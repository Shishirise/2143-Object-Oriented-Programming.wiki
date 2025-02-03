# C++ Class Concepts

## 1. Class
A **class** is a blueprint or template for creating objects. It defines the properties (variables) and behaviors (methods) the objects created from the class will have.
class Car {
public:
    // Properties (variables)
    string color;
    string model;

    // Behaviors (methods)
    void drive() {
        cout << "The car is driving!" << endl;
    }
};

### 2.Instance Variables
**Instance variables** variables defined inside a class but outside any method. They belong to an instance (object) of the class, and each object has its own copy of these variables.

### 3.Member Variables
This is another name for instance variables. They are the variables that belong to an object and define its state.

