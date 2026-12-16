# 06 – Encapsulation and Properties

## 1. Encapsulation

**Definition:** Encapsulation groups data and the methods that operate on that data inside a class. It also supports controlled access to an object's state.

## 2. Why use encapsulation?

- Apply validation before data changes.
- Reduce accidental modification.
- Keep internal implementation details organised.
- Maintain valid object state.

## 3. Naming conventions in Python

Python does not enforce Java-style access modifiers. It uses naming conventions and name mangling.

| Style | Example | Meaning |
|---|---|---|
| Public | `name` | Intended for general access |
| Non-public convention | `_name` | Internal-use convention |
| Name-mangled | `__name` | Helps avoid accidental clashes in subclasses |

A double underscore does not make data absolutely private or secure. Python applies name mangling, for example `__balance` inside `BankAccount` becomes `_BankAccount__balance`.

## 4. Example: Bank account

```python
class BankAccount:
    def __init__(self, owner, opening_balance=0):
        self.owner = owner
        self.__balance = opening_balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self.__balance += amount

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal must be positive")
        if amount > self.__balance:
            raise ValueError("Insufficient balance")
        self.__balance -= amount

    def get_balance(self):
        return self.__balance


account = BankAccount("Ananya", 5000)
account.deposit(1500)
account.withdraw(1000)

print("Account holder:", account.owner)
print("Balance:", account.get_balance())
```

**Output**
```text
Account holder: Ananya
Balance: 5500
```

## 5. Properties

**Definition:** A property lets a class provide attribute-style access while controlling how a value is read, assigned or deleted. Python's `@property` decorator is commonly used for this.

### Example

```python
class Product:
    def __init__(self, price):
        self.price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        if value < 0:
            raise ValueError("Price cannot be negative")
        self._price = value


product = Product(500)
print(product.price)

product.price = 750
print(product.price)
```

**Output**
```text
500
750
```

## 6. Important points

- Encapsulation is about bundling and managing access to state.
- `_attribute` signals internal use by convention.
- `__attribute` triggers name mangling.
- Methods and properties can validate changes.
- Do not describe Python double-underscore attributes as completely inaccessible or secure.

## Interview questions

1. What is encapsulation?
2. What is the difference between `_name` and `__name`?
3. Does Python have strict private variables?
4. What is name mangling?
5. What is the purpose of `@property`?
6. How can a property setter validate data?
