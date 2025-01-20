← [back to index page](../index.md)
# 3.2 Performance Optimization

## Overview
Performance optimization focuses on writing efficient Python code that executes faster and uses resources effectively. This section covers techniques for profiling code, using high-performance libraries, and implementing multi-threading and multi-processing.

### Learning Objectives
By the end of this section, you will:
- Learn how to profile and measure code performance.
- Use libraries like `NumPy` for high-performance computations.
- Understand multi-threading and multi-processing for parallel execution.
- Explore the Global Interpreter Lock (GIL) and strategies to work around it.

---

## 1. Profiling Code Performance

### Using `timeit` for Code Timing
- Measures the execution time of small code snippets.
- Example:
```
import timeit

code = """
result = []
for i in range(1000):
    result.append(i ** 2)
"""
execution_time = timeit.timeit(stmt=code, number=100)
print(f"Execution Time: {execution_time:.5f} seconds")
```

### Using `cProfile` for Comprehensive Profiling
- Provides detailed reports on function calls and execution time.
- Example:
```
import cProfile

def compute():
    result = []
    for i in range(1000):
        result.append(i ** 2)
    return result

cProfile.run("compute()")
```

---

## 2. High-Performance Computations with `NumPy`

### Why Use `NumPy`?
- `NumPy` is optimized for numerical operations and is faster than native Python loops for large datasets.

### Example: Element-Wise Operations
```
import numpy as np

# Using Python lists
python_list = [i ** 2 for i in range(1000)]

# Using NumPy
numpy_array = np.arange(1000) ** 2
print(numpy_array)
```

### Matrix Operations with `NumPy`
```
# Create two matrices
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

# Matrix multiplication
C = np.dot(A, B)
print(C)
```

---

## 3. Multi-Threading and Multi-Processing

### Multi-Threading
- **Threads** run in the same memory space, making it suitable for I/O-bound tasks.
- Example:
```
import threading
import time

def print_numbers():
    for i in range(5):
        print(i)
        time.sleep(1)

# Create and start threads
thread1 = threading.Thread(target=print_numbers)
thread2 = threading.Thread(target=print_numbers)

thread1.start()
thread2.start()

thread1.join()
thread2.join()
```

### Multi-Processing
- **Processes** run in separate memory spaces, suitable for CPU-bound tasks.
- Example:
```
from multiprocessing import Process

def compute_squares(numbers):
    print([n ** 2 for n in numbers])

if __name__ == "__main__":
    numbers = range(10)
    process1 = Process(target=compute_squares, args=(numbers,))
    process2 = Process(target=compute_squares, args=(numbers,))

    process1.start()
    process2.start()

    process1.join()
    process2.join()
```

---

## 4. Global Interpreter Lock (GIL)

### What is the GIL?
- The **Global Interpreter Lock** allows only one thread to execute Python bytecode at a time.
- It limits the effectiveness of multi-threading for CPU-bound tasks in Python.

### Bypassing the GIL
1. Use **multi-processing** instead of multi-threading for CPU-bound tasks.
2. Use libraries like **NumPy** and **Cython**, which execute computations outside the GIL.

---

## Example Exercise
**Objective**: Optimize a program that computes the sum of squares for a large dataset using multi-processing.

**Example Code**:
```
from multiprocessing import Pool

def compute_sum_of_squares(numbers):
    return sum(n ** 2 for n in numbers)

if __name__ == "__main__":
    dataset = range(1_000_000)
    num_workers = 4

    # Split dataset into chunks
    chunk_size = len(dataset) // num_workers
    chunks = [list(dataset[i:i + chunk_size]) for i in range(0, len(dataset), chunk_size)]

    # Use multiprocessing
    with Pool(num_workers) as pool:
        results = pool.map(compute_sum_of_squares, chunks)

    print("Total Sum of Squares:", sum(results))
```

---

## Additional Resources
1. [Python `timeit` Documentation](https://docs.python.org/3/library/timeit.html)
2. [Python `cProfile` Documentation](https://docs.python.org/3/library/profile.html)
3. [NumPy Official Documentation](https://numpy.org/doc/)
4. [Python `multiprocessing` Module](https://docs.python.org/3/library/multiprocessing.html)

---

## Key Takeaways
- Use `timeit` and `cProfile` to measure and optimize code performance.
- Leverage `NumPy` for efficient numerical computations.
- Multi-threading is suitable for I/O-bound tasks, while multi-processing is better for CPU-bound tasks.
- Understand the GIL and choose appropriate strategies to optimize parallel execution.

---

## Practice Challenge
**Task**: Write a Python program that:
1. Creates a large 2D matrix with random integers using `NumPy`.
2. Computes the sum of all rows in parallel using `multiprocessing`.

**Hint**:
- Use `np.random.randint()` to generate the matrix.
- Split the matrix into chunks for parallel processing.

**Example Code**:
```
import numpy as np
from multiprocessing import Pool

# Generate a random matrix
matrix = np.random.randint(0, 100, size=(1000, 1000))

# Function to compute row sums
def row_sum(row):
    return sum(row)

if __name__ == "__main__":
    # Use multiprocessing
    with Pool(4) as pool:
        results = pool.map(row_sum, matrix)

    print("Total Sum of Rows:", sum(results))
```
Good luck!


← [back to index page](../index.md)