# Chapter 07 — Our Ten Digits

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Our Ten Digits

---

## 1. Are Numbers a Universal Code?

Words change from one language to another. For example, the animal we call a cat in English has different names in other languages.

Numbers can seem different. Across many languages, people commonly use the same written symbols:

`0 1 2 3 4 5 6 7 8 9`

But these symbols are also a **code**. They are a shared way of representing quantities.

The symbol `3` does not have to represent three apples. Depending on the context, it can represent a score, a date, a channel, or any other quantity.

**Important distinction:**

- **Quantity** — how many things there are.
- **Numeral** — the written symbol or group of symbols used to represent a number.

The quantity of three objects stays the same even if a different numeral system is used to write it.

## 2. Why Do We Use Ten Digits?

Our everyday number system uses ten basic digits:

`0 1 2 3 4 5 6 7 8 9`

The reason is largely historical and practical: humans commonly count using their ten fingers.

The word **digit** can refer to a finger or toe, as well as one of the symbols used to write numbers.

Our system is called **base ten**, or the **decimal system**. The word decimal comes from a Latin word meaning ten.

There is nothing mathematically special about ten as a base. If humans had developed a different number of fingers, we might have become accustomed to a different counting system.

## 3. From Counting Objects to Number Symbols

Early counting methods could represent quantities directly.

For example, someone counting four animals might draw four pictures:

`🐤 🐤 🐤 🐤`

Another approach is to draw one picture and add four marks beside it:

`🐤 ||||`

This works for small quantities, but becomes inconvenient as the number grows. Representing 27 objects with 27 separate marks is not efficient.

People therefore developed number systems: organised sets of symbols and rules for representing quantities.

**Main idea:** A number system allows us to represent large quantities without drawing or marking every object individually.

## 4. Roman Numerals: An Earlier Number System

Roman numerals are an example of a number system that is still used in some situations, such as clock faces, book sections, and dates on buildings.

The main Roman numeral symbols are:

| Symbol | Value |
|:---:|---:|
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1,000 |

For example:

`XXVII = 10 + 10 + 5 + 1 + 1 = 27`

Roman numerals can represent numbers, but calculations with large numbers are less convenient than with our modern decimal system.

The decimal system makes arithmetic easier because it uses a small set of digits and a consistent place-value structure.

## 5. The Hindu-Arabic Number System

The number system we use today is commonly called the **Hindu-Arabic** or **Indo-Arabic number system**.

It originated in India and was later transmitted to Europe through Arab scholars and mathematicians. The Persian mathematician **Al-Khwarizmi** helped introduce this system of calculation to the wider mathematical world through his influential writings.

Three important features distinguish this system:

1. **Positional notation** — a digit's value depends on its position.
2. **Ten basic digits** — the symbols `0` through `9` are reused to write numbers of any size.
3. **Zero** — zero represents an empty place and is also a number in its own right.

These features make the system powerful and practical.

## 6. Positional Notation: Why Position Matters

In a positional number system, the position of a digit determines its value.

Consider these two numbers:

- `100`
- `1,000,000`

Both contain the digit `1`, but their values are very different. The position of the digit changes what it represents.

### Example: Understanding 4,825

The number `4,825` contains four digits:

| Digit | Position | Value |
|:---:|---|---:|
| 4 | Thousands | 4,000 |
| 8 | Hundreds | 800 |
| 2 | Tens | 20 |
| 5 | Ones | 5 |

We can expand the number:

[
4825 = 4000 + 800 + 20 + 5
]

Or write it using multiplication:

[
4825 = 4\times1000 + 8\times100 + 2\times10 + 5\times1
]

Each digit is multiplied by the value of its position.

## 7. Powers of Ten

Every position in a decimal number corresponds to a power of ten.

| Power | Value | Place |
|:---:|---:|---|
| (10^0) | 1 | Ones |
| (10^1) | 10 | Tens |
| (10^2) | 100 | Hundreds |
| (10^3) | 1,000 | Thousands |
| (10^4) | 10,000 | Ten thousands |
| (10^5) | 100,000 | Hundred thousands |
| (10^6) | 1,000,000 | Millions |

Notice the pattern:

[
10^0=1,\quad 10^1=10,\quad 10^2=100,\quad 10^3=1000
]

Every step to the left in a whole number multiplies the place value by ten.

We can therefore rewrite `4,825` using powers of ten:

[
4825 = 4\times10^3 + 8\times10^2 + 2\times10^1 + 5\times10^0
]

**Remember:** The rightmost digit in a whole number has a place value of (10^0=1).

## 8. Why Zero Is So Important

Zero is one of the most important parts of the Hindu-Arabic number system.

It serves two closely related purposes:

- **As a number:** it represents a quantity of none.
- **As a placeholder:** it keeps other digits in their correct positions.

Compare:

| Number | Meaning |
|---|---|
| 25 | 2 tens and 5 ones |
| 205 | 2 hundreds, 0 tens, and 5 ones |
| 250 | 2 hundreds, 5 tens, and 0 ones |

Without zero as a placeholder, it would be difficult to distinguish these numbers clearly.

Zero allows us to keep the positional structure consistent even when a particular place has no quantity.

## 9. Place Value and the Decimal Point

The same place-value idea also works for fractions.

Digits to the **left** of the decimal point represent ones, tens, hundreds, and larger powers of ten.

Digits to the **right** represent tenths, hundredths, thousandths, and smaller fractions.

| Position | Power of ten | Value |
|---|:---:|---:|
| Hundreds | (10^2) | 100 |
| Tens | (10^1) | 10 |
| Ones | (10^0) | 1 |
| Decimal point | — | Separates whole and fractional parts |
| Tenths | (10^{-1}) | 0.1 |
| Hundredths | (10^{-2}) | 0.01 |
| Thousandths | (10^{-3}) | 0.001 |

### Example: 42,705.684

Each digit has a value determined by its position:

[
\begin{aligned}
42,705.684 ={}& 4\times10^4 + 2\times10^3 + 7\times10^2 \\
&+ 0\times10^1 + 5\times10^0 \\
&+ 6\times10^{-1} + 8\times10^{-2} + 4\times10^{-3}
\end{aligned}
]

The exponents decrease as we move right: they reach zero at the ones position and become negative after the decimal point.

For example:

[
10^{-1}=0.1,\quad 10^{-2}=0.01,\quad 10^{-3}=0.001
]

## 10. Why Positional Notation Makes Arithmetic Easier

The decimal system makes calculations manageable because large numbers can be broken down into smaller place-value operations.

For example:

[
30+40=70
]

[
300+400=700
]

[
3000+4000=7000
]

The same basic digit relationships are reused at different place values.

Addition and multiplication can therefore be performed using the digits `0` through `9`, together with rules for carrying and positioning the results.

This is one reason the positional system is much more convenient for arithmetic than systems such as Roman numerals.

## 11. The Important Idea: A Number System Is a Code

A number system is another example of a code: it uses symbols and rules to represent information.

The decimal system uses ten symbols, but those symbols can represent quantities of any size because their positions carry meaning.

This connects to the earlier chapters:

- **Chapter 1 — Best Friends:** Morse code uses dots and dashes to represent letters.
- **Chapter 2 — Codes and Combinations:** two possible signals create combinations.
- **Chapter 3 — Braille and Binary Codes:** patterns of two-state positions represent information.
- **Chapter 7 — Our Ten Digits:** ten symbols and positional rules represent quantities.

The next chapter explores what happens when we use a number system with a base other than ten.

---

## Key Takeaways

- A numeral is a symbol or group of symbols used to represent a number.
- Our everyday number system is called **decimal** or **base ten** because it uses ten digits.
- The use of ten digits is historically connected to counting on our fingers.
- Roman numerals are an example of an older number system, but they are less convenient for complex arithmetic.
- The Hindu-Arabic number system originated in India and spread to Europe through Arab scholars.
- **Positional notation** means a digit's value depends on its position.
- Each position in a decimal number represents a power of ten.
- Zero represents no quantity and acts as a placeholder.
- Digits to the right of the decimal point represent negative powers of ten.
- A small set of symbols can represent very large or very small quantities when combined with consistent rules.

## Chapter 07 in One Picture

```text
                 DECIMAL SYSTEM
                  (BASE TEN)
                       |
             Uses ten basic digits
             0 1 2 3 4 5 6 7 8 9
                       |
                POSITIONAL RULES
                       |
             Each position has a
                power of ten
                       |
             +---------+---------+
             |                   |
        WHOLE NUMBERS        FRACTIONS
          10⁰, 10¹, ...      10⁻¹, 10⁻², ...
             |                   |
             +---------+---------+
                       |
                 PLACE VALUE
                       |
               ZERO AS A PLACEHOLDER
                       |
             Numbers of any size
              can be represented
```

*Notes refined from my reading of Chapter Seven, “Our Ten Digits,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold.*
