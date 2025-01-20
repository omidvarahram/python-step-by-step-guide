← [back to index page](../index.md)
# 3.4 Testing and Debugging

## Overview
Testing and debugging are critical components of software development. Proper testing ensures your code works as expected, while debugging helps identify and fix issues. Python provides several tools and libraries for testing and debugging.

### Learning Objectives
By the end of this section, you will:
- Understand the importance of testing and debugging.
- Learn how to write unit tests using Python’s `unittest` module.
- Use `pytest` for more advanced testing scenarios.
- Explore debugging techniques with `pdb` and IDE-based tools.

---

## 1. Unit Testing with `unittest`

### What is Unit Testing?
- **Unit Testing**: Testing individual components of a program (e.g., functions, methods).
- Python's built-in `unittest` module allows you to create and run unit tests.

### Writing a Test Case
1. Import the `unittest` module.
2. Create a test class that inherits from `unittest.TestCase`.
3. Define test methods starting with `test_`.
4. Use assertions to verify expected outcomes.

**Example**:
```
import unittest

# Function to test
def add(a, b):
    return a + b

# Test case
class TestMathOperations(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)  # Pass
        self.assertEqual(add(-1, 1), 0)  # Pass

if __name__ == "__main__":
    unittest.main()
```

### Common Assertions
| Assertion                  | Description                                   |
|----------------------------|-----------------------------------------------|
| `assertEqual(a, b)`        | Checks if `a == b`.                          |
| `assertNotEqual(a, b)`     | Checks if `a != b`.                          |
| `assertTrue(x)`            | Checks if `x` is `True`.                     |
| `assertFalse(x)`           | Checks if `x` is `False`.                    |
| `assertRaises(Exception)`  | Checks if an exception is raised.            |

---

## 2. Advanced Testing with `pytest`

### Why Use `pytest`?
- **`pytest`** is a third-party testing framework with a simpler syntax and powerful features like fixtures and parameterized tests.

### Installing `pytest`
```
pip install pytest
```

### Writing a Test with `pytest`
1. Test functions must start with `test_`.
2. Use `assert` statements for validation.

**Example**:
```
# Function to test
def multiply(a, b):
    return a * b

# Test function
def test_multiply():
    assert multiply(2, 3) == 6
    assert multiply(-1, 1) == -1

# Run the test with pytest
# Command: pytest test_file.py
```

### Using Fixtures
- Fixtures provide setup and teardown functionality for tests.

**Example**:
```
import pytest

@pytest.fixture
def sample_data():
    return [1, 2, 3]

def test_sum(sample_data):
    assert sum(sample_data) == 6
```

### Parameterized Testing
- Test a function with multiple sets of inputs and expected outputs.

**Example**:
```
import pytest

@pytest.mark.parametrize("a, b, expected", [
    (2, 3, 6),
    (-1, 5, -5),
    (0, 10, 0)
])
def test_multiply(a, b, expected):
    assert multiply(a, b) == expected
```

---

## 3. Debugging Techniques

### Using `pdb` (Python Debugger)
- `pdb` is Python's built-in debugger for step-by-step execution.

**Common Commands**:
| Command | Description                                |
|---------|--------------------------------------------|
| `n`     | Execute the next line of code.             |
| `s`     | Step into a function call.                 |
| `c`     | Continue execution until a breakpoint.     |
| `q`     | Quit the debugger.                         |
| `p`     | Print the value of a variable.             |

**Example**:
```
def divide(a, b):
    import pdb; pdb.set_trace()  # Start the debugger
    return a / b

divide(10, 2)
```

### Debugging with IDEs
- Most IDEs (e.g., PyCharm, VS Code) provide graphical debugging tools:
  - Set breakpoints to pause execution.
  - Inspect variables and evaluate expressions.
  - Step through code interactively.

---

## Example Exercise
**Objective**: Write unit tests for a program that calculates the factorial of a number and debug an error in the implementation.

1. **Factorial Function**:
```
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

2. **Test Case**:
```
import unittest

class TestFactorial(unittest.TestCase):
    def test_factorial(self):
        self.assertEqual(factorial(0), 1)
        self.assertEqual(factorial(5), 120)
        self.assertEqual(factorial(3), 6)

if __name__ == "__main__":
    unittest.main()
```

3. **Debugging with `pdb`**:
- If the function fails for a specific input, use `pdb` to investigate.

**Example**:
```
def factorial(n):
    import pdb; pdb.set_trace()
    if n == 0:
        return 1
    return n * factorial(n - 1)

factorial(5)
```

---

## Additional Resources
1. [Python `unittest` Documentation](https://docs.python.org/3/library/unittest.html)
2. [pytest Documentation](https://docs.pytest.org/)
3. [Python `pdb` Debugger Documentation](https://docs.python.org/3/library/pdb.html)

---

## Key Takeaways
- Use `unittest` and `pytest` to write robust tests for your code.
- Debugging tools like `pdb` and IDE debuggers help identify and resolve errors efficiently.
- Writing tests and debugging regularly improve code quality and reliability.

---

## Practice Challenge
**Task**: Write a Python program to manage a bank account with the following features:
1. Deposit and withdraw money.
2. Check the current balance.
3. Write unit tests to validate these features.

**Example**:
```
class BankAccount:
    def __init__(self):
        self.balance = 0

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount

    def get_balance(self):
        return self.balance

# Test Cases
import unittest

class TestBankAccount(unittest.TestCase):
    def setUp(self):
        self.account = BankAccount()

    def test_deposit(self):
        self.account.deposit(100)
        self.assertEqual(self.account.get_balance(), 100)

    def test_withdraw(self):
        self.account.deposit(100)
        self.account.withdraw(50)
        self.assertEqual(self.account.get_balance(), 50)

    def test_insufficient_funds(self):
        with self.assertRaises(ValueError):
            self.account.withdraw(50)

if __name__ == "__main__":
    unittest.main()
```
Good luck!


← [back to index page](../index.md)