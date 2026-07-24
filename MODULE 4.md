# Module 4: Conditional Statements in Python

## Learning Objectives

By the end of this module, you will be able to:

- Understand decision making in Python.
- Use `if`, `else`, and `elif` statements.
- Write nested `if` statements.
- Use the `match-case` statement (Python 3.10+).
- Use the ternary operator.
- Understand indentation in conditional statements.
- Apply conditional logic in real-world programs.

---

# What are Conditional Statements?

Conditional statements allow a program to **make decisions** based on certain conditions.

A condition is an expression that evaluates to either:

- `True`
- `False`

Depending on the result, Python executes different blocks of code.

---

# Real-Life Analogy

Imagine you are at an ATM.

```text
Is PIN Correct?

        │
   ┌────┴────┐
  Yes       No
   │         │
Withdraw   Show Error
Money
```

The computer makes decisions exactly like this.

---

# Flow of a Conditional Statement

```text
Condition

     │

True? ───► Yes ───► Execute Code

     │

     ▼

    No

     │

Execute Alternative Code
```

---

# The if Statement

The `if` statement executes a block of code only if the condition is `True`.

### Syntax

```python
if condition:
    statement
```

### Example

```python
age = 20

if age >= 18:
    print("Eligible to Vote")
```

Output

```text
Eligible to Vote
```

---

# if Statement with False Condition

```python
age = 15

if age >= 18:
    print("Eligible")
```

Output

```text
No Output
```

Because the condition is `False`.

---

# The if-else Statement

The `else` block executes when the condition is `False`.

### Syntax

```python
if condition:
    statements
else:
    statements
```

### Example

```python
age = 16

if age >= 18:
    print("Eligible")
else:
    print("Not Eligible")
```

Output

```text
Not Eligible
```

---

# The if-elif-else Statement

Use `elif` when there are multiple conditions.

### Syntax

```python
if condition1:
    statements

elif condition2:
    statements

else:
    statements
```

### Example

```python
marks = 85

if marks >= 90:
    print("Grade A")

elif marks >= 75:
    print("Grade B")

elif marks >= 50:
    print("Grade C")

else:
    print("Fail")
```

Output

```text
Grade B
```

---

# Flow of if-elif-else

```text
Condition 1

True?

│

├── Yes → Execute Block

│

No

↓

Condition 2

↓

Condition 3

↓

Else
```

---

# Nested if Statement

An `if` statement inside another `if` statement.

### Syntax

```python
if condition1:

    if condition2:

        statements
```

### Example

```python
age = 22
citizen = True

if age >= 18:
    if citizen:
        print("Eligible to Vote")
```

Output

```text
Eligible to Vote
```

---

# Why Use Nested if?

Use nested `if` when one condition depends on another.

Example:

- Login Successful
- Then Check User Role

---

# match-case Statement

Introduced in **Python 3.10**.

Works similarly to the **switch statement** in C, C++, and Java.

### Syntax

```python
match variable:

    case value1:
        statements

    case value2:
        statements

    case _:
        default block
```

### Example

```python
day = 2

match day:

    case 1:
        print("Monday")

    case 2:
        print("Tuesday")

    case 3:
        print("Wednesday")

    case _:
        print("Invalid Day")
```

Output

```text
Tuesday
```

---

# Ternary Operator

A shorter way to write simple `if-else` statements.

### Syntax

```python
value_if_true if condition else value_if_false
```

### Example

```python
age = 20

status = "Adult" if age >= 18 else "Minor"

print(status)
```

Output

```text
Adult
```

---

# Multiple Conditions Using Logical Operators

### Using and

```python
age = 20

if age >= 18 and age <= 30:
    print("Eligible")
```

---

### Using or

```python
marks = 95

if marks >= 90 or marks == 100:
    print("Excellent")
```

---

### Using not

```python
logged_in = False

if not logged_in:
    print("Please Login")
```

---

# Indentation

Python uses indentation to define blocks of code.

Correct

```python
if True:
    print("Hello")
```

Wrong

```python
if True:
print("Hello")
```

Output

```text
IndentationError
```

---

# Boolean Conditions

Python treats some values as `False`.

```python
False
0
0.0
''
[]
{}
None
```

Everything else is considered `True`.

Example

```python
name = ""

if name:
    print("Name Available")
else:
    print("Empty String")
```

Output

```text
Empty String
```

---

# Common Beginner Mistakes

### Forgetting the Colon

Wrong

```python
if age > 18
```

Correct

```python
if age > 18:
```

---

### Wrong Indentation

Wrong

```python
if True:
print("Hello")
```

Correct

```python
if True:
    print("Hello")
```

---

### Using = Instead of ==

Wrong

```python
if age = 20:
```

Correct

```python
if age == 20:
```

---

### Incorrect Condition Order

Wrong

```python
marks = 95

if marks >= 50:
    print("Pass")

elif marks >= 90:
    print("Excellent")
```

The second condition never executes.

Correct

```python
if marks >= 90:
    print("Excellent")

elif marks >= 50:
    print("Pass")
```

---

# Debugging Tips

- Check indentation.
- Verify all conditions.
- Use `==` for comparison.
- Add `print()` statements to check variable values.
- Read error messages carefully.

---

# Best Practices

- Keep conditions simple.
- Avoid deeply nested `if` statements.
- Use `elif` instead of multiple `if` statements when appropriate.
- Use meaningful variable names.
- Use the ternary operator only for simple conditions.

---

# Real-World Applications

## ATM Machine

```python
balance = 5000
withdraw = 3000

if withdraw <= balance:
    print("Transaction Successful")
else:
    print("Insufficient Balance")
```

---

## Login System

```python
password = "python123"

user = input("Enter Password: ")

if user == password:
    print("Login Successful")
else:
    print("Invalid Password")
```

---

## Voting Eligibility

```python
age = 18

if age >= 18:
    print("Eligible to Vote")
else:
    print("Not Eligible")
```

---

## Grade Calculator

```python
marks = 88

if marks >= 90:
    print("A")

elif marks >= 75:
    print("B")

elif marks >= 50:
    print("C")

else:
    print("Fail")
```

---

# Memory Tricks

### Decision Making

```text
Condition

↓

True ?

↓

Yes → Execute

↓

No → Skip
```

---

### if-elif-else

```text
Check 1

↓

Check 2

↓

Check 3

↓

Else
```

---

### Ternary Operator

```text
Value1 if Condition else Value2
```

Read as:

"If the condition is True, use Value1; otherwise, use Value2."

---

# Quick Revision

- Conditional statements help a program make decisions.
- `if` executes when the condition is `True`.
- `else` executes when the condition is `False`.
- `elif` checks multiple conditions.
- Nested `if` allows one condition inside another.
- `match-case` is used for multiple fixed values.
- Ternary operator is a one-line `if-else`.
- Python uses indentation to define code blocks.
- Conditions always evaluate to `True` or `False`.

---

# Module 4 Cheat Sheet

```python
# if
if condition:
    pass

# if-else
if condition:
    pass
else:
    pass

# if-elif-else
if condition:
    pass
elif condition:
    pass
else:
    pass

# Nested if
if condition:
    if condition:
        pass

# match-case
match value:
    case 1:
        pass
    case _:
        pass

# Ternary Operator
result = "Yes" if condition else "No"
```
