# 03 – Types of Methods in Python

Python classes commonly use instance methods, class methods and static methods.

## 1. Instance method

**Definition:** An instance method operates on a particular object's data. Its first parameter is conventionally `self`.

### Example

```python
class Student:
    def __init__(self, name):
        self.name = name

    def display(self):
        print("Student:", self.name)


student = Student("Ananya")
student.display()
```

**Output**
```text
Student: Ananya
```

**Use:** Choose an instance method when the operation needs to read or update an object's state.

## 2. Class method

**Definition:** A class method receives the class as its first argument, conventionally named `cls`. It is declared with `@classmethod` and is useful for working with class-level state or providing alternative constructors.

### Example

```python
class Employee:
    company = "ABC Technologies"

    @classmethod
    def change_company(cls, new_company):
        cls.company = new_company


Employee.change_company("XYZ Solutions")
print(Employee.company)
```

**Output**
```text
XYZ Solutions
```

## 3. Static method

**Definition:** A static method does not automatically receive an instance or class as its first argument. It is declared with `@staticmethod` and is useful for utility logic related to the class.

### Example

```python
class Calculator:
    @staticmethod
    def add(first, second):
        return first + second


print(Calculator.add(10, 20))
```

**Output**
```text
30
```

## 4. Comparison

| Feature | Instance method | Class method | Static method |
|---|---|---|---|
| Decorator | None | `@classmethod` | `@staticmethod` |
| First automatic argument | `self` | `cls` | None |
| Main focus | Instance state | Class state | Related utility logic |
| Can be called through | Instance or class (with suitable arguments) | Class or instance | Class or instance |

## 5. Example using all three

```python
class Student:
    college = "KPRIT"

    def __init__(self, name):
        self.name = name

    def display_name(self):
        return self.name

    @classmethod
    def display_college(cls):
        return cls.college

    @staticmethod
    def is_adult(age):
        return age >= 18


student = Student("Ananya")

print(student.display_name())
print(Student.display_college())
print(Student.is_adult(20))
```

**Output**
```text
Ananya
KPRIT
True
```

## Interview questions

1. What are the three common types of methods?
2. What is the difference between `self` and `cls`?
3. What does `@classmethod` do?
4. What does `@staticmethod` do?
5. Can a static method access instance attributes directly?
6. When would you use a class method as an alternative constructor?
