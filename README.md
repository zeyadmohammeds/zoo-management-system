# 🦁 Zoo Management Console Application

A Java-based console application developed as my first project in the Amazon Junior Software Developer learning journey.

The project introduces object-oriented programming concepts through a simple zoo management system featuring different animal types, interactive menus, and animal property management.

## 🚀 Project Overview

The application allows users to interact with different animals through a menu-driven console interface.

Currently supported animals:
- Tiger
- Dolphin
- Penguin

Users can select an animal, access its management menu, set its properties, and display its details.

## 🧩 Project Structure

```text
creating-a-zoo/
├── src/
│   ├── Animal.java
│   ├── Tiger.java
│   ├── Dolphin.java
│   ├── Penguin.java
│   ├── Eat.java
│   ├── Swim.java
│   ├── Walk.java
│   └── Main.java
└── README.md
```

## 🛠️ Technologies

- Java
- Object-Oriented Programming
- IntelliJ IDEA
- Java Console I/O

## 🎯 Learning Objectives

- Understanding Java fundamentals.
- Working with classes and objects.
- Exploring interfaces and object-oriented design.
- Handling user input.
- Building interactive console menus.
- Organizing code into multiple classes.

## ▶️ Getting Started

1. Clone the repository.
2. Open the project in IntelliJ IDEA.
3. Make sure Java JDK is installed.
4. Run `Main.java`.

## 📸 Class Diagram

```mermaid
classDiagram
    class Animal {
        <<abstract>>
        -String name
        -int age
        +getName()
        +setName()
        +getAge()
        +setAge()
    }

    class Tiger
    class Dolphin
    class Penguin

    class Eat {
        <<interface>>
        +eat()
    }

    class Swim {
        <<interface>>
        +swim()
    }

    class Walk {
        <<interface>>
        +walk()
    }

    Animal <|-- Tiger
    Animal <|-- Dolphin
    Animal <|-- Penguin
    Tiger ..|> Eat
    Tiger ..|> Walk
    Dolphin ..|> Eat
    Dolphin ..|> Swim
    Penguin ..|> Eat
    Penguin ..|> Swim
    Penguin ..|> Walk
```

## 📚 Learning Journey

This project was developed during the **Introduction to Software Development** course in the Amazon Junior Software Developer Program offered by Re:Coded.

It represents my first project in this seven-course learning journey.

---

**Built by Zeyad Mohammed**

Learning, building, and exploring software engineering one project at a time.
