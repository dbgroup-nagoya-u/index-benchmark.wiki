- [Read/Write APIs](#readwrite-apis)
    - [Standard APIs](#standard-apis)
    - [Iterators for Scanning](#iterators-for-scanning)
    - [Example for reading/writing records one by one](#example-for-readingwriting-records-one-by-one)
    - [Example for scanning records](#example-for-scanning-records)
    - [Example for multi-threading](#example-for-multi-threading)
    - [Example for merging payloads](#example-for-merging-payloads)
    - [Example for variable-length data](#example-for-variable-length-data)
    - [Example for bulkloading](#example-for-bulkloading)

## Read/Write APIs

Each of our index implementations provides two kinds of classes, and all the implementations share the same read/write APIs.

- Standard classes (e.g., `BTree` for our B<sup>+</sup>-tree) accept both fixed-length and variable-length keys/payloads. Their APIs receive the lengths of keys and payloads explicitly and output payloads via `PayloadBuf` (see [Standard APIs](#standard-apis)).
- Fixed-length wrappers (e.g., `BTreeFixLen`), whose names have the `FixLen` suffix, accept only fixed-length payloads. Their APIs use `sizeof(Key)` as the default key length and return payloads via `std::optional`.

The fixed-length wrappers have the following read/write APIs (arguments in brackets are optional):

- `Read(key[, key_len])`: read (i.e., get) the payload corresponding to a given key. It returns the payload if the key exists, and `std::nullopt` otherwise.
- `Scan([begin_key, end_key])`: perform a range scan in ascending order with given begin/end keys. It returns an iterator for accessing scan results.
- `ScanBackward([begin_key, end_key])`: perform a range scan in descending order with given begin/end keys. It returns an iterator for accessing scan results.
- `Write(key, payload[, key_len, merger])`: write (i.e., put) a given key/payload pair. This API always succeeds and returns nothing.
- `Upsert(key, payload[, key_len, merger])`: update or insert a given key/payload pair. It returns the previous payload if the key exists (i.e., the record is updated), and `std::nullopt` otherwise (i.e., a new record is inserted).
- `Insert(key, payload[, key_len])`: insert a given key/payload pair if the key does not exist in an index. It returns `std::nullopt` if succeeded, and the existing payload otherwise.
- `Update(key, payload[, key_len, merger])`: update the record corresponding to a given key with a given payload. It returns the previous payload if succeeded, and `std::nullopt` otherwise (i.e., the key does not exist).
- `Delete(key[, key_len])`: delete the record corresponding to a given key from an index. It returns the deleted payload if succeeded, and `std::nullopt` otherwise (i.e., the key does not exist).
- `Bulkload(entries[, thread_num, ...])`: load sorted key/payload pairs into an empty index (see [Example for bulkloading](#example-for-bulkloading)).

If you give `merger` (a function pointer of `::dbgroup::index::Merger`), the write APIs merge a given payload with the existing one instead of overwriting it (see [Example for merging payloads](#example-for-merging-payloads)). If the lengths of keys or payloads are invalid, these APIs throw `std::invalid_argument`.

### Standard APIs

The standard classes have the following APIs. `PayloadBuf` (i.e., `Index::PayloadBuf`) is a buffer for receiving a payload: `buf.Get()` returns the stored payload (a read-only pointer to the buffer for variable-length payloads), and `buf.len` holds its length. A null `PayloadBuf` pointer means that the API does not output the payload.

```cpp
// read a payload into `out` and return true if the key exists
auto Read(const Key& key, size_t key_len, PayloadBuf* out) -> bool;

// perform a range scan in ascending/descending order
auto Scan(const ScanKey<Key>& begin_key = std::nullopt,
          const ScanKey<Key>& end_key = std::nullopt) -> Iterator<true>;
auto ScanBackward(const ScanKey<Key>& begin_key = std::nullopt,
                  const ScanKey<Key>& end_key = std::nullopt) -> Iterator<false>;

// write a key/payload pair (always succeed)
void Write(const Key& key, size_t key_len, const Payload& payload, size_t pay_len,
           Merger<Payload, Payload> merger = nullptr);

// return true if an existing record is updated (`old` receives its previous payload)
auto Upsert(const Key& key, size_t key_len, const Payload& payload, size_t pay_len,
            PayloadBuf* old = nullptr, Merger<Payload, Payload> merger = nullptr) -> bool;

// return true if a new record is inserted (`old` receives the existing payload otherwise)
auto Insert(const Key& key, size_t key_len, const Payload& payload, size_t pay_len,
            PayloadBuf* old = nullptr) -> bool;

// return true if the key exists (`old` receives its previous payload)
template <class T = Payload>
auto Update(const Key& key, size_t key_len, const T& payload, size_t pay_len,
            PayloadBuf* old = nullptr, Merger<Payload, T> merger = nullptr) -> bool;

// return true if the key exists (`old` receives its deleted payload)
auto Delete(const Key& key, size_t key_len, PayloadBuf* old = nullptr) -> bool;

// bulkload sorted entries without duplicate keys into an empty index
template <class Entry>
void Bulkload(const std::vector<Entry>& entries, size_t thread_num = 1, ...);
```

If `Read` returns `false`, the contents of `out` are unspecified. `Update` can also receive a delta of the `Delta` class (a template parameter of the standard classes) by `Update<Delta>(...)`, which requires `merger` to apply the delta to the current payload.

### Iterators for Scanning

`Scan` and `ScanBackward` receive begin/end keys as `::dbgroup::index::ScanKey<Key>`, which is `std::optional<std::tuple<Key, size_t, bool>>`: a key, its length, and a flag for indicating whether the range includes the key (`::dbgroup::index::kClosed`) or not (`::dbgroup::index::kOpen`). `std::nullopt` means an unbounded range. Note that `ScanBackward` also receives a smaller begin key and a larger end key.

An iterator has the following APIs:

- `operator bool`: return `true` if the iterator indicates a record (i.e., you can continue scanning),
- `operator*`: return a pair of the key and payload indicated by the iterator,
- `operator++`: forward the iterator,
- `GetKey`/`GetPayload`: return the key/payload indicated by the iterator, and
- `GetKeyLength`/`GetPayloadLength`: return the length of the key/payload indicated by the iterator.

An iterator holds a guard for garbage collection, so it must be destroyed before its index (long-lived iterators also delay releasing garbage). Since the guards cannot be nested, a thread holding an iterator must not call the other APIs of the index. For variable-length keys/payloads, the iterator returns pointers to its internal buffer, which are invalidated by forwarding or destroying the iterator.

### Example for reading/writing records one by one

This is a snippet for using our B<sup>+</sup>-tree, and you can use the other implementations in the same ways by replacing the header and class (e.g., `<dbgroup/index/bw_tree/bw_tree.hpp>` and `::dbgroup::index::bw_tree::BwTreeFixLen` for our Bw-tree).

```cpp
// C++ standard libraries
#include <cstdint>
#include <iostream>

// our libraries
#include <dbgroup/index/b_tree/b_tree.hpp>

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::b_tree::BTreeFixLen<Key, Value>;

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char** argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};

  /*##########################################################################*
   * Read API examples
   *##########################################################################*/
  std::cout << "Read API:" << '\n';

  // read a not inserted key
  auto val = index.Read(0UL);
  if (!val) {
    std::cout << "Reading the value of key '0' was failed." << '\n'
              << "NOTE: 'std::nullopt' is returned if keys are not found." << '\n';
  }

  /*##########################################################################*
   * Write API examples
   *##########################################################################*/
  std::cout << '\n' << "Write API:" << '\n';

  // write a key/value pair (the write API always succeeds)
  index.Write(0UL, 0UL);
  std::cout << "(0, 0) was stored by the write API." << '\n';

  // read the written value
  val = index.Read(0UL);
  if (val) {
    std::cout << "The value of key '0' was successfully read: " << *val << "." << '\n';
  }

  /*##########################################################################*
   * Upsert API examples
   *##########################################################################*/
  std::cout << '\n' << "Upsert API:" << '\n';

  // upsert an existing key
  auto old = index.Upsert(0UL, 1UL);
  if (old) {
    std::cout << "(0, 1) was stored by the upsert API." << '\n'
              << "NOTE: the previous value is returned if keys exist: " << *old << "." << '\n';
  }

  /*##########################################################################*
   * Insert API examples
   *##########################################################################*/
  std::cout << '\n' << "Insert API:" << '\n';

  // insert a duplicate key
  old = index.Insert(0UL, 2UL);
  if (old) {
    // inserting duplicate keys must fail
    std::cout << "Inserting (0, 2) was failed." << '\n'
              << "NOTE: the existing value is returned if keys exist: " << *old << "." << '\n';
  }

  // insert a unique key
  old = index.Insert(1UL, 1UL);
  if (!old) {
    std::cout << "(1, 1) was stored by the insert API." << '\n';
  }

  // read the inserted value
  val = index.Read(1UL);
  if (val) {
    std::cout << "The value of key '1' was successfully read: " << *val << "." << '\n';
  }

  /*##########################################################################*
   * Update API examples
   *##########################################################################*/
  std::cout << '\n' << "Update API:" << '\n';

  // update a not inserted key
  old = index.Update(2UL, 2UL);
  if (!old) {
    // updating non-existent keys must fail
    std::cout << "Updating (2, 2) was failed." << '\n';
  }

  // update the inserted value
  old = index.Update(1UL, 2UL);
  if (old) {
    std::cout << "(1, 2) was stored by the update API (previous value: " << *old << ")." << '\n';
  }

  // read the updated value
  val = index.Read(1UL);
  if (val) {
    std::cout << "The value of key '1' was successfully read: " << *val << "." << '\n';
  }

  /*##########################################################################*
   * Delete API examples
   *##########################################################################*/
  std::cout << '\n' << "Delete API:" << '\n';

  // delete a not inserted key
  old = index.Delete(2UL);
  if (!old) {
    // deleting non-existent keys must fail
    std::cout << "Deleting (2, x) was failed." << '\n';
  }

  // delete the inserted value
  old = index.Delete(1UL);
  if (old) {
    std::cout << "(1, " << *old << ") was removed by the delete API." << '\n';
  }

  // read the deleted key
  val = index.Read(1UL);
  if (!val) {
    std::cout << "Reading the value of key '1' was failed." << '\n';
  }

  return 0;
}
```

This code will output the following results.

```txt
Read API:
Reading the value of key '0' was failed.
NOTE: 'std::nullopt' is returned if keys are not found.

Write API:
(0, 0) was stored by the write API.
The value of key '0' was successfully read: 0.

Upsert API:
(0, 1) was stored by the upsert API.
NOTE: the previous value is returned if keys exist: 0.

Insert API:
Inserting (0, 2) was failed.
NOTE: the existing value is returned if keys exist: 1.
(1, 1) was stored by the insert API.
The value of key '1' was successfully read: 1.

Update API:
Updating (2, 2) was failed.
(1, 2) was stored by the update API (previous value: 1).
The value of key '1' was successfully read: 2.

Delete API:
Deleting (2, x) was failed.
(1, 2) was removed by the delete API.
Reading the value of key '1' was failed.
```

### Example for scanning records

`Scan` and `ScanBackward` return an iterator for accessing scan results. You can access the scan results by `operator bool` and `*`/`++` operators.

```cpp
// C++ standard libraries
#include <cstdint>
#include <iostream>
#include <tuple>

// our libraries
#include <dbgroup/index/b_tree/b_tree.hpp>
#include <dbgroup/index/utility.hpp>

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::b_tree::BTreeFixLen<Key, Value>;
using ScanKey = ::dbgroup::index::ScanKey<Key>;

constexpr auto kOpen = ::dbgroup::index::kOpen;
constexpr auto kClosed = ::dbgroup::index::kClosed;
constexpr size_t kKeyLen = sizeof(Key);

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char** argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};
  ScanKey begin_key = std::nullopt;
  ScanKey end_key = std::nullopt;

  // write key/value pairs
  for (Key i = 0; i < 10UL; ++i) {
    index.Write(i, i);
  }

  /*##########################################################################*
   * Full Scan
   *##########################################################################*/
  std::cout << "Full Scan:" << '\n';
  for (auto iter = index.Scan(); iter; ++iter) {
    const auto& [key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << '\n';

    // NOTE: you can get keys and payloads separately
    // const auto key = iter.GetKey();
    // const auto value = iter.GetPayload();
  }

  /*##########################################################################*
   * Scan with closed-interval
   *##########################################################################*/
  std::cout << '\n' << "Scan with closed-interval (-infinity, 5]:" << '\n';
  begin_key = std::nullopt;
  end_key = std::make_tuple(5UL, kKeyLen, kClosed);
  for (auto iter = index.Scan(begin_key, end_key); iter; ++iter) {
    const auto& [key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << '\n';
  }
  std::cout << "NOTE: 'std::nullopt' is treated as infinity." << '\n';

  /*##########################################################################*
   * Scan with open-interval
   *##########################################################################*/
  std::cout << '\n' << "Scan with open-interval (5, infinity):" << '\n';
  begin_key = std::make_tuple(5UL, kKeyLen, kOpen);
  end_key = std::nullopt;
  for (auto iter = index.Scan(begin_key, end_key); iter; ++iter) {
    const auto& [key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << '\n';
  }

  /*##########################################################################*
   * Scan with open/closed-interval
   *##########################################################################*/
  std::cout << '\n' << "Scan with open/closed-interval (2, 7]:" << '\n';
  begin_key = std::make_tuple(2UL, kKeyLen, kOpen);
  end_key = std::make_tuple(7UL, kKeyLen, kClosed);
  for (auto iter = index.Scan(begin_key, end_key); iter; ++iter) {
    const auto& [key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << '\n';
  }

  /*##########################################################################*
   * Backward Scan
   *##########################################################################*/
  std::cout << '\n' << "Backward scan with open/closed-interval (2, 7]:" << '\n';
  for (auto iter = index.ScanBackward(begin_key, end_key); iter; ++iter) {
    const auto& [key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << '\n';
  }
  std::cout << "NOTE: begin/end keys are given in ascending order." << '\n';

  return 0;
}
```

This code will output the following results.

```txt
Full Scan:
(0, 0)
(1, 1)
(2, 2)
(3, 3)
(4, 4)
(5, 5)
(6, 6)
(7, 7)
(8, 8)
(9, 9)

Scan with closed-interval (-infinity, 5]:
(0, 0)
(1, 1)
(2, 2)
(3, 3)
(4, 4)
(5, 5)
NOTE: 'std::nullopt' is treated as infinity.

Scan with open-interval (5, infinity):
(6, 6)
(7, 7)
(8, 8)
(9, 9)

Scan with open/closed-interval (2, 7]:
(3, 3)
(4, 4)
(5, 5)
(6, 6)
(7, 7)

Backward scan with open/closed-interval (2, 7]:
(7, 7)
(6, 6)
(5, 5)
(4, 4)
(3, 3)
NOTE: begin/end keys are given in ascending order.
```

### Example for multi-threading

Our implementations are thread-safe. You can call all the read/write APIs except `Bulkload` from multiple threads concurrently. Note that concurrent writes follow the last-writer-wins protocol, and so you need some concurrency control methods (e.g., snapshot isolation) externally to guarantee the strict order of read/write operations.

```cpp
// C++ standard libraries
#include <cstdint>
#include <iostream>
#include <memory>
#include <thread>
#include <vector>

// our libraries
#include <dbgroup/index/b_tree/b_tree.hpp>

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::b_tree::BTreeFixLen<Key, Value>;

constexpr uint64_t kRecNum = 4'000'000;
constexpr uint64_t kThreadNum = 4;

auto
Sum(               //
    Index& index)  //
    -> uint64_t
{
  uint64_t sum = 0;
  for (auto iter = index.Scan(); iter; ++iter) {
    sum += iter.GetPayload();
  }
  return sum;
}

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char** argv)  //
    -> int
{
  // create an instance of a target index
  auto index = std::make_unique<Index>();

  // a lambda function for a multi-threading example
  auto f = [&](const uint64_t begin_id, const uint64_t end_id) {
    for (uint64_t i = begin_id; i < end_id; ++i) {
      index->Write(i, i);
    }
  };

  // write values by a single thread
  std::vector<std::thread> threads{};
  threads.emplace_back(f, 0, kRecNum);
  for (auto&& t : threads) t.join();

  // compute the sum of all the values for validation
  std::cout << "Sum of values written in a single thread: " << Sum(*index) << '\n';

  // reset an index instance
  index = std::make_unique<Index>();

  // write values by four threads
  threads.clear();
  constexpr auto kRecPerThread = kRecNum / kThreadNum;
  for (uint64_t i = 0; i < kThreadNum; ++i) {
    threads.emplace_back(f, i * kRecPerThread, (i + 1) * kRecPerThread);
  }
  for (auto&& t : threads) t.join();

  // check all the values are written
  std::cout << "Sum of values written in multi threads  : " << Sum(*index) << '\n';

  return 0;
}
```

This code will output the following results.

```txt
Sum of values written in a single thread: 7999998000000
Sum of values written in multi threads  : 7999998000000
```

### Example for merging payloads

The write APIs (`Write`, `Upsert`, and `Update`) can merge a given payload with the existing one by `merger`, which is a function pointer of `::dbgroup::index::Merger`. A merger receives the current payload and its length, a given payload (or delta) and its length, and an output buffer, and it returns the length of the merged payload. `Write` and `Upsert` store a given payload as is if the key does not exist. Since a merger may be called multiple times due to retries, it must not have side effects.

```cpp
// C++ standard libraries
#include <cstddef>
#include <cstdint>
#include <iostream>

// our libraries
#include <dbgroup/index/b_tree/b_tree.hpp>

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::b_tree::BTreeFixLen<Key, Value>;

// a merger for adding a given value to a current one
auto
Add(  //
    const Value* old_val,
    [[maybe_unused]] size_t old_len,
    const Value* delta,
    [[maybe_unused]] size_t delta_len,
    Value* out)  //
    -> size_t
{
  *out = *old_val + *delta;
  return sizeof(Value);
}

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char** argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};

  // write values with a merger (a new value is written as is)
  for (Value i = 1; i <= 10UL; ++i) {
    index.Write(0UL, i, sizeof(Key), &Add);
  }
  std::cout << "Sum of 1 to 10 by the write API: " << *index.Read(0UL) << '\n';

  // update a value with a merger
  const auto old = index.Update(0UL, 45UL, sizeof(Key), &Add);
  std::cout << "Previous value: " << *old << '\n' << "Current value : " << *index.Read(0UL) << '\n';

  return 0;
}
```

This code will output the following results.

```txt
Sum of 1 to 10 by the write API: 55
Previous value: 55
Current value : 100
```

### Example for variable-length data

By default, our implementations treat only `std::byte *` as variable-length data. To use other classes (e.g., `char *`) as variable-length keys or payloads, specialize `::dbgroup::index::IsVarLenData` before including the headers of indexes. Since the fixed-length wrappers do not accept variable-length payloads, use the standard classes and `PayloadBuf` for them.

Indexes that have the `Comp` template parameter (e.g., B<sup>+</sup>-trees) sort keys by it, so you need to give a comparator for variable-length keys (e.g., `::dbgroup::index::CompareAsCString` for null-terminated strings). Indexes without `Comp` (e.g., ARTs) compare keys as byte sequences, so omit the comparator for them; see the README of each implementation for its key order. The maximum lengths of variable-length keys and payloads are set by the build options of each implementation (e.g., `B_TREE_MAX_VARLEN_KEY_SIZE` and `B_TREE_MAX_VARLEN_PAYLOAD_SIZE`, `256` by default).

```cpp
// C++ standard libraries
#include <cstddef>
#include <iostream>
#include <string>
#include <vector>

// our libraries
#include <dbgroup/index/utility.hpp>

// define specialization for variable-length data before including indexes
template <>
constexpr auto ::dbgroup::index::IsVarLenData<char*>() noexcept  //
    -> bool
{
  return true;
}

// our libraries
#include <dbgroup/index/b_tree/b_tree.hpp>

using Key = char*;
using Value = char*;
using Comp = ::dbgroup::index::CompareAsCString;

using Index = ::dbgroup::index::b_tree::BTree<Key, Value, Comp>;

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char** argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};

  // write records with variable-length keys and payloads
  std::vector<std::string> keys{"frank", "alice", "carol", "bob", "george", "ellen", "dave"};
  for (size_t i = 0; i < keys.size(); ++i) {
    auto& key = keys[i];
    auto value = std::string(i + 1, '*');
    // NOTE: lengths include the terminating null characters
    index.Write(key.data(), key.size() + 1, value.data(), value.size() + 1);
  }

  // read a payload by using a buffer
  Index::PayloadBuf buf{};
  std::string key = "carol";
  if (index.Read(key.data(), key.size() + 1, &buf)) {
    std::cout << "The value of key 'carol': " << buf.Get() << " (" << buf.len << " bytes)" << '\n';
  }

  // scan written records
  std::cout << '\n' << "Full Scan:" << '\n';
  for (auto iter = index.Scan(); iter; ++iter) {
    const auto& [key, value] = *iter;
    std::cout << key << ": " << value << '\n';
  }

  return 0;
}
```

This code will output the following results.

```txt
The value of key 'carol': *** (4 bytes)

Full Scan:
alice: **
bob: ****
carol: ***
dave: *******
ellen: ******
frank: *
george: *****
```

### Example for bulkloading

`Bulkload` loads given entries into an empty index. Prepare a vector of entries (`std::pair` or `std::tuple`) whose keys are unique and sorted in ascending order. Each entry consists of a key and a payload, optionally followed by the length of the key (for variable-length keys) and the length of the payload (required for variable-length payloads). You can also give the number of threads for bulkloading as the second argument.

`Bulkload` must not be called concurrently with other APIs. If entries are not sorted without duplicates or have invalid lengths, it throws `std::invalid_argument`, and if an index is not empty, it throws `std::logic_error`.

```cpp
// C++ standard libraries
#include <cstdint>
#include <iostream>
#include <utility>
#include <vector>

// our libraries
#include <dbgroup/index/b_tree/b_tree.hpp>

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::b_tree::BTreeFixLen<Key, Value>;
using Entry = std::pair<Key, Value>;

constexpr uint64_t kRecNum = 4'000'000;

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char** argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};

  // create sorted entries without duplicate keys
  std::vector<Entry> entries{};
  entries.reserve(kRecNum);
  for (Key i = 0; i < kRecNum; ++i) {
    entries.emplace_back(i, i);
  }

  // bulkload the entries by four threads
  index.Bulkload(entries, 4);

  // read bulkloaded keys and one key that has not been inserted
  size_t found = 0;
  for (Key i = 0; i <= kRecNum; ++i) {
    if (index.Read(i)) {
      ++found;
    } else {
      std::cout << "Key '" << i << "' was not found." << '\n';
    }
  }
  std::cout << "The number of bulkloaded records: " << found << '\n';

  return 0;
}
```

This code will output the following results.

```txt
Key '4000000' was not found.
The number of bulkloaded records: 4000000
```
