# 01 – Introduction to OOP, Classes and Objects

## 1. What is Object-Oriented Programming?

**Definition:** Object-Oriented Programming (OOP) is a programming paradigm that organises software around objects. An object combines data (attributes) and behaviour (methods). Python classes define the structure and behaviour of objects.

### Why use OOP?
- **Organisation:** Groups related data and behaviour together.
- **Reusability:** Reuses methods and class designs.
- **Maintainability:** Makes larger programs easier to update.
- **Extensibility:** Allows existing designs to be extended.
- **Modelling:** Represents entities such as students, accounts and products.

OOP is useful when a program has multiple entities with their own data and behaviour. A small script does not always need classes.

## 2. Class

**Definition:** A class is a user-defined type that describes the attributes and methods its instances can have. It acts like a blueprint.

### Syntax

```python
class ClassName:
    # attributes and methods
    pass
```

### Example

```python
class Student:
    college = "KPR Institute of Technology"

    def display_message(self):
        print("Welcome to Python OOP")


student = Student()
student.display_message()
```

**Output**
```text
Welcome to Python OOP
```

## 3. Object

**Definition:** An object is an instance of a class. Each object has its own identity and can hold its own instance data.

### Example: Multiple objects

```python
class Student:
    def __init__(self, name, roll_number):
        self.name = name
        self.roll_number = roll_number

    def display(self):
        print(f"Name: {self.name}")
        print(f"Roll number: {self.roll_number}")


student1 = Student("Ananya", "101")
student2 = Student("Rahul", "102")

student1.display()
student2.display()
```

**Output**
```text
Name: Ananya
Roll number: 101
Name: Rahul
Roll number: 102
```

## 4. Attributes and methods

- **Attribute:** Data associated with a class or object, such as `name` or `age`.
- **Method:** A function defined inside a class, such as `display()` or `calculate_total()`.

## 5. Class vs Object

| Class | Object |
|---|---|
| Defines a type or blueprint | An instance of a class |
| Defines possible attributes and methods | Holds actual instance state |
| Declared using `class` | Created by calling the class |
| Example: `Student` | Example: `student1` |

## 6. Key points

- A class is defined with the `class` keyword.
- An object is created by calling the class.
- One class can create many objects.
- Different objects can have different instance-attribute values.
- In Python, classes are objects too, but a class is not an instance of itself.

## Interview questions

1. What is OOP?
2. Why is OOP used?
3. What is a class?
4. What is an object?
5. What is the difference between a class and an object?
6. What are attributes and methods?
