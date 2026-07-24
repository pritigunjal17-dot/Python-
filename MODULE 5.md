# Module 5: Loops in Python

## Learning Objectives

By the end of this module, you will be able to:

- Understand what loops are and why they are used.
- Use `while` loops.
- Use `for` loops.
- Work with the `range()` function.
- Control loop execution using `break`, `continue`, and `pass`.
- Write nested loops.
- Print different patterns.
- Avoid infinite loops.
- Apply loops in real-world programming.

---

# What is a Loop?

A **loop** is a control structure that executes a block of code repeatedly until a condition becomes false or until all items in a sequence have been processed.

Without loops, repetitive tasks would require writing the same code multiple times.

---

# Real-Life Analogy

Imagine a teacher checking attendance.

Instead of asking each student's name manually by writing the same instruction repeatedly, the teacher repeats the same action for every student.

```text
Student 1 ✓

Student 2 ✓

Student 3 ✓

...

Student N ✓
```

This repetition is exactly what loops do.

---

# Types of Loops in Python

Python provides two main loops.

| Loop | Used When |
|------|-----------|
| while | Number of iterations is unknown |
| for | Number of iterations is known |

---

# The while Loop

A `while` loop executes as long as the given condition is `True`.

### Syntax

```python
while condition:
    statements
```

---

## Example

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

Output

```text
1
2
3
4
5
```

---

# Flow of while Loop

```text
Initialize Variable

↓

Check Condition

↓

True?

↓

Execute Loop

↓

Update Variable

↓

Back to Condition

↓

False

↓

Exit Loop
```

---

# Infinite Loop

If the loop condition never becomes `False`, the loop runs forever.

Example

```python
while True:
    print("Hello")
```

Always make sure the loop condition changes.

---

# The for Loop

The `for` loop is used to iterate over a sequence.

Examples of sequences:

- List
- Tuple
- String
- Dictionary
- Set
- Range

### Syntax

```python
for variable in sequence:
    statements
```

---

## Example

```python
fruits = ["Apple", "Banana", "Mango"]

for fruit in fruits:
    print(fruit)
```

Output

```text
Apple
Banana
Mango
```

---

# The range() Function

`range()` generates a sequence of numbers.

### Syntax

```python
range(stop)

range(start, stop)

range(start, stop, step)
```

---

## Example 1

```python
for i in range(5):
    print(i)
```

Output

```text
0
1
2
3
4
```

---

## Example 2

```python
for i in range(1, 6):
    print(i)
```

Output

```text
1
2
3
4
5
```

---

## Example 3

```python
for i in range(2, 11, 2):
    print(i)
```

Output

```text
2
4
6
8
10
```

---

# Loop Control Statements

Python provides three statements to control loops.

- `break`
- `continue`
- `pass`

---

# break Statement

`break` immediately terminates the loop.

Example

```python
for i in range(1, 10):

    if i == 5:
        break

    print(i)
```

Output

```text
1
2
3
4
```

---

# continue Statement

`continue` skips the current iteration and moves to the next one.

Example

```python
for i in range(1, 6):

    if i == 3:
        continue

    print(i)
```

Output

```text
1
2
4
5
```

---

# pass Statement

`pass` does nothing.

It is used as a placeholder.

Example

```python
for i in range(5):

    if i == 2:
        pass

    print(i)
```

Output

```text
0
1
2
3
4
```

---

# Nested Loops

A loop inside another loop is called a nested loop.

### Syntax

```python
for i in range():

    for j in range():

        statements
```

---

## Example

```python
for i in range(3):

    for j in range(2):

        print(i, j)
```

Output

```text
0 0
0 1
1 0
1 1
2 0
2 1
```

---

# Pattern Printing

## Square Pattern

```python
for i in range(5):

    print("*" * 5)
```

Output

```text
*****
*****
*****
*****
*****
```

---

## Right Triangle

```python
for i in range(1, 6):

    print("*" * i)
```

Output

```text
*
**
***
****
*****
```

---

## Reverse Triangle

```python
for i in range(5, 0, -1):

    print("*" * i)
```

Output

```text
*****
****
***
**
*
```

---

# Looping Through a String

```python
name = "Python"

for letter in name:
    print(letter)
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

# Looping Through a List

```python
numbers = [10, 20, 30]

for num in numbers:
    print(num)
```

Output

```text
10
20
30
```

---

# Looping Through a Dictionary

```python
student = {
    "Name": "Priti",
    "Age": 20
}

for key in student:
    print(key, student[key])
```

Output

```text
Name Priti
Age 20
```

---

# Common Beginner Mistakes

### Forgetting to Update the Variable

Wrong

```python
count = 1

while count <= 5:
    print(count)
```

Infinite loop.

Correct

```python
count += 1
```

---

### Wrong Range

```python
range(1,5)
```

Produces

```text
1 2 3 4
```

Remember:

The stop value is **not included**.

---

### Confusing break and continue

`break`

```text
Stops the loop completely.
```

`continue`

```text
Skips only the current iteration.
```

---

# Debugging Tips

- Check loop conditions carefully.
- Update loop variables.
- Avoid infinite loops.
- Print variable values while debugging.
- Verify the range values.

---

# Best Practices

- Use `for` loops when the number of iterations is known.
- Use `while` loops when the stopping condition is unknown.
- Avoid deeply nested loops when possible.
- Write meaningful loop variable names.
- Keep loop bodies simple and readable.

---

# Real-World Applications

## Password Validation

```python
password = ""

while password != "python123":

    password = input("Enter Password: ")

print("Access Granted")
```

---

## Countdown Timer

```python
for i in range(10, 0, -1):
    print(i)

print("Time's Up!")
```

---

## Sum of Numbers

```python
total = 0

for i in range(1, 6):
    total += i

print(total)
```

Output

```text
15
```

---

## Multiplication Table

```python
num = 5

for i in range(1, 11):
    print(num, "x", i, "=", num * i)
```

---

# Memory Tricks

## while Loop

```text
Initialize

↓

Condition

↓

Execute

↓

Update

↓

Repeat
```

---

## for Loop

```text
Sequence

↓

One Item

↓

Execute

↓

Next Item

↓

Finish
```

---

## break vs continue

```text
break

↓

Exit Loop
```

```text
continue

↓

Skip Current Iteration
```

---

# Quick Revision

- Loops execute code repeatedly.
- Python provides `while` and `for` loops.
- `while` depends on a condition.
- `for` iterates over a sequence.
- `range()` generates a sequence of numbers.
- `break` exits the loop.
- `continue` skips the current iteration.
- `pass` acts as a placeholder.
- Nested loops are loops inside loops.
- Avoid infinite loops by updating conditions.

---

# Module 5 Cheat Sheet

```python
# while loop
while condition:
    pass

# for loop
for item in sequence:
    pass

# range()
range(stop)
range(start, stop)
range(start, stop, step)

# break
break

# continue
continue

# pass
pass

# Nested Loop
for i in range():
    for j in range():
        pass
```
