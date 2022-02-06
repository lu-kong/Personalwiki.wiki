# C++ 

## Basics
* Namespaces: many things are in `std::` namespace
    * e.g. std::cout, std::cin,...
* Basic Syntax:
    * Semicolons at EOL
    * Primitive types
    * Basic grammar rules...

## Types and Structs
### Types
* C++ Fundamental types:
```c++
#include <string>
int val = 5; //32 bits
char ch = 'F'; //8 bits
float decimalVal1 = 5.0;  //32 bits(usually)
double decimalVal2 = 5.0;  //64 bits(usually)
bool bVal = true;  //1 bit
std::string str = "Frankie";  //Attention, use "" instead of ''
```
* Types for function return
```c++
int d(int foo) { return foo / 2; }  //foo=5 return 2
double e(double foo) { return foo / 2; }
int f(double foo) { return int(foo / 2); }

void g(double c) {
    std::cout << c << std::endl;
}
```
* C++  is a `statically typed` language: everything with a name (variables, functions, etc) is given a type **before runtime**
* `auto` can be used for simple types.
### Overloading
We can define two functions with same name but different types.
```C++
int half(int x) {  //(1)
    return x / 2;
}

double half(double x) {  //(2)
    return x / 2;
}
half(3)      //uses version (1), returns 1

half(3.0)    //uses version (2), returns 1.5
```

### Structs
Considered like a simple class with only variables (but no functions). For example,
```c++
struct Student {
    string name;
    string state;
    int age;
}
Student s;
s.name = "Lu KONG";
s.stage = "NJ";
s.age = 25;
// is the same as ...
Student s = {"Lu KONG", "NJ", 25};
```
* `std::pair`: An STL built-in struct with two fields of any type.
  * The fields in pairs are named `first` and `second`
  * `std::pair` is a _template_: We define the type by specifying the types within <>.
```c++
std::pair<int, string> ageName = {25, "Lu"};

cout << ageName.second << ageName.first <<endl;
//print Lu25
return std::make_pair(a,b)  //use this can return a pair
```
## Streams
***
`stream`: an abstraction for input/output. Streams convert between _data_ and the _string representation of data_.

### cout
* `std::cout` is an _output stream_ of type `std::ostream`. (means out stream)
* Can only send data using the `<<` operator
  *Convert any type into string and sends it to the stream.
* `std::cout` is the output stream that goes to the console.
```c++
std::cout << "Lu is " << 25 << endl; //convert 25 to string and sends "Lu is 25" to the console output stream.
```




















