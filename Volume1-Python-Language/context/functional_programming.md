← [back to index page](../index.md)
# 2.3 Functional Programming

## Overview
Functional programming is a programming paradigm where computations are treated as evaluations of mathematical functions. It emphasizes immutability, stateless functions, and avoiding side effects. Python supports functional programming features, enabling concise and efficient code.

### Learning Objectives
By the end of this section, you will:
- Understand the principles of functional programming.
- Use higher-order functions like `map()`, `filter()`, and `reduce()`.
- Learn about lambda functions, closures, and decorators.

---

## Core Principles of Functional Programming

### 1. Pure Functions
- A pure function produces the same output for the same input and has no side effects.
- Example:
```
def add(a, b):
    return a + b

print(add(3, 5))  # Always outputs 8
```

### 2. Immutability
- Data is not modified after creation. Instead, new data structures are created.
- Example:
```
numbers = (1, 2, 3)
new_numbers = numbers + (4,)  # Creates a new tuple
print(new_numbers)  # Output: (1, 2, 3, 4)
```

### 3. Higher-Order Functions
- Functions that take other functions as arguments or return them as results.

---

## Functional Programming Tools in Python

### 1. Lambda Functions
- Anonymous functions defined with the `lambda` keyword.
- Syntax:
```
lambda arguments: expression
```
- Example:
```
square = lambda x: x ** 2
print(square(5))  # Output: 25
```

### 2. `map()` Function
- Applies a function to all items in an iterable.
- Example:
```
numbers = [1, 2, 3, 4]
squared = map(lambda x: x ** 2, numbers)
print(list(squared))  # Output: [1, 4, 9, 16]
```

### 3. `filter()` Function
- Filters items in an iterable based on a condition.
- Example:
```
numbers = [1, 2, 3, 4, 5, 6]
even_numbers = filter(lambda x: x % 2 == 0, numbers)
print(list(even_numbers))  # Output: [2, 4, 6]
```

### 4. `reduce()` Function
- Applies a rolling computation to items in a sequence. Requires the `functools` module.
- Example:
```
from functools import reduce

numbers = [1, 2, 3, 4]
product = reduce(lambda x, y: x * y, numbers)
print(product)  # Output: 24
```

---

## Closures
- A closure is a function that remembers the variables from its enclosing scope, even if the scope is no longer active.
- Example:
```
def multiplier(factor):
    def multiply(number):
        return number * factor
    return multiply

double = multiplier(2)
print(double(5))  # Output: 10
```
Before function execution Hello, World! After function execution
---

## Decorators
- Decorators modify or extend the behavior of a function or method.
- Example:
```
def decorator(func):
    def wrapper():
        print("Before function execution")
        func()
        print("After function execution")
    return wrapper

@decorator
def greet():
    print("Hello, World!")

greet()
```
- Output:


---

## Example Exercise
**Objective**: Create a program to:
1. Take a list of numbers as input.
2. Filter out odd numbers.
3. Calculate the square of each remaining number.
4. Display the results.

**Example Code**:
```
numbers = list(map(int, input("Enter numbers separated by spaces: ").split()))
even_squares = list(map(lambda x: x ** 2, filter(lambda x: x % 2 == 0, numbers)))
print(f"Even squares: {even_squares}")
```

---

## Advanced Functional Concepts

### 1. Comprehensions
- List comprehensions offer a functional way to create new lists.
- Example:
```
squared = [x ** 2 for x in range(5)]
print(squared)  # Output: [0, 1, 4, 9, 16]
```

### 2. Generator Expressions
- Generators produce items lazily, saving memory.
- Example:
```
squared_gen = (x ** 2 for x in range(5))
print(list(squared_gen))  # Output: [0, 1, 4, 9, 16]
```

---

## Additional Resources
1. [Real Python: Functional Programming in Python](https://realpython.com/python-functional-programming/)
2. [Python `functools` Module Documentation](https://docs.python.org/3/library/functools.html)

---

## Key Takeaways
- Functional programming encourages writing pure, reusable functions with minimal side effects.
- Tools like `map()`, `filter()`, `reduce()`, and lambda functions enable concise and efficient operations.
- Decorators and closures are powerful for modifying and extending function behavior.

---

## Practice Challenge
**Task**: Write a Python program that:
1. Creates a list of numbers from 1 to 20.
2. Filters numbers divisible by 3.
3. Computes the cube of each filtered number.
4. Prints the result.

**Hint**:
- Use `filter()` and `map()`.

**Example**:
```
numbers = range(1, 21)
filtered_cubes = list(map(lambda x: x ** 3, filter(lambda x: x % 3 == 0, numbers)))
print(f"Cubes of numbers divisible by 3: {filtered_cubes}")
```
Good luck!

← [back to index page](../index.md)