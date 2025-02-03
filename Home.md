# 1. OOP Terminology

## [Class](#class)

A **class** is a blueprint or template for creating objects (instances). It defines the attributes (also called properties or data members) and behaviors (also called methods or functions) that the objects of the class will have.

In object-oriented programming (OOP), classes encapsulate data and the functions that operate on that data into a single unit. Objects created from a class are instances of that class and can hold specific values for the attributes and access the methods defined in the class.

---

## <a name="class-example"></a> Class Example

Here is an example of a class in C++:

```cpp
class Car {
public:
    string brand;  // Attribute
    int speed;     // Attribute

    void display() {  // Behavior (Method)
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};
