*1. Class
A class is a blueprint for creating objects. It defines attributes (data members) and behaviors (methods).

Example:
cpp
Copy
Edit
class Car {
public:
    string brand;
    int speed;
    
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};
2. Class Variable
A class variable is shared among all instances of a class. It is declared as static.

Example:
cpp
Copy
Edit
class Counter {
public:
    static int count;
    
    Counter() { count++; }
};

int Counter::count = 0;
3. Constructor
A constructor is a special function that initializes an object when it is created.

Example:
cpp
Copy
Edit
class Car {
public:
    string brand;
    
    Car() {  // Constructor
        brand = "Toyota";
    }
};
4. Copy Constructor
A copy constructor creates a new object as a copy of an existing object.

Example:
cpp
Copy
Edit
class Car {
public:
    string brand;
    
    Car(string b) { brand = b; }
    
    Car(const Car &c) {  // Copy Constructor
        brand = c.brand;
    }
};
5. Parameterized Constructor
A parameterized constructor accepts arguments to initialize an object.

Example:
cpp
Copy
Edit
class Car {
public:
    string brand;
    
    Car(string b) { brand = b; }  // Parameterized Constructor
};
6. Data Member
A data member is a variable inside a class that stores object data.

Example:
cpp
Copy
Edit
class Student {
public:
    string name;  // Data member
    int age;
};
7. Instance of a Class
An instance is an object created from a class.

Example:
cpp
Copy
Edit
Car myCar; // Creating an instance of class Car
8. Encapsulation
Encapsulation hides internal details and provides controlled access.

Example:
cpp
Copy
Edit
class BankAccount {
private:
    double balance;  // Private data member

public:
    void setBalance(double b) { balance = b; }  // Public method to modify balance
    double getBalance() { return balance; }
};
9. Overriding Functions
Function overriding occurs when a subclass defines a method with the same signature as its parent class.

Example:
cpp
Copy
Edit
class Animal {
public:
    virtual void makeSound() { cout << "Animal sound" << endl; }
};

class Dog : public Animal {
public:
    void makeSound() override { cout << "Bark" << endl; }  // Overriding function
};
