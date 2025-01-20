← [back to index page](../index.md)
# 2.2 Advanced Data Structures

## Overview
Advanced data structures extend beyond basic ones like lists and dictionaries, offering efficient solutions for specific computational problems. This section introduces stacks, queues, deques, linked lists, trees, graphs, and Python's `collections` module.

### Learning Objectives
By the end of this section, you will:
- Understand and implement advanced data structures in Python.
- Learn how to use the `collections` module for enhanced functionality.
- Gain practical knowledge of stacks, queues, deques, linked lists, and trees.

---

## Advanced Data Structures

### 1. Stacks
- **Definition**: A Last In, First Out (LIFO) data structure.
- **Applications**: Undo functionality, expression evaluation, recursion.
- **Implementation**:
```
stack = []
stack.append(10)  # Push
stack.append(20)
print(stack.pop())  # Pop: 20
print(stack[-1])    # Peek: 10
```
- Using `collections.deque` for efficient stack operations:
```
from collections import deque
stack = deque()
stack.append(10)
stack.append(20)
print(stack.pop())
```

---

### 2. Queues
- **Definition**: A First In, First Out (FIFO) data structure.
- **Applications**: Scheduling tasks, handling requests.
- **Implementation**:
```
from collections import deque
queue = deque()
queue.append(10)  # Enqueue
queue.append(20)
print(queue.popleft())  # Dequeue: 10
```

---

### 3. Deques
- **Definition**: A double-ended queue that allows insertion and deletion at both ends.
- **Applications**: Sliding window problems, caching.
- **Implementation**:
```
from collections import deque
dq = deque()
dq.append(10)       # Add to right
dq.appendleft(5)    # Add to left
print(dq.pop())     # Remove from right: 10
print(dq.popleft()) # Remove from left: 5
```

---

### 4. Linked Lists
- **Definition**: A data structure where elements (nodes) are linked using pointers.
- **Applications**: Efficient insertion and deletion, implementing stacks and queues.
- **Implementation**:
```
class Node:
    def __init__(self, value):
        self.value = value
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, value):
        new_node = Node(value)
        if not self.head:
            self.head = new_node
        else:
            current = self.head
            while current.next:
                current = current.next
            current.next = new_node

    def display(self):
        current = self.head
        while current:
            print(current.value, end=" -> ")
            current = current.next
        print("None")

# Example usage
ll = LinkedList()
ll.append(10)
ll.append(20)
ll.append(30)
ll.display()
```

---

### 5. Trees
- **Definition**: A hierarchical data structure with a root node and child nodes.
- **Applications**: File systems, databases, search algorithms.
- **Binary Tree Example**:
```
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

# Creating a binary tree
root = TreeNode(1)
root.left = TreeNode(2)
root.right = TreeNode(3)
print(root.value)         # 1
print(root.left.value)    # 2
print(root.right.value)   # 3
```

---

### 6. Graphs
- **Definition**: A collection of nodes (vertices) connected by edges.
- **Applications**: Social networks, navigation systems, dependency graphs.
- **Adjacency List Representation**:
```
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A", "D"],
    "D": ["B", "C"]
}
print(graph["A"])  # Output: ['B', 'C']
```

---

### 7. `collections` Module
- Python's `collections` module provides specialized data structures for advanced use cases.
- **Examples**:
  - `Counter`: Counts occurrences of elements.
    ```
    from collections import Counter
    counts = Counter("aabbcc")
    print(counts)  # Output: Counter({'a': 2, 'b': 2, 'c': 2})
    ```
  - `defaultdict`: Provides default values for missing keys.
    ```
    from collections import defaultdict
    dd = defaultdict(int)
    dd["key1"] += 1
    print(dd["key1"])  # Output: 1
    ```
  - `OrderedDict`: Maintains the order of keys.
    ```
    from collections import OrderedDict
    od = OrderedDict()
    od["a"] = 1
    od["b"] = 2
    print(od)  # Output: OrderedDict([('a', 1), ('b', 2)])
    ```

---

## Example Exercise
**Objective**: Implement a stack using a linked list.
1. Define a `Node` class to represent each element in the stack.
2. Define a `Stack` class with `push`, `pop`, and `peek` methods.

**Example Code**:
```
class Node:
    def __init__(self, value):
        self.value = value
        self.next = None

class Stack:
    def __init__(self):
        self.top = None

    def push(self, value):
        new_node = Node(value)
        new_node.next = self.top
        self.top = new_node

    def pop(self):
        if not self.top:
            return None
        popped_value = self.top.value
        self.top = self.top.next
        return popped_value

    def peek(self):
        return self.top.value if self.top else None

# Example usage
stack = Stack()
stack.push(10)
stack.push(20)
print(stack.pop())  # Output: 20
print(stack.peek()) # Output: 10
```

---

## Additional Resources
1. [Python `collections` Documentation](https://docs.python.org/3/library/collections.html)
2. [GeeksforGeeks: Advanced Data Structures](https://www.geeksforgeeks.org/data-structures/)
3. [Real Python: Linked Lists](https://realpython.com/linked-lists-python/)

---

## Key Takeaways
- Advanced data structures like stacks, queues, deques, and linked lists optimize specific computational tasks.
- Python's `collections` module offers built-in solutions for many advanced data structures.
- Understanding these structures is critical for solving complex problems efficiently.

← [back to index page](../index.md)