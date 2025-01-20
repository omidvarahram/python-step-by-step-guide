← [back to index page](../index.md)

# 3.3 Working with Databases

## Overview
Databases store and manage data efficiently, and Python provides tools for interacting with both relational and non-relational databases. This section focuses on relational databases, SQL basics, using SQLite with Python, and the basics of Object-Relational Mapping (ORM) with `SQLAlchemy`.

### Learning Objectives
By the end of this section, you will:
- Understand relational databases and SQL basics.
- Use Python’s `sqlite3` module for database operations.
- Learn the basics of Object-Relational Mapping (ORM) with `SQLAlchemy`.

---

## 1. Basics of SQL and Relational Databases

### Key Concepts
- **Relational Database**: Data is stored in tables with rows and columns.
- **SQL (Structured Query Language)**: A language used to interact with relational databases.

### Common SQL Commands
| Command         | Description                                      |
|------------------|--------------------------------------------------|
| `CREATE TABLE`  | Creates a new table                              |
| `INSERT INTO`   | Adds new records to a table                      |
| `SELECT`        | Retrieves data from a table                      |
| `UPDATE`        | Updates existing records                         |
| `DELETE`        | Deletes records                                  |
| `DROP TABLE`    | Deletes an entire table                          |

### Example SQL Queries
1. **Create a Table**:
    ```sql
    CREATE TABLE users (
        id INTEGER PRIMARY KEY,
        name TEXT,
        email TEXT
    );
    ```
2. **Insert Data**:
    ```sql
    INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
    ```
3. **Select Data**:
    ```sql
    SELECT * FROM users;
    ```

---

## 2. Using `sqlite3` in Python

### Introduction to SQLite
- **SQLite**: A lightweight, file-based database that comes with Python.
- **Advantages**: No server setup, easy to use, great for small to medium applications.

### Connecting to a Database
```
import sqlite3

# Connect to (or create) a database
connection = sqlite3.connect("example.db")

# Create a cursor object
cursor = connection.cursor()

# Close the connection
connection.close()
```

### Creating a Table
```
connection = sqlite3.connect("example.db")
cursor = connection.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT
);
""")
connection.commit()
connection.close()
```

### Inserting Data
```
connection = sqlite3.connect("example.db")
cursor = connection.cursor()

cursor.execute("""
INSERT INTO users (name, email)
VALUES (?, ?)
""", ("Alice", "alice@example.com"))

connection.commit()
connection.close()
```

### Querying Data
```
connection = sqlite3.connect("example.db")
cursor = connection.cursor()

cursor.execute("SELECT * FROM users")
rows = cursor.fetchall()

for row in rows:
    print(row)

connection.close()
```

### Updating Data
```
connection = sqlite3.connect("example.db")
cursor = connection.cursor()

cursor.execute("""
UPDATE users
SET email = ?
WHERE name = ?
""", ("alice@newdomain.com", "Alice"))

connection.commit()
connection.close()
```

### Deleting Data
```
connection = sqlite3.connect("example.db")
cursor = connection.cursor()

cursor.execute("DELETE FROM users WHERE name = ?", ("Alice",))

connection.commit()
connection.close()
```

---

## 3. Object-Relational Mapping (ORM) with `SQLAlchemy`

### What is an ORM?
- An **Object-Relational Mapper (ORM)** maps database tables to Python objects.
- Benefits: Simplifies database operations, eliminates the need to write raw SQL queries.

### Installing `SQLAlchemy`
- Install `SQLAlchemy` using pip:
    ```bash
    pip install sqlalchemy
    ```

### Defining a Model
```
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String)

# Database setup
engine = create_engine("sqlite:///example.db")
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
session = Session()
```

### Adding Data
```
new_user = User(name="Alice", email="alice@example.com")
session.add(new_user)
session.commit()
```

### Querying Data
```
users = session.query(User).all()
for user in users:
    print(user.name, user.email)
```

### Updating Data
```
user = session.query(User).filter_by(name="Alice").first()
user.email = "alice@newdomain.com"
session.commit()
```

### Deleting Data
```
user = session.query(User).filter_by(name="Alice").first()
session.delete(user)
session.commit()
```

---

## Example Exercise
**Objective**: Create a database for a bookstore and manage books using `sqlite3`.

1. Create a table called `books` with columns: `id`, `title`, `author`, and `price`.
2. Insert some sample data.
3. Write functions to:
   - Add a new book.
   - List all books.
   - Update a book’s price.
   - Delete a book by its ID.

**Example Code**:
```
import sqlite3

def create_table():
    connection = sqlite3.connect("bookstore.db")
    cursor = connection.cursor()
    cursor.execute("""
    CREATE TABLE IF NOT EXISTS books (
        id INTEGER PRIMARY KEY,
        title TEXT,
        author TEXT,
        price REAL
    );
    """)
    connection.commit()
    connection.close()

def add_book(title, author, price):
    connection = sqlite3.connect("bookstore.db")
    cursor = connection.cursor()
    cursor.execute("INSERT INTO books (title, author, price) VALUES (?, ?, ?)", (title, author, price))
    connection.commit()
    connection.close()

def list_books():
    connection = sqlite3.connect("bookstore.db")
    cursor = connection.cursor()
    cursor.execute("SELECT * FROM books")
    books = cursor.fetchall()
    connection.close()
    return books

# Example usage
create_table()
add_book("1984", "George Orwell", 9.99)
add_book("To Kill a Mockingbird", "Harper Lee", 12.99)

for book in list_books():
    print(book)
```

---

## Additional Resources
1. [SQLite Documentation](https://sqlite.org/docs.html)
2. [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
3. [Python Database Programming with SQLite](https://realpython.com/python-sqlite-sqlalchemy/)

---

## Key Takeaways
- SQL is essential for interacting with relational databases.
- Python’s `sqlite3` module is great for lightweight database operations.
- ORMs like `SQLAlchemy` simplify database interactions by abstracting raw SQL queries.

---

## Practice Challenge
**Task**: Create a Python program to manage a student database. Implement the following features:
1. Add a new student (name, age, grade).
2. List all students.
3. Update a student’s grade.
4. Delete a student by ID.

Good luck!

← [back to index page](../index.md)