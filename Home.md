Welcome to the 2143-Object-Oriented-Programming wiki!


# Core OOP Principles in C++

This page explains the four core principles of Object-Oriented Programming (OOP) with and code snippets in C++.

---

## 1. Encapsulation
**Definition**: Bundling data (attributes) and methods (functions) that operate on the data into a single unit (class) and restricting access to certain details.

**Day-to-Day Example**:  
Think of a **bank account**. You have a balance, and you can deposit or withdraw money. However, you cannot directly change the balance; you must use the provided methods (like deposit or withdraw) to modify it.

**C++ Code Example**:
```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:
    double balance;  // Private attribute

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

int main() {
    BankAccount account(1000);
    account.deposit(500);
    account.withdraw(200);
    cout << "Current Balance: " << account.getBalance() << endl;  // Output: 1300
    return 0;
}

## 
## 2. Polymorphism
**Definition**: The ability of different classes to be treated as instances of the same class through method overriding and overloading.

**Day-to-Day Example**:  
Imagine a **music player**. It can play different types of audio files (MP3, WAV, etc.). Each file type has its own implementation of the `play()` method, but the music player treats them all the same.

**C++ Code Example**:
```cpp
#include <iostream>
using namespace std;

// Base class: AudioFile
class AudioFile {
public:
    // Pure virtual function (must be overridden by derived classes)
    virtual void play() const = 0;
};

// Derived class: MP3
class MP3 : public AudioFile {
public:
    // Override the `play()` method
    void play() const override {
        cout << "Playing MP3 file" << endl;
    }
};

// Derived class: WAV
class WAV : public AudioFile {
public:
    // Override the `play()` method
    void play() const override {
        cout << "Playing WAV file" << endl;
    }
};

int main() {
    // Array of base class pointers
    AudioFile* files[] = {new MP3(), new WAV()};

    // Polymorphism in action
    for (const auto& file : files) {
        file->play();  // Calls the correct `play()` method based on the object type
        delete file;   // Free memory
    }

    return 0;
}