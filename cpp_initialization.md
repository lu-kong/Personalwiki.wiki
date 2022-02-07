## Initialization
* **Definition**: How we provide initial values to variables.
* Basically initialization can be done when defining the types. Remark two different to initialize the Student struct.
* Multiple ways to initialize a pair...
```c++
std::pair<int, string> numSuffix1 = {1,"st"};
std::pair<int, string> numSuffix2;
numSuffix2.first = 2;
numSuffix2.second = "nd";
std::pair<int, string> numSuffix2 = std::make_pair(3, "rd");
```
* Initialization of vectors.
```c++
std::vector<int> vec1(3,5);   // makes {5, 5, 5}, not {3, 5}!
std::vector<int> vec2;
vec2 = {3,5};                 // initialize vec2 to {3, 5} after its declared
```
### Uniform initialization
* **Definition**: `Uniform initialization`: curly bracket initialization. Available for all types, immediate initialization on declaration!

```c++
std::vector<int> vec{1,3,5};
std::pair<int, string> numSuffix1{1,"st"};
Student s{"Frankie", "MN" , 21};
// less common/nice for primitive types, but possible!
int x{5};
string f{"Frankie"};
```
### Attention to `auto`
* `auto` assigns types automatically to the variable when initiated.
* We use it to reduce long type names
### Structure binding
```c++
//before binding
auto p =
    std::make_pair(“s”, 5);
string a = p.first;
int b = p.second;
//after binding
auto p =
    std::make_pair(“s”, 5);
auto [a, b] = p;
// a is string, b is int
// auto [a, b] = std::make_pair(...);
```

[Next, Reference](cpp_reference/)