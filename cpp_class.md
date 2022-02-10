## Class

* `Class`: A programmer-deﬁned custom type. An abstraction of an object or data type.
* Different from `struct`, `Classes` provide their users with a public
interface and separate this from a private
implementation, more complicated and well defined...
* Turn `Student` into a class: Header File
```c++
//student.h
class Student {
    public:
    std::string getName();
    void setName(string name);
    int getAge();
    void setAge(int age);
    
    private:
    std::string name;
    std::string state;
    int age;
};
// .cpp file
#include student.h
std::string Student::getName() {
    //implement here
}
void Student::setName() {...}
int Student::getAge() {...}
void Student::setAge(int age) {...}

```
* `header file` is used to declare the content of a class.
* `namespace_name::name` in a function prototype means “this is the implementation for an interface function in `namespace_name`”
* use `this` to avoid ambiguity.
* Constructor and Destructor. `Destructor` is defined by `Class_name::~Class_name`. Just like all member functions, declare it in the .h and implement in the .cpp!

### Some Intro for template.
* Not fix for input types. write a general class/struct that accept all types as inputs.
```c++
//mypair.h
template<typename First, typename Second> class MyPair {
    public:
        First getFirst();
        Second getSecond();
        void setFirst(First f);
        void setSecond(Second f);
    private:
        First first;
        Second second;
};

//mypair.cpp
#include “mypair.h”
template<typename First, typename Second>
First MyPair::getFirst(){
    return first;
}

template<typename Second, typename First>
Second MyPair::getSecond(){
    return second;
}
```
* **IMPORTANT**: When writing a template headfile, we should `include` the corresponded **.cpp**. Templates don’t emit code until instantiated, so include the `.cpp` in the `.h` instead of the other way around!

