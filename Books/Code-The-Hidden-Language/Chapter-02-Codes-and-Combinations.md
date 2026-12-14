# Chapter 02 — Codes and Combinations

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Codes and Combinations

---

## 1. The Problem: Receiving Morse Code

In Chapter 01, we learned that Morse code represents letters using two signals:

- **Dot (.)** — a short signal.
- **Dash (-)** — a long signal.

Sending Morse code is relatively straightforward. The receiver, however, has to work backwards: after receiving a sequence, they must identify the letter it represents.

For example, receiving `- . - -` means searching the Morse table until we find the matching letter: **Y**.

The usual alphabetical table helps us translate in one direction:

`Letter → Morse code`

But decoding requires the reverse:

`Morse code → Letter`

An alphabetical table is not ideal for this because dots and dashes cannot be arranged alphabetically.

## 2. A Better Way to Organise the Codes

Instead of grouping Morse codes by letter, we can group them by the **number of signals** in each sequence.

Every position has exactly two possibilities: a dot or a dash.

### One position

There are two possible sequences:

`.` and `-`

They represent **E** and **T**.

### Two positions

Each of the two first-position choices can be followed by either a dot or a dash:

`..   .-   -.   --`

These four sequences represent **I, A, N, M**.

### Three positions

There are eight possible sequences:

`...   ..-   .-.   .--   -..   -.-   --.   ---`

They represent **S, U, R, W, D, K, G, O**.

### Four positions

There are sixteen possible sequences. Together, the four groups contain:

`2 + 4 + 8 + 16 = 30` possible codes.

The Latin alphabet has 26 letters, so the four-position group has enough additional codes for some accented letters as well.

## 3. The Pattern: Each Position Doubles the Possibilities

| Number of positions | Calculation | Number of combinations |
|:---:|:---:|:---:|
| 1 | 2 | **2** |
| 2 | 2 × 2 | **4** |
| 3 | 2 × 2 × 2 | **8** |
| 4 | 2 × 2 × 2 × 2 | **16** |

Why does the number double?

Every sequence from the previous group can be extended in two ways:

1. Add a dot.
2. Add a dash.

So, each additional position doubles the number of possible sequences.

### Powers of two

Repeated multiplication can be written using exponents:

| Positions (`n`) | Number of combinations |
|:---:|:---:|
| 1 | 2¹ = 2 |
| 2 | 2² = 4 |
| 3 | 2³ = 8 |
| 4 | 2⁴ = 16 |

<blockquote>
**The general rule**

`Number of combinations = 2ⁿ`

Here, `n` is the number of positions in the sequence.
</blockquote>

This is an important pattern: powers of two appear frequently when information is built from two possible states.

## 4. The Big Tree: Finding a Code by Following Its Signals

A table groups the codes by length. A tree gives us another way to organise them.

Start at the top. At every level, choose one of two branches:

- **Dot (.)** — follow the dot branch.
- **Dash (-)** — follow the dash branch.

After four choices, you reach a four-signal sequence. The letter at that endpoint is the code's meaning.

The diagram below shows how the combinations branch out. Letter labels are included for the standard Morse letters; the remaining four four-signal combinations are used for additional characters in the book's table.

```text
                         START
                       /       \
                      .         -
                     /           \
                    E             T
                  /   \         /   \
                 .     -       .     -
                /       \     /       \
               I         A   N         M
              / \       / \ / \       / \
             .   -     .  - .  -     .   -
            /     \   /    X    \   /     \
           S       U R       W   D       K
          / \     / \ / \   / \ / \     / \
         .   -   .  - .  - .  - .  -   .   -
        /     \ /    X    X    X    \ /     \
       H      V F   [additional four-signal codes]
```

*The tree is a way to visualise the choices at each position. Each complete path from the top represents one unique dot-and-dash sequence.*

## 5. Reading the Tree

To decode a sequence:

1. Start at the root.
2. Read the received signals from left to right.
3. Follow the matching dot or dash branch for each signal.
4. The endpoint identifies the sequence.

For example, `.-` means:

- First signal: dot.
- Second signal: dash.
- Endpoint: **A**.

The tree makes the structure easier to understand because every decision narrows down the possible code.

## 6. Important Observations

- There are two choices at every position: dot or dash.
- A sequence with exactly `n` positions has `2ⁿ` possible combinations.
- Adding one more position doubles the number of combinations.
- Grouping codes by length makes Morse sequences easier to search.
- A branching tree represents the same combinations visually.
- Powers of two are a recurring idea in systems built from two possible states.

## 7. Core Concept

**Two choices, repeated across multiple positions, create powers of two.**

This simple pattern will become important when we explore how computers represent information using two states.

---

<p align="center">
  <sub>Chapter 02 · Codes and Combinations · <em>Learning by understanding, not memorising.</em></sub>
</p>
