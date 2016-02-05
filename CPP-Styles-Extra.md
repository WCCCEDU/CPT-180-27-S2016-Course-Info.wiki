### More details about C++ Styles

- Use `snake_case`
- Do not use `using namespace std`
- Use `using-declaration` to remove repetition
- Attempt to produce logical blocks of code with the lowest vertical distance possible bordered by whitespace
- Limit horizontal distance to ~80 characters indent line continuations
- Always encapsulate bodies of `if` statements within `{}` don't reply on single line if branches
- Spaces around operators like `=` `<<` `/` ...

#### snake_case
All characters are lowercase with underscores `_` to replace spaces

Constants are all uppercase with `_` to replace spaces. These should include the `const` keyword.

#### Do not use `using namespace std`
This declaration does simplify simple code but since each file can only have one `using namespace` declaration you cannot use it and declare your own custom namesapce

#### Use `using-declarations`
These are a little bit different than `using namespace` which gives us shortcut access to all members of a namespace hence this example

With using namespace
```cpp
using namespace std;

int main(){
    cout << "cout has been made available from std for this file" << endl;
}
```

Without using namespace
```cpp
int main(){
    std::cout << "cout has been made available from std for this file" << std::endl;
}
```

With using-declarations
```cpp
using std::cout;
using std::endl;

int main(){
    cout << "cout has been made available from std for this file" << endl;
}
```

Individual using-declarations allow us to expose members from a namespace one by one without specifying the namespace for our file. Think of it as a happy middle ground.

#### Low vertical logical distance
GOOD!
```cpp
using std::cin;
using std::cout;
using std::endl;

int main(){
    int apple_count = 0;
    cin >> apple_count;
    cout << "you have " << apple_count << " apples." << endl;

    int orange_count = 0;
    cin >> orange_count;
    cout << "you have " << orange_count << " apples." << endl;
}
```
BAD!
```cpp
using std::cin;
using std::cout;
using std::endl;

int main(){
    int apple_count = 0;
    int orange_count = 0;
    cin >> apple_count;
    cin >> orange_count;
    cout << "you have " << apple_count << " apples." << endl;
    cout << "you have " << orange_count << " apples." << endl;
}
```

#### Limit horizontal distance to ~80 characters
GOOD!
```cpp
cout << "you have " << apple_count << " apples.\n" << "You have "
    << orange_count << " oranges." << endl;
```
BAD!
```cpp
cout << "you have " << apple_count << " apples.\n" << "You have " << orange_count << " oranges." << endl;
```

#### Encapsulate bodies with `{}`
GOOD!
```cpp
if(true){
    cout << "happy" << endl;
}
```
BAD!
```cpp
if(true)
    cout << "happy" << endl;
```

#### Spaces around operators
GOOD!
```cpp
int a = 1;
cout << "happy" << endl;
```
BAD!
```cpp
int a=1;
cout<<"happy"<<endl;
```
