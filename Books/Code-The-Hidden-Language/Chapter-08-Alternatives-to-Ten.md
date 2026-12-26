# Chapter 08 — Alternatives to Ten

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Alternatives to Ten

---

## 1. Is Base Ten the Only Number System?

We are familiar with the decimal system because we usually count using ten fingers. However, base ten is not the only way to represent numbers.

A number system is built from:
- A set of digit symbols.
- A base that determines how many different digits are available.
- Positional rules that determine each digit's value.

The same quantity can be represented differently depending on the base.

**Important:** The numeral `10` does not always mean ten. Its value depends on the number system being used.

## 2. Octal: Base Eight

Imagine a counting system designed around eight fingers, like the four-fingered hands often given to cartoon characters. Such a system would use **base eight**, also called **octal**.

Octal uses eight digits:

`0 1 2 3 4 5 6 7`

There are no separate digit symbols for eight or nine.

### Counting in octal

After using all eight available digits, the next number is written as `10`.

| Decimal (base 10) | Octal (base 8) |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |
| 8 | 10 |
| 9 | 11 |
| 10 | 12 |
| 11 | 13 |
| 12 | 14 |
| 13 | 15 |
| 14 | 16 |
| 15 | 17 |
| 16 | 20 |

The key point is that:

[
10_8 = 8_{10}
]

The subscript tells us which base is being used.

## 3. Place Values in Octal

Octal follows the same positional structure as decimal. The difference is that each position is a power of eight rather than a power of ten.

| Position | Power of 8 | Decimal value |
|---|---:|---:|
| Ones | (8^0) | 1 |
| Eights | (8^1) | 8 |
| Sixty-fours | (8^2) | 64 |
| Five-hundred-twelves | (8^3) | 512 |
| Four-thousand-ninety-sixes | (8^4) | 4,096 |

### Example: Expanding an octal number

Consider:

[
3725_8
]

Expand it by place value:

[
3725_8 = 3(8^3) + 7(8^2) + 2(8^1) + 5(8^0)
]

[
= 3(512) + 7(64) + 2(8) + 5(1)
]

[
= 1536 + 448 + 16 + 5
]

[
oxed{3725_8 = 2005_{10}}
]

This is how an octal number can be converted into decimal.

## 4. Powers of Two and Octal

A useful connection appears when we compare octal numbers with powers of two.

| Power of two | Decimal | Octal |
|---:|---:|---:|
| (2^0) | 1 | 1 |
| (2^1) | 2 | 2 |
| (2^2) | 4 | 4 |
| (2^3) | 8 | 10 |
| (2^4) | 16 | 20 |
| (2^5) | 32 | 40 |
| (2^6) | 64 | 100 |
| (2^7) | 128 | 200 |
| (2^8) | 256 | 400 |
| (2^9) | 512 | 1000 |

Octal's place values are powers of eight, and:

[
8 = 2^3
]

That is why octal place values correspond to powers of two. This makes octal useful as a more compact way to write groups of binary digits.

## 5. Other Bases: Quaternary and Binary

The chapter also considers number systems based on other quantities.

### Quaternary — base four

A base-four system uses four digits:

`0 1 2 3`

After 3, the next number is `10` in base four.

### Binary — base two

A base-two system uses only two digits:

`0 1`

After 1, the next number is `10` in binary.

| Decimal | Binary |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 10 |
| 3 | 11 |
| 4 | 100 |
| 5 | 101 |
| 6 | 110 |
| 7 | 111 |
| 8 | 1000 |
| 9 | 1001 |
| 10 | 1010 |
| 11 | 1011 |
| 12 | 1100 |
| 13 | 1101 |
| 14 | 1110 |
| 15 | 1111 |
| 16 | 10000 |

Binary numerals can become long quickly, but their values are not necessarily large. The number of digits and the quantity represented are different things.

## 6. Place Values in Binary

Like decimal and octal, binary is positional. Each position represents a power of two.

| Position | Power of two | Value |
|---|---:|---:|
| Ones | (2^0) | 1 |
| Twos | (2^1) | 2 |
| Fours | (2^2) | 4 |
| Eights | (2^3) | 8 |
| Sixteens | (2^4) | 16 |
| Thirty-twos | (2^5) | 32 |
| Sixty-fours | (2^6) | 64 |
| One-hundred-twenty-eights | (2^7) | 128 |

### Example: Converting binary to decimal

Take:

[
101101_2
]

Write each digit multiplied by its place value:

[
1(2^5)+0(2^4)+1(2^3)+1(2^2)+0(2^1)+1(2^0)
]

[
=32+0+8+4+0+1
]

[
oxed{101101_2=45_{10}}
]

A binary digit is either zero or one, so each position either contributes its place value or contributes nothing.

## 7. Arithmetic in Different Bases

Addition and multiplication still follow the familiar arithmetic principles in other bases. What changes is when we carry to the next position.

In octal, the digits run from 0 to 7. Therefore:

[
5_8+7_8=14_8
]

This is because (5+7=12) in decimal, and twelve is written as (14_8).

Binary is even simpler because it has only two digits:

| Binary addition | Result |
|---|---|
| (0+0) | 0 |
| (0+1) | 1 |
| (1+0) | 1 |
| (1+1) | 10 |

In binary, (1+1=10_2), which represents two in decimal. The extra one is carried into the next position.

The same principle applies to multiplication: the arithmetic rules stay consistent, but the results are written using the digits allowed by the base.

## 8. From Binary Numbers to Electrical States

Binary is especially important to computers because it uses only two possible digits:

- `0`
- `1`

Earlier chapters introduced electrical components that can represent two states:

| Component | One state | Other state |
|---|---|---|
| Wire | Current flowing | No current flowing |
| Switch | Closed | Open |
| Lightbulb | Lit | Unlit |
| Relay | Activated | At rest |

These two-state components provide a physical way to represent binary digits.

Binary therefore connects number representation with the electrical ideas introduced earlier in the book.

## 9. Where Did the Word “Bit” Come From?

The chapter closes by connecting binary digits to a shorter term.

Around 1948, mathematician **John Wilder Tukey** recognised that the phrase *binary digit* would become important as computers developed. He considered shorter alternatives and settled on **bit**.

A **bit** is short for **binary digit**. It represents one binary position, which can hold either 0 or 1.

The next chapter develops this idea further.

---

## Key Takeaways

- Decimal is base ten, but other bases can represent the same quantities.
- The numeral `10` means one group of the base and zero remaining units; its value depends on the base.
- Octal uses eight digits: `0` through `7`.
- Quaternary uses four digits: `0` through `3`.
- Binary uses only `0` and `1`.
- Positional notation works in every base; only the place values change.
- Octal place values are powers of eight, while binary place values are powers of two.
- Arithmetic works in different bases, with carrying determined by the base.
- Two-state electrical components can represent binary digits.
- The word **bit** comes from **binary digit**.

## Chapter 08 in One Picture

```text
                 NUMBER SYSTEMS
                       |
              Different possible bases
                       |
          +------------+-------------+
          |            |             |
       OCTAL       QUATERNARY      BINARY
       Base 8        Base 4         Base 2
      0 to 7        0 to 3          0 and 1
          |            |             |
          +------------+-------------+
                       |
               POSITIONAL NOTATION
                       |
             Each place is a power
                   of its base
                       |
                BINARY DIGITS
                    0 and 1
                       |
             TWO-STATE COMPONENTS
          switches, wires, bulbs, relays
                       |
                     BIT
                Binary digit
```

*Notes refined from my reading of Chapter Eight, “Alternatives to Ten,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold.*
