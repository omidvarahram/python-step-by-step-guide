← [back to index page](../index.md)

# 2.5 Regular Expressions (Regex)

## Overview
Regular Expressions (Regex) are powerful tools for pattern matching and text processing. They allow you to search, match, and manipulate strings efficiently. Python provides the `re` module for working with regular expressions.

### Learning Objectives
By the end of this section, you will:
- Understand the basics of regular expressions and pattern matching.
- Learn how to use Python's `re` module for common regex operations.
- Apply regular expressions to validate and parse text.

---

## Basics of Regular Expressions

### Common Regex Patterns
| Pattern      | Description                                   | Example                   |
|--------------|-----------------------------------------------|---------------------------|
| `.`          | Matches any character except a newline        | `h.t` matches `hat`, `hot`|
| `\d`         | Matches any digit (0-9)                      | `\d+` matches `123`, `56` |
| `\w`         | Matches any word character (alphanumeric + _) | `\w+` matches `hello123`  |
| `\s`         | Matches any whitespace character              | `\s+` matches spaces      |
| `^`          | Matches the start of a string                 | `^hello` matches `hello`  |
| `$`          | Matches the end of a string                   | `world$` matches `my world`|
| `[abc]`      | Matches any character inside brackets         | `[aeiou]` matches `a`, `e`|
| `[^abc]`     | Matches any character not inside brackets     | `[^aeiou]` matches `b`, `c`|
| `*`          | Matches 0 or more repetitions                | `a*` matches `aaa`, ``    |
| `+`          | Matches 1 or more repetitions                | `a+` matches `aaa`, `a`   |
| `?`          | Matches 0 or 1 repetition                    | `a?` matches `a`, ``      |
| `{n}`        | Matches exactly `n` repetitions              | `a{3}` matches `aaa`      |
| `{n,}`       | Matches `n` or more repetitions              | `a{2,}` matches `aa`, `aaa` |
| `{n,m}`      | Matches between `n` and `m` repetitions       | `a{1,3}` matches `a`, `aa`, `aaa` |

---

## Python's `re` Module

### Common Functions in the `re` Module
1. **`re.search()`**: Searches for the first match of a pattern in a string.
   Example:
   ```
   import re

   result = re.search(r"\d+", "The number is 42.")
   print(result.group())  # Output: 42
   ```

2. **`re.match()`**: Checks for a match at the start of the string.
   Example:
   ```
   result = re.match(r"The", "The number is 42.")
   print(result.group())  # Output: The
   ```

3. **`re.findall()`**: Returns all non-overlapping matches as a list.
   Example:
   ```
   result = re.findall(r"\d+", "123 apples, 456 bananas.")
   print(result)  # Output: ['123', '456']
   ```

4. **`re.sub()`**: Replaces matches with a specified string.
   Example:
   ```
   result = re.sub(r"apples", "oranges", "I like apples.")
   print(result)  # Output: I like oranges.
   ```

5. **`re.split()`**: Splits a string based on a pattern.
   Example:
   ```
   result = re.split(r",\s*", "apple, banana, cherry")
   print(result)  # Output: ['apple', 'banana', 'cherry']
   ```

---

## Practical Examples

### 1. Validating Email Addresses
```
import re

def validate_email(email):
    pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    return bool(re.match(pattern, email))

print(validate_email("test@example.com"))  # Output: True
print(validate_email("invalid-email"))    # Output: False
```

### 2. Extracting Phone Numbers
```
text = "Contact us at 123-456-7890 or 987-654-3210."
pattern = r"\d{3}-\d{3}-\d{4}"
phone_numbers = re.findall(pattern, text)
print(phone_numbers)  # Output: ['123-456-7890', '987-654-3210']
```

### 3. Replacing Dates in Text
```
text = "Today's date is 2025-01-01."
pattern = r"\d{4}-\d{2}-\d{2}"
updated_text = re.sub(pattern, "YYYY-MM-DD", text)
print(updated_text)  # Output: Today's date is YYYY-MM-DD.
```

---

## Example Exercise
**Objective**: Write a Python program to:
1. Extract all words starting with a capital letter from a text.
2. Replace all digits in the text with `#`.

**Example Code**:
```
text = "Alice has 2 cats and Bob has 4 dogs."

# Extract capitalized words
capitalized_words = re.findall(r"\b[A-Z][a-z]*\b", text)
print("Capitalized Words:", capitalized_words)  # Output: ['Alice', 'Bob']

# Replace digits with #
updated_text = re.sub(r"\d", "#", text)
print("Updated Text:", updated_text)  # Output: Alice has # cats and Bob has # dogs.
```

---

## Additional Resources
1. [Python `re` Module Documentation](https://docs.python.org/3/library/re.html)
2. [Regex101](https://regex101.com/) – A great tool for testing and understanding regex patterns.
3. [Regular Expressions Tutorial](https://www.regular-expressions.info/)

---

## Key Takeaways
- Regular expressions are a powerful tool for pattern matching and text manipulation.
- Python’s `re` module provides functions like `search`, `match`, `findall`, and `sub` for regex operations.
- Practice with real-world tasks like validation, extraction, and replacement to master regex.

---

## Practice Challenge
**Task**: Write a Python program that:
1. Extracts all hashtags from a social media post (e.g., `#Python`, `#Coding`).
2. Validates if a string is a valid IPv4 address (e.g., `192.168.1.1`).

**Hint**:
- Use regex patterns for hashtags (`#\w+`) and IPv4 addresses (`\b\d{1,3}(\.\d{1,3}){3}\b`).

**Example Code**:
```
# Extract hashtags
post = "Learning #Python and #Regex is fun! #Coding"
hashtags = re.findall(r"#\w+", post)
print("Hashtags:", hashtags)  # Output: ['#Python', '#Regex', '#Coding']

# Validate IPv4 address
def is_valid_ipv4(ip):
    pattern = r"\b\d{1,3}(\.\d{1,3}){3}\b"
    return bool(re.match(pattern, ip))

print(is_valid_ipv4("192.168.1.1"))  # Output: True
print(is_valid_ipv4("999.999.999.999"))  # Output: False
```
Good luck!

← [back to index page](../index.md)