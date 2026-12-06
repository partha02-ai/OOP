# 💻 Object-Oriented Programming (OOP) in C++

A collection of C++ programs and examples created while learning the fundamentals of **Object-Oriented Programming (OOP)**.

This folder is part of my ongoing C++ learning journey, where I practice programming concepts through simple implementations and examples.

## 📚 Concepts Covered

| Concept | Description |
|---|---|
| Class | Blueprint for creating objects |
| Object | Instance of a class |
| Encapsulation | Wrapping data and methods together |
| Inheritance | Reusing properties and methods of another class |
| Polymorphism | Ability to perform tasks in different ways |
| Abstraction | Hiding implementation details |

## 🧑‍💻 Example

```cpp
#include <iostream>
#include <string>
using namespace std;

class Student {
public:
    string name;
    int age;

    void display() {
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
    }
};

int main() {
    Student s1;

    s1.name = "Atish";
    s1.age = 18;

    s1.display();

    return 0;
}
```

## 🎯 Purpose

- Build a strong understanding of OOP concepts.
- Practice C++ programming through implementation.
- Improve coding skills and logical thinking.
- Maintain a collection of examples for future reference.

## 🛠️ Language & Tools

- **Language:** C++
- **Compiler:** GCC / MinGW
- **Editor:** Visual Studio Code
- **Platform:** GitHub

## ▶️ How to Run

Compile any `.cpp` file using a C++ compiler.

```bash
g++ filename.cpp -o output
./output
```

## 🚀 Learning Journey

This repository is continuously updated as new concepts are learned and existing programs are improved.

---

⭐ *Learning OOP one concept at a time through C++ programming.*
