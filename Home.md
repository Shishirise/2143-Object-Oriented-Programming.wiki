# OOP Terminology
## 1. Class
A class is a blueprint or template for creating objects (instances). It defines the attributes (also called properties or data members) and behaviors (also called methods or functions) that the objects of the class will have.

  In object-oriented programming (OOP), classes encapsulate data and the functions that operate on that data into a single unit. Objects created from a class are instances of that class and can hold specific values for the attributes and access the methods defined in the class.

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

## 9. Encapsulation
Encapsulation is the bundling of the data (variables) and the methods (functions) that operate on the data into a single unit, called a class. Encapsulation also restricts direct access to some of the object's components, which can prevent unintended interference and misuse of the data.

## 10. Function Overloading
Function overloading allows multiple functions with the same name to be defined as long as they have different parameter lists.