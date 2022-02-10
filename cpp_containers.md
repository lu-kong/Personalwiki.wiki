## Containers

### Basics
* In C++, Very large idea to treat with...
* We need something to store our data. Containers are something in the STL to supply the service to store data.
* What's in the STL？
  * Containers
  * Iterators
  * Functions
  * Algorithms
* Types of containers
  * Sequence containers
    * Simple Units (vector, deque, list, tuple)
    * Adaptors     (with wrapper to deliver service...)
  * Associative Containers
    * Ordered
    * Unordered

### Deep Implementations (Of containers)
* Vector: `std::vector` consists of a fixed-sized array.
* Deque: Arrange a series of data in connected `boxes`.
  * each `box` has capacity and once is plain, new data will be saved in its neighbour box.
  * When `boxes` are used up in one side, re-allocate some `boxes` in both side.

`std::vector`: use for almost everything \
`std::deque`: use if you are frequently inserting/removing at front \
`std::list`: use very rarely, and only if you need to split/join multiple lists

### Wrapper（封装）
```c++
template<
    class T,
    class Container = std::deque<T>
> class queue;

template<
    class T,
    class Container = std::deque<T>
> class stack;
```
Some concrete examples

```c++
std::queue<int> stack_deque;                    // Container = std::deque
std::queue<int, std::list<int>> stack_list;     // Container = std::list
std::queue<int, std::vector<int>> stack_vector; // Container = std::vector
```

### Associative Containers
* Types: `set`, `map`
* STL maps actually store pairs! Every `std::map<K, V>` is actually backed by:
`std::pair<const K, V>`
  * Attention to the `const K`, you know why it is const?
* if using simple data types/you’re familiar with hash functions, use `std::unordered_map` and `std::unordered_set`.

[Next, Iterator and Pointer](cpp_pointer/)
