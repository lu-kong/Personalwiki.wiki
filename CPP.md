## Basics
* Namespaces: many things are in `std::` namespace
    * e.g. std::cout, std::cin,...
* Basic Syntax:
    * Semicolons at EOL
    * Primitive types
    * Basic grammar rules...
1. [Types and Structs](cpp_typestructs/)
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
* `std::cout` is a **global constant object** that we get from `#include <iostream>`
```c++
std::cout << "Lu is " << 25 << endl; //convert 25 to string and sends "Lu is 25" to the console output stream.
```
### Output File Streams
* Have type `std::ofstram`
* Only receive data using `<<` operator
  * Convert data of any type into a string and sends it to the **file stream**
* Must initialize `ofstream` object linked to file.
```c++
std::ofstream output("out.txt");
output << 5 << std::endl; //out.txt contains 5
```
### Input streams
* `std::cin` is an input stream. It has type `std::istream`.
* Can only **receive** data using `>>` operator.
  * **Receives** a string from the stream and converts it to data.
* `std::cin` is the input stream that gets input from the console.
```c++
int s;
string str;
std::cin >> s >> str; //read exactly one int and then one string from console.
```
* Some details
  * First call to `std::cin <<` create a command line prompt that allows user to tyoe until they hint enter.
  * Each `>>` ONLY reads until the next whitespace
     * whitespace = tab, space, newline
  * Everything after the first whitespace gets saved and used the next time `std::cin <<` is called. (The place that saves it is called a **buffer**)
  * If there is nothing waiting in the buffer, `std::cin <<` creates a new command line prompt.
```c++
int age;
double wage;
cout << "Enter your age" << endl;  //type 2.17
std::cin << age;                   //read until not an int --> age = 2
cout << "Enter your wage" << endl; //No prompt, cause buffer contains .17/n
std::cin << wage;                  //read until whitespace --> wage = .17
```
### Get lines
* `std::cin >>` read until the first whitespace, while we can use `std::getline` to get a line.
```c++
std::getline(istream& stream, string& line); // general format

std::ifstream input("text.txt");
string line,fakeline;
std::getline(input,line);  //get a line from "text.txt" and line get the string of this line.
input >> fakeline;         //fakeline only get the first word of the next line.
```
### Some other iostreams
* `std::istringstream` get string input
* `std::ostringstream` send string output
















