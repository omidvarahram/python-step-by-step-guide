← [back to index page](../index.md)

# 3.1 Advanced Python Concepts

## Overview
Advanced Python concepts enable developers to write efficient, maintainable, and scalable code. This section covers iterators, generators, context managers, coroutines, and metaprogramming techniques.

### Learning Objectives
By the end of this section, you will:
- Understand and use iterators and generators.
- Learn how to work with context managers (`with` statement).
- Explore asynchronous programming using `asyncio`.
- Dive into metaprogramming and introspection for dynamic behavior.

---

## 1. Iterators and Generators

### Iterators
- An **iterator** is an object that implements the `__iter__()` and `__next__()` methods.
- Example:
```
class Counter:
    def __init__(self, start, end):
        self.current = start
        self.end = end

    def __iter__(self):
        return self

    def __next__(self):
        if self.current > self.end:
            raise StopIteration
        value = self.current
        self.current += 1
        return value

counter = Counter(1, 5)
for num in counter:
    print(num)  # Output: 1, 2, 3, 4, 5
```

### Generators
- A **generator** is a simpler way to create iterators using the `yield` keyword.
- Example:
```
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for num in countdown(5):
    print(num)  # Output: 5, 4, 3, 2, 1
```

- **Generator Expressions**:
  - Similar to list comprehensions but produce items lazily.
  - Example:
  ```
  gen = (x ** 2 for x in range(5))
  print(list(gen))  # Output: [0, 1, 4, 9, 16]
  ```

---

## 2. Context Managers

### Using `with` Statement
- **Context managers** handle resource management (e.g., files, database connections) automatically.
- Example:
```
with open("example.txt", "w") as file:
    file.write("Hello, Python!")
# The file is automatically closed after the block.
```

### Creating Custom Context Managers
- Use the `__enter__()` and `__exit__()` methods.
- Example:
```
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode

    def __enter__(self):
        self.file = open(self.filename, self.mode)
        return self.file

    def __exit__(self, exc_type, exc_value, traceback):
        self.file.close()

with FileManager("example.txt", "w") as file:
    file.write("Custom context manager!")
```

---

## 3. Asynchronous Programming with `asyncio`

### Coroutines
- **Coroutines** are functions defined with `async def` that can be paused and resumed.
- Example:
```
import asyncio

async def greet():
    print("Hello")
    await asyncio.sleep(1)
    print("World")

asyncio.run(greet())
```

### Tasks and Event Loops
- Run multiple coroutines concurrently using tasks.
- Example:
```
async def task1():
    await asyncio.sleep(1)
    print("Task 1 completed")

async def task2():
    await asyncio.sleep(2)
    print("Task 2 completed")

async def main():
    await asyncio.gather(task1(), task2())

asyncio.run(main())
# Output:
# Task 1 completed
# Task 2 completed
```

---

## 4. Metaprogramming and Introspection

### Metaprogramming with `type`
- Use `type` to dynamically create classes.
- Example:
```
MyClass = type("MyClass", (object,), {"greet": lambda self: "Hello, World!"})
obj = MyClass()
print(obj.greet())  # Output: Hello, World!
```

### Introspection
- Introspection allows examining objects at runtime.
- Example:
```
class Example:
    def method(self):
        pass

obj = Example()
print(type(obj))              # Output: <class '__main__.Example'>
print(dir(obj))               # List of attributes and methods
print(callable(obj.method))   # Check if method is callable
```

### Decorators for Dynamic Behavior
- Decorators dynamically modify the behavior of functions or classes.
- Example:
```
def log_decorator(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_decorator
def add(a, b):
    return a + b

print(add(2, 3))  # Output: Calling add \n 5
```

---

## Example Exercise
**Objective**: Create a program to:
1. Generate Fibonacci numbers using a generator.
2. Use a custom context manager to handle file operations.
3. Run two asynchronous tasks concurrently.

**Example Code**:
```
# 1. Fibonacci Generator
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

print(list(fibonacci(10)))  # Output: First 10 Fibonacci numbers

# 2. Custom Context Manager
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode

    def __enter__(self):
        self.file = open(self.filename, self.mode)
        return self.file

    def __exit__(self, exc_type, exc_value, traceback):
        self.file.close()

with FileManager("output.txt", "w") as file:
    file.write("Fibonacci series written!")

# 3. Asynchronous Tasks
import asyncio

async def task1():
    await asyncio.sleep(1)
    print("Async Task 1")

async def task2():
    await asyncio.sleep(2)
    print("Async Task 2")

async def main():
    await asyncio.gather(task1(), task2())

asyncio.run(main())
```

---

## Additional Resources
1. [Python Iterators Documentation](https://docs.python.org/3/tutorial/classes.html#iterators)
2. [Understanding Generators](https://realpython.com/introduction-to-python-generators/)
3. [Python `asyncio` Documentation](https://docs.python.org/3/library/asyncio.html)
4. [Metaprogramming in Python](https://realpython.com/python-metaclasses/)

---

## Key Takeaways
- Iterators and generators simplify working with sequences and memory management.
- Context managers ensure proper resource handling, reducing errors.
- Asynchronous programming enables concurrent tasks and improves performance.
- Metaprogramming and introspection allow dynamic and flexible code design.

---

## Practice Challenge
**Task**: Write a Python program that:
1. Creates a generator to yield prime numbers up to a given limit.
2. Implements a custom context manager to log generator output to a file.
3. Uses `asyncio` to run tasks that print prime numbers concurrently.

**Hint**:
- Use the `yield` keyword for prime number generation.
- Use `__enter__` and `__exit__` for file handling.

**Example Code**:
```
# Prime Number Generator
def primes(limit):
    for num in range(2, limit + 1):
        if all(num % i != 0 for i in range(2, int(num**0.5) + 1)):
            yield num

# Custom Context Manager
class Logger:
    def __init__(self, filename):
        self.filename = filename

    def __enter__(self):
        self.file = open(self.filename, "w")
        return self.file

    def __exit__(self, exc_type, exc_value, traceback):
        self.file.close()

# Asynchronous Tasks
import asyncio

async def log_primes(limit):
    async with Logger("primes.txt") as file:
        for prime in primes(limit):
            await asyncio.sleep(0.1)
            file.write(f"{prime}\n")

asyncio.run(log_primes(50))
```
Good luck!

← [back to index page](../index.md)