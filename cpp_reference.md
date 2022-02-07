## Reference
* **Definition**: `Reference`： An alias (another name) for a named variable.
* When defined in function variables: ref `&` means that set a reference name for the input variable (and hence can perform changes locally for the input variables). 
* Basic example:
```c++
void changeX(int& x){ //changes to x will persist
    x = 0;
}
void keepX(int x){
    x = 0;
}
int a = 100;
int b = 100;

changeX(a); //a becomes a reference to x
keepX(b); //b becomes a copy of x

cout << a << endl; //0
cout << b << endl; //100
```
* A better example with vector
```c++
vector<int> original{1, 2};
vector<int> copy = original;
vector<int>& ref = original;
original.push_back(3);
copy.push_back(4);
ref.push_back(5);

cout << original << endl; // {1, 2, 3, 5}
cout << copy << endl; // {1, 2, 4}
cout << ref << endl; // {1, 2, 3, 5}
```
### Classic reference-copy bug
```c++
void shift(vector<std::pair<int, int>>& nums) { //ref to the variable, ok
    for (auto [num1, num2]: nums) {             //create a copy
        num1++;                                 //add locally, shift doesn't happend...
        num2++;
    }
}
```
* **Correction**
```c++
void shift(vector<std::pair<int, int>>& nums) { //ref to the variable, ok
    for (auto& [num1, num2]: nums) {             //create a REF
        num1++;                                 //add by reference, shift happends
        num2++;
    }
}
```
* `l-value` and `r-value`: `l-value` can appear on the **left** or **right** of an `=`. It has a name and can be referenced. While on the other hand, `r-value` do not have a name and appear only on the **right** of `=`. `r-value` can not be refered.
```c++
void shift(vector<std::pair<int, int>>& nums) {
    for (auto& [num1, num2]: nums) {
        num1++;
        num2++;
    }
}
shift({{1, 1}});
// {{1, 1}} is an rvalue, it can’t be referenced
//correction
auto my_nums = {{1,1}};
shift(my_nums);      //That works!
```
### Const and Const Reference
* `const` indicates a variable can't be modified.
```c++
std::vector<int> vec{1, 2, 3};
const std::vector<int> c_vec{7, 8}; // a const variable
std::vector<int>& ref = vec; // a regular reference
const std::vector<int>& c_ref = vec; // a const reference

vec.push_back(3); // OKAY
c_vec.push_back(3); // BAD - const
ref.push_back(3); // OKAY
c_ref.push_back(3); // BAD - const

std::vector<int>& bad_ref = c_vec;
//BAD - can't declare non-const ref to const vector
const std::vector<int>& bad_ref = c_vec; //fixed
const std::vector<int>& ref = c_ref;     //same for const ref, can only referenced to const variable.

const auto& c_a_ref = c_ref; //works as const reference
const auto copy = c_ref; //works as const copy
```

[Next, Containers](cpp_containers/)

