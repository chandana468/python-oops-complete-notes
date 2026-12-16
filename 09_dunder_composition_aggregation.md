# 09 – Dunder Methods, Composition and Aggregation

## 1. Dunder methods

**Definition:** Dunder (double-underscore) methods are special methods whose names begin and end with double underscores. They let user-defined objects participate in Python operations and built-in functions.

### Common dunder methods

| Method | Purpose |
|---|---|
| `__init__()` | Initialises an instance |
| `__str__()` | Human-readable string representation |
| `__repr__()` | Developer-oriented representation |
| `__len__()` | Behaviour for `len(object)` |
| `__add__()` | Behaviour for `object1 + object2` |
| `__eq__()` | Behaviour for equality comparison |
| `__iter__()` | Returns an iterator |
| `__del__()` | Finalizer; execution timing is not guaranteed |

### Example: `__str__()` and `__len__()`

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"{self.title} ({self.pages} pages)"

    def __len__(self):
        return self.pages


book = Book("Python Basics", 250)

print(book)
print(len(book))
```

**Output**
```text
Python Basics (250 pages)
250
```

### `__str__()` vs `__repr__()`

- `__str__()` aims to provide a readable representation for users.
- `__repr__()` aims to provide an unambiguous, developer-oriented representation, ideally one that helps recreate the object when practical.

## 2. Composition

**Definition:** Composition is an object relationship in which one object contains or manages another object as part of its implementation. It is commonly described as a “has-a” relationship.

### Example

```python
class Engine:
    def start(self):
        print("Engine started")


class Car:
    def __init__(self):
        self.engine = Engine()

    def start(self):
        self.engine.start()
        print("Car is ready")


car = Car()
car.start()
```

**Output**
```text
Engine started
Car is ready
```

## 3. Aggregation

**Definition:** Aggregation is a looser “has-a” relationship in which one object refers to another object that can exist independently.

### Example

```python
class Teacher:
    def __init__(self, name):
        self.name = name


class Department:
    def __init__(self, teacher):
        self.teacher = teacher


teacher = Teacher("Meera")
department = Department(teacher)

print(department.teacher.name)
```

**Output**
```text
Meera
```

The `Teacher` object is created separately and passed to the `Department`.

## 4. Composition vs Aggregation

| Composition | Aggregation |
|---|---|
| Stronger ownership relationship | Looser association |
| Containing object commonly creates/manages the component | Related object is often supplied from outside |
| Component is treated as part of the whole | Related object can exist independently |

In Python, these are design concepts rather than relationships enforced by special language syntax.

## 5. Inheritance vs Composition

- **Inheritance:** An “is-a” relationship. Example: `Dog` is an `Animal`.
- **Composition:** A “has-a” relationship. Example: `Car` has an `Engine`.

## Interview questions

1. What are dunder methods?
2. What is the difference between `__str__()` and `__repr__()`?
3. What is composition?
4. What is aggregation?
5. What is the difference between inheritance and composition?
6. Does Python guarantee when `__del__()` runs?
