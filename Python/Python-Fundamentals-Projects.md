# Python Fundamentals — Chapter 1 Projects

> **Chapter:** Python Fundamentals  
> **Level:** Beginner  
> **Purpose:** Apply the concepts from Chapter 1 by building three small Python programs.

These projects use the fundamentals covered in this chapter: variables, data types, input and output, type conversion, operators, strings, indexing, and built-in functions.

---

## 01 · Personal Introduction Generator

Create a program that collects a few details from the user and displays them as a formatted introduction.

### Concepts practiced

- Variables and data types
- User input with `input()`
- Type conversion with `int()`
- Formatted output with f-strings
- Newline escape sequence (`\n`)

### Code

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

---

## 02 · Simple Calculator

Create a program that accepts two numbers and displays the result of four basic arithmetic operations.

### Concepts practiced

- Variables and numeric data types
- User input and type conversion
- Arithmetic operators (`+`, `-`, `*`, `/`)
- Formatted output with f-strings

### Code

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

---

## 03 · Text Analyzer

Create a program that accepts a sentence and displays basic information about the text.

### Concepts practiced

- String data and string methods
- `len()` and `split()`
- Uppercase and lowercase conversion
- String indexing
- Membership operator (`in`)

### Code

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

---

## Chapter 1 · Project Checklist

- [ ] Personal Introduction Generator
- [ ] Simple Calculator
- [ ] Text Analyzer

## Notes

- The calculator currently accepts integers and does not handle division by zero. These are limitations to revisit as you learn more Python.
- The text analyzer expects a non-empty sentence because it accesses the first and last characters.
- Try writing each program independently before referring to the code above.

---

<p align="center">
  <strong>PYTHON FUNDAMENTALS · CHAPTER 01 PROJECTS</strong><br>
  <sub>Computer Science Journey · sagun-labs</sub>
</p>
