# C++ OOP Terminology

## 1. Class
A **class** is a blueprint for creating objects. It defines attributes (data members) and behaviors (methods).

```cpp
#include <iostream>  // Includes the I/O stream library to use cout
#include <string>    // Includes the string library to use string type

using namespace std; // Allows the use of standard library names without prefixing "std::"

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
