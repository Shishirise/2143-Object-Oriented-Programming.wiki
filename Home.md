Welcome to the 2143-Object-Oriented-Programming wiki!


# Core OOP Principles in C++

This page explains the four core principles of Object-Oriented Programming (OOP) with day-to-day examples and C++ code snippets.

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