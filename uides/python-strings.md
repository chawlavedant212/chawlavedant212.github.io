---
layout: default
title: Python String Manipulation Cheat Sheet
---

# Python String Manipulation Cheat Sheet

Strings are one of the first data types you use in Python—whether you're cleaning user input, formatting output, or solving coding problems like palindrome checks. Because Python strings are **immutable** (they can't be changed in place), knowing a few core methods saves a lot of debugging time.

## 1. Indexing and Slicing

Every character in a string has an index starting at `0` from the left, or `-1` from the right.

```python
word = "Python"

print(word[0])    # P (first character)
print(word[-1])   # n (last character)
print(word[0:3])  # Pyt (start inclusive, end exclusive)
print(word[::-1]) # nohtyP (reverse a string)
```

> **Tip:** The slicing syntax is `string[start:stop:step]`. Leaving `start` and `stop` blank with a `step` of `-1` is the shortest way to reverse a string in Python.

## 2. Cleaning and Transforming Text

Most real-world string bugs come from extra spaces or inconsistent capitalization.

```python
raw_name = "  aArAv sHaRmA  "

cleaned = raw_name.strip()         # "aArAv sHaRmA" (removes outer spaces)
lower_name = cleaned.lower()       # "aarav sharma"
upper_name = cleaned.upper()       # "AARAV SHARMA"
title_name = cleaned.title()       # "Aarav Sharma"

print(title_name)
```

## 3. Splitting and Joining

Use `.split()` to break a string into a list, and `.join()` to glue a list back into a string.

```python
tags = "python, git, markdown"
tag_list = tags.split(", ")        # ['python', 'git', 'markdown']

formatted = " | ".join(tag_list)   # "python | git | markdown"
print(formatted)
```

## 4. Searching and Replacing

```python
sentence = "I am learning Java in college."

print("Java" in sentence)                  # True
print(sentence.find("Java"))               # 14 (returns -1 if not found)
print(sentence.replace("Java", "Python"))  # "I am learning Python in college."
```

## 5. Quick Formatting with f-Strings

f-strings let you drop variables and expressions directly inside a string without messy `+` concatenation.

```python
user = "Aarav"
year = 1
print(f"Hi, I'm {user}, a Year {year} engineering student.")
```

## Quick-Reference Table

| Task | Method / Syntax | Example Result |
| :--- | :--- | :--- |
| Get length | `len(s)` | `len("hi")` → `2` |
| Trim whitespace | `s.strip()` | `"  hi  ".strip()` → `"hi"` |
| Check digits only | `s.isdigit()` | `"123".isdigit()` → `True` |
| Check letters only | `s.isalpha()` | `"abc".isalpha()` → `True` |
| Count occurrences | `s.count(sub)` | `"banana".count("a")` → `3` |
| Reverse string | `s[::-1]` | `"abc"[::-1]` → `"cba"` |

## 3 Common Beginner Mistakes

### 1. Forgetting that strings are immutable
Calling a string method does **not** modify the original string—you must reassign it to a variable.

```python
# Wrong
text = "hello"
text.upper()
print(text)  # Still prints "hello"

# Right
text = text.upper()
print(text)  # Prints "HELLO"
```

### 2. Off-by-one slicing
In `s[0:3]`, index `3` is **not** included. You get indices `0`, `1`, and `2`.

### 3. Trying to concatenate strings and numbers directly
Python raises a `TypeError` if you use `+` between a string and an integer.

```python
# Wrong
age = 18
# print("Age: " + age)  # TypeError!

# Right (use an f-string)
print(f"Age: {age}")
```

---

[← Back to Portfolio Home](../README.md)
