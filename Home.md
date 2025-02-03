# C++ OOP Terminology

## 1. Class
A **class** is a blueprint for creating objects. It defines attributes (data members) and behaviors (methods).

```cpp
class Dates {  // Defines a class named "Dates"
public:
    string month;  // Data member to store the month (of type string)
    int day;       // Data member to store the day (of type int)
    
    void display() {  // Method to display the values of month and day
        cout << "Month: " << month << ", Day: " << day << endl; // Prints the month and day
    }
};

int main() {
    Dates today;  // Creates an object 'today' of class Dates

    today.month = "February";  // Assigns the value "February" to the month attribute
    today.day = 3;             // Assigns the value 3 to the day attribute
    
    today.display();  // Calls the display method to print the month and day (Outputs: Month: February, Day: 3)

    return 0;  // Indicates successful program termination
}
## Instance Variables 
A class variable (instance variable) is a variable that belongs to an object created from the class.
```cpp
class Car {
public:
    int totalCars;  // Instance variable, specific to each object of the class
    
    Car() {  // Constructor
        totalCars = 0;  // Initializes totalCars for each object
    }

    void increment() {  // Method to increase totalCars
        totalCars++;  // Increments totalCars for the specific object
    }
};

// Example usage:
Car car1;  // Creates an object car1
car1.increment();  // Increments car1's totalCars (car1.totalCars = 1)

Car car2;  // Creates another object car2
car2.increment();  // Increments car2's totalCars (car2.totalCars = 1)

cout << "Car 1 Total Cars: " << car1.totalCars << endl;  // Outputs: Car 1 Total Cars: 1
cout << "Car 2 Total Cars: " << car2.totalCars << endl;  // Outputs: Car 2 Total Cars: 1

