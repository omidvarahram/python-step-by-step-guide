← [back to index page](../index.md)

# 2.1 Object-Oriented Programming (OOP)

## Overview
Object-Oriented Programming (OOP) is a programming paradigm that uses objects and classes to design and organize code. It focuses on encapsulating data and behavior into reusable components, making programs more modular and easier to maintain.

### Learning Objectives
By the end of this section, you will:
- Understand the principles of OOP: encapsulation, inheritance, polymorphism, and abstraction.
- Learn how to define and use classes and objects.
- Work with constructors, destructors, and methods.
- Explore advanced OOP concepts like method overriding and special methods.

---

## Key OOP Concepts

### 1. Classes and Objects
- **Class**: A blueprint for creating objects.
- **Object**: An instance of a class.
- Example:
```
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} makes a sound."

# Creating an object
dog = Animal("Dog")
print(dog.speak())
```

### 2. Encapsulation
- Encapsulation involves bundling data (attributes) and methods (functions) into a single unit (class).
- Access control can be implemented using:
  - **Public**: Accessible anywhere (`self.attribute`).
  - **Protected**: Prefix with `_` (e.g., `self._attribute`).
  - **Private**: Prefix with `__` (e.g., `self.__attribute`).
- Example:
```
class Person:
    def __init__(self, name, age):
        self.name = name      # Public
        self._age = age       # Protected
        self.__id = 12345     # Private

    def display(self):
        return f"Name: {self.name}, Age: {self._age}"

person = Person("Alice", 30)
print(person.display())
```

### 3. Inheritance
- Inheritance allows a class (child) to inherit attributes and methods from another class (parent).
- Example:
```
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} makes a sound."

class Dog(Animal):
    def speak(self):
        return f"{self.name} barks."

dog = Dog("Buddy")
print(dog.speak())
```

### 4. Polymorphism
- Polymorphism allows methods in different classes to be called through the same interface.
- Example:
```
class Cat(Animal):
    def speak(self):
        return f"{self.name} meows."

animals = [Dog("Buddy"), Cat("Whiskers")]

for animal in animals:
    print(animal.speak())
```

### 5. Abstraction
- Abstraction hides implementation details and shows only the necessary features.
- Use the `abc` module to create abstract classes.
- Example:
```
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius ** 2

circle = Circle(5)
print(circle.area())
```

---

## Special Methods
Special methods, also known as "dunder methods," enable custom behavior for built-in operations.

### Common Special Methods
- `__init__(self)`: Constructor, initializes the object.
- `__str__(self)`: Returns a string representation of the object.
- `__repr__(self)`: Returns a developer-friendly representation.
- `__add__(self, other)`: Defines behavior for `+` operator.
- Example:
```
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)

    def __str__(self):
        return f"Point({self.x}, {self.y})"

p1 = Point(1, 2)
p2 = Point(3, 4)
p3 = p1 + p2
print(p3)
```

---

## Example Exercise
**Objective**: Create a class to manage a library system.
1. Define a `Book` class with attributes like `title`, `author`, and `year`.
2. Define a `Library` class to manage a collection of books.
3. Add methods to add, remove, and display books.

**Example Code**:
```
class Book:
    def __init__(self, title, author, year):
        self.title = title
        self.author = author
        self.year = year

    def __str__(self):
        return f"{self.title} by {self.author} ({self.year})"

class Library:
    def __init__(self):
        self.books = []

    def add_book(self, book):
        self.books.append(book)

    def remove_book(self, title):
        self.books = [book for book in self.books if book.title != title]

    def display_books(self):
        if not self.books:
            print("No books in the library.")
        else:
            for book in self.books:
                print(book)

# Example usage
library = Library()
book1 = Book("1984", "George Orwell", 1949)
book2 = Book("To Kill a Mockingbird", "Harper Lee", 1960)

library.add_book(book1)
library.add_book(book2)
library.display_books()
```
---

## Additional Resources
1. [Python Classes and Objects](https://docs.python.org/3/tutorial/classes.html)
2. [Real Python: OOP Guide](https://realpython.com/python3-object-oriented-programming/)
3. "Automate the Boring Stuff with Python" - Chapter on Classes and Objects.

---

## Key Takeaways
- OOP is a powerful paradigm for structuring Python code.
- Classes encapsulate data and behavior, while objects represent instances of classes.
- Principles like encapsulation, inheritance, and polymorphism make code reusable and maintainable.


← [back to index page](../index.md)