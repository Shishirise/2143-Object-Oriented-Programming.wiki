# C++ OOP Terminology

## 1. Class
A **class** is a blueprint for creating objects. It defines attributes (data members) and behaviors (methods).

```cpp
class Car {
public:
    string brand;
    int speed;
    
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};