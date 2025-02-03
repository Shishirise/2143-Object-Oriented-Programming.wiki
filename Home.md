# C++ Class Concepts

## 1. Class
A **class**  is a blueprint or template for creating objects. It defines attributes (data members) and behaviors (methods) that objects of that class will have.
class Car {
public:
    string brand;
    int speed;
    
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};