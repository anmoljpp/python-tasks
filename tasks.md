# Python Practice Tasks

10 tasks covering core Python concepts. No solutions here — figure it out, that's the whole point. Hints are there if you're genuinely stuck, not as a shortcut.

---

## Task 1 — Data Types Detective

You have these values:
```
a = "42"
b = 42
c = 42.0
d = True
e = None
```

Write a program that prints the **type** of each variable and then checks: which of these are equal to each other using `==`? Which are *identical* using `is`? Print your findings in a readable format.

> **Hint:** Look into `type()` and the difference between equality (`==`) and identity (`is`). `True == 1` might surprise you.

---

## Task 2 — String Slicing Puzzle

Given this string:
```python
text = "Python is really fun to learn"
```

Without hardcoding any index manually (no magic numbers like `[7:13]`), do all of the following:
- Print the string **reversed**
- Print every **alternate character**
- Extract the word `"really"` using slicing
- Print the last 10 characters

> **Hint:** Slicing syntax is `[start:stop:step]`. To find where a word starts, `str.index()` or `str.find()` can help.

---

## Task 3 — List Operations

Start with this list:
```python
scores = [45, 82, 91, 38, 76, 55, 91, 60, 82, 100]
```

- Remove all **duplicate scores** while keeping the original order (don't just convert to a set)
- Find the **second highest** score without using `sort()` or `sorted()`
- Insert the value `70` at the **third position**
- Print a **reversed** version of the final list without modifying the original

> **Hint:** For removing duplicates while preserving order, think about looping and checking membership. For second highest, think about `max()` and removing an element temporarily.

---

## Task 4 — Tuple Unpacking

```python
students = [
    ("Aryan", 21, "Computer Science"),
    ("Meera", 22, "Mathematics"),
    ("Rohan", 20, "Physics"),
    ("Sneha", 23, "Computer Science"),
]
```

- Unpack and print each student's details in this format: `Aryan (21) - Computer Science`
- Count how many students are from `"Computer Science"`
- Find the **oldest** student using tuple operations
- Create a **new tuple** that contains only the names

> **Hint:** You can unpack tuples directly in a for loop: `for name, age, dept in students`. Tuples are immutable but you can build new ones.

---

## Task 5 — Set Operations

You're given two lists of students who attended workshops:

```python
workshop_a = ["Aryan", "Meera", "Rohan", "Fatima", "Karan"]
workshop_b = ["Meera", "Karan", "Priya", "Sneha", "Aryan"]
```

Convert them to sets and find:
- Students who attended **both** workshops
- Students who attended **only workshop A**
- Students who attended **at least one** workshop
- Students who attended **exactly one** workshop (not both)

Print a summary of each result.

> **Hint:** Sets have built-in methods like `.intersection()`, `.difference()`, `.union()`, and `.symmetric_difference()` — or you can use operators `&`, `-`, `|`, `^`.

---

## Task 6 — Dictionary Deep Dive

```python
inventory = {
    "apples": 50,
    "bananas": 30,
    "mangoes": 0,
    "oranges": 120,
    "grapes": 0,
    "watermelon": 8
}
```

- Print only items that are **in stock** (quantity > 0)
- Add a new item `"pineapple": 15` to the dictionary
- Update `"bananas"` to `45`
- Remove all items with quantity `0` from the dictionary (modify it directly)
- Print the item with the **highest quantity**

> **Hint:** You can't modify a dictionary while iterating over it — make a copy or collect keys first. `max()` with a `key` argument works nicely on dicts.

---

## Task 7 — For Loop Patterns

Write a program using **only for loops** (no list comprehensions, no built-in functions like `sum()` or `max()`) to:

- Calculate the **sum** of all even numbers from 1 to 100
- Build a **multiplication table** for 7 (from 7×1 to 7×12)
- Given `words = ["sky", "blue", "deep", "ocean", "wide"]`, print only words longer than 3 characters
- Count how many times the letter `"a"` appears across all words in that list

> **Hint:** Use `range()` with a step for even numbers. For counting letters, you'll need a nested loop — one for words, one for characters.

---

## Task 8 — While Loop Logic

Build a number guessing game (without `random` if you want a challenge — just hardcode the secret number as `secret = 47`):

- The user keeps guessing until they get it right
- After each wrong guess, print "Too high" or "Too low"
- Count the number of attempts
- If the user types `"quit"`, exit the loop and print how many guesses they made
- After a correct guess, print a message with the attempt count

> **Hint:** `input()` always returns a string — convert it with `int()` but wrap it in a `try/except` in case the user types something that isn't a number. Use `break` to exit the loop when needed.

---

## Task 9 — Formatted Strings

Given this data:

```python
products = [
    {"name": "Mechanical Keyboard", "price": 3499.00, "stock": 12},
    {"name": "USB Hub", "price": 899.50, "stock": 0},
    {"name": "Monitor Stand", "price": 1250.75, "stock": 5},
    {"name": "Webcam", "price": 2199.00, "stock": 3},
]
```

Print a **formatted table** that looks like this (widths aligned, prices to 2 decimal places, out-of-stock items flagged):

```
Product              Price (₹)    Stock    Status
--------------------------------------------------
Mechanical Keyboard  3499.00      12       Available
USB Hub              899.50       0        Out of Stock
Monitor Stand        1250.75      5        Available
Webcam               2199.00      3        Available
```

> **Hint:** f-strings support alignment and precision — look into `f"{value:<20}"` for left-align with width, and `f"{price:.2f}"` for decimal formatting. Print the header and divider line separately.

---

## Task 10 — Putting It All Together

You have a raw dataset as a list of strings (imagine it came from a CSV):

```python
raw_data = [
    "Alice,28,Engineer,75000",
    "Bob,34,Designer,62000",
    "Charlie,28,Engineer,80000",
    "Diana,31,Manager,95000",
    "Eve,34,Designer,58000",
    "Frank,28,Engineer,72000",
]
```

Using **all the concepts** from the previous tasks:
- Parse each string into a dictionary with keys: `name`, `age`, `role`, `salary`
- Store all parsed records in a list
- Use a **set** to find all unique roles
- Use a **dictionary** to group employees by role (role → list of names)
- Find the **average salary** per role
- Print a summary using **formatted strings**

> **Hint:** `str.split(",")` breaks a string by delimiter. Build the result dictionary step by step — first parse, then group, then calculate. Don't try to do it all in one loop.

---

*Work through these in order — each task builds on something from the previous ones. If you're breezing through, skip the hints.*
