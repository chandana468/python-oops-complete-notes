# 02 – self, Constructors and Variables

## 1. The `self` parameter

**Definition:** `self` is the conventional name for the first parameter of an instance method. It refers to the current instance and lets the method access that object's attributes and other methods.

`self` is not a reserved Python keyword, but using it is the standard convention.

### Example

```python
class Student:
    def set_details(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print("Name:", self.name)
        print("Age:", self.age)


student1 = Student()
student1.set_details("Ananya", 20)
student1.display()
```

**Output**
```text
Name: Ananya
Age: 20
```

When `student1.display()` is called, Python passes `student1` as the first argument. Conceptually, this is equivalent to `Student.display(student1)`.

## 2. Constructor and `__init__()`

**Definition:** In Python, `__init__()` is an initialisation method automatically called after a new object has been created. It is commonly used to set the initial state of an instance.

Technically, `__new__()` creates an instance and `__init__()` initialises it.

### Syntax

```python
class ClassName:
    def __init__(self, parameters):
        # initialise attributes
        pass
```

### Example: Parameterised initialisation

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(f"{self.name} is {self.age} years old.")


student = Student("Ananya", 20)
student.display()
```

**Output**
```text
Ananya is 20 years old.
```

### Example: No-argument initialisation

```python
class Student:
    def __init__(self):
        self.name = "Ananya"
        self.age = 20


student = Student()
print(student.name, student.age)
```

**Output**
```text
Ananya 20
```

> “Default constructor” and “parameterised constructor” are common teaching labels. More precisely, Python classes define an initializer (`__init__`). If none is supplied, an inherited or default initializer may be used.

## 3. Instance variables

**Definition:** Instance variables belong to an individual object. Different objects can store different values.

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary


employee1 = Employee("Ananya", 40000)
employee2 = Employee("Rahul", 45000)

print(employee1.name, employee1.salary)
print(employee2.name, employee2.salary)
```

**Output**
```text
Ananya 40000
Rahul 45000
```

## 4. Class variables

**Definition:** A class variable is defined in the class body and is shared through the class, unless an instance creates an attribute that shadows it.

```python
class Employee:
    company = "ABC Technologies"

    def __init__(self, name):
        self.name = name


first = Employee("Ananya")
second = Employee("Rahul")

print(first.company)
print(second.company)
print(Employee.company)
```

**Output**
```text
ABC Technologies
ABC Technologies
ABC Technologies
```

## 5. Local variables

**Definition:** A local variable is created inside a function or method and is normally available only within that function's local scope.

```python
class Calculator:
    def add(self):
        first_number = 10
        second_number = 20
        result = first_number + second_number
        print("Result:", result)


Calculator().add()
```

**Output**
```text
Result: 30
```

## 6. Comparison

| Instance variable | Class variable | Local variable |
|---|---|---|
| Belongs to an instance | Defined on the class | Belongs to a local scope |
| Often assigned using `self` | Defined in class body | Defined inside a function/method |
| Can differ per object | Shared unless shadowed | Used during local execution |

**Important:** Put per-object mutable values, such as lists, inside `__init__()`. Avoid using one mutable class variable when every object needs its own separate list.

## Interview questions

1. What is `self`?
2. Is `self` a keyword?
3. What is `__init__()`?
4. What is the difference between `__new__()` and `__init__()`?
5. What is an instance variable?
6. What is a class variable?
7. What is a local variable?
8. What happens if two objects change a class variable?
