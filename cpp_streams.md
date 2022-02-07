## Streams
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
* `std::ostringstream` send string output
```c++
string IntegerToString(int Myint) {
    std::ostringstream converter;
    converter << Myint;
    return converter.str();
```
* `std::istringstream` get string input
```c++
int StringToInteger(const string& str) {
    std::istringstream formator(str);
    int res;
    if (formator >> res) {
        char c;
        if (formator >> c) {
            throw std::domain_error(string("Find a char ..."));
        }
        return res;
    }
    throw std::domain_error(string("no int found"));
```

