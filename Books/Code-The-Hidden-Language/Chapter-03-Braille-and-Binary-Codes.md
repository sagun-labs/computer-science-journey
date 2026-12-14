# Chapter 03 — Braille and Binary Codes

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Braille and Binary Codes

---

## 1. What Is Braille?

**Braille** is a system of reading and writing that represents letters, numbers, punctuation, and other symbols through patterns of raised dots. People read the patterns by touch.

It is named after **Louis Braille**, a French educator who became blind as a young child. He developed the system while he was still a teenager.

## 2. How Braille Developed

Before Louis Braille's system, there were other attempts to make reading possible for blind people.

### Valentin Haüy — raised letters

Valentin Haüy developed a method that used raised versions of ordinary printed letters. These letters could be felt, but reading them by touch was difficult and the books were expensive and time-consuming to produce.

### Charles Barbier — night writing

In 1819, French army officer Charles Barbier developed a system called *écriture nocturne*, meaning **night writing**.

- It used raised dots and dashes.
- It was designed to let soldiers exchange messages silently in the dark.
- Its patterns represented sounds rather than individual letters.
- The system was complicated and could require many symbols to write a word.

### Louis Braille — a simpler system

Louis Braille encountered Barbier's system when he was 12. He recognised the usefulness of raised dots because they could be read by touch and written with a stylus.

He worked to simplify the system and developed his own version by the age of **15**. His system used compact patterns of dots to represent letters and other symbols.

## 3. The Six-Dot Braille Cell

A standard Braille cell has **six positions**, arranged in two columns and three rows.

The positions are numbered in this order:

```text
      Left   Right

       1       4
       2       5
       3       6
```

Each position has two possible states:

- **Raised** — the dot can be felt.
- **Flat** — no raised dot is present at that position.

A particular Braille character is made by choosing which of the six positions are raised.

## 4. The Connection to Binary

This connects directly to the idea from Chapter 02.

In Morse code, each position has two possible signals: a dot or a dash.

In Braille, each position also has two possible states: raised or flat.

That makes each Braille position a **binary element**: it has exactly two possible values.

There are six positions, so the number of possible patterns is:

[
2^6 = 64
]

<box>
**One six-dot cell can form 64 different patterns.**

That is because each of its six positions has two possible states.
</box>

### All 64 possible patterns

| Number of raised dots | Number of patterns |
|:---:|:---:|
| 0 | 1 |
| 1 | 6 |
| 2 | 15 |
| 3 | 20 |
| 4 | 15 |
| 5 | 6 |
| 6 | 1 |
| **Total** | **64** |

These counts group the patterns by how many dots are raised. Together, they account for all possible combinations.

## 5. The Basic Braille Alphabet

The following table shows the standard six-dot Braille patterns for the lowercase English alphabet. The Braille symbols are shown alongside the dot numbers that are raised.

| Letter | Braille | Raised dot positions |
|:---:|:---:|:---|
| a | ⠁ | 1 |
| b | ⠃ | 1, 2 |
| c | ⠉ | 1, 4 |
| d | ⠙ | 1, 4, 5 |
| e | ⠑ | 1, 5 |
| f | ⠋ | 1, 2, 4 |
| g | ⠛ | 1, 2, 4, 5 |
| h | ⠓ | 1, 2, 5 |
| i | ⠊ | 2, 4 |
| j | ⠚ | 2, 4, 5 |
| k | ⠅ | 1, 3 |
| l | ⠇ | 1, 2, 3 |
| m | ⠍ | 1, 3, 4 |
| n | ⠝ | 1, 3, 4, 5 |
| o | ⠕ | 1, 3, 5 |
| p | ⠏ | 1, 2, 3, 4 |
| q | ⠟ | 1, 2, 3, 4, 5 |
| r | ⠗ | 1, 2, 3, 5 |
| s | ⠎ | 2, 3, 4 |
| t | ⠞ | 2, 3, 4, 5 |
| u | ⠥ | 1, 3, 6 |
| v | ⠧ | 1, 2, 3, 6 |
| w | ⠺ | 2, 4, 5, 6 |
| x | ⠭ | 1, 3, 4, 6 |
| y | ⠽ | 1, 3, 4, 5, 6 |
| z | ⠵ | 1, 3, 5, 6 |

**A useful observation:** the traditional basic alphabet has a pattern. The letters a–j use the upper four positions (1, 2, 4, and 5). The next groups build on similar patterns by adding lower dots.

The original French alphabet did not include **w** in the same way as English, so the letter was added later.

## 6. Grade 2 Braille — More Meaning with the Same 64 Patterns

The six-dot cell has only 64 possible patterns. However, Braille can represent far more than 64 meanings.

How? **The meaning of a pattern can depend on its context.**

Grade 2 Braille uses contractions to make reading and writing faster and reduce the space needed.

Instead of writing every letter in a word separately, a single Braille pattern can represent:

- A common whole word.
- A frequently used group of letters.
- A contraction within a word.

For example, a standalone pattern can represent a common word such as **the** or **and**, rather than spelling each letter individually.

This means a pattern does not always have one fixed meaning. Its interpretation depends on how and where it is used.

### Reusing patterns

The chapter explains several ways the available patterns are put to use:

- Some patterns represent whole-word contractions.
- Other patterns represent groups of letters inside words.
- Some patterns are used for punctuation.
- Other patterns act as indicators that change how following patterns should be interpreted.

The important idea is that a limited set of patterns can carry many meanings when rules and context are used.

## 7. Representing Numbers in Braille

Braille uses a **number indicator** to tell the reader that the following patterns should be interpreted as numbers rather than letters.

The number indicator is made using dots **3, 4, 5, and 6**:

`⠼`

After this indicator, the patterns for letters **a–j** are interpreted as the digits **1–0**.

| Braille pattern | Meaning after the number indicator |
|:---:|:---:|
| ⠁ | 1 |
| ⠃ | 2 |
| ⠉ | 3 |
| ⠙ | 4 |
| ⠑ | 5 |
| ⠋ | 6 |
| ⠛ | 7 |
| ⠓ | 8 |
| ⠊ | 9 |
| ⠚ | 0 |

For example, the number **256** is represented conceptually as:

`Number indicator → 2 → 5 → 6`

The number indicator changes how the following patterns are read. A **letter indicator** (dots 5 and 6, `⠰`) can switch the interpretation back to letters.

## 8. Capital Letters and the Capital Indicator

Braille also needs a way to distinguish uppercase from lowercase letters.

The **capital indicator** uses dot **6**:

`⠠`

It tells the reader that the **next letter only** should be read as uppercase.

For example, a capital indicator before the Braille letter for `a` means **A**, not **a**.

This is different from the number indicator: the capital indicator applies to the next letter, while the number indicator changes the interpretation of a following sequence until the mode is changed.

## 9. Shift Codes and Escape Codes

The chapter introduces two important terms for codes that change how other codes are interpreted.

### Shift codes (precedence codes)

A **shift code** changes the interpretation of the codes that follow it, until another indicator changes it back.

In Braille:

- The number indicator switches the following patterns into number interpretation.
- The letter indicator switches the interpretation back to letters.

Think of it as changing the mode of reading.

### Escape codes

An **escape code** changes the interpretation of a limited part of the message, rather than changing the mode indefinitely.

The capital indicator is an example: it changes the next letter to uppercase, then normal lowercase interpretation continues.

These ideas are not limited to Braille. Similar techniques appear in other systems that represent written information using codes.

## 10. Key Takeaways

- Braille represents written information using patterns of raised dots.
- A standard Braille cell has six positions arranged in two columns and three rows.
- Each position can be raised or flat: two possible states.
- Six binary positions create (2^6 = 64) possible patterns.
- Grade 2 Braille uses contractions and context to represent more meanings with the same patterns.
- Indicators can change how later patterns are interpreted.
- A number indicator and a letter indicator act as shift codes.
- The capital indicator is an escape code because it applies to the next letter only.

## 11. Core Concept

**A limited number of binary patterns can represent much more information when we use rules and context.**

Braille demonstrates that a code does not need a unique pattern for every possible meaning. Indicators and shared conventions allow the same patterns to be interpreted in different ways.

---

<p align="center">
  <sub>Chapter 03 · Braille and Binary Codes · <em>Learning by understanding, not memorising.</em></sub>
</p>
