# Module 2: Variables and Data Types

## Learning Objectives

By the end of this module, you will be able to:

- Understand what variables are.
- Follow Python variable naming rules.
- Work with different data types.
- Take input from users.
- Display output.
- Convert one data type into another.
- Understand dynamic typing.
- Learn about constants and best practices.

---

# What is a Variable?

A **variable** is a named memory location used to store data.

Think of a variable as a **container (box)** that stores information.

### Real-Life Analogy

Imagine labeled boxes.

```text
+---------+
| Age     | ---> 20
+---------+

+---------+
| Name    | ---> "Priti"
+---------+

+---------+
| CGPA    | ---> 8.75
+---------+
```

The label is the **variable name**, and the value inside the box is the **data**.

---

# Creating Variables

Python creates variables automatically when you assign a value.

### Syntax

```python
variable_name = value
```

### Example

```python
name = "Priti"
age = 20
cgpa = 8.75

print(name)
print(age)
print(cgpa)
```

Output

```text
Priti
20
8.75
```

---

# Rules for Naming Variables

### Valid Variable Names

```python
student_name = "Rahul"
age = 20
marks1 = 95
total_marks = 450
```

### Invalid Variable Names

```python
1age = 20          ❌ Starts with a number
my name = "Rahul"  ❌ Contains space
class = "CE"       ❌ Keyword
```

### Naming Rules

- Can contain letters (A-Z, a-z)
- Can contain numbers (0-9)
- Can contain underscore (_)
- Cannot start with a number
- Cannot contain spaces
- Cannot use Python keywords
- Variable names are case-sensitive

Example

```python
age = 20
Age = 30

print(age)
print(Age)
```

Output

```text
20
30
```

---

# Best Naming Practices

Use meaningful names.

Good

```python
student_name = "Priti"
total_marks = 450
salary = 50000
```

Bad

```python
a = "Priti"
x = 450
```

---

# Data Types

A **data type** defines the type of value stored in a variable.

Python provides several built-in data types.

| Data Type | Description | Example |
|------------|-------------|---------|
| int | Integer | 10 |
| float | Decimal Number | 3.14 |
| str | Text | "Python" |
| bool | True or False | True |

---

# Integer (int)

Stores whole numbers.

Example

```python
age = 20
marks = 95

print(age)
print(marks)
```

---

# Float

Stores decimal numbers.

Example

```python
price = 99.99
pi = 3.14159

print(price)
print(pi)
```

---

# String (str)

Stores text.

Strings are enclosed in single or double quotes.

Example

```python
name = "Priti"
college = 'XYZ College'

print(name)
print(college)
```

---

# Boolean (bool)

Stores only two values.

- True
- False

Example

```python
is_student = True
is_logged_in = False

print(is_student)
print(is_logged_in)
```

---

# Checking Data Types

Use the `type()` function.

Example

```python
age = 20
price = 99.99
name = "Python"
status = True

print(type(age))
print(type(price))
print(type(name))
print(type(status))
```

Output

```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

---

# Dynamic Typing

Python is a **dynamically typed language**.

You don't need to specify the data type.

Example

```python
x = 10
print(type(x))

x = "Python"
print(type(x))

x = 3.14
print(type(x))
```

Output

```text
<class 'int'>
<class 'str'>
<class 'float'>
```

---

# Multiple Variable Assignment

Assign multiple variables at once.

```python
a, b, c = 10, 20, 30

print(a)
print(b)
print(c)
```

Output

```text
10
20
30
```

---

# Assign Same Value to Multiple Variables

```python
x = y = z = 100

print(x)
print(y)
print(z)
```

Output

```text
100
100
100
```

---

# User Input

Use the `input()` function to accept input from the user.

### Syntax

```python
variable = input("Message")
```

Example

```python
name = input("Enter your name: ")

print("Hello", name)
```

Output

```text
Enter your name: Priti
Hello Priti
```

---

# Important Note About input()

The `input()` function always returns a **string**.

Example

```python
age = input("Enter age: ")

print(type(age))
```

Output

```text
<class 'str'>
```

---

# Type Conversion

Convert one data type into another.

### Integer Conversion

```python
age = int(input("Enter age: "))

print(age)
print(type(age))
```

---

### Float Conversion

```python
price = float(input("Enter price: "))
```

---

### String Conversion

```python
num = 100

text = str(num)

print(text)
print(type(text))
```

---

### Boolean Conversion

```python
print(bool(1))
print(bool(0))
```

Output

```text
True
False
```

---

# Common Type Conversion Functions

| Function | Purpose |
|----------|---------|
| int() | Convert to Integer |
| float() | Convert to Float |
| str() | Convert to String |
| bool() | Convert to Boolean |

---

# Constants

Python doesn't have true constants.

By convention, constants are written in **UPPERCASE**.

Example

```python
PI = 3.14159
MAX_USERS = 100
COLLEGE_NAME = "XYZ College"
```

These values should not be changed.

---

# Memory Representation

```text
Variable Name      Value

name ------------> "Priti"

age -------------> 20

cgpa ------------> 8.75

student ----------> True
```

---

# Common Beginner Mistakes

### Forgetting Quotes

Wrong

```python
name = Priti
```

Correct

```python
name = "Priti"
```

---

### Using Wrong Variable Names

Wrong

```python
1name = "Rahul"
```

Correct

```python
name1 = "Rahul"
```

---

### Forgetting Type Conversion

Wrong

```python
age = input("Age: ")

print(age + 5)
```

Correct

```python
age = int(input("Age: "))

print(age + 5)
```

---

# Debugging Tips

- Check spelling of variable names.
- Variable names are case-sensitive.
- Convert input to the correct type.
- Use `type()` to verify data types.
- Read error messages carefully.

---

# Best Practices

- Use meaningful variable names.
- Follow snake_case naming.
- Avoid single-letter variable names.
- Use constants for fixed values.
- Write readable code.

---

# Memory Tricks

### Variable

```text
Variable = Box

Name ----> Value
```

---

### Data Types

Remember:

```text
ISFB

I → Integer

S → String

F → Float

B → Boolean
```

---

### Type Conversion

```text
int()   → Integer

float() → Decimal

str()   → Text

bool()  → True/False
```

---

# Quick Revision

- Variables store data.
- Python is dynamically typed.
- Four basic data types:
  - int
  - float
  - str
  - bool
- Use `input()` to take user input.
- `input()` always returns a string.
- Use `int()`, `float()`, `str()`, and `bool()` for type conversion.
- Constants are written in uppercase by convention.
- Use meaningful variable names.

---

# Module 2 Cheat Sheet

```python
# Variables
name = "Priti"
age = 20

# Data Types
print(type(name))
print(type(age))

# User Input
name = input("Enter Name: ")

# Type Conversion
age = int(input("Enter Age: "))
price = float(input("Enter Price: "))

# Constants
PI = 3.14159

# Multiple Assignment
a, b, c = 1, 2, 3

# Same Value
x = y = z = 100
```
