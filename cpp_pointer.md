## Iterator and Pointer

* Problem at the beginning, how can we loop over collections?
```c++
std::vector<int> vec{3, 1, 4, 1, 5, 9};
for (std::size_t i = 0; i < vec.size(); ++i) {
    const auto& elem = vec[i];
    cout << elem << endl;
}
std::set<int> s{3, 1, 4, 1, 5, 9};
for (uhh; wait a sec; what++) {
    const auto& elem; //= = ?
    cout << elem << endl;
}
```

### Iterators
* `Iterators` are used for accessing containers. Another important thing in `STL`. Generally, STL iterators support the following operations:
```c++
std::set<type> s = {0, 1, 2, 3, 4};
std::set::iterator iter = s.begin();    // at 0
++iter;                                 // at 1
*iter;                                  // 1
(iter != s.end());                      // can compare iterator equality
auto second_iter = iter;                // "copy construction"
```
* Well organized pointer: implemented for different container so that no mistakes when container struct change scale or reallocate memory.
* For looping again:
```c++
std::set<int> set{3, 1, 4, 1, 5, 9};
for (auto iter = set.begin(); iter != set.end(); ++iter) {
const auto& elem = *iter;
cout << elem << endl;
}
std::map<int> map{{1, 6}, {1, 8}, {0, 3}, {3, 9}};
for (auto iter = map.begin(); iter != map.end(); ++iter) {
    const auto& [key, value] = *iter;
    cout << key << ":" << value << ", " << endl;
}

// Or ...
std::set<int> set{3, 1, 4, 1, 5, 9};
for (const auto& elem : set) {
    cout << elem << endl;
}

std::map<int> map{{1, 6}, {1, 8}, {0, 3}, {3, 9}};
for (const auto& [key, value] : map) {
    cout << key << ":" << value << ", " << endl;
}
```
### `++i` or `i++`
`++iter` returns the value after being incremented!
`iter++` returns the previous value and then increments it. (wastes
just a bit of time)

### Pointers
* One of the main strengths of C++: accessing objects by address! 
* When variables are created, they're given an address in memory.
* Pointers are objects that store and address and type of variable.
* To get the value of a pointer, we can dereference it (get the object referenced by
the pointer)

[Next, Class](cpp_class/)