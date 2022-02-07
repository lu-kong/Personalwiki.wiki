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
