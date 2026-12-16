# 🐍 Chapter 2 · Control Flow

> **Make decisions. Repeat instructions. Control how a program runs.**

Control flow determines the order in which Python executes instructions. It allows a program to make decisions, repeat tasks, and respond differently depending on conditions.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Chapter](https://img.shields.io/badge/Chapter-02-8957e5?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-17-16a34a?style=flat-square)
![Projects](https://img.shields.io/badge/Projects-03-64748b?style=flat-square)

---

## 🧭 Learning Map

| # | Topic | What you'll understand |
|:---:|---|---|
| 01 | [Boolean Data Type](#01--boolean-data-type) | Truth values and truthiness |
| 02 | [Comparison Operators](#02--comparison-operators) | Comparing values |
| 03 | [Logical Operators](#03--logical-operators) | Combining conditions and short-circuiting |
| 04 | [Conditional Statements](#04--conditional-statements) | Running code when a condition is true |
| 05 | [if-else Statements](#05--if-else-statements) | Choosing between two paths |
| 06 | [if-elif-else Statements](#06--if-elif-else-statements) | Selecting from multiple conditions |
| 07 | [Nested Conditionals](#07--nested-conditional-statements) | Checking conditions inside other conditions |
| 08 | [match-case](#08--match-case-statement) | Structural pattern matching |
| 09 | [Introduction to Loops](#09--introduction-to-loops) | Repeating instructions |
| 10 | [while Loop](#10--while-loop) | Repeating while a condition is true |
| 11 | [for Loop](#11--for-loop) | Iterating over an iterable |
| 12 | [range() Function](#12--range-function) | Generating integer sequences |
| 13 | [Nested Loops](#13--nested-loops) | Using a loop inside another loop |
| 14 | [break Statement](#14--break-statement) | Exiting a loop |
| 15 | [continue Statement](#15--continue-statement) | Skipping an iteration |
| 16 | [pass Statement](#16--pass-statement) | Using a placeholder statement |
| 17 | [Loop else Clause](#17--loop-else-clause) | Handling normal loop completion |

### 🎯 What you should be able to do

By the end of this chapter, you should be able to:

- Understand boolean values and how Python evaluates truthiness.
- Compare values and combine conditions.
- Write conditional branches using if, elif, else, and match.
- Choose between for and while loops.
- Control loops using break, continue, and pass.
- Use range() and nested loops.
- Understand when a loop's else block executes.

> **How to study:** Trace each example carefully. Change the values, predict the output, and then run the code to check your understanding.

---

# 01 · Boolean Data Type

*A boolean represents one of two logical truth values: True or False.*

Python's boolean type is named bool. The first letter of each boolean literal must be capitalized.

~~~python
is_online = True
has_permission = False

print(type(is_online))
print(type(has_permission))
~~~

**Output**
~~~text
<class 'bool'>
<class 'bool'>
~~~

## Truthiness

Python objects have an inherent truth value when evaluated in a conditional context. This behaviour is called **truthiness**.

### Falsy values

The following values evaluate to False:

| Value | Meaning |
|---|---|
| False | Boolean false |
| None | Absence of a value |
| 0, 0.0, 0j | Numeric zero |
| "" | Empty string |
| [] | Empty list |
| () | Empty tuple |
| {} | Empty dictionary |
| set() | Empty set |
| range(0) | Empty range |

### Truthy values

Almost everything else is truthy, including non-zero numbers, non-empty strings, and non-empty collections.

## Checking truthiness with bool()

The built-in bool() function converts a value into its truth value.

~~~python
print(bool(0))
print(bool(25))
print(bool(""))
print(bool("Python"))
print(bool([]))
print(bool([1, 2, 3]))
~~~

**Output**
~~~text
False
True
False
True
False
True
~~~

> **Remember:** bool is a subclass of int in Python. Therefore, True == 1 and False == 0 evaluate to True. Use booleans for logical meaning, rather than treating them as ordinary numbers.

---

# 02 · Comparison Operators

*Comparison operators compare two values and produce a boolean result.*

| Operator | Meaning | Example | Result |
|:---:|---|---|:---:|
| == | Equal to | 10 == 10 | True |
| != | Not equal to | 10 != 5 | True |
| > | Greater than | 10 > 5 | True |
| < | Less than | 5 < 10 | True |
| >= | Greater than or equal to | 10 >= 10 | True |
| <= | Less than or equal to | 5 <= 10 | True |

~~~python
temperature = 35

print(temperature > 30)
print(temperature == 35)
print(temperature != 20)
print(temperature <= 40)
~~~

**Output**
~~~text
True
True
True
True
~~~

## Chained comparisons

Python supports chained comparisons. This lets you check multiple relationships in one expression.

~~~python
age = 16

print(10 < age < 20)
print(10 <= age <= 16)
~~~

**Output**
~~~text
True
True
~~~

The expression 10 < age < 20 is equivalent in meaning to 10 < age and age < 20.

> **Common mistake:** = assigns a value, while == checks whether two values are equal.

---

# 03 · Logical Operators

*Logical operators combine conditions or reverse a truth value.*

| Operator | Meaning | Example | Result |
|---|---|---|:---:|
| and | Both operands must be truthy | True and False | False |
| or | At least one operand must be truthy | True or False | True |
| not | Reverses the truth value | not True | False |

~~~python
is_connected = True
has_permission = False

print(is_connected and has_permission)
print(is_connected or has_permission)
print(not is_connected)
~~~

**Output**
~~~text
False
True
False
~~~

## Short-circuit evaluation

Python uses **short-circuit evaluation** with and and or. It stops evaluating once the result is already determined.

- With and, if the first operand is falsy, Python does not need to evaluate the second operand.
- With or, if the first operand is truthy, Python does not need to evaluate the second operand.

~~~python
is_ready = False

result = is_ready and print("This will not run")
print(result)
~~~

**Output**
~~~text
False
~~~

> **Important:** Unlike comparison operators, and and or do not always return a boolean. They return one of their operands. Use them in conditions when you want to test truthiness.

---

# 04 · Conditional Statements

*An if statement executes an indented block only when its condition evaluates to True.*

A condition is an expression that Python evaluates as truthy or falsy.

### Syntax

~~~python
if condition:
    # Code runs when the condition is truthy
    statement
~~~

### Example

~~~python
temperature = 35

if temperature > 30:
    print("High temperature warning.")
~~~

**Output**
~~~text
High temperature warning.
~~~

The colon (:) introduces the block, and indentation identifies the statements inside it. The usual convention is four spaces per indentation level.

---

# 05 · if-else Statements

*An if-else statement provides two possible execution paths.*

- The if block runs when its condition is truthy.
- The else block runs when the condition is falsy.

### Syntax

~~~python
if condition:
    statement_if_true
else:
    statement_if_false
~~~

### Example

~~~python
battery = 15

if battery > 20:
    print("Battery level normal.")
else:
    print("Low battery. Connect charger.")
~~~

**Output**
~~~text
Low battery. Connect charger.
~~~

Only one of these two blocks executes.

---

# 06 · if-elif-else Statements

*Use elif when you need to check multiple conditions.*

Python evaluates the conditions from top to bottom. Once it finds a truthy condition, its block executes and the remaining branches are skipped.

### Syntax

~~~python
if condition_one:
    statement_one
elif condition_two:
    statement_two
elif condition_three:
    statement_three
else:
    default_statement
~~~

### Example

~~~python
status_code = 404

if status_code == 200:
    print("OK")
elif status_code == 404:
    print("Not Found")
elif status_code == 500:
    print("Internal Server Error")
else:
    print("Unknown Status")
~~~

**Output**
~~~text
Not Found
~~~

> **Good practice:** Order conditions carefully. In a sequence of if/elif branches, only the first matching branch executes.

---

# 07 · Nested Conditional Statements

*A nested conditional is a conditional statement placed inside another conditional block.*

Nested conditions are useful when a decision depends on more than one level of checking.

### Example

~~~python
user_exists = True
password_correct = False

if user_exists:
    if password_correct:
        print("Access granted.")
    else:
        print("Invalid password.")
else:
    print("User not found.")
~~~

**Output**
~~~text
Invalid password.
~~~

### Understanding the logic

1. Python checks whether the user exists.
2. If the user exists, Python checks the password.
3. If both conditions are true, access is granted.
4. Otherwise, the corresponding message is displayed.

Nested conditions can make logic clear, but too many levels of nesting can make code difficult to read. Consider simplifying complex conditions when appropriate.

---

# 08 · match-case Statement

*The match-case statement provides structural pattern matching.*

Introduced in **Python 3.10**, it compares a subject against patterns and executes the block for the first matching case.

### Syntax

~~~python
match subject:
    case pattern_one:
        statement_one
    case pattern_two:
        statement_two
    case _:
        default_statement
~~~

### Example

~~~python
command = "restart"

match command:
    case "start":
        print("Starting service...")
    case "stop":
        print("Stopping service...")
    case "restart" | "reload":
        print("Reloading configuration...")
    case _:
        print("Unrecognized command.")
~~~

**Output**
~~~text
Reloading configuration...
~~~

### Important pattern syntax

| Pattern | Meaning |
|---|---|
| case "start": | Matches the string "start" |
| case "restart" \| "reload": | Matches either alternative |
| case 1: | Matches the value 1 |
| case _: | Wildcard pattern; matches anything |

The underscore (_) acts as a wildcard pattern. It is commonly used as the default case.

> **Note:** match-case is more powerful than a simple switch-style equality check. It can also match structures and patterns in sequences, mappings, and objects. The examples here introduce its basic use.

---

# 09 · Introduction to Loops

*Loops allow a block of code to execute repeatedly.*

Instead of writing the same instruction many times, a loop repeats it according to a condition or by iterating over a collection.

Python has two main loop statements:

| Loop | How it works | Common use |
|---|---|---|
| while | Repeats while a condition remains truthy | Repeating until a condition changes |
| for | Iterates over items in an iterable | Processing strings, lists, ranges, and other collections |

### Basic idea

~~~text
       Start
         |
         v
    Check / Iterate
         |
         v
    Run loop body
         |
         +------> Repeat
         |
         v
        End
~~~

A while loop checks a condition before each iteration. A for loop obtains items from an iterable until there are no more items.

---

# 10 · while Loop

*A while loop continues executing as long as its condition is truthy.*

### Syntax

~~~python
while condition:
    statement
~~~

### Example

~~~python
attempts = 3

while attempts > 0:
    print(f"Attempts remaining: {attempts}")
    attempts -= 1
~~~

**Output**
~~~text
Attempts remaining: 3
Attempts remaining: 2
Attempts remaining: 1
~~~

### Understanding the loop

1. attempts begins at 3.
2. Python checks whether attempts > 0.
3. The loop body runs and decreases attempts by one.
4. The condition is checked again.
5. When attempts becomes 0, the condition is false and the loop ends.

> **Important:** Make sure a while loop can eventually reach a falsy condition, or provide a deliberate way to exit it. Otherwise, it may run indefinitely.

---

# 11 · for Loop

*A for loop iterates over the items of an iterable object.*

An **iterable** is an object that can provide its items one at a time. Common examples include lists, tuples, strings, dictionaries, sets, and ranges.

### Syntax

~~~python
for item in iterable:
    statement
~~~

### Example with a list

~~~python
languages = ["Python", "C", "Bash"]

for language in languages:
    print(f"Learning {language}")
~~~

**Output**
~~~text
Learning Python
Learning C
Learning Bash
~~~

### Example with a string

~~~python
for character in "CODE":
    print(character)
~~~

**Output**
~~~text
C
O
D
E
~~~

The loop processes each character in the string, one at a time.

---

# 12 · range() Function

*The range() function produces an immutable sequence of integers.*

It is commonly used with for loops when you need to repeat an operation a specific number of times.

## Three forms of range()

| Form | Behaviour |
|---|---|
| range(stop) | Starts at 0 and stops before stop |
| range(start, stop) | Starts at start and stops before stop |
| range(start, stop, step) | Moves from start toward stop using step |

### Examples

**One argument**

~~~python
for number in range(5):
    print(number, end=" ")
~~~

Output: 0 1 2 3 4

**Two arguments**

~~~python
for number in range(2, 7):
    print(number, end=" ")
~~~

Output: 2 3 4 5 6

**Three arguments**

~~~python
for number in range(0, 10, 2):
    print(number, end=" ")
~~~

Output: 0 2 4 6 8

### Understanding the arguments

- start is included.
- stop is excluded.
- step controls the increment or decrement.
- The step cannot be zero.
- A negative step can generate a descending sequence.

~~~python
for number in range(5, 0, -1):
    print(number, end=" ")
~~~

Output: 5 4 3 2 1

---

# 13 · Nested Loops

*A nested loop is a loop placed inside another loop.*

The inner loop completes its iterations for each iteration of the outer loop.

### Example

~~~python
for row in range(1, 4):
    for col in range(1, 4):
        print(f"({row}, {col})", end=" ")
    print()
~~~

**Output**
~~~text
(1, 1) (1, 2) (1, 3)
(2, 1) (2, 2) (2, 3)
(3, 1) (3, 2) (3, 3)
~~~

### Understanding the execution

- The outer loop selects a row.
- The inner loop processes all three columns for that row.
- After the inner loop finishes, print() moves to a new line.
- The outer loop then moves to the next row.

Nested loops are commonly used for grids, tables, and processing combinations of items.

---

# 14 · break Statement

*The break statement immediately terminates the nearest enclosing loop.*

Execution continues with the first statement after that loop.

### Example

~~~python
for number in range(1, 10):
    if number == 5:
        break
    print(number)
~~~

**Output**
~~~text
1
2
3
4
~~~

When number becomes 5, break ends the loop. The remaining iterations do not run.

> **Remember:** In nested loops, break exits only the nearest enclosing loop, not every loop.

---

# 15 · continue Statement

*The continue statement skips the rest of the current iteration and moves to the next iteration.*

### Example

~~~python
for number in range(1, 6):
    if number == 3:
        continue
    print(number)
~~~

**Output**
~~~text
1
2
4
5
~~~

When number becomes 3, Python skips the print() statement for that iteration and continues with the next number.

### break vs continue

| Statement | Behaviour |
|---|---|
| break | Terminates the nearest enclosing loop |
| continue | Skips the current iteration and continues the loop |

---

# 16 · pass Statement

*The pass statement performs no operation.*

It acts as a placeholder when Python requires a statement syntactically, but you have not written the logic yet.

### Example

~~~python
for item in [1, 2, 3]:
    if item == 2:
        pass  # Placeholder for future logic
    print(item)
~~~

**Output**
~~~text
1
2
3
~~~

Unlike break and continue, pass does not change the loop's execution. Python simply moves to the next statement.

### Common uses

~~~python
def future_function():
    pass

if True:
    pass
~~~

This is useful while planning a program or creating a function whose implementation will be added later.

---

# 17 · Loop else Clause

*Python allows an optional else block after a for or while loop.*

The loop's else block executes when the loop finishes normally. It does **not** execute if the loop is terminated by break.

### Example

~~~python
target = 7
numbers = [1, 3, 5, 9]

for number in numbers:
    if number == target:
        print("Target found!")
        break
else:
    print("Target not in list.")
~~~

**Output**
~~~text
Target not in list.
~~~

The target is not in the list, so the loop completes without encountering break. Therefore, the else block executes.

### What if the target is found?

~~~python
target = 5
numbers = [1, 3, 5, 9]

for number in numbers:
    if number == target:
        print("Target found!")
        break
else:
    print("Target not in list.")
~~~

**Output**
~~~text
Target found!
~~~

The loop exits through break, so the else block is skipped.

> **Important:** A loop's else is associated with the loop, not with an if statement. It is useful for search operations where you need to distinguish between finding an item and completing the search without finding it.

---

# 🛠️ Chapter 2 · Practice Projects

> **Purpose:** Apply control flow by building programs that make decisions, repeat operations, and respond to user input.

These projects practise boolean logic, comparisons, conditionals, loops, range(), and loop control statements.

## 01 · Number Guessing Game

Create a program in which the user tries to guess a secret number within a limited number of attempts.

**Concepts practiced:** while loops, if-elif-else, comparisons, counters, break, and loop else.

~~~python
secret_number = 27
max_attempts = 8
attempts = 0

print("========== NUMBER GUESSING GAME ==========")
print("Guess the number between 1 and 50.")

while attempts < max_attempts:
    guess = int(input(f"Attempt {attempts + 1}/{max_attempts}: "))
    attempts += 1

    if guess < secret_number:
        print("Try a higher number.")
    elif guess > secret_number:
        print("Try a lower number.")
    else:
        print(f"Correct! You guessed it in {attempts} attempts.")
        break
else:
    print(f"Out of attempts! The number was {secret_number}.")
~~~

**How it works:**

1. The program stores a secret number and an attempt limit.
2. The while loop continues while attempts remain.
3. The user's guess is compared with the secret number.
4. The program gives a higher/lower hint or ends the loop with break.
5. If the loop finishes without break, its else block displays the answer.

**Current limitation:** This introductory version expects a valid integer as input. Handling invalid input will be covered when studying error and exception handling.

## 02 · Student Grade Calculator

Create a program that accepts marks for multiple subjects, calculates the average, and determines the final grade.

**Concepts practiced:** for loops, conditionals, comparison operators, boolean variables, arithmetic, and f-strings.

~~~python
subjects = ["Math", "Physics", "Computer Science", "English"]

total_marks = 0
passed_all = True

for subject in subjects:
    score = float(input(f"Enter marks for {subject} (0-100): "))
    total_marks += score

    if score < 35:
        passed_all = False

average = total_marks / len(subjects)

if not passed_all:
    grade = "F (Failed in one or more subjects)"
elif average >= 90:
    grade = "A+"
elif average >= 80:
    grade = "A"
elif average >= 70:
    grade = "B"
elif average >= 60:
    grade = "C"
else:
    grade = "D"

print(f"\nAverage: {average:.2f}%")
print(f"Final Grade: {grade}")
~~~

**How it works:**

1. The for loop asks for marks in each subject.
2. The total is updated after every input.
3. If any subject score is below 35, passed_all becomes False.
4. The average is calculated using the number of subjects.
5. The conditional chain determines the final grade.

**Current limitation:** This version assumes that entered marks are valid numbers between 0 and 100. Input validation can be added in a later chapter.

## 03 · Quiz Application

Create a simple multiple-choice quiz that checks answers and calculates the user's score.

**Concepts practiced:** for loops, range(), if-elif-else, comparisons, continue, and counters.

~~~python
score = 0

for question_number in range(1, 4):
    if question_number == 1:
        print("\nQ1: Which keyword skips the current loop iteration?")
        print("a) break   b) continue   c) pass")
        correct_answer = "b"

    elif question_number == 2:
        print("\nQ2: What does bool(0) return?")
        print("a) True    b) False      c) None")
        correct_answer = "b"

    else:
        print("\nQ3: Which operator checks whether two values are equal?")
        print("a) =       b) ==         c) !=")
        correct_answer = "b"

    answer = input("Your answer: ").strip().lower()

    if answer not in ("a", "b", "c"):
        print("Invalid choice. Skipping question.")
        continue

    if answer == correct_answer:
        print("Correct!")
        score += 1
    else:
        print(f"Wrong! The correct answer was {correct_answer}.")

print(f"\nFinal Score: {score}/3")
~~~

**How it works:**

1. range(1, 4) runs the quiz for question numbers 1, 2, and 3.
2. Conditional statements display the appropriate question.
3. The user's answer is cleaned with strip() and lower().
4. Invalid choices are skipped using continue.
5. Correct answers increase the score.
6. The final score is displayed after the loop finishes.

---

## ✅ Chapter 2 · Completion Checklist

Use this checklist to review the concepts before moving forward.

### Conditions and logic
- [ ] Explain True, False, truthy, and falsy values.
- [ ] Use comparison operators and chained comparisons.
- [ ] Combine conditions with and, or, and not.
- [ ] Understand short-circuit evaluation.
- [ ] Write if, if-else, and if-elif-else statements.
- [ ] Understand nested conditions.
- [ ] Use basic match-case patterns.

### Loops and control
- [ ] Explain the difference between for and while.
- [ ] Iterate over strings and collections.
- [ ] Use range() with one, two, and three arguments.
- [ ] Understand nested loops.
- [ ] Explain the difference between break, continue, and pass.
- [ ] Explain when a loop's else block executes.

### Practice projects
- [ ] Number Guessing Game
- [ ] Student Grade Calculator
- [ ] Quiz Application

---

## 📌 Key Takeaway

Control flow gives a program the ability to make decisions and repeat work. Conditions determine which path runs; loops determine how often instructions run; and loop-control statements determine when execution changes direction.

**Understand the logic first. Then write the code.**

---

<p align="center">
  <strong>PYTHON · CHAPTER 02 · CONTROL FLOW</strong><br>
  <sub>Computer Science Journey · sagun-labs</sub>
</p>
