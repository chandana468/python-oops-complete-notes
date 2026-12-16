# 04 – Inheritance and Method Resolution Order (MRO)

## 1. Inheritance

**Definition:** Inheritance is an OOP feature in which a child class derives and can extend attributes and methods from a parent class.

- **Parent/base class:** The class being inherited from.
- **Child/derived class:** The class that inherits.

### Why use inheritance?
- Reuse common behaviour.
- Reduce repeated code.
- Extend existing functionality.
- Model genuine “is-a” relationships.

### Basic syntax

```python
class Parent:
    pass

class Child(Parent):
    pass
```

### Basic example

```python
class Animal:
    def eat(self):
        print("Animal eats food")


class Dog(Animal):
    def bark(self):
        print("Dog barks")


dog = Dog()
dog.eat()
dog.bark()
```

**Output**
```text
Animal eats food
Dog barks
```

## 2. Types of inheritance

### 2.1 Single inheritance

**Definition:** One child class inherits from one parent class.

```python
class Parent:
    def show_parent(self):
        print("Parent method")


class Child(Parent):
    def show_child(self):
        print("Child method")


obj = Child()
obj.show_parent()
obj.show_child()
```

### 2.2 Multiple inheritance

**Definition:** One child class inherits from more than one parent class.

```python
class Father:
    def gardening(self):
        print("Gardening")


class Mother:
    def cooking(self):
        print("Cooking")


class Child(Father, Mother):
    pass


obj = Child()
obj.gardening()
obj.cooking()
```

### 2.3 Multilevel inheritance

**Definition:** Inheritance forms a chain, where a derived class becomes the parent of another class.

```python
class Grandparent:
    def house(self):
        print("Grandparent's house")


class Parent(Grandparent):
    def car(self):
        print("Parent's car")


class Child(Parent):
    def bike(self):
        print("Child's bike")


obj = Child()
obj.house()
obj.car()
obj.bike()
```

### 2.4 Hierarchical inheritance

**Definition:** Multiple child classes inherit from the same parent class.

```python
class Vehicle:
    def start(self):
        print("Vehicle started")


class Car(Vehicle):
    pass


class Bike(Vehicle):
    pass


Car().start()
Bike().start()
```

### 2.5 Hybrid inheritance

**Definition:** Hybrid inheritance combines two or more inheritance patterns.

```python
class A:
    def show(self):
        print("Method from A")


class B(A):
    pass


class C(A):
    pass


class D(B, C):
    pass


obj = D()
obj.show()
print([cls.__name__ for cls in D.mro()])
```

## 3. `super()` function

**Definition:** `super()` returns a proxy that delegates a method call to the next class in the Method Resolution Order. It is commonly used to extend inherited behaviour.

```python
class Person:
    def __init__(self, name):
        self.name = name


class Student(Person):
    def __init__(self, name, course):
        super().__init__(name)
        self.course = course


student = Student("Ananya", "Computer Science")
print(student.name)
print(student.course)
```

**Output**
```text
Ananya
Computer Science
```

## 4. Method Resolution Order (MRO)

**Definition:** MRO is the order Python follows when searching for a method or attribute in an inheritance hierarchy. Python uses the C3 linearisation algorithm.

```python
class A:
    def show(self):
        print("A")


class B(A):
    def show(self):
        print("B")


class C(A):
    def show(self):
        print("C")


class D(B, C):
    pass


obj = D()
obj.show()

print([cls.__name__ for cls in D.mro()])
```

**Output**
```text
B
['D', 'B', 'C', 'A', 'object']
```

## 5. Important points

- Python supports single and multiple inheritance.
- `super()` follows MRO; it does not simply mean “call my direct parent”.
- Multiple inheritance should be designed carefully.
- Prefer inheritance for an “is-a” relationship.
- Consider composition for a “has-a” relationship.

## Interview questions

1. What is inheritance?
2. What are the five commonly taught types of inheritance?
3. Does Python support multiple inheritance?
4. What is `super()`?
5. What is MRO?
6. What is the diamond inheritance pattern?
7. Why should deep inheritance hierarchies be avoided?
