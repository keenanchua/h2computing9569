# Unit 2.5 — Fundamentals of Object-Oriented Programming

**Syllabus refs:** 2.5.1–2.5.5
**Learning outcome:** Understand concepts of encapsulation, inheritance and polymorphism.
**Excluded:** method overloading, multiple inheritance.

## 1. Classes and objects (2.5.1)

A **class** is a blueprint/template describing the attributes (data) and methods (behaviour) that
its objects will have. An **object** is a specific instance created from that class.

```python
class Student:
    def __init__(self, name, score):
        self.name = name        # attribute
        self.score = score       # attribute

    def display(self):           # method
        print(f"{self.name}: {self.score}")

alex = Student("Alex", 78)   # alex is an object (instance) of class Student
bella = Student("Bella", 85)
alex.display()   # Alex: 78
bella.display()  # Bella: 85
```

## 2. Encapsulation (2.5.2)

Encapsulation bundles data and the methods that operate on it together within a class, and
restricts direct external access to internal details (**information hiding**), exposing only what's
necessary through defined methods. This gives **implementation independence**: the internal
representation can change without breaking code that uses the class, as long as the public
interface (method signatures) stays the same.

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance   # "private" by convention (name-mangled with double underscore)

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
        else:
            print("Invalid withdrawal")

    def get_balance(self):
        return self.__balance

account = BankAccount(100)
account.deposit(50)
print(account.get_balance())   # 150
# account.__balance would not work directly from outside — access is via methods only
```

## 3. Inheritance (2.5.3)

Inheritance lets a new class (**subclass/child**) reuse and extend an existing class's
(**superclass/parent**) attributes and methods, promoting software reuse and avoiding duplicated
code.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def greet(self):
        print(f"Hello, I am {self.name}")

class Student(Person):          # Student inherits from Person
    def __init__(self, name, student_id):
        super().__init__(name)   # reuse Person's __init__
        self.student_id = student_id

    def display_id(self):
        print(f"{self.name}'s student ID is {self.student_id}")

s = Student("Chris", "S1003")
s.greet()        # inherited from Person: "Hello, I am Chris"
s.display_id()   # Student's own method: "Chris's student ID is S1003"
```

## 4. Polymorphism (2.5.4)

Polymorphism ("many forms") allows different classes to be treated through a common interface,
where each class provides its own specific implementation of a shared method name — enabling code
generalisation (writing code that works with any object providing that method, without knowing its
exact class).

```python
class Dog:
    def speak(self):
        return "Woof"

class Cat:
    def speak(self):
        return "Meow"

animals = [Dog(), Cat()]
for animal in animals:
    print(animal.speak())    # "Woof" then "Meow" — same method call, different behaviour per class
```
(Excluded: method overloading — defining multiple versions of a method with different parameter
lists in the same class — and multiple inheritance — a class inheriting from more than one
superclass simultaneously. You are not required to know or use these.)

## 5. Class diagrams (2.5.5)

A class diagram box has three sections: class name, attributes, methods.

```
┌─────────────────────────┐
│        Student          │
├─────────────────────────┤
│ - name: string           │
│ - score: integer          │
├─────────────────────────┤
│ + display(): void         │
└─────────────────────────┘
```

Relationships between classes are shown with an arrow: an open triangular arrowhead pointing from
subclass to superclass represents inheritance.

```
┌─────────────┐
│   Person    │
├─────────────┤
│ - name      │
├─────────────┤
│ + greet()    │
└──────┬──────┘
       △  (inheritance arrow — points up to the superclass)
       │
┌──────┴───────────┐
│      Student      │
├───────────────────┤
│ - student_id       │
├───────────────────┤
│ + display_id()      │
└───────────────────┘
```
Convention: `-` denotes a private attribute/method, `+` denotes public.

## Common pitfalls

- Confusing a class with an object — a class is the blueprint; an object is a specific instance
  created from it (there can be many objects of one class).
- Attempting to demonstrate method overloading or multiple inheritance — both explicitly excluded;
  if the exam shows you code using them, you're not expected to produce it yourself.
- In class diagrams, forgetting the direction of the inheritance arrow (it points from subclass up
  to superclass, not the other way).
- Treating "private" attributes in Python as truly enforced — Python's double-underscore is a
  convention/name-mangling, not hard access control like some other languages; for 9569 purposes,
  what matters conceptually is understanding *why* encapsulation restricts direct access, not
  Python's specific enforcement mechanism.
