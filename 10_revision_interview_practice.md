# 10 – OOP Revision, Best Practices and Interview Practice

## 1. Advantages of OOP

1. **Reusability:** Reuse methods and designs.
2. **Modularity:** Split a large application into focused classes.
3. **Maintainability:** Keep related data and behaviour together.
4. **Extensibility:** Add new behaviours through clear interfaces.
5. **Data control:** Validate and manage access to object state.
6. **Real-world modelling:** Represent entities and their relationships.

## 2. Limitations of OOP

1. Classes can add unnecessary structure to small scripts.
2. Deep inheritance hierarchies can be difficult to understand.
3. Poorly designed classes can become tightly coupled.
4. Creating many objects can add memory and runtime overhead.
5. Good object-oriented design requires practice.

## 3. Best practices

- Use `PascalCase` for class names, such as `BankAccount`.
- Use `snake_case` for methods and variables, such as `calculate_total`.
- Keep each class focused on a clear responsibility.
- Initialise instance-specific data in `__init__()`.
- Prefer composition when a “has-a” relationship is more natural.
- Use inheritance for genuine “is-a” relationships.
- Validate values before changing important object state.
- Use properties when attribute-style access needs validation.
- Write docstrings for public classes and methods.
- Avoid unnecessary inheritance and shared mutable class variables.

## 4. Important differences

### Class vs Object

| Class | Object |
|---|---|
| Defines a type | Instance of a type |
| Blueprint | Actual instance |
| Declared with `class` | Created by calling the class |

### Encapsulation vs Abstraction

| Encapsulation | Abstraction |
|---|---|
| Bundles data and related methods | Exposes essential behaviour and hides implementation details |
| Helps control access to state | Helps reduce complexity |
| Uses methods and properties | Can use abstract base classes |

### Instance, Class and Static methods

| Instance method | Class method | Static method |
|---|---|---|
| Receives `self` | Receives `cls` | Receives no automatic first argument |
| Uses instance state | Uses class state | Utility logic |
| No decorator | `@classmethod` | `@staticmethod` |

### Inheritance vs Composition

| Inheritance | Composition |
|---|---|
| Is-a relationship | Has-a relationship |
| Derives from a base class | Uses another object as a component |
| Reuses inherited behaviour | Reuses collaborating objects |

## 5. Interview questions

### Beginner
1. What is OOP in Python?
2. Why do we use OOP?
3. What is a class?
4. What is an object?
5. What is the difference between a class and an object?
6. What are attributes and methods?
7. What is `self`?
8. Is `self` a keyword?
9. What is `__init__()`?
10. What is the difference between instance and class variables?

### Intermediate
11. What are instance, class and static methods?
12. What are the four pillars of OOP?
13. What is inheritance?
14. What are the types of inheritance?
15. What is polymorphism?
16. What is encapsulation?
17. What is abstraction?
18. What is method overriding?
19. Does Python support traditional method overloading?
20. What is `super()`?

### Advanced
21. What is MRO?
22. What is duck typing?
23. What is operator overloading?
24. What are dunder methods?
25. What is the diamond problem?
26. What is name mangling?
27. What is `@property`?
28. What is composition?
29. What is aggregation?
30. When should you avoid OOP?

## 6. Practice programs

### Beginner
1. Create a `Student` class with name, roll number and marks. Display the details.
2. Create a `Rectangle` class with methods to calculate area and perimeter.
3. Create an `Employee` class and calculate annual salary.
4. Create a `Calculator` class with add, subtract, multiply and divide methods.
5. Create a `Book` class and instantiate at least three books.

### Intermediate
6. Create a bank account class with deposit, withdrawal and balance methods.
7. Demonstrate single, multiple, multilevel and hierarchical inheritance.
8. Demonstrate method overriding using `Animal`, `Dog` and `Cat`.
9. Create an abstract `Shape` class with `Circle` and `Rectangle` subclasses.
10. Create a class method that updates a shared class variable.

### Mini-projects
11. **Student Management System:** Add students, display records and calculate average marks.
12. **Banking System:** Create accounts and support deposits, withdrawals and balance checks.
13. **Library Management System:** Represent books and members; issue and return books.
14. **Employee Management System:** Store employee details and calculate salary information.
15. **Shopping Cart:** Represent products and a cart; add items and calculate the total.

## 7. Quick revision glossary

- **OOP:** Programming paradigm organised around objects.
- **Class:** User-defined type describing object structure and behaviour.
- **Object:** Instance of a class.
- **Attribute:** Data associated with an object or class.
- **Method:** Function defined in a class.
- **`self`:** Conventional reference to the current instance.
- **`__init__()`:** Initialises an instance.
- **Inheritance:** Deriving and extending a class.
- **Polymorphism:** Different objects responding to a common operation.
- **Encapsulation:** Bundling data and related methods, with controlled access.
- **Abstraction:** Exposing essentials while hiding implementation details.
- **Overriding:** Subclass supplies its own implementation of an inherited method.
- **MRO:** Order Python follows to look up methods and attributes.
- **Composition:** One object contains or manages another object.
