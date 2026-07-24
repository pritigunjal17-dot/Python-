# Module 3: Operators in Python

## Learning Objectives

By the end of this module, you will be able to:

- Understand what operators are.
- Perform arithmetic operations.
- Compare values using relational operators.
- Use logical operators.
- Use assignment operators.
- Use membership operators.
- Use identity operators.
- Perform bitwise operations.
- Understand operator precedence.
- Evaluate expressions like a computer.

---

# What is an Operator?

An **operator** is a symbol that performs an operation on one or more operands (values or variables).

### Example

```python
a = 10
b = 5

print(a + b)
```

Output

```text
15
```

Here,

- `a` and `b` are **operands**.
- `+` is an **operator**.

---

# Types of Operators

Python provides the following types of operators:

| Operator Type | Purpose |
|---------------|---------|
| Arithmetic | Mathematical calculations |
| Relational (Comparison) | Compare two values |
| Logical | Combine conditions |
| Assignment | Assign values |
| Membership | Check membership in a sequence |
| Identity | Compare object identity |
| Bitwise | Perform binary operations |

---

# 1. Arithmetic Operators

Used to perform mathematical calculations.

| Operator | Meaning | Example |
|----------|---------|---------|
| + | Addition | 10 + 5 |
| - | Subtraction | 10 - 5 |
| * | Multiplication | 10 * 5 |
| / | Division | 10 / 5 |
| // | Floor Division | 10 // 3 |
| % | Modulus (Remainder) | 10 % 3 |
| ** | Exponent (Power) | 2 ** 3 |

### Example

```python
a = 10
b = 3

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

Output

```text
13
7
30
3.3333333333333335
3
1
1000
```

---

# Floor Division (`//`)

Returns only the integer part of the division.

Example

```python
print(10 // 3)
```

Output

```text
3
```

---

# Modulus Operator (`%`)

Returns the remainder.

Example

```python
print(10 % 3)
```

Output

```text
1
```

Uses:

- Check even/odd numbers
- Cyclic operations
- Password validation
- Games

Example

```python
num = 8

print(num % 2 == 0)
```

Output

```text
True
```

---

# Exponent Operator (`**`)

Raises a number to a power.

Example

```python
print(2 ** 5)
```

Output

```text
32
```

---

# 2. Relational (Comparison) Operators

Used to compare values.

The result is always **True** or **False**.

| Operator | Meaning |
|----------|---------|
| == | Equal to |
| != | Not Equal |
| > | Greater Than |
| < | Less Than |
| >= | Greater Than or Equal |
| <= | Less Than or Equal |

Example

```python
a = 10
b = 20

print(a == b)
print(a != b)
print(a > b)
print(a < b)
```

Output

```text
False
True
False
True
```

---

# 3. Logical Operators

Used to combine multiple conditions.

| Operator | Meaning |
|----------|---------|
| and | True if both conditions are True |
| or | True if at least one condition is True |
| not | Reverses the result |

### and

```python
age = 20

print(age > 18 and age < 30)
```

Output

```text
True
```

### or

```python
print(True or False)
```

Output

```text
True
```

### not

```python
print(not True)
```

Output

```text
False
```

---

# Truth Table

### AND

| A | B | Result |
|---|---|--------|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

### OR

| A | B | Result |
|---|---|--------|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

### NOT

| A | Result |
|---|--------|
| True | False |
| False | True |

---

# 4. Assignment Operators

Used to assign values.

| Operator | Example | Same As |
|----------|---------|---------|
| = | x = 5 | Assign value |
| += | x += 2 | x = x + 2 |
| -= | x -= 2 | x = x - 2 |
| *= | x *= 2 | x = x * 2 |
| /= | x /= 2 | x = x / 2 |
| %= | x %= 2 | x = x % 2 |
| //= | x //= 2 | x = x // 2 |
| **= | x **= 2 | x = x ** 2 |

Example

```python
x = 10

x += 5
print(x)

x *= 2
print(x)
```

Output

```text
15
30
```

---

# 5. Membership Operators

Used to check whether an element exists in a sequence.

| Operator | Meaning |
|----------|---------|
| in | Present |
| not in | Not Present |

Example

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

Example with List

```python
numbers = [10, 20, 30]

print(20 in numbers)
print(100 not in numbers)
```

Output

```text
True
True
```

---

# 6. Identity Operators

Used to compare whether two variables refer to the **same object in memory**.

| Operator | Meaning |
|----------|---------|
| is | Same object |
| is not | Different object |

Example

```python
a = [1, 2]
b = a

print(a is b)
```

Output

```text
True
```

Example

```python
a = [1, 2]
b = [1, 2]

print(a == b)
print(a is b)
```

Output

```text
True
False
```

**Important Difference**

- `==` compares values.
- `is` compares memory locations (object identity).

---

# 7. Bitwise Operators

Bitwise operators work on the binary representation of integers.

| Operator | Meaning |
|----------|---------|
| & | AND |
| \| | OR |
| ^ | XOR |
| ~ | NOT |
| << | Left Shift |
| >> | Right Shift |

Example

```python
a = 5
b = 3

print(a & b)
print(a | b)
```

Output

```text
1
7
```

### Binary Representation

```text
5 = 101

3 = 011

AND

101

011

001 = 1
```

Bitwise operators are commonly used in:

- Embedded Systems
- IoT
- Networking
- Operating Systems
- Device Drivers

---

# Operator Precedence

Python follows a specific order while evaluating expressions.

Highest to Lowest

```text
()

**

+x, -x

*, /, //, %

+, -

<, <=, >, >=

==, !=

not

and

or
```

Example

```python
print(5 + 2 * 3)
```

Output

```text
11
```

Because multiplication happens before addition.

Using parentheses

```python
print((5 + 2) * 3)
```

Output

```text
21
```

---

# Expression Evaluation

Example

```python
result = 10 + 5 * 2 - 3
```

Step 1

```text
5 * 2 = 10
```

Step 2

```text
10 + 10 = 20
```

Step 3

```text
20 - 3 = 17
```

Final Output

```text
17
```

---

# Common Beginner Mistakes

### Confusing `=` with `==`

Wrong

```python
if x = 10:
```

Correct

```python
if x == 10:
```

---

### Confusing `is` with `==`

Wrong

```python
a = [1,2]
b = [1,2]

print(a is b)
```

Use `==` when comparing values.

---

### Division Confusion

```python
10 / 3
```

returns

```text
3.3333
```

whereas

```python
10 // 3
```

returns

```text
3
```

---

# Debugging Tips

- Check operator precedence.
- Use parentheses for clarity.
- Verify the data types of operands.
- Use `==` for value comparison.
- Use `is` only for object identity.

---

# Best Practices

- Write readable expressions.
- Use parentheses when expressions become complex.
- Prefer `==` for comparing values.
- Avoid unnecessary nested operations.

---

# Memory Tricks

### Arithmetic Operators

```text
+  Add

-  Subtract

*  Multiply

/  Divide

// Floor Divide

%  Remainder

** Power
```

---

### Logical Operators

```text
AND

Both True

↓

True
```

```text
OR

Any One True

↓

True
```

```text
NOT

Reverse the Answer
```

---

### Comparison

```text
== → Value Comparison

is → Memory Comparison
```

---

# Quick Revision

- Operators perform operations on values.
- Arithmetic operators perform mathematical calculations.
- Comparison operators return True or False.
- Logical operators combine conditions.
- Assignment operators update variable values.
- Membership operators check whether an element exists.
- Identity operators compare object identity.
- Bitwise operators work on binary numbers.
- Python follows operator precedence while evaluating expressions.
- Use parentheses to improve readability.

---

# Module 3 Cheat Sheet

```python
# Arithmetic
+
-
*
/
/
//
%
**

# Comparison
==
!=
>
<
>=
<=

# Logical
and
or
not

# Assignment
=
+=
-=
*=
/=
%=

//=
**=

# Membership
in
not in

# Identity
is
is not

# Bitwise
&
|
^
~
<<
>>

# Type Check
type(variable)
```
