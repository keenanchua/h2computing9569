# Unit 2.5 — Lab Exercises

---

### Exercise 1 (Guided) — Define a class with encapsulation

Create a `Rectangle` class with private attributes `width` and `height`, a method `area()`, and a
method `set_dimensions(width, height)` that validates both are positive before updating (reuse
Unit 2.4 validation ideas).

<details><summary>Solution</summary>

```python
class Rectangle:
    def __init__(self, width, height):
        self.__width = 0
        self.__height = 0
        self.set_dimensions(width, height)

    def set_dimensions(self, width, height):
        if width > 0 and height > 0:
            self.__width = width
            self.__height = height
        else:
            print("Invalid dimensions")

    def area(self):
        return self.__width * self.__height

r = Rectangle(4, 5)
print(r.area())          # 20
r.set_dimensions(-1, 5)   # Invalid dimensions
print(r.area())           # 20 (unchanged)
```
</details>

---

### Exercise 2 — Inheritance chain

Create a base class `Shape` with a method `describe()` that prints "I am a shape". Create
subclasses `Circle` and `Square` that inherit from `Shape`, each adding their own `area()` method
(circle needs radius, square needs side length). Confirm both subclasses can still call the
inherited `describe()`.

<details><summary>Solution</summary>

```python
import math

class Shape:
    def describe(self):
        print("I am a shape")

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return math.pi * self.radius ** 2

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

c = Circle(3)
sq = Square(4)
c.describe()          # inherited: "I am a shape"
sq.describe()         # inherited: "I am a shape"
print(round(c.area(), 2))   # 28.27
print(sq.area())              # 16
```
</details>

---

### Exercise 3 — Polymorphism in action

Using the `Circle` and `Square` classes from Exercise 2, write a function `total_area(shapes)` that
takes a list of shape objects (of any subclass) and returns the sum of their areas, without knowing
in advance which specific shape classes are in the list.

<details><summary>Solution</summary>

```python
def total_area(shapes):
    total = 0
    for shape in shapes:
        total += shape.area()   # polymorphism: same method call, different implementation per class
    return total

shapes = [Circle(2), Square(3), Circle(1)]
print(round(total_area(shapes), 2))  # sum of all three areas
```
This demonstrates polymorphism/code generalisation: `total_area` works with any object that
provides an `area()` method, regardless of its specific class.
</details>

---

### Exercise 4 — Draw a class diagram

Draw (describe in text form) a class diagram for a `Vehicle` superclass (attributes: `make`,
`model`; method: `display_info()`) and a `Car` subclass (additional attribute: `num_doors`;
additional method: `honk()`).

<details><summary>Solution</summary>

```
┌───────────────────┐
│      Vehicle       │
├───────────────────┤
│ - make: string      │
│ - model: string      │
├───────────────────┤
│ + display_info(): void │
└─────────┬─────────┘
          △
          │
┌─────────┴─────────┐
│        Car          │
├───────────────────┤
│ - num_doors: integer  │
├───────────────────┤
│ + honk(): void        │
└───────────────────┘
```
</details>

---

### Exercise 5 (Independent, harder) — Combine with Section 1 data structures

Design (and implement) a `LibraryBook` class with private attributes `title` and `is_borrowed`
(Boolean), methods `borrow()` and `return_book()` that validate state transitions (can't borrow an
already-borrowed book), and a subclass `ReferenceBook` that overrides `borrow()` to always print
"Reference books cannot be borrowed" and never change state. Store multiple `LibraryBook`/
`ReferenceBook` objects in a linked list (Unit 1.3) and write a function to print all currently
borrowed books by traversing it.

*(No solution provided — self-check exercise combining Units 1.3 and 2.5. This is a good "capstone"
task showing OOP and data structures working together, similar in spirit to what Paper 2 lab tasks
may combine.)*
