#include <iostream>
#include <string>
using namespace std;

/*
===============================================
1. Encapsulation
===============================================
Definition: Bundling data (attributes) and methods (functions) that operate on the data into a single unit (class) and restricting access to certain details.

Day-to-Day Example: A bank account where you can deposit or withdraw money, but you cannot directly modify the balance.

Code Example:
*/
class BankAccount {
private:
    double balance;  // Private attribute (encapsulated)

public:
    BankAccount(double initialBalance) : balance(initialBalance) {}

    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
        }
    }

    double getBalance() const {
        return balance;
    }
};

/*
===============================================
2. Abstraction
===============================================
Definition: Hiding complex implementation details and exposing only the necessary functionality.

Day-to-Day Example: Driving a car where you don't need to know how the engine works internally. You only interact with the steering wheel, pedals, and gear shift.

Code Example:
*/
class Car {
private:
    string engine;  // Hidden implementation detail

    void igniteEngine() {  // Private method (hidden from the user)
        cout << "Igniting " << engine << endl;
    }

public:
    Car() : engine("V8 Engine") {}

    void start() {
        igniteEngine();
        cout << "Car started" << endl;
    }
};

/*
===============================================
3. Inheritance
===============================================
Definition: Creating a new class based on an existing class, inheriting its properties and behaviors.

Day-to-Day Example: A vehicle hierarchy where a `Car` and a `Bike` are both types of `Vehicle`. They inherit common properties like `speed` and methods like `move()`.

Code Example:
*/
class Vehicle {
protected:
    int speed;

public:
    Vehicle(int speed) : speed(speed) {}

    void move() const {
        cout << "Moving at " << speed << " km/h" << endl;
    }
};

class CarInherited : public Vehicle {
private:
    string brand;

public:
    CarInherited(int speed, string brand) : Vehicle(speed), brand(brand) {}

    void honk() const {
        cout << brand << " car is honking!" << endl;
    }
};

/*
===============================================
4. Polymorphism
===============================================
Definition: The ability of different classes to be treated as instances of the same class through method overriding and overloading.

Day-to-Day Example: A music player that can play different types of audio files (MP3, WAV, etc.). Each file type has its own implementation of the `play()` method, but the music player treats them all the same.

Code Example:
*/
class AudioFile {
public:
    virtual void play() const = 0;  // Pure virtual function (abstract class)
};

class MP3 : public AudioFile {
public:
    void play() const override {
        cout << "Playing MP3 file" << endl;
    }
};

class WAV : public AudioFile {
public:
    void play() const override {
        cout << "Playing WAV file" << endl;
    }
};

/*
===============================================
Main Function
===============================================
*/
int main() {
    // 1. Encapsulation Example
    cout << "===== Encapsulation =====" << endl;
    BankAccount account(1000);
    account.deposit(500);
    account.withdraw(200);
    cout << "Current Balance: " << account.getBalance() << endl;  // Output: 1300
    cout << endl;

    // 2. Abstraction Example
    cout << "===== Abstraction =====" << endl;
    Car myCar;
    myCar.start();  // Output: Igniting V8 Engine \n Car started
    cout << endl;

    // 3. Inheritance Example
    cout << "===== Inheritance =====" << endl;
    CarInherited myInheritedCar(120, "Toyota");
    myInheritedCar.move();  // Output: Moving at 120 km/h
    myInheritedCar.honk();  // Output: Toyota car is honking!
    cout << endl;

    // 4. Polymorphism Example
    cout << "===== Polymorphism =====" << endl;
    AudioFile* files[] = {new MP3(), new WAV()};
    for (const auto& file : files) {
        file->play();  // Output: Playing MP3 file \n Playing WAV file
        delete file;   // Free memory
    }

    return 0;
}