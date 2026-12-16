# 08 – Overriding, Overloading and Operator Overloading

## 1. Method overriding

**Definition:** Method overriding occurs when a subclass defines its own implementation of an inherited method, using the same method name and a compatible method signature.

### Example

```python
class Animal:
    def sound(self):
        print("Animal makes a sound")


class Dog(Animal):
    def sound(self):
        print("Dog barks")


animal = Animal()
dog = Dog()

animal.sound()
dog.sound()
```

**Output**
```text
Animal makes a sound
Dog barks
```

A subclass can call the inherited implementation using `super()` when appropriate.

## 2. Method overloading

**Definition:** In languages such as Java, method overloading commonly means defining multiple methods with the same name but different parameter lists.

Python does not support traditional signature-based method overloading by repeating method definitions. If the same method name is defined again in a class body, the later definition replaces the earlier one.

Python alternatives include:
- Default parameter values.
- Variable-length arguments (`*args` and `**kwargs`).
- Type-based dispatch tools such as `functools.singledispatch` for functions.

### Example using default arguments

```python
class Calculator:
    def add(self, first, second=0, third=0):
        return first + second + third


calculator = Calculator()

print(calculator.add(10, 20))
print(calculator.add(10, 20, 30))
print(calculator.add(10))
```

**Output**
```text
30
60
10
```

## 3. Operator overloading

**Definition:** Operator overloading allows operators such as `+`, `-` and `==` to work with user-defined objects by implementing special methods.

### Example: Overload `+`

```python
class Number:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        if not isinstance(other, Number):
            return NotImplemented
        return Number(self.value + other.value)


first = Number(10)
second = Number(20)
result = first + second

print(result.value)
```

**Output**
```text
30
```

## 4. Common operator special methods

| Operator | Special method |
|---|---|
| `+` | `__add__()` |
| `-` | `__sub__()` |
| `*` | `__mul__()` |
| `/` | `__truediv__()` |
| `//` | `__floordiv__()` |
| `%` | `__mod__()` |
| `==` | `__eq__()` |
| `<` | `__lt__()` |
| `>` | `__gt__()` |

## 5. Comparison

| Method overriding | Overloading-like techniques in Python |
|---|---|
| Subclass changes inherited behaviour | One implementation handles different argument patterns |
| Requires inheritance | Can use default arguments or `*args` |
| A standard OOP feature | Python does not provide traditional signature-based method overloading through repeated definitions |

## Interview questions

1. What is method overriding?
2. What is method overloading?
3. Does Python support traditional method overloading?
4. How can default arguments imitate overloading?
5. What is operator overloading?
6. Which special method is used for the `+` operator?
