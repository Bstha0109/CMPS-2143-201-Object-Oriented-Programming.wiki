## 2.Class Variable
A class variable is a static variable that belongs to the class rather than any particular instance (object). It is shared among all objects of the class.
Example:
```cpp
class Student {
public:
    static int count;  // Class variable
};

int Student::count = 0;

