# Chapter 01 — Best Friends

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Best Friends

---

## 1. Two Friends Find a Way to Communicate

The chapter begins with two best friends who live across the street from each other. They can see one another through their bedroom windows.

At night, they want to communicate, but speaking aloud is not an option because their parents might hear them. So, they decide to use flashlights to send messages.

### Their first idea: drawing letters with light

They try drawing letters in the air with their flashlights. However, forming recognisable letters this way is difficult and impractical.

### Their second idea: assigning numbers to letters

They decide to give every letter of the alphabet a number:

| Letter | Number of blinks |
|:---:|:---:|
| A | 1 |
| B | 2 |
| C | 3 |
| ... | ... |
| Z | 26 |

This method works, but it is inefficient. A letter near the end of the alphabet would require many flashes. The receiver would also need to count each flash carefully.

They need a simpler system.

---

## 2. Morse Code

The friends discover **Morse code**, a communication system that represents letters and numbers using combinations of two signals:

- **Dot (.)** — a short signal.
- **Dash (-)** — a long signal.

Instead of sending a different number of flashes for every letter, they can combine short and long signals to represent information.

### Morse Code: Letters A–Z

| Letter | Morse | Letter | Morse |
|:---:|:---:|:---:|:---:|
| A | `.-` | N | `-.` |
| B | `-...` | O | `---` |
| C | `-.-.` | P | `.--.` |
| D | `-..` | Q | `--.-` |
| E | `.` | R | `.-.` |
| F | `..-.` | S | `...` |
| G | `--.` | T | `-` |
| H | `....` | U | `..-` |
| I | `..` | V | `...-` |
| J | `.---` | W | `.--` |
| K | `-.-` | X | `-..-` |
| L | `.-..` | Y | `-.--` |
| M | `--` | Z | `--..` |

### Morse Code: Numbers 0–9

| Number | Morse code |
|:---:|:---:|
| 0 | `-----` |
| 1 | `.----` |
| 2 | `..---` |
| 3 | `...--` |
| 4 | `....-` |
| 5 | `.....` |
| 6 | `-....` |
| 7 | `--...` |
| 8 | `---..` |
| 9 | `----.` |

---

## 3. Why Pauses Matter

Morse code is not just about dots and dashes. **The pauses between signals help the receiver understand where one part ends and another begins.**

The standard timing uses different gaps:

| Pause | Meaning | Standard duration |
|---|---|---:|
| Short gap | Between dots and dashes in the same letter | 1 time unit |
| Letter gap | Between two letters | 3 time units |
| Word gap | Between two words | 7 time units |

For example, the message `SOS` is written as:

`... --- ...`

The gaps help distinguish the three letters rather than treating the whole sequence as one continuous signal.

---

## 4. What Does “Code” Mean?

The chapter then introduces an important idea: **what is a code?**

A code is a system for representing and transferring information between people or machines.

In simple terms:

> **A code is a way of communicating information using an agreed set of symbols or rules.**

Morse code is one example. The dots and dashes represent letters and numbers, allowing people to send messages using signals.

Codes are useful because the same information can be represented in different forms, as long as the sender and receiver understand the system.

---

## 5. Key Takeaways

- Communication does not always require spoken words.
- Information can be represented using signals and symbols.
- A system that assigns numbers to letters can work, but may be inefficient.
- Morse code uses two basic signals: dots and dashes.
- Pauses are important because they separate parts of a message.
- A code is a system of rules used to represent and communicate information.

## 6. Important Concept to Remember

**Code = a system for representing and communicating information.**

Morse code demonstrates how a small set of signals, when organised according to shared rules, can communicate many different messages.

---

<p align="center">
  <sub>Chapter 01 · Best Friends · <em>Learning by understanding, not memorising.</em></sub>
</p>
