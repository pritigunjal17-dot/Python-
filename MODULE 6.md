# Module 6: Functions in Python

## Learning Objectives

By the end of this module, you will be able to:

- Understand what functions are.
- Create and call functions.
- Pass arguments to functions.
- Return values from functions.
- Use default and keyword arguments.
- Work with variable-length arguments.
- Understand variable scope.
- Write lambda functions.
- Understand recursion.
- Write clean, reusable, and modular code.

---

# What is a Function?

A **function** is a reusable block of code that performs a specific task.

Instead of writing the same code multiple times, we create a function once and call it whenever needed.

---

# Real-Life Analogy

Imagine a calculator.

```text
Addition Button

↓

Input Numbers

↓

Calculator Performs Addition

↓

Returns Answer
```

The addition button behaves like a function.

---

# Advantages of Functions

- Code Reusability
- Easy Maintenance
- Better Readability
- Reduced Code Duplication
- Modular Programming
- Easier Debugging

---

# Types of Functions

Python provides two types of functions.

### Built-in Functions

Examples

```python
print()
input()
len()
type()
sum()
max()
min()
```

---

### User-Defined Functions

Functions created by the programmer.

---

# Creating a Function

### Syntax

```python
def function_name():
    statements
```

Example

```python
def greet():
    print("Welcome to Python")

greet()
```

Output

```text
Welcome to Python
```

---

# Calling a Function

A function executes only when it is called.

Example

```python
def hello():
    print("Hello")

hello()
```

Output

```text
Hello
```

---

# Function with Parameters

A parameter receives data when a function is called.

### Syntax

```python
def function(parameter):
    statements
```

Example

```python
def greet(name):
    print("Hello", name)

greet("Priti")
```

Output

```text
Hello Priti
```

---

# Function with Multiple Parameters

```python
def add(a, b):
    print(a + b)

add(10, 20)
```

Output

```text
30
```

---

# Return Statement

The `return` statement sends a value back to the caller.

Example

```python
def add(a, b):
    return a + b

result = add(10, 20)

print(result)
```

Output

```text
30
```

---

# Difference Between print() and return

### print()

Displays output.

```python
def add(a, b):
    print(a + b)
```

---

### return

Returns the value for further use.

```python
def add(a, b):
    return a + b
```

Use `return` when the result needs to be used later.

---

# Default Arguments

Default values are used if no argument is provided.

Example

```python
def greet(name="Guest"):
    print("Hello", name)

greet()
greet("Priti")
```

Output

```text
Hello Guest
Hello Priti
```

---

# Keyword Arguments

Arguments can be passed using parameter names.

Example

```python
def student(name, age):
    print(name, age)

student(age=20, name="Priti")
```

Output

```text
Priti 20
```

---

# Positional Arguments

Arguments are assigned based on position.

Example

```python
def student(name, age):
    print(name, age)

student("Priti", 20)
```

---

# Variable-Length Arguments

Sometimes the number of arguments is unknown.

Python provides:

- `*args`
- `**kwargs`

---

# *args

Stores multiple positional arguments.

Example

```python
def total(*numbers):
    print(sum(numbers))

total(10,20,30)
```

Output

```text
60
```

---

# **kwargs

Stores multiple keyword arguments.

Example

```python
def details(**student):
    print(student)

details(name="Priti", age=20)
```

Output

```text
{'name': 'Priti', 'age': 20}
```

---

# Variable Scope

Scope defines where a variable can be accessed.

Python has two main scopes.

- Local Scope
- Global Scope

---

# Local Variable

Declared inside a function.

Example

```python
def demo():
    x = 10
    print(x)

demo()
```

Outside the function,

```python
print(x)
```

Produces

```text
NameError
```

---

# Global Variable

Declared outside a function.

Example

```python
x = 100

def demo():
    print(x)

demo()
```

Output

```text
100
```

---

# Global Keyword

Used to modify a global variable.

Example

```python
count = 0

def increase():
    global count
    count += 1

increase()

print(count)
```

Output

```text
1
```

---

# Lambda Functions

A lambda function is an anonymous function written in one line.

### Syntax

```python
lambda arguments: expression
```

Example

```python
square = lambda x: x * x

print(square(5))
```

Output

```text
25
```

---

# Recursion

A recursive function calls itself.

Example

```python
def countdown(n):

    if n == 0:
        return

    print(n)

    countdown(n-1)

countdown(5)
```

Output

```text
5
4
3
2
1
```

---

# Recursive Factorial

```python
def factorial(n):

    if n == 1:
        return 1

    return n * factorial(n-1)

print(factorial(5))
```

Output

```text
120
```

---

# Memory Representation

```text
Program

↓

Function Call

↓

Function Executes

↓

Return Value

↓

Back to Program
```

---

# Function Call Stack

Example

```python
def A():
    B()

def B():
    print("Hello")

A()
```

Call Stack

```text
Main

↓

A()

↓

B()

↓

Return

↓

A()

↓

Main
```

---

# Common Beginner Mistakes

### Forgetting to Call the Function

Wrong

```python
def hello():
    print("Hello")
```

Nothing happens.

Correct

```python
hello()
```

---

### Forgetting return

Wrong

```python
def add(a,b):
    a+b
```

Correct

```python
return a+b
```

---

### Using Local Variables Outside

Wrong

```python
def demo():
    x=10

print(x)
```

Produces

```text
NameError
```

---

### Infinite Recursion

Wrong

```python
def fun():
    fun()
```

Produces

```text
RecursionError
```

Always provide a base case.

---

# Debugging Tips

- Check function names carefully.
- Verify the number of arguments.
- Ensure `return` is used when needed.
- Avoid infinite recursion.
- Use `print()` statements to trace function calls.

---

# Best Practices

- Keep functions small.
- Perform one task per function.
- Use meaningful function names.
- Use docstrings for documentation.
- Prefer `return` over `print` for reusable functions.
- Avoid modifying global variables unnecessarily.

---

# Real-World Applications

## Calculator

```python
def add(a,b):
    return a+b

print(add(5,3))
```

---

## Area of Circle

```python
PI = 3.14159

def area(radius):
    return PI * radius * radius

print(area(5))
```

---

## Login Validation

```python
def login(password):

    if password == "python123":
        return True

    return False

print(login("python123"))
```

---

## Temperature Converter

```python
def celsius_to_fahrenheit(c):
    return (c * 9/5) + 32

print(celsius_to_fahrenheit(25))
```

---

# Memory Tricks

## Function

```text
Input

↓

Function

↓

Output
```

---

## Parameters vs Arguments

```text
Parameter

↓

Placeholder

↓

Argument

↓

Actual Value
```

---

## Scope

```text
Global Variable

↓

Accessible Everywhere

Local Variable

↓

Accessible Inside Function Only
```

---

## Lambda

```text
One Line

↓

Small Function

↓

Quick Calculation
```

---

# Quick Revision

- Functions are reusable blocks of code.
- Use `def` to create a function.
- Call a function using its name.
- Parameters receive values.
- Arguments provide values.
- `return` sends values back.
- Default arguments have predefined values.
- Keyword arguments improve readability.
- `*args` accepts multiple positional arguments.
- `**kwargs` accepts multiple keyword arguments.
- Local variables exist only inside functions.
- Global variables exist throughout the program.
- Lambda functions are anonymous one-line functions.
- Recursion is a function calling itself.

---

# Module 6 Cheat Sheet

```python
# Function
def function():
    pass

# Function with Parameter
def add(a, b):
    return a + b

# Default Argument
def greet(name="Guest"):
    pass

# Keyword Argument
student(age=20, name="Priti")

# *args
def total(*numbers):
    pass

# **kwargs
def details(**info):
    pass

# Lambda
square = lambda x: x * x

# Global Variable
global count

# Recursion
def factorial(n):
    if n == 1:
        return 1
    return n * factorial(n - 1)
```
