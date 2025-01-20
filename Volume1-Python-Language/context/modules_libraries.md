← [back to index page](../index.md)
# 2.4 Modules and Libraries

## Overview
Modules and libraries allow you to organize and reuse code efficiently. Python provides a rich standard library and supports third-party packages to enhance functionality. This section covers how to create, import, and use modules, explore Python's standard libraries, and manage external packages with `pip`.

### Learning Objectives
By the end of this section, you will:
- Understand the purpose of modules and libraries.
- Learn how to create and import modules.
- Explore common Python standard libraries.
- Use `pip` to install and manage third-party libraries.

---

## What is a Module?
- A **module** is a file containing Python code (functions, classes, variables) that can be reused in other programs.
- Modules help organize code into manageable pieces.

### Creating and Importing a Module
1. Create a Python file, e.g., `math_utils.py`:
```
# math_utils.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```
2. Import and use the module in another script:
```
import math_utils

print(math_utils.add(10, 5))       # Output: 15
print(math_utils.subtract(10, 5)) # Output: 5
```
3. Import specific functions:
```
from math_utils import add

print(add(10, 5))  # Output: 15
```
4. Use aliases for modules or functions:
```
import math_utils as mu

print(mu.add(10, 5))  # Output: 15
```

---

## Python Standard Libraries
Python's standard library includes modules for various functionalities.

### Commonly Used Libraries
1. **`os`**: Interacting with the operating system.
   Example:
   ```
   import os

   print(os.getcwd())  # Get current working directory
   os.mkdir("test")    # Create a new directory
   ```
   
2. **`sys`**: System-specific parameters and functions.
   Example:
   ```
   import sys

   print(sys.version)  # Python version
   print(sys.argv)     # Command-line arguments
   ```
   
3. **`datetime`**: Working with dates and times.
   Example:
   ```
   from datetime import datetime

   now = datetime.now()
   print(now.strftime("%Y-%m-%d %H:%M:%S"))  # Current timestamp
   ```
   
4. **`math`**: Mathematical functions.
   Example:
   ```
   import math

   print(math.sqrt(16))  # Output: 4.0
   print(math.pi)        # Output: 3.141592653589793
   ```
   
5. **`random`**: Generating random numbers.
   Example:
   ```
   import random

   print(random.randint(1, 10))  # Random integer between 1 and 10
   print(random.choice(["apple", "banana", "cherry"]))  # Random choice
   ```
   
6. **`re`**: Regular expressions for pattern matching.
   Example:
   ```
   import re

   match = re.search(r"\d+", "The number is 42.")
   print(match.group())  # Output: 42
   ```
   
7. **`json`**: Working with JSON data.
   Example:
   ```
   import json

   data = {"name": "Alice", "age": 30}
   json_str = json.dumps(data)  # Convert dictionary to JSON string
   print(json_str)
   ```
   
---

## Package Management with `pip`
- **`pip`** is Python's package manager for installing and managing third-party libraries.

### Installing a Package
1. Use the `pip install` command:
   ```
   pip install requests
   ```
2. Example using the installed package:
   ```
   import requests

   response = requests.get("https://api.github.com")
   print(response.status_code)
   ```
   
### Listing Installed Packages
- Run:
   ```
   pip list
   ```
   
### Uninstalling a Package
- Run:
   ```
   pip uninstall requests
   ```

---

## Example Exercise
**Objective**: Create a module for basic math operations and use it in another script.

1. Create a file called `my_math.py`:
```
# my_math.py
def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Cannot divide by zero"
    return a / b
```
2. Create another script to use the module:
```
import my_math

print(my_math.multiply(6, 7))  # Output: 42
print(my_math.divide(42, 7))  # Output: 6.0
```

---

## Additional Resources
1. [Python Standard Library Documentation](https://docs.python.org/3/library/)
2. [PyPI (Python Package Index)](https://pypi.org/)
3. [Using pip](https://pip.pypa.io/en/stable/)

---

## Key Takeaways
- Python modules help organize and reuse code across projects.
- The standard library provides prebuilt modules for many common tasks.
- Third-party libraries can be installed and managed using `pip`.
- Modular code enhances readability, maintainability, and reusability.

---

## Practice Challenge
**Task**: Write a Python program that:
1. Creates a module named `string_utils.py` with functions:
   - `to_uppercase(s)` – Converts a string to uppercase.
   - `reverse_string(s)` – Reverses a string.
2. Import the module in another script.
3. Call the functions to transform a user-input string.

**Hint**:
- Use `input()` to take user input.

**Example Code**:
```
// string_utils.py
def to_uppercase(s):
    return s.upper()

def reverse_string(s):
    return s[::-1]

// main.py
import string_utils

user_input = input("Enter a string: ")
print("Uppercase:", string_utils.to_uppercase(user_input))
print("Reversed:", string_utils.reverse_string(user_input))
```
Good luck!


← [back to index page](../index.md)