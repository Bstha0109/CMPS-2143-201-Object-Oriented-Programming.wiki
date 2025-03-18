# OOP terminology

## 1.Class
A class is a blueprint or template for creating objects. It defines the attributes (data members) and behaviors (member functions) that the objects of that class will have. A class provides structure and encapsulation in object-oriented programming.
Example:
```cpp
class Car {
public:
    string brand;
    int year;

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};
```

## 2.Class Variable
A class variable is a static variable that belongs to the class rather than any particular instance (object). It is shared among all objects of the class.
Example:
```cpp
class Student {
public:
    static int count;  // Class variable
};

int Student::count = 0;
```

## 3.Constructor
A constructor is a special member function that is automatically called when an object is created. It initializes the object’s attributes.
Example:
```cpp
class Person {
public:
    string name;

    Person() {
        cout << "Constructor called!" << endl;
    }
};



