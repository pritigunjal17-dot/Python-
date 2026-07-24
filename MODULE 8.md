# Module 8: Lists in Python

## Learning Objectives

By the end of this module, you will be able to:

- Understand what lists are.
- Create and access lists.
- Perform CRUD (Create, Read, Update, Delete) operations.
- Use list indexing and slicing.
- Work with important list methods.
- Copy lists correctly.
- Understand shallow copy vs deep copy.
- Create nested lists.
- Use list comprehensions.
- Iterate through lists.
- Apply lists in real-world applications.

---

# What is a List?

A **list** is an ordered, mutable (changeable) collection that can store multiple values of different data types.

Lists are one of the most commonly used data structures in Python.

---

# Real-Life Analogy

Imagine a shopping basket.

```text
Shopping Basket

↓

Milk
Bread
Eggs
Butter
Rice
```

Instead of carrying each item separately, the basket stores everything together.

A Python list works the same way.

---

# Characteristics of Lists

- Ordered
- Mutable (Can be Modified)
- Allows Duplicate Values
- Stores Multiple Data Types
- Indexed
- Dynamic Size

---

# Creating a List

### Syntax

```python
list_name = [item1, item2, item3]
```

Example

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits)
```

Output

```text
['Apple', 'Banana', 'Mango']
```

---

# Lists with Different Data Types

```python
data = [10, 3.14, "Python", True]

print(data)
```

Output

```text
[10, 3.14, 'Python', True]
```

---

# Empty List

```python
numbers = []

print(numbers)
```

Output

```text
[]
```

---

# List Indexing

Lists use indexing just like strings.

```text
Index

0   1    2    3

↓

Apple Banana Mango Orange

↑

-4 -3 -2 -1
```

Example

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits[0])
print(fruits[-1])
```

Output

```text
Apple
Mango
```

---

# List Slicing

### Syntax

```python
list[start:stop:step]
```

Example

```python
numbers = [10,20,30,40,50]

print(numbers[1:4])
```

Output

```text
[20, 30, 40]
```

---

# CRUD Operations

CRUD stands for:

- Create
- Read
- Update
- Delete

---

# Create

```python
students = ["A", "B", "C"]
```

---

# Read

```python
print(students[1])
```

Output

```text
B
```

---

# Update

```python
students[1] = "Priti"

print(students)
```

Output

```text
['A', 'Priti', 'C']
```

---

# Delete

```python
del students[1]

print(students)
```

Output

```text
['A', 'C']
```

---

# Important List Methods

## append()

Adds an element to the end.

```python
numbers = [1,2]

numbers.append(3)

print(numbers)
```

Output

```text
[1, 2, 3]
```

---

## insert()

Inserts an element at a specific position.

```python
numbers = [1,3]

numbers.insert(1,2)

print(numbers)
```

Output

```text
[1, 2, 3]
```

---

## extend()

Adds multiple elements.

```python
a = [1,2]

b = [3,4]

a.extend(b)

print(a)
```

Output

```text
[1,2,3,4]
```

---

## remove()

Removes the first occurrence of a value.

```python
numbers = [10,20,30]

numbers.remove(20)

print(numbers)
```

Output

```text
[10,30]
```

---

## pop()

Removes an element by index.

```python
numbers = [10,20,30]

numbers.pop()

print(numbers)
```

Output

```text
[10,20]
```

---

## clear()

Removes all elements.

```python
numbers = [1,2,3]

numbers.clear()

print(numbers)
```

Output

```text
[]
```

---

## index()

Returns the index of an element.

```python
fruits = ["Apple","Banana","Mango"]

print(fruits.index("Banana"))
```

Output

```text
1
```

---

## count()

Counts occurrences.

```python
numbers = [1,2,2,3]

print(numbers.count(2))
```

Output

```text
2
```

---

## sort()

Sorts the list.

```python
numbers = [5,2,8,1]

numbers.sort()

print(numbers)
```

Output

```text
[1,2,5,8]
```

---

## reverse()

Reverses the list.

```python
numbers = [1,2,3]

numbers.reverse()

print(numbers)
```

Output

```text
[3,2,1]
```

---

# Copying Lists

## Assignment

```python
a = [1,2,3]

b = a
```

Both variables refer to the same list.

---

## copy()

Creates a shallow copy.

```python
a = [1,2,3]

b = a.copy()
```

Now modifying `b` does not affect `a`.

---

# Shallow Copy vs Deep Copy

### Shallow Copy

Copies only the outer list.

```python
import copy

a = [[1,2],[3,4]]

b = copy.copy(a)
```

---

### Deep Copy

Copies all nested objects.

```python
import copy

a = [[1,2],[3,4]]

b = copy.deepcopy(a)
```

---

# Nested Lists

Lists can contain other lists.

```python
matrix = [

    [1,2,3],

    [4,5,6],

    [7,8,9]

]

print(matrix)
```

Output

```text
[[1,2,3],[4,5,6],[7,8,9]]
```

Accessing an element

```python
print(matrix[1][2])
```

Output

```text
6
```

---

# Iterating Through Lists

Using `for`

```python
fruits = ["Apple","Banana","Mango"]

for fruit in fruits:

    print(fruit)
```

---

Using `while`

```python
i = 0

while i < len(fruits):

    print(fruits[i])

    i += 1
```

---

# List Comprehension

A concise way to create lists.

### Syntax

```python
[expression for item in iterable]
```

Example

```python
numbers = [x for x in range(5)]

print(numbers)
```

Output

```text
[0,1,2,3,4]
```

---

Squares

```python
squares = [x*x for x in range(1,6)]

print(squares)
```

Output

```text
[1,4,9,16,25]
```

---

Even Numbers

```python
evens = [x for x in range(10) if x % 2 == 0]

print(evens)
```

Output

```text
[0,2,4,6,8]
```

---

# Common Built-in Functions

```python
numbers = [5,2,8,1]

print(len(numbers))

print(max(numbers))

print(min(numbers))

print(sum(numbers))
```

Output

```text
4
8
1
16
```

---

# Common Beginner Mistakes

### Index Out of Range

Wrong

```python
numbers = [1,2,3]

print(numbers[5])
```

Produces

```text
IndexError
```

---

### Using remove() for an Index

Wrong

```python
numbers.remove(0)
```

`remove()` deletes by **value**, not by index.

Use

```python
numbers.pop(0)
```

---

### Assignment Instead of Copy

Wrong

```python
b = a
```

Use

```python
b = a.copy()
```

---

# Debugging Tips

- Check list indexes.
- Verify list length using `len()`.
- Use `print()` to inspect list contents.
- Use `.copy()` when creating duplicates.
- Read error messages carefully.

---

# Best Practices

- Use meaningful variable names.
- Prefer list comprehensions for simple transformations.
- Avoid modifying a list while iterating over it.
- Keep lists organized and readable.
- Use built-in functions whenever possible.

---

# Real-World Applications

## Shopping Cart

```python
cart = []

cart.append("Laptop")

cart.append("Mouse")

print(cart)
```

---

## Student Marks

```python
marks = [80,90,95]

average = sum(marks)/len(marks)

print(average)
```

---

## To-Do List

```python
tasks = []

tasks.append("Study Python")

tasks.append("Complete Assignment")

print(tasks)
```

---

# Memory Tricks

## CRUD

```text
Create

↓

Read

↓

Update

↓

Delete
```

---

## Important Methods

```text
append()

↓

insert()

↓

extend()

↓

remove()

↓

pop()

↓

sort()

↓

reverse()
```

---

## List Comprehension

```text
Expression

↓

for Loop

↓

Optional if Condition

↓

New List
```

---

# Quick Revision

- Lists store multiple values.
- Lists are ordered and mutable.
- Access elements using indexing.
- Extract data using slicing.
- CRUD operations modify lists.
- Use `append()`, `insert()`, `extend()`, `remove()`, `pop()`, `sort()`, and `reverse()`.
- Use `.copy()` to create independent copies.
- Nested lists store lists inside lists.
- List comprehensions provide a concise way to create lists.

---

# Module 8 Cheat Sheet

```python
# Create List
numbers = [1,2,3]

# Indexing
numbers[0]

# Slicing
numbers[1:3]

# Add Elements
append()
insert()
extend()

# Remove Elements
remove()
pop()
clear()

# Search
index()
count()

# Sort
sort()
reverse()

# Copy
copy()

# List Comprehension
[x for x in iterable]

# Useful Functions
len()
sum()
max()
min()
```
