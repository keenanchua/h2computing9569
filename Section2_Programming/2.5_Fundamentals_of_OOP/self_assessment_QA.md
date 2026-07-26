# Unit 2.5 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Explain the difference between a class and an object.

<details><summary>Answer</summary>

A class is a blueprint or template that defines the attributes and methods that its instances will
have — it does not itself hold specific data values. (1 mark) An object is a specific instance
created from a class, with its own actual values for the class's attributes; many different objects
can be created from the same class. (1 mark)
</details>

---

**Q2 (AO1, 3 marks).** Explain what is meant by encapsulation and how it provides implementation
independence.

<details><summary>Answer</summary>

Encapsulation bundles an object's data (attributes) and the methods that operate on that data
together within a class, restricting direct external access to internal details — this is also
called information hiding. (1 mark) External code interacts with the object only through its
defined public methods, not by directly manipulating its internal attributes. (1 mark) This gives
implementation independence: the internal representation or logic of the class can be changed
(e.g. how a value is stored or calculated internally) without breaking any external code that uses
the class, provided the public method interface stays the same. (1 mark)
</details>

---

**Q3 (AO2, 4 marks).** Complete the missing subclass code so that `Manager` inherits from
`Employee`, reuses its constructor, and adds a `team_size` attribute and a `display_team_size()`
method.

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

class Manager(Employee):
    def __init__(self, name, salary, team_size):
        ______________
        self.team_size = team_size

    def display_team_size(self):
        ______________
```

<details><summary>Answer</summary>

```python
class Manager(Employee):
    def __init__(self, name, salary, team_size):
        super().__init__(name, salary)
        self.team_size = team_size

    def display_team_size(self):
        print(f"{self.name} manages a team of {self.team_size}")
```
Mark scheme: 2 marks for correct use of `super().__init__(...)` to reuse the parent constructor, 1
mark for correctly storing `team_size`, 1 mark for a working `display_team_size` method.
</details>

---

**Q4 (AO1/AO2, 4 marks).** Explain polymorphism using the following code, and state what would be
printed.

```python
class Bird:
    def move(self):
        return "flies"

class Fish:
    def move(self):
        return "swims"

animals = [Bird(), Fish(), Bird()]
for animal in animals:
    print(animal.move())
```

<details><summary>Answer</summary>

Polymorphism allows different classes (here, `Bird` and `Fish`) to be used interchangeably through
a common method name (`move()`), with each class providing its own specific behaviour — this lets
the `for` loop call `animal.move()` without needing to know which specific class each object
belongs to. (2 marks) Output: "flies", "swims", "flies" (2 marks — 1 for correct values, 1 for
correct order).
</details>

---

**Q5 (AO3, 6 marks — extended).** Draw (describe in text form) a class diagram showing an
`Account` superclass (attributes: `account_number`, `balance`; methods: `deposit()`, `withdraw()`)
and two subclasses `SavingsAccount` (additional attribute: `interest_rate`; additional method:
`apply_interest()`) and `CurrentAccount` (additional attribute: `overdraft_limit`). Then write the
Python class definitions matching your diagram, including appropriate use of `super()`.

<details><summary>Answer</summary>

Class diagram:
```
┌─────────────────────────┐
│         Account          │
├─────────────────────────┤
│ - account_number: string  │
│ - balance: real            │
├─────────────────────────┤
│ + deposit(): void           │
│ + withdraw(): void           │
└────────────┬────────────┘
             △
     ┌───────┴────────┐
     │                  │
┌────┴──────────┐  ┌────┴───────────┐
│ SavingsAccount  │  │ CurrentAccount   │
├───────────────┤  ├────────────────┤
│ - interest_rate │  │ - overdraft_limit │
├───────────────┤  ├────────────────┤
│ + apply_interest│  │                   │
└───────────────┘  └────────────────┘
```
(3 marks: 1 for correct superclass box, 1 for both inheritance arrows pointing up correctly, 1 for
correctly placed additional attributes/methods)

```python
class Account:
    def __init__(self, account_number, balance):
        self.account_number = account_number
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount <= self.balance:
            self.balance -= amount

class SavingsAccount(Account):
    def __init__(self, account_number, balance, interest_rate):
        super().__init__(account_number, balance)
        self.interest_rate = interest_rate

    def apply_interest(self):
        self.balance += self.balance * self.interest_rate

class CurrentAccount(Account):
    def __init__(self, account_number, balance, overdraft_limit):
        super().__init__(account_number, balance)
        self.overdraft_limit = overdraft_limit
```
(3 marks: 1 per correctly implemented class, using `super()` correctly to reuse the parent
constructor)
</details>
