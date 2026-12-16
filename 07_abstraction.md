# 07 – Abstraction in Python

## 1. Definition

**Abstraction** is an OOP principle that exposes essential operations while hiding unnecessary implementation details. It allows a user to understand what an object does without needing to know all the details of how it does it.

## 2. Why use abstraction?

- Reduces complexity for users of a class.
- Defines a common interface.
- Encourages consistent implementations in subclasses.
- Separates required behaviour from implementation details.

## 3. Abstract class

**Definition:** An abstract base class defines a common interface and may contain abstract methods that concrete subclasses must implement.

Python provides the `abc` module, `ABC` and `@abstractmethod` to create abstract base classes.

## 4. Abstract method

**Definition:** An abstract method is a method declared in an abstract base class that must be implemented by a concrete subclass before that subclass can be instantiated.

## 5. Practical example

```python
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width


class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2


rectangle = Rectangle(5, 3)
circle = Circle(2)

print("Rectangle area:", rectangle.area())
print("Circle area:", round(circle.area(), 2))
```

**Output**
```text
Rectangle area: 15
Circle area: 12.57
```

## 6. Important points

- Import `ABC` and `abstractmethod` from `abc`.
- An abstract class can contain both abstract and concrete methods.
- A concrete subclass must implement inherited abstract methods before it can be instantiated.
- Attempting to instantiate an abstract class with unimplemented abstract methods raises `TypeError`.

## 7. Abstraction vs Encapsulation

| Abstraction | Encapsulation |
|---|---|
| Hides implementation complexity | Bundles data and related methods |
| Focuses on what an object exposes | Focuses on organising and controlling access to state |
| Often uses abstract base classes | Often uses methods, conventions and properties |

## Interview questions

1. What is abstraction?
2. What is an abstract class?
3. What is an abstract method?
4. Which Python module supports abstract base classes?
5. Can an abstract class contain a normal method?
6. What is the difference between abstraction and encapsulation?
