# Module 7: Strings in Python

## Learning Objectives

By the end of this module, you will be able to:

- Understand what strings are.
- Create and use strings.
- Access characters using indexing.
- Extract parts of strings using slicing.
- Perform string operations.
- Use important string methods.
- Format strings using different techniques.
- Use f-strings.
- Understand escape sequences.
- Learn basic regular expressions (Regex).
- Apply string manipulation in real-world applications.

---

# What is a String?

A **string** is a sequence of characters enclosed within **single quotes (' ')**, **double quotes (" ")**, or **triple quotes (''' ''' or """ """)**.

Strings are used to store text.

### Example

```python
name = "Priti"
college = 'ABC College'
message = """Welcome to Python"""
```

---

# Real-Life Analogy

Imagine a word written on paper.

```text
P  y  t  h  o  n
```

Each letter has its own position (index).

---

# Creating Strings

```python
name = "Python"
city = 'Nashik'

paragraph = """
Python is easy to learn.
It is beginner-friendly.
"""
```

---

# String Characteristics

- Ordered collection
- Immutable (cannot be changed after creation)
- Supports indexing and slicing
- Allows duplicate characters
- Iterable

---

# String Indexing

Each character has an index.

```text
String = Python

Positive Index

 P  y  t  h  o  n
 0  1  2  3  4  5

Negative Index

-6 -5 -4 -3 -2 -1
```

Example

```python
language = "Python"

print(language[0])
print(language[3])
print(language[-1])
```

Output

```text
P
h
n
```

---

# String Slicing

Slicing extracts a portion of a string.

### Syntax

```python
string[start:stop:step]
```

---

## Examples

```python
text = "Python"

print(text[0:2])
```

Output

```text
Py
```

---

```python
print(text[:4])
```

Output

```text
Pyth
```

---

```python
print(text[2:])
```

Output

```text
thon
```

---

```python
print(text[::-1])
```

Output

```text
nohtyP
```

---

# String Concatenation

Joining two strings.

```python
first = "Hello"
second = "World"

print(first + " " + second)
```

Output

```text
Hello World
```

---

# String Repetition

```python
print("Python " * 3)
```

Output

```text
Python Python Python
```

---

# Membership Operators

```python
name = "Python"

print("P" in name)
print("Z" in name)
```

Output

```text
True
False
```

---

# Length of a String

```python
name = "Python"

print(len(name))
```

Output

```text
6
```

---

# Important String Methods

## upper()

Converts to uppercase.

```python
text = "python"

print(text.upper())
```

Output

```text
PYTHON
```

---

## lower()

Converts to lowercase.

```python
text = "PYTHON"

print(text.lower())
```

Output

```text
python
```

---

## title()

Capitalizes the first letter of each word.

```python
text = "python programming"

print(text.title())
```

Output

```text
Python Programming
```

---

## capitalize()

Capitalizes only the first letter.

```python
print("python".capitalize())
```

Output

```text
Python
```

---

## strip()

Removes leading and trailing spaces.

```python
text = "  Python  "

print(text.strip())
```

Output

```text
Python
```

---

## lstrip()

Removes left spaces.

```python
print("  Python".lstrip())
```

---

## rstrip()

Removes right spaces.

```python
print("Python   ".rstrip())
```

---

## replace()

Replaces text.

```python
text = "I like Java"

print(text.replace("Java", "Python"))
```

Output

```text
I like Python
```

---

## find()

Returns the index of the first occurrence.

```python
text = "Python"

print(text.find("t"))
```

Output

```text
2
```

Returns `-1` if not found.

---

## index()

Works like `find()`, but raises an error if not found.

```python
text = "Python"

print(text.index("t"))
```

---

## count()

Counts occurrences.

```python
text = "banana"

print(text.count("a"))
```

Output

```text
3
```

---

## startswith()

```python
text = "Python"

print(text.startswith("Py"))
```

Output

```text
True
```

---

## endswith()

```python
text = "Python"

print(text.endswith("on"))
```

Output

```text
True
```

---

## split()

Splits a string into a list.

```python
text = "Python Java C"

print(text.split())
```

Output

```text
['Python', 'Java', 'C']
```

---

## join()

Joins list elements into a string.

```python
languages = ["Python", "Java", "C"]

print(", ".join(languages))
```

Output

```text
Python, Java, C
```

---

# String Formatting

## Using +

```python
name = "Priti"

print("Hello " + name)
```

---

## Using format()

```python
name = "Priti"

print("Hello {}".format(name))
```

---

## Using f-Strings (Recommended)

```python
name = "Priti"
age = 20

print(f"My name is {name} and I am {age} years old.")
```

Output

```text
My name is Priti and I am 20 years old.
```

---

# Escape Characters

| Escape | Meaning |
|---------|---------|
| \n | New Line |
| \t | Tab |
| \\ | Backslash |
| \' | Single Quote |
| \" | Double Quote |

Example

```python
print("Hello\nWorld")
```

Output

```text
Hello
World
```

---

# String Immutability

Strings cannot be modified directly.

Wrong

```python
name = "Python"

name[0] = "J"
```

Produces

```text
TypeError
```

Correct

```python
name = "Python"

name = "J" + name[1:]

print(name)
```

Output

```text
Jython
```

---

# Iterating Through a String

```python
name = "Python"

for ch in name:
    print(ch)
```

Output

```text
P
y
t
h
o
n
```

---

# Regular Expressions (Regex)

The `re` module is used for pattern matching.

```python
import re

text = "Python 2026"

result = re.findall(r"\d+", text)

print(result)
```

Output

```text
['2026']
```

### Common Regex Patterns

| Pattern | Meaning |
|----------|---------|
| `\d` | Digit |
| `\D` | Non-digit |
| `\w` | Letter, Digit, Underscore |
| `\W` | Special Character |
| `\s` | Whitespace |
| `.` | Any Character |
| `^` | Start of String |
| `$` | End of String |

---

# Common Beginner Mistakes

### Forgetting Quotes

Wrong

```python
name = Python
```

Correct

```python
name = "Python"
```

---

### Index Out of Range

```python
name = "Python"

print(name[10])
```

Produces

```text
IndexError
```

---

### Modifying a String

Wrong

```python
name[0] = "J"
```

Strings are immutable.

---

### Confusing find() and index()

- `find()` returns `-1` if not found.
- `index()` raises a `ValueError`.

---

# Debugging Tips

- Check string indexes.
- Use `len()` before accessing indexes.
- Verify case sensitivity.
- Use `strip()` to remove unwanted spaces.
- Use `print(repr(string))` to view hidden characters.

---

# Best Practices

- Use f-strings for formatting.
- Use meaningful variable names.
- Avoid unnecessary string concatenation inside loops.
- Use built-in string methods instead of manual processing.
- Validate user input before processing.

---

# Real-World Applications

## Email Validation

```python
email = "user@example.com"

if "@" in email and "." in email:
    print("Valid Email")
```

---

## Password Checker

```python
password = "Python123"

if len(password) >= 8:
    print("Strong Password")
```

---

## Reverse a String

```python
text = "Python"

print(text[::-1])
```

Output

```text
nohtyP
```

---

## Count Words

```python
sentence = "Python is easy to learn"

words = sentence.split()

print(len(words))
```

Output

```text
5
```

---

# Memory Tricks

## Indexing

```text
Positive

0 1 2 3 ...

Negative

... -3 -2 -1
```

---

## Slicing

```text
[start : stop : step]
```

Remember:

- Start is included.
- Stop is excluded.

---

## Formatting

```text
+

↓

format()

↓

f-string (Best)
```

---

## String Methods

```text
Case Conversion

↓

upper()

lower()

title()

capitalize()
```

---

# Quick Revision

- Strings store text.
- Strings are immutable.
- Use indexing to access characters.
- Use slicing to extract substrings.
- `+` concatenates strings.
- `*` repeats strings.
- `len()` returns string length.
- Use `upper()`, `lower()`, `replace()`, `find()`, `split()`, and `join()` for common operations.
- Use f-strings for formatting.
- Escape characters create special formatting.
- Regex helps in pattern matching and validation.

---

# Module 7 Cheat Sheet

```python
# Length
len(string)

# Indexing
string[0]
string[-1]

# Slicing
string[start:stop:step]

# Concatenation
+
*

# Case Conversion
upper()
lower()
title()
capitalize()

# Search
find()
index()
count()

# Replace
replace()

# Split & Join
split()
join()

# Strip
strip()
lstrip()
rstrip()

# Formatting
format()
f"..."

# Membership
in
not in

# Regex
import re
```
