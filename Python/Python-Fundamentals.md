# 🐍 Python Fundamentals

> **The foundation layer of the Python learning path**  
> Understand the language, learn how its building blocks work, and become comfortable reading and writing small Python programs.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-2ea44f?style=flat-square)
![Sections](https://img.shields.io/badge/Sections-08-8957e5?style=flat-square)

---

## 🧭 Learning Map

| # | Topic | What you'll understand |
|:---:|---|---|
| 01 | [Introduction to Python](#1-introduction-to-python) | What Python is and how a program runs |
| 02 | [Variables and Data Types](#2-variables-and-data-types) | How values are stored and represented |
| 03 | [Input and Output](#3-input-and-output) | How programs communicate with users |
| 04 | [Operators](#4-operators) | How Python performs operations and comparisons |
| 05 | [Strings](#5-strings) | How text is stored, accessed, and changed |
| 06 | [Numbers and Type Operations](#6-numbers-and-type-operations) | Integer and floating-point behaviour |
| 07 | [Basic Built-in Functions](#7-basic-built-in-functions) | Useful tools available in Python |
| 08 | [Python Syntax and Structure](#8-python-syntax-and-structure) | How Python code is written and organized |

### 🎯 What you should be able to do

By the end of these notes, you should be able to:

- Explain what Python is and describe its basic execution process.
- Create variables and recognize common data types.
- Receive input, convert it, and display formatted output.
- Read and use the main operator families.
- Access and work with strings.
- Understand common number operations and floating-point limitations.
- Use basic built-in functions.
- Read Python indentation, blocks, and a simple program structure.

> **How to study:** Read one concept at a time. Trace the examples line by line, then run them in Python 3 and change a value to observe what changes. The examples are demonstrations, not a list of exercises.

---

# 01 · Introduction to Python

*Start with the language itself: what it is, why it exists, and what happens when you run a program.*

## What is Python?

Python is a **high-level, general-purpose programming language** designed to make code readable and development productive.

- **High-level:** Python handles many low-level details for you, so you can focus more on the problem.
- **General-purpose:** It can be used for automation, web development, data analysis, scientific computing, scripting, and many other tasks.
- **Dynamically typed:** You do not have to declare a variable's type before assigning a value. Python determines the type of the object at runtime.
- **Readable:** Its syntax uses indentation to organize code blocks instead of curly braces.

## A little history

Python was created by **Guido van Rossum** at Centrum Wiskunde & Informatica (CWI) in the Netherlands. Its first public release was in **1991**.

The name *Python* came from the comedy group and television series **Monty Python's Flying Circus** — not from the snake.

## Key features

| Feature | What it means |
|---|---|
| Readable syntax | Code is designed to be clear and easy to follow. |
| Dynamic typing | Names can refer to objects of different types during a program's execution. |
| Multi-paradigm | Supports procedural, object-oriented, and functional styles. |
| Standard library | Includes many ready-to-use modules — often described as “batteries included.” |
| Cross-platform | Python is available on Windows, Linux, macOS, and more. |
| Open-source | Its implementation and development are openly available. |
| C/C++ integration | Python can work with C and C++ through extensions and interfaces. |

## How Python code runs

Python is often called an *interpreted language*. That is a useful description, but the actual process in the common **CPython** implementation has more than one step.

```text
  Python source file
       program.py
           |
           v
   Parse and compile
           |
           v
      Bytecode
           |
           v
 Python Virtual Machine
           |
           v
      Program runs
```

1. **Source code:** You write instructions in a `.py` file.
2. **Compilation:** CPython parses the source and compiles it into bytecode.
3. **Bytecode cache:** Python may save cached bytecode in a `__pycache__` directory as a `.pyc` file.
4. **Execution:** The Python Virtual Machine (part of the interpreter runtime) executes the bytecode.
5. **Memory management:** CPython manages memory automatically using reference counting and a cyclic garbage collector.

> **Important:** This is a simplified description of CPython. Other Python implementations may work differently. A `.pyc` file is a bytecode cache; it is not the original Python source code, and it is not necessarily created in every situation.

## The Python interpreter

An **interpreter** is the program that runs Python code. Depending on the system, you may start it using `python` or `python3`.

### Two ways to run Python

| Mode | How it works | When it is useful |
|---|---|---|
| Interactive mode (REPL) | Enter code directly at the `>>>` prompt and see results immediately. | Trying a small expression or checking behaviour. |
| Script mode | Save code in a `.py` file and run that file. | Writing and running a complete program. |

```bash
# Start the interactive interpreter
python3

# Then, at the >>> prompt:
>>> print("Hello, Python!")
Hello, Python!

# Run a saved script from the terminal
python3 program.py
```

### Common Python implementations

- **CPython:** The standard and most widely used implementation, written in C.
- **PyPy:** An implementation that uses a Just-In-Time (JIT) compiler.
- **MicroPython:** A lightweight implementation designed for microcontrollers and constrained devices.

---

# 02 · Variables and Data Types

*A variable gives a name to a value so that your program can use it later.*

## What is a variable?

In Python, a variable is best understood as a **name bound to an object**. The assignment operator `=` makes a name refer to the object on its right.

```python
host = "localhost"
port = 8080
```

Here, `host` refers to the string object `"localhost"`, while `port` refers to the integer object `8080`.

```text
  host ───────────> "localhost"
  port ───────────> 8080
```

You do not need to write a type declaration before assigning a value.

## Variable naming rules

| Rule | Valid example | Invalid example |
|---|---|---|
| Can contain letters, digits, and underscores | `device_name` | — |
| Cannot begin with a digit | `port2` | `2port` |
| Names are case-sensitive | `host` and `Host` are different | — |
| Cannot be a Python keyword | `class_name` | `class` |
| Use descriptive names | `retry_count` | `x` (when the meaning is unclear) |

**Convention:** Python commonly uses `snake_case` for variable and function names.

## Assigning values

### Basic assignment

```python
username = "sagun"
attempts = 3
```

### Assigning the same value to multiple names

```python
x = y = z = 0
```

All three names refer to the same integer object.

### Multiple assignment (unpacking)

```python
name, age, country = "Sagun", 16, "India"
```

The values are assigned from left to right.

### Swapping values

```python
a = 10
b = 20

a, b = b, a

print(a)  # 20
print(b)  # 10
```

Python evaluates the right-hand side first, then assigns the values to the names.

## Common data types

A **data type** describes what kind of object a value is and what operations are appropriate for it.

| Type | Example | Description |
|---|---|---|
| `int` | `42`, `-8` | Whole numbers with arbitrary precision. |
| `float` | `3.14`, `-0.5` | Floating-point numbers. |
| `str` | `"Python"` | Immutable sequence of Unicode characters. |
| `bool` | `True`, `False` | Logical truth values. |

### Integer — `int`

Integers are whole numbers without a decimal point. Python integers can grow to very large sizes, limited by available memory.

```python
age = 16
temperature = -5
large_number = 12345678901234567890

print(type(age))
```

**Output**
```text
<class 'int'>
```

### Float — `float`

Floats represent numbers with a fractional part. In standard CPython builds, a `float` is usually a 64-bit IEEE 754 double-precision value.

```python
height = 1.75
load = 0.856
scientific_value = 2.5e3

print(scientific_value)
```

**Output**
```text
2500.0
```

### String — `str`

A string is an immutable sequence of Unicode characters. Strings can be written with single quotes, double quotes, or triple quotes.

```python
language = "Python"
message = 'Hello'
description = """This is
a multi-line string."""
```

### Boolean — `bool`

Booleans represent one of two truth values: `True` or `False`.

```python
is_online = True
has_access = False

print(type(is_online))
print(True == 1)
print(False == 0)
```

**Output**
```text
<class 'bool'>
True
True
```

> **Small but important detail:** In Python, `bool` is a subclass of `int`. That is why `True == 1` and `False == 0` evaluate to `True`. They are still normally used as logical values.

## Checking a value's type

Use the built-in `type()` function to inspect an object's type.

```python
value = 100

print(type(value))
print(type("hello"))
print(type(3.14))
print(type(True))
```

**Output**
```text
<class 'int'>
<class 'str'>
<class 'float'>
<class 'bool'>
```

## Type conversion (casting)

Type conversion means creating a value of another type from an existing value.

| Function | Purpose | Example |
|---|---|---|
| `int()` | Convert to an integer when possible | `int("25")` → `25` |
| `float()` | Convert to a float when possible | `float("2.5")` → `2.5` |
| `str()` | Convert to a string representation | `str(25)` → `"25"` |
| `bool()` | Convert using truth-value rules | `bool(1)` → `True` |

```python
number_text = "42"

number = int(number_text)
decimal_number = float(number)
text_again = str(number)

print(number, type(number))
print(decimal_number, type(decimal_number))
print(text_again, type(text_again))
```

**Output**
```text
42 <class 'int'>
42.0 <class 'float'>
42 <class 'str'>
```

### How `bool()` conversion works

Python treats certain values as **falsy** when converted to a boolean.

| Falsy values | Boolean result |
|---|---|
| `0`, `0.0` | `False` |
| `""` (empty string) | `False` |
| `None` | `False` |
| `[]`, `()`, `{}`, `set()` (empty collections) | `False` |

Most other values are truthy, including non-empty strings and non-empty collections.

```python
print(bool(0))
print(bool("Python"))
print(bool([]))
print(bool([1, 2]))
```

**Output**
```text
False
True
False
True
```

> **Watch out:** Not every conversion is possible. For example, `int("hello")` raises a `ValueError` because the text does not represent a valid integer.

---

# 03 · Input and Output

*Input lets a program receive information. Output lets it show information.*

## Output with `print()`

The `print()` function displays values in the output area or terminal.

```python
print("Hello, world!")
print(10)
print("Python", "Linux", "C")
```

**Output**
```text
Hello, world!
10
Python Linux C
```

### Useful `print()` parameters

| Parameter | What it controls | Default |
|---|---|---|
| `sep` | Text placed between multiple values | A space |
| `end` | Text printed after the final value | A newline (`\n`) |

```python
print("Python", "Linux", "C", sep=" | ")
print("Loading", end="...")
print("done")
```

**Output**
```text
Python | Linux | C
Loading...done
```

## Input with `input()`

The `input()` function pauses the program and waits for the user to enter text. It **always returns a string**, even if the user types digits.

```python
name = input("Enter your name: ")
print("Welcome,", name)
```

**Example run**
```text
Enter your name: Sagun
Welcome, Sagun
```

### Why conversion matters

If you want to perform mathematical operations on user input, convert the returned string to a number.

```python
age = int(input("Enter your age: "))
next_year = age + 1

print(f"Next year, you will be {next_year}.")
```

**Example run**
```text
Enter your age: 16
Next year, you will be 17.
```

```text
User types: 16
      |
      v
input() returns "16"   <- string
      |
      v
int("16") returns 16   <- integer
      |
      v
16 + 1 = 17
```

> **Common mistake:** `input()` does not automatically turn numeric-looking text into a number. Without `int()` or `float()`, you are working with a string.

## Formatted output with f-strings

An **f-string** lets you place expressions inside curly braces within a string. It is usually the clearest way to format values.

```python
name = "Sagun"
age = 16

print(f"My name is {name} and I am {age} years old.")
```

**Output**
```text
My name is Sagun and I am 16 years old.
```

### Formatting numbers

A format specification after a colon controls how a value is displayed.

```python
load = 0.856

print(f"Load: {load:.1%}")
print(f"Load: {load:.2f}")
```

**Output**
```text
Load: 85.6%
Load: 0.86
```

- `:.1%` displays a percentage with one digit after the decimal point.
- `:.2f` displays a floating-point value with two digits after the decimal point.

## Escape sequences

An escape sequence begins with a backslash (`\`) and represents a special character inside a string.

| Sequence | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Horizontal tab |
| `\\` | A literal backslash |
| `\"` | A double quote |
| `\'` | A single quote |

```python
print("First line\nSecond line")
print("Name:\tSagun")
print("A folder path: C:\\Users\\Sagun")
print("He said, \"Hello!\"")
```

**Output**
```text
First line
Second line
Name:   Sagun
A folder path: C:\Users\Sagun
He said, "Hello!"
```

---

# 04 · Operators

*Operators are symbols or keywords that tell Python to perform an operation on values.*

## Arithmetic operators

These operators perform mathematical calculations.

| Operator | Name | Example | Result |
|:---:|---|---:|---:|
| `+` | Addition | `7 + 3` | `10` |
| `-` | Subtraction | `7 - 3` | `4` |
| `*` | Multiplication | `7 * 3` | `21` |
| `/` | Division | `7 / 2` | `3.5` |
| `//` | Floor division | `7 // 2` | `3` |
| `%` | Modulus (remainder) | `7 % 2` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |

### Understanding floor division and modulus

For positive numbers, floor division gives the whole-number result rounded down, while modulus gives the remainder.

```python
print(7 / 3)
print(7 // 3)
print(7 % 3)
```

**Output**
```text
2.3333333333333335
2
1
```

A useful relationship is:

```text
dividend = (divisor × quotient) + remainder
     7   = (  3    ×    2   ) +    1
```

> **Important:** Floor division rounds down toward negative infinity, not simply toward zero. For example, `-7 // 3` is `-3`.

## Assignment operators

Assignment operators store a value in a variable. The combined forms perform an operation and assign the result back.

| Operator | Equivalent idea |
|:---:|---|
| `=` | Assign a value |
| `+=` | `x = x + value` |
| `-=` | `x = x - value` |
| `*=` | `x = x * value` |
| `/=` | `x = x / value` |
| `//=` | `x = x // value` |
| `%=` | `x = x % value` |
| `**=` | `x = x ** value` |

```python
count = 10
count += 5
count *= 2

print(count)
```

**Output**
```text
30
```

## Comparison operators

Comparison operators compare two values and produce a boolean: `True` or `False`.

| Operator | Meaning | Example |
|:---:|---|---|
| `==` | Equal to | `5 == 5` → `True` |
| `!=` | Not equal to | `5 != 3` → `True` |
| `>` | Greater than | `5 > 3` → `True` |
| `<` | Less than | `3 < 5` → `True` |
| `>=` | Greater than or equal to | `5 >= 5` → `True` |
| `<=` | Less than or equal to | `3 <= 5` → `True` |

```python
port = 8080

print(port == 8080)
print(port != 80)
print(port > 1024)
```

**Output**
```text
True
True
True
```

> **Do not confuse:** `=` assigns a value; `==` compares two values.

## Logical operators

Logical operators combine or reverse truth values.

| Operator | Meaning | Example |
|---|---|---|
| `and` | True when both sides are truthy | `True and False` → `False` |
| `or` | True when at least one side is truthy | `True or False` → `True` |
| `not` | Reverses truth value | `not True` → `False` |

```python
is_connected = True
has_permission = False

print(is_connected and has_permission)
print(is_connected or has_permission)
print(not is_connected)
```

**Output**
```text
False
True
False
```

Python's `and` and `or` use **short-circuit evaluation**: Python may not evaluate the second part if the first part already determines the result.

## Membership operators

Membership operators check whether a value exists inside a sequence or collection.

| Operator | Meaning |
|---|---|
| `in` | The value is present |
| `not in` | The value is not present |

```python
course = "Python programming"

print("Python" in course)
print("Java" not in course)
```

**Output**
```text
True
True
```

Membership works with strings, lists, tuples, sets, and dictionaries. For dictionaries, it checks **keys** by default.

## Identity operators

Identity operators check whether two names refer to the **same object**, not merely whether their values are equal.

| Operator | Meaning |
|---|---|
| `is` | Refers to the same object |
| `is not` | Refers to different objects |

```python
first = [1, 2, 3]
second = first
third = [1, 2, 3]

print(first == third)
print(first is second)
print(first is third)
```

**Output**
```text
True
True
False
```

- `==` compares values.
- `is` compares object identity.
- Use `is None` when checking whether a value is `None`.

## Operator precedence

When an expression contains multiple operators, Python follows precedence rules to decide what is evaluated first.

From higher to lower precedence, a simplified order is:

1. Parentheses: `()`
2. Exponentiation: `**`
3. Unary operators: `+x`, `-x`, `~x`
4. Multiplication, division, floor division, modulus: `*`, `/`, `//`, `%`
5. Addition and subtraction: `+`, `-`
6. Comparisons, membership, and identity: `==`, `in`, `is`, and related operators
7. Logical `not`
8. Logical `and`
9. Logical `or`

```python
result = 5 + 2 * 3
print(result)

clear_result = (5 + 2) * 3
print(clear_result)
```

**Output**
```text
11
21
```

> **Good habit:** Use parentheses when an expression might be difficult to read. Clear code is better than relying on someone to remember every precedence rule.

---

# 05 · Strings

*A string is text: a sequence of characters that Python lets you store, inspect, and work with.*

## Creating strings

Strings can be written using single quotes, double quotes, or triple quotes.

```python
single = 'Hello'
double = "Python"
multiple_lines = """This is
a multi-line string."""
```

Use the quote style that makes the text easiest to read. Triple quotes are useful for multi-line strings and documentation strings.

## Strings are immutable

**Immutable** means that a string cannot be changed in place after it has been created. String methods return a new string instead.

```python
language = "python"
upper_language = language.upper()

print(language)
print(upper_language)
```

**Output**
```text
python
PYTHON
```

The original variable still refers to `"python"`.

## Indexing

Each character in a string has a position called an **index**. Python uses zero-based indexing, so the first character is at index `0`.

For the string `"PYTHON"`:

| Character | P | Y | T | H | O | N |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Positive index | 0 | 1 | 2 | 3 | 4 | 5 |
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

```python
word = "PYTHON"

print(word[0])
print(word[3])
print(word[-1])
```

**Output**
```text
P
H
N
```

## Slicing

Slicing extracts part of a string.

```python
text[start:stop:step]
```

- `start`: where to begin (included).
- `stop`: where to stop (excluded).
- `step`: how far to move between positions.

```python
word = "PYTHON"

print(word[0:3])
print(word[2:5])
print(word[:3])
print(word[3:])
print(word[::2])
print(word[::-1])
```

**Output**
```text
PYT
THO
PYT
HON
PTO
NOHTYP
```

The stop index is **not included**. A step of `-1` moves backwards through the string.

## Useful string methods

String methods help inspect or create modified versions of text.

| Method | What it does | Example |
|---|---|---|
| `.lower()` | Converts letters to lowercase | `"HELLO".lower()` → `"hello"` |
| `.upper()` | Converts letters to uppercase | `"hello".upper()` → `"HELLO"` |
| `.capitalize()` | Capitalizes the first character | `"python".capitalize()` → `"Python"` |
| `.title()` | Capitalizes word beginnings | `"hello world".title()` → `"Hello World"` |
| `.strip()` | Removes whitespace at both ends | `" hi ".strip()` → `"hi"` |
| `.lstrip()` | Removes whitespace at the left | `" hi".lstrip()` → `"hi"` |
| `.rstrip()` | Removes whitespace at the right | `"hi ".rstrip()` → `"hi"` |
| `.replace(old, new)` | Replaces matching text | `"cat".replace("c", "b")` → `"bat"` |
| `.split()` | Splits text into a list | `"a b".split()` → `["a", "b"]` |
| `.join(items)` | Joins strings using a separator | `"-".join(["a", "b"])` → `"a-b"` |
| `.find(text)` | Finds the first position, or `-1` | `"python".find("t")` → `2` |
| `.count(text)` | Counts occurrences | `"banana".count("a")` → `3` |
| `.startswith(text)` | Checks the beginning | `"python".startswith("py")` → `True` |
| `.endswith(text)` | Checks the ending | `"file.txt".endswith(".txt")` → `True` |
| `.isdigit()` | Checks whether all characters are digits | `"123".isdigit()` → `True` |
| `.isalpha()` | Checks whether all characters are letters | `"hello".isalpha()` → `True` |

### A few methods in action

```python
message = "  hello python  "

print(message.strip())
print(message.upper())
print(message.replace("python", "world"))
print("one,two,three".split(","))
```

**Output**
```text
hello python
  HELLO PYTHON
  hello world
['one', 'two', 'three']
```

### Understanding `.join()`

The separator is the string that calls `.join()`. It is placed between the items.

```python
parts = ["learn", "by", "building"]

print(" ".join(parts))
print("-".join(parts))
```

**Output**
```text
learn by building
learn-by-building
```

## String formatting

### f-strings

```python
name = "Sagun"
topic = "Python"

print(f"{name} is learning {topic}.")
```

### `.format()`

```python
name = "Sagun"
topic = "Python"

print("{} is learning {}.".format(name, topic))
```

### Percent formatting

This is an older formatting style that you may still encounter in existing code.

```python
name = "Sagun"
topic = "Python"

print("%s is learning %s." % (name, topic))
```

## Other string operations

| Operation | Example | Result |
|---|---|---|
| Concatenation | `"Hello" + " World"` | `"Hello World"` |
| Repetition | `"ha" * 3` | `"hahaha"` |
| Membership | `"py" in "python"` | `True` |
| Length | `len("python")` | `6` |

---

# 06 · Numbers and Type Operations

*Python can work with whole numbers and decimal-looking values, but they do not all behave in exactly the same way.*

## Integers and arithmetic

An `int` stores whole numbers. Integer arithmetic supports addition, subtraction, multiplication, floor division, modulus, and exponentiation.

```python
a = 10
b = 3

print(a + b)
print(a * b)
print(a // b)
print(a % b)
print(a ** b)
```

**Output**
```text
13
30
3
1
1000
```

Regular division (`/`) produces a `float`, even when the answer is a whole number.

```python
print(10 / 2)
print(type(10 / 2))
```

**Output**
```text
5.0
<class 'float'>
```

## Floating-point precision

Computers store most floating-point values using binary fractions. Some decimal fractions cannot be represented exactly in binary.

That is why this expression may produce a result that looks surprising:

```python
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
```

**Typical output**
```text
0.30000000000000004
False
```

This is a normal floating-point precision limitation, not a Python bug.

> **Remember:** Avoid relying on exact equality for many floating-point calculations. For approximate comparisons, use a tolerance or `math.isclose()`.

## Rounding numbers

Use `round(number, digits)` to round a number to a chosen number of decimal places.

```python
value = 3.14159

print(round(value))
print(round(value, 2))
```

**Output**
```text
3
3.14
```

Python uses **round half to even** for exact halfway cases. Also, a decimal-looking float may not be stored as an exact halfway value because of binary representation.

Rounding changes the returned numeric value; it is not a way to make binary floating-point arithmetic exact.

## Useful numeric built-ins

| Function | Purpose | Example |
|---|---|---|
| `abs(x)` | Absolute value (distance from zero) | `abs(-8)` → `8` |
| `min(...)` | Smallest value | `min(4, 9, 2)` → `2` |
| `max(...)` | Largest value | `max(4, 9, 2)` → `9` |
| `pow(a, b)` | Raises a number to a power | `pow(2, 3)` → `8` |
| `round(x, n)` | Rounds to a number of digits | `round(3.14159, 2)` → `3.14` |

```python
numbers = [12, 5, 28, 3]

print(abs(-15))
print(min(numbers))
print(max(numbers))
print(pow(2, 4))
```

**Output**
```text
15
3
28
16
```

## The `math` module

Python's `math` module provides additional mathematical functions. You must import it before using its functions.

```python
import math

print(math.sqrt(25))
print(math.floor(4.9))
print(math.ceil(4.1))
```

**Output**
```text
5.0
4
5
```

| Function | Purpose |
|---|---|
| `math.sqrt(x)` | Square root |
| `math.floor(x)` | Greatest integer less than or equal to `x` |
| `math.ceil(x)` | Smallest integer greater than or equal to `x` |

## When decimal precision matters

For calculations that require exact decimal arithmetic — such as financial amounts — Python provides the `decimal` module.

```python
from decimal import Decimal

total = Decimal("0.1") + Decimal("0.2")
print(total)
```

**Output**
```text
0.3
```

Create `Decimal` values from strings when you need to preserve the intended decimal values.

---

# 07 · Basic Built-in Functions

*Built-in functions are tools Python makes available without requiring you to import a module.*

## `len()` — count items

Returns the number of items in an object, such as the characters in a string or the elements in a collection.

```python
print(len("Python"))
print(len([10, 20, 30]))
print(len({"name": "Sagun", "age": 16}))
```

**Output**
```text
6
3
2
```

For a dictionary, `len()` counts its keys (the number of key-value pairs).

## `type()` — inspect a type

Returns the type of an object.

```python
value = 25

print(type(value))
print(type("hello"))
```

**Output**
```text
<class 'int'>
<class 'str'>
```

## `id()` — inspect object identity

Returns an integer representing an object's identity during its lifetime.

```python
value = "Python"
print(id(value))
```

The exact number is runtime-dependent. In CPython it is often related to the object's memory address, but Python does not guarantee that interpretation across all implementations.

## `isinstance()` — check an object's type

Checks whether an object is an instance of a given class or of a subclass of that class.

```python
age = 16

print(isinstance(age, int))
print(isinstance("Python", str))
print(isinstance(3.14, int))
```

**Output**
```text
True
True
False
```

In most cases, `isinstance()` is more useful than comparing `type(value)` directly because it respects inheritance.

> **Remember:** Since `bool` is a subclass of `int`, `isinstance(True, int)` returns `True`.

## `help()` — access documentation

Displays help and documentation about an object, function, or module.

```python
help(str)
help(len)
```

Use it in the interactive interpreter when you want to learn what something does and which arguments it accepts.

## `dir()` — discover available names

Returns a list of names available on an object. It is often useful for exploring an object's attributes and methods.

```python
print(dir("Python"))
```

This produces a long list of string methods and other attributes. Try looking for familiar names such as `upper`, `lower`, and `split`.

### Quick reference

| Function | Main question it helps answer |
|---|---|
| `len(obj)` | How many items are here? |
| `type(obj)` | What is this object's type? |
| `id(obj)` | What is this object's identity? |
| `isinstance(obj, type)` | Is this object an instance of this type? |
| `help(obj)` | Where can I find its documentation? |
| `dir(obj)` | What names and methods are available? |

---

# 08 · Python Syntax and Structure

*Syntax is the set of rules that determines how valid Python code is written.*

## Indentation

Python uses **indentation** to define code blocks. Unlike languages that use braces to group statements, Python uses consistent leading whitespace.

The usual convention is **4 spaces per indentation level**, as recommended by PEP 8.

```python
if True:
    print("Inside the block")
    print("Still inside the block")

print("Outside the block")
```

**Output**
```text
Inside the block
Still inside the block
Outside the block
```

> **Important:** Statements belonging to the same block must use the same indentation level. Avoid mixing tabs and spaces.

## Statements and expressions

These two terms describe different parts of code.

- An **expression** is code that evaluates to a value.
- A **statement** is an instruction that performs an action.

| Code | Description |
|---|---|
| `5 + 3` | Expression — evaluates to `8`. |
| `name = "Sagun"` | Assignment statement — binds a name to a value. |
| `print("Hello")` | Expression statement — calls a function for its side effect. |

Expressions can be used inside statements:

```python
total = 5 + 3
print(total)
```

## Code blocks

A block usually begins with a header ending in a colon (`:`). The indented statements that follow belong to that block.

```python
if 10 > 5:
    print("The condition is true")
```

The colon introduces the block; indentation shows which statements are inside it.

## Common syntax errors

Python reports errors when code breaks its syntax rules.

| Error | Common cause |
|---|---|
| `SyntaxError` | Invalid syntax, such as a missing colon or an unclosed string. |
| `IndentationError` | Incorrect indentation in a block. |
| `TabError` | Inconsistent use of tabs and spaces for indentation. |

### Examples of mistakes

**Missing colon**
```python
# Incorrect
if age >= 18
    print("Adult")
```

**Unclosed string**
```python
# Incorrect
message = "Hello
```

**Incorrect indentation**
```python
# Incorrect
if True:
print("This line should be indented")
```

When an error appears, read the error type and the line number. The reported line is a useful starting point for finding the problem.

## A basic Python program structure

As programs grow, organizing code into clear sections makes it easier to understand and maintain.

A common structure is:

1. **Imports** — bring in modules that the program needs.
2. **Constants and configuration** — define values used throughout the program.
3. **Functions and classes** — group reusable logic.
4. **Main guard** — run the main part only when the file is executed directly.

```python
# 1. Imports
# (Add imports here when needed)

# 2. Constants
MAX_RETRIES = 3

# 3. Function definitions
def check_port(port):
    return 1 <= port <= 65535

def main():
    print("Valid:", check_port(8080), "Retries:", MAX_RETRIES)

# 4. Main guard
if __name__ == "__main__":
    main()
```

**Output**
```text
Valid: True Retries: 3
```

### What does the main guard mean?

`if __name__ == "__main__":` checks whether the file is being run directly.

- If you run the file directly, Python sets `__name__` to `"__main__"`, so `main()` is called.
- If the file is imported into another Python file, that condition is false, so the guarded code does not run automatically.

This makes it possible to reuse functions from a file without automatically running its main program.

---

## ✅ Fundamentals checkpoint

You have reached the end of the eight foundational topics.

Before moving on, make sure you can explain these ideas in your own words:

- [ ] What Python is and the basic path from source code to execution.
- [ ] How variables refer to objects and how common data types differ.
- [ ] Why `input()` returns a string and how `print()` formats output.
- [ ] The difference between arithmetic, comparison, logical, membership, and identity operators.
- [ ] How string indexing, slicing, immutability, and methods work.
- [ ] Why floating-point results can have small precision differences.
- [ ] What the basic built-in functions are used for.
- [ ] How indentation, blocks, expressions, and statements shape Python code.

> **Keep the goal in mind:** Understanding the fundamentals matters more than memorizing every method or operator. You can always look up a function; the important skill is knowing what problem it helps solve.

---

# 🛠️ Chapter 1 · Practice Projects

> **Purpose:** Apply the concepts from Python Fundamentals by building three small programs.

These projects use variables, data types, input and output, type conversion, operators, strings, indexing, and built-in functions.

## 01 · Personal Introduction Generator

Create a program that collects a few details from the user and displays them as a formatted introduction.

**Concepts practiced:** Variables, data types, `input()`, `int()`, f-strings, and newline formatting.

```python
print("========== PERSONAL INTRODUCTION GENERATOR ==========")

name = input("Enter your name: ")
age = int(input("Enter your age: "))
fav_lang = input("Enter your favourite programming language: ")
hobby = input("Enter your hobby: ")

print("\n-------------------- YOUR PROFILE --------------------")

print(
    f"Name:                       {name}\n"
    f"Age:                        {age} years\n"
    f"Favourite Programming Language: {fav_lang}\n"
    f"Hobby:                      {hobby}"
)

print("------------------------------------------------------")
print("Thank you for using the Personal Introduction Generator!")
```

## 02 · Simple Calculator

Create a program that accepts two numbers and displays the result of four basic arithmetic operations.

**Concepts practiced:** Numeric data types, input, type conversion, arithmetic operators, and f-strings.

```python
print("=============== SIMPLE CALCULATOR ===============")

num1 = int(input("Enter the first number: "))
num2 = int(input("Enter the second number: "))

print("\n---------------- CALCULATION RESULTS ----------------")

print(f"Addition:       {num1} + {num2} = {num1 + num2}")
print(f"Subtraction:    {num1} - {num2} = {num1 - num2}")
print(f"Multiplication: {num1} * {num2} = {num1 * num2}")
print(f"Division:       {num1} / {num2} = {num1 / num2}")

print("-----------------------------------------------------")
print("Thank you for using the Simple Calculator!")
```

## 03 · Text Analyzer

Create a program that accepts a sentence and displays basic information about the text.

**Concepts practiced:** Strings, `len()`, `split()`, string methods, indexing, and the membership operator.

```python
print("================ TEXT ANALYZER ================")

sentence = input("Enter a sentence for analysis: ")

print("\n---------------- ANALYSIS RESULTS ----------------")

print("Total characters:", len(sentence))
print("Total words:", len(sentence.split()))
print("Uppercase:", sentence.upper())
print("Lowercase:", sentence.lower())
print("First character:", sentence[0])
print("Last character:", sentence[len(sentence) - 1])

print("------------------------------------------------")
print("Thank you for using the Text Analyzer!")
```

## Project Checklist

- [ ] Personal Introduction Generator
- [ ] Simple Calculator
- [ ] Text Analyzer

**Notes:**
- The calculator currently accepts integers and does not handle division by zero. Revisit these limitations when you study more Python.
- The text analyzer expects a non-empty sentence because it accesses the first and last characters.
- Try writing each program independently before referring to the code.

---

<p align="center">
  <strong>PYTHON FUNDAMENTALS · FOUNDATION 01</strong><br>
  <sub>Computer Science Journey · sagun-labs</sub>
</p>
