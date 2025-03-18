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
```

## 4.Default Constructor
A default constructor is a constructor that takes no arguments and provides default values to object attributes.
Example:
```cpp
class Animal {
public:
    Animal() {
        cout << "Default constructor called." << endl;
    }
};
```

## 5.Parameterized Constructor
A parameterized constructor is a constructor that accepts arguments to initialize an object with specific values.
Example:
```cpp
class Car {
public:
    string model;
    int year;

    Car(string m, int y) {  // Parameterized constructor
        model = m;
        year = y;
    }
};
```

## 6.Copy Constructor
A copy constructor is used to create a new object as a copy of an existing object. It initializes an object using another object of the same class.
Example:
```cpp
class Book {
public:
    string title;

    Book(string t) {
        title = t;
    }

    Book(const Book &b) {  // Copy constructor
        title = b.title;
    }
};
```

## 7.Data Member
A data member is a variable that belongs to a class. It holds the attributes or properties of an object.
Example:
```cpp
class Laptop {
public:
    string brand;  // Data member
    int price;
};




