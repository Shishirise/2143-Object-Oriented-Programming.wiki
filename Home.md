# OOP Terminology
## 1. Class
A class in C++ is a user-defined template for creating objects. It defines the properties (data members) and behaviors (member functions) the objects created from the class will have. A class serves as a template from which individual objects are instantiated, allowing for encapsulation, inheritance, and polymorphism.

## 2. Class Variable
 A class variable is a variable that is shared by all instances (objects) of a class. They are usually used for data that should be consistent across all instances.

## 3. Constructor
A constructor is a special member function of a class that is automatically called when an object of the class is created. It is used to initialize the object’s attributes or to perform any setup that the object requires.

## 4. Default Constructor
A default constructor is a constructor that takes no arguments. If no constructor is provided by the programmer, the compiler automatically generates a default constructor that initializes all member variables to default values (e.g., zero for numeric types, null for pointers, etc.).

## 5. Parameterized Constructor
 A parameterized constructor is a constructor that takes arguments to initialize an object with specific values at the time of creation. Unlike the default constructor, which initializes an object with default values, the parameterized constructor allows you to pass values when creating an instance of a class.

## 6. Copy Constructor
A copy constructor is a special type of constructor that initializes a new object as a copy of an existing object. It is typically used when a new object is created as a copy of another object, either by passing an object as an argument to a function or returning an object from a function.

## 7. Data Member 
A data member refers to a variable that is declared within a class or struct. These members hold the state or properties of an object of that class.

## 8. Destructor(~)
A special member function is automatically called when an object goes out of scope or is explicitly deleted. Its primary purpose is to clean up resources that were acquired during the lifetime of the object, such as dynamic memory allocation or file handles.

## 9. Function Overloading
Function overloading allows multiple functions with the same name to be defined as long as they have different parameter lists.
```cpp
class Car {
public:
    // Overloaded drive function - No parameters
    void drive() 
    
    // Overloaded drive function - With speed parameter
    void drive(int speed) 
      
    // Overloaded drive function - With speed and fuel type
    void drive(int speed, string fuel) {
        
};
```
## 10. Function Overriding 
Function overriding occurs when a derived class provides a new implementation for a function that is already defined in its base class.
```cpp
class Car {
public:
    virtual void drive() {  // Virtual function for overriding
        cout << "This car is moving" << endl;
    }
    virtual ~Car() {} 
};
class Sedan: public Car {
public:
    void drive() override {  // Overriding the base class function
        cout << "Sedan runs smoothly" << endl;
    }
};
```

## 11. Polymorphism
Polymorphism is the ability of a function, method, or operator to behave differently based on the context. It allows the same function or operator to work with different data types or objects, enabling flexibility and reuse code.

## 12. Inheritance
Inheritance is an object-oriented programming concept where a derived class acquires the properties and behaviors of a base class. This promotes code reusability, hierarchical relationships, and better organization by allowing the derived class to extend or modify the functionality of the base class.

## 13. Encapsulation
Encapsulation is the bundling of the data (variables) and the methods (functions) that operate on the data into a single unit, called a class. Encapsulation also restricts direct access to some of the object's components, which can prevent unintended interference and misuse of the data.

## 14. Virtual Function
A virtual function in C++ is a member function in a base class that you can override in a derived class. It allows dynamic (runtime) polymorphism.

```cpp
class car{
public:

  //A virtual function in C++ is a member function in a base class
       virtual void drive() 

        cout<<"this car is moving"<< endl;
    }
    virtual ~car(){}
};
```
## 15.Dynamic Polymorphism

Dynamic polymorphism allows method overriding and enables run-time method resolution using base class pointers or references. This is achieved through virtual functions.

```cpp
// Base class
class Car {
public:
    virtual void drive() { // Virtual function for dynamic polymorphism
        cout << "This car is moving" << endl;
    }

    virtual ~Car() { // Virtual destructor for proper cleanup
        cout << "Car destroyed" << endl;
    }
};

## 16.JSON

JSON (JavaScript Object Notation) is a simple format used to store and share data. It organizes information using key-value pairs, making it easy for clients to read and servers to understand. 


