- [Read/Write APIs](#readwrite-apis)
    - [Example for reading/writing records one by one](#example-for-readingwriting-records-one-by-one)
    - [Example for scanning records](#example-for-scanning-records)
    - [Example for multi-threading](#example-for-multi-threading)
    - [Example for variable-length keys](#example-for-variable-length-keys)
    - [Example for bulk-loading (WIP)](#example-for-bulk-loading)

## Read/Write APIs

Our implementations have the following read/write APIs:

- `Read(key, value)`: read (i.e., get) the payload corresponding to a given key if it exists,
- `Scan(begin_key, end_key)`: perform a range scan with given begin/end keys,
- `Write(key, value)`: write (i.e., put) a given key/payload pair,
- `Insert(key, value)`: insert a given key/payload pair if the given key does not exist in an index,
- `Update(key, value)`: update the record corresponding to a given key with a given payload, and
- `Delete(key)`: delete the record corresponding to a given key from an index.

### Example for reading/writing records one by one

This is a snippet for using our BwTree, and you can use the other implementations in the same ways.

```cpp
#include <iostream>

#include "bw_tree/bw_tree.hpp"

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::bw_tree::BwTreeFixLen<Key, Value>;
using ::dbgroup::index::bw_tree::ReturnCode;

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char **argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};

  /*####################################################################################
   * Read API examples
   *##################################################################################*/
  std::cout << "Read API:" << std::endl;

  // read a not inserted key
  auto &&val = index.Read(0UL);
  if (!val) {
    std::cout << "Reading the value of key '0' was failed." << std::endl
              << "NOTE: 'std::nullopt' is returned if keys are not found." << std::endl;
  }

  /*####################################################################################
   * Write API examples
   *##################################################################################*/
  std::cout << std::endl << "Write API:" << std::endl;

  // write a key/value pair
  auto rc = index.Write(0UL, 0UL);
  if (rc == ReturnCode::kSuccess) {
    std::cout << "(0, 0) was stored by the write API." << std::endl
              << "NOTE: the return code of the write API is always 'kSuccess'." << std::endl;
  }

  // read the written value
  val = index.Read(0UL);
  if (val) {
    std::cout << "The value of key '0' was successfully read: " << *val << "." << std::endl;
  }

  /*####################################################################################
   * Insert API examples
   *##################################################################################*/
  std::cout << std::endl << "Insert API:" << std::endl;

  // insert a duplicate key
  rc = index.Insert(0UL, 1UL);
  if (rc == ReturnCode::kKeyExist) {
    // inserting duplicate keys must fail
    std::cout << "Inserting (0, 1) was failed." << std::endl;
  }

  // insert a unique key
  rc = index.Insert(1UL, 1UL);
  if (rc == ReturnCode::kSuccess) {
    std::cout << "(1, 1) was stored by the insert API." << std::endl;
  }

  // read the inserted value
  val = index.Read(1UL);
  if (val) {
    std::cout << "The value of key '1' was successfully read: " << *val << "." << std::endl;
  }

  /*####################################################################################
   * Update API examples
   *##################################################################################*/
  std::cout << std::endl << "Update API:" << std::endl;

  // update a not inserted key
  rc = index.Update(2UL, 2UL);
  if (rc == ReturnCode::kKeyNotExist) {
    // updating non-existent keys must fail
    std::cout << "Updating (2, 2) was failed." << std::endl;
  }

  // update the inserted value
  rc = index.Update(1UL, 2UL);
  if (rc == ReturnCode::kSuccess) {
    std::cout << "(1, 2) was stored by the update API." << std::endl;
  }

  // read the updated value
  val = index.Read(1UL);
  if (val) {
    std::cout << "The value of key '1' was successfully read: " << *val << "." << std::endl;
  }

  /*####################################################################################
   * Delete API examples
   *##################################################################################*/
  std::cout << std::endl << "Delete API:" << std::endl;

  // delete a not inserted key
  rc = index.Delete(2UL);
  if (rc == ReturnCode::kKeyNotExist) {
    // deleting non-existent keys must fail
    std::cout << "Deleting (2, x) was failed." << std::endl;
  }

  // delete the inserted value
  rc = index.Delete(1UL);
  if (rc == ReturnCode::kSuccess) {
    std::cout << "(1, 2) was removed by the delete API." << std::endl;
  }

  // read the deleted key
  val = index.Read(1UL);
  if (!val) {
    std::cout << "Reading the value of key '1' was failed." << std::endl;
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
NOTE: the return code of the write API is always 'kSuccess'.
The value of key '0' was successfully read: 0.

Insert API:
Inserting (0, 1) was failed.
(1, 1) was stored by the insert API.
The value of key '1' was successfully read: 1.

Update API:
Updating (2, 2) was failed.
(1, 2) was stored by the update API.
The value of key '1' was successfully read: 2.

Delete API:
Deleting (2, x) was failed.
(1, 2) was removed by the delete API.
Reading the value of key '1' was failed.
```

### Example for scanning records

A `Scan` function returns an iterator for scanning results. We prepare a `HasNext` function and `*`/`++` operators to access scan results.

```cpp
#include <iostream>

#include "bw_tree/bw_tree.hpp"

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::bw_tree::BwTreeFixLen<Key, Value>;
using ::dbgroup::index::bw_tree::ReturnCode;

constexpr auto kOpen = ::dbgroup::index::bw_tree::kOpen;
constexpr auto kClosed = ::dbgroup::index::bw_tree::kClosed;

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char **argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};
  std::optional<std::pair<Key, bool>> begin_key = std::nullopt;
  std::optional<std::pair<Key, bool>> end_key = std::nullopt;

  // write key/value pairs
  for (size_t i = 0; i < 10UL; ++i) {
    index.Write(i, i);
  }

  /*####################################################################################
   * Full Scan
   *##################################################################################*/
  std::cout << "Full Scan:" << std::endl;
  for (auto &&iter = index.Scan(); iter.HasNext(); ++iter) {
    const auto &[key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << std::endl;

    // NOTE: you can get keys and payloads separately
    // const auto &key = iter.GetKey();
    // const auto &value = iter.GetPayload();
  }

  /*####################################################################################
   * Scan with closed-interval
   *##################################################################################*/
  std::cout << std::endl << "Scan with closed-interval (-infinity, 5]:" << std::endl;
  begin_key = std::nullopt;
  end_key = std::make_pair(5UL, kClosed);
  for (auto &&iter = index.Scan(begin_key, end_key); iter.HasNext(); ++iter) {
    const auto &[key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << std::endl;
  }
  std::cout << "NOTE: 'std::nullopt' is treated as infinity." << std::endl;

  /*####################################################################################
   * Scan with open-interval
   *##################################################################################*/
  std::cout << std::endl << "Scan with open-interval (5, infinity):" << std::endl;
  begin_key = std::make_pair(5UL, kOpen);
  end_key = std::nullopt;
  for (auto &&iter = index.Scan(begin_key, end_key); iter.HasNext(); ++iter) {
    const auto &[key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << std::endl;
  }

  /*####################################################################################
   * Scan with open/closed-interval
   *##################################################################################*/
  std::cout << std::endl << "Scan with open/closed-interval (2, 7]:" << std::endl;
  begin_key = std::make_pair(2UL, kOpen);
  end_key = std::make_pair(7UL, kClosed);
  for (auto &&iter = index.Scan(begin_key, end_key); iter.HasNext(); ++iter) {
    const auto &[key, value] = *iter;
    std::cout << "(" << key << ", " << value << ")" << std::endl;
  }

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
```

### Example for multi-threading

Our implementations are thread-safe. You can call all the APIs from multi-threads concurrently. Note that concurrent writes follow the last-write-win protocol, and so you need to some concurrency control methods (e.g., snapshot isolation) externally to guarantee the strict order of read/write operations.

```cpp
#include <iostream>
#include <memory>
#include <thread>
#include <vector>

#include "bw_tree/bw_tree.hpp"

using Key = uint64_t;
using Value = uint64_t;

using Index = ::dbgroup::index::bw_tree::BwTreeFixLen<Key, Value>;

auto
Sum(const std::unique_ptr<Index> &index)  //
    -> uint64_t
{
  uint64_t sum = 0;
  for (auto &&iter = index->Scan(); iter.HasNext(); ++iter) {
    sum += iter.GetPayload();
  }
  return sum;
}

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char **argv)  //
    -> int
{
  // create an instance of a target index
  auto &&index = std::make_unique<Index>();

  // a lambda function for a multi-threading example
  auto f = [&](const uint64_t begin_id, const uint64_t end_id) {
    for (uint64_t i = begin_id; i < end_id; ++i) {
      index->Write(i, i);
    }
  };

  // write values by a single thread
  std::vector<std::thread> threads{};
  threads.emplace_back(f, 0, 4e6);
  for (auto &&t : threads) t.join();

  // compute the sum of all the values for validation
  std::cout << "Sum of values written in a single thread: " << Sum(index) << std::endl;

  // reset a Bw-tree instance
  index = std::make_unique<Index>();

  // write values by four threads
  threads.clear();
  threads.emplace_back(f, 0, 1e6);
  threads.emplace_back(f, 1e6, 2e6);
  threads.emplace_back(f, 2e6, 3e6);
  threads.emplace_back(f, 3e6, 4e6);
  for (auto &&t : threads) t.join();

  // check all the values are written
  std::cout << "Sum of values written in multi threads  : " << Sum(index) << std::endl;

  return 0;
}
```

This code will output the following results.

```txt
Sum of values written in a single thread: 7999998000000
Sum of values written in multi threads  : 7999998000000
```

### Example for variable-length keys

If you use variable-length keys (i.e., binary data), you need to define a specialized `IsVariableLengthData` function and give their lengths as the third argument for write APIs. Note that our indexes do *NOT* support variable-length payloads for simplicity of implementation.

```cpp
#include <iostream>

#include "bw_tree/bw_tree.hpp"

using Key = char *;
using Value = uint64_t;
using Comp = ::dbgroup::index::bw_tree::CompareAsCString;

using Index = ::dbgroup::index::bw_tree::BwTreeVarLen<Key, Value, Comp>;

// define specialization for variable-length data
template <>
constexpr auto ::dbgroup::index::bw_tree::IsVariableLengthData<Key>()  //
    -> bool
{
  return true;
}

auto
main(  //
    [[maybe_unused]] int argc,
    [[maybe_unused]] char **argv)  //
    -> int
{
  // create an instance of a target index
  Index index{};

  // write records with variable-length keys
  size_t count = 0;
  index.Write("frank", count++, sizeof("frank"));
  index.Write("alice", count++, sizeof("alice"));
  index.Write("carol", count++, sizeof("carol"));
  index.Write("bob", count++, sizeof("bob"));
  index.Write("george", count++, sizeof("george"));
  index.Write("ellen", count++, sizeof("ellen"));
  index.Write("dave", count++, sizeof("dave"));

  // scan written records
  for (auto &&iter = index.Scan(); iter.HasNext(); ++iter) {
    const auto &[key, value] = *iter;
    std::cout << key << ": " << value << std::endl;
  }

  return 0;
}
```

This code will output the following results.

```txt
alice: 1
bob: 3
carol: 2
dave: 6
ellen: 5
frank: 0
george: 4
```

### Example for bulk-loading

If you use bulk-load api, please prepare an EntryArray, which is a vector of tuples of key, payload, key length, and payload length.

```cpp
#include <iostream>

#include "bztree/bztree.hpp"

using Key = uint64_t;
using Value = uint64_t;

using BzTree_t = ::dbgroup::index::bztree::BzTree<Key, Value>;
using ::dbgroup::index::bztree::ReturnCode;

using Entry = ::dbgroup::index::bztree::BulkloadEntry<Key, Value>;
using EntryArray = std::vector<Entry>;

int
main([[maybe_unused]] int argc, [[maybe_unused]] char** argv)
{
  // create a BzTree instance
  BzTree_t bztree{};

  // create entries
  EntryArray entries;
  for (Key i = 0; i <= 4096; ++i) {
    entries.emplace_back(Entry{i, i});
  }

  // bulk-load entries
  bztree.BulkLoadForSingleThread(entries);

  // read bulk-loaded key and one key that has not been inserted
  for (Key i = 0; i <= 4096 + 1; ++i) {
    auto [rc, value] = bztree.Read(i);

    if (rc != ReturnCode::kSuccess) {
      std::cout << "Search key: " << i << std::endl;
      std::cout << "Return code: " << rc << std::endl;
    }
  }

  return 0;
}
```

This code will output the following results.

```txt
Search key: 4097
Return code: 1
```
