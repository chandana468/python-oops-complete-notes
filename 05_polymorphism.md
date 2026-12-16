# 05 – Polymorphism in Python

## 1. Definition

**Polymorphism** means “many forms”. In programming, it allows different objects or values to respond to the same operation or interface in different ways.

## 2. Why use polymorphism?

- Makes code flexible.
- Allows different object types to share a common interface.
- Reduces repeated type-specific conditional logic.
- Supports extensible designs.

## 3. Polymorphism through a common method name

```python
class Dog:
    def sound(self):
        print("Bark")


class Cat:
    def sound(self):
        print("Meow")


animals = [Dog(), Cat()]

for animal in animals:
    animal.sound()
```

**Output**
```text
Bark
Meow
```

The same method call, `animal.sound()`, produces different behaviour depending on the object.

## 4. Polymorphism through method overriding

**Definition:** Method overriding occurs when a subclass provides its own implementation of an inherited method.

```python
class Animal:
    def sound(self):
        print("An animal makes a sound")


class Dog(Animal):
    def sound(self):
        print("A dog barks")


animal = Animal()
dog = Dog()

animal.sound()
dog.sound()
```

**Output**
```text
An animal makes a sound
A dog barks
```

## 5. Duck typing

**Definition:** Duck typing is a Python programming style in which an object's suitability is determined by the operations it supports, rather than by its exact class or inheritance.

The idea is often summarised as: if an object provides the required behaviour, it can be used.

```python
class PDFDocument:
    def open(self):
        print("Opening PDF document")


class WordDocument:
    def open(self):
        print("Opening Word document")


def open_document(document):
    document.open()


open_document(PDFDocument())
open_document(WordDocument())
```

**Output**
```text
Opening PDF document
Opening Word document
```

The function does not need to know the exact document class. It only needs an object that provides `open()`.

## 6. Operator overloading as polymorphic behaviour

Python operators can work with different built-in types and can be customised for user-defined classes using special methods.

```python
print(10 + 20)
print("Hello " + "Python")
print([1, 2] + [3, 4])
```

**Output**
```text
30
Hello Python
[1, 2, 3, 4]
```

## 7. Important points

- Polymorphism means one interface can support different behaviours.
- Method overriding is a common OOP example.
- Duck typing is an important Python feature.
- Operator overloading is implemented using special methods.
- Python does not support traditional signature-based method overloading simply by defining the same method repeatedly.

## Interview questions

1. What is polymorphism?
2. How does method overriding support polymorphism?
3. What is duck typing?
4. What is operator overloading?
5. How does polymorphism improve extensibility?
