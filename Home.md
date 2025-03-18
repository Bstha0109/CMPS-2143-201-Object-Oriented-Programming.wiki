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
```

## 8.Destructor
A destructor is a special member function that is called when an object goes out of scope or is explicitly deleted. It is used to release resources allocated during an object's lifetime.
Example:
```cpp
class File {
public:
    ~File() {
        cout << "Destructor called. Resources released!" << endl;
    }
};
```

## 9.Function Overloading
Function overloading is the ability to define multiple functions with the same name but different parameters in a class.
Example:
```cpp
class Math {
public:
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
};
```
## 10.Function Overriding
Function overriding occurs when a subclass provides a new implementation of a method that is already defined in its base class. The overridden function in the derived class must have the same signature as in the base class.
Example:
```cpp
class Parent {
public:
    virtual void show() {
        cout << "Parent class function" << endl;
    }
};

class Child : public Parent {
public:
    void show() override {
        cout << "Child class function" << endl;
    }
};
```

## 11.Polymorphism
Polymorphism allows a function or an object to take multiple forms. It enables the same interface to be used for different underlying data types.
Example:
```cpp
class Shape {
public:
    virtual void draw() { cout << "Drawing Shape" << endl; }
};

class Circle : public Shape {
public:
    void draw() override { cout << "Drawing Circle" << endl; }
};
```

## 12.Inheritance
Inheritance is an OOP principle that allows a class (child class) to derive properties and behaviors from another class (parent class).
Example:
```cpp
class Animal {
public:
    void eat() {
        cout << "Eating..." << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Barking..." << endl;
    }
};
```

## 13.Encapsulation
Encapsulation is the concept of bundling data and methods that operate on that data within a single unit (class). It restricts direct access to some of an object's components.
Example:
```cpp
class BankAccount {
private:
    double balance;

public:
    void deposit(double amount) {
        balance += amount;
    }
    double getBalance() {
        return balance;
    }
};
```

## 14.Virtual Function
A virtual function is a function that is declared in a base class and overridden in derived classes. It enables runtime polymorphism.
Example:
```cpp
class Base {
public:
    virtual void display() { cout << "Base class" << endl; }
};

class Derived : public Base {
public:
    void display() override { cout << "Derived class" << endl; }
};
```

## 15.Dynamic Polymorphism
Dynamic polymorphism is achieved through function overriding and virtual functions. The function call is resolved at runtime using a pointer or reference to the base class.
Example:
```cpp
class Animal {
public:
    virtual void makeSound() { cout << "Animal sound" << endl; }
};

class Dog : public Animal {
public:
    void makeSound() override { cout << "Bark" << endl; }
};

int main() {
    Animal* a = new Dog();
    a->makeSound();  // Output: Bark
    delete a;
}





