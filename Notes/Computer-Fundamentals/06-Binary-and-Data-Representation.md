# 06 — Binary and Data Representation

> Discover how computers represent numbers, text, images, sound, and other information using digital data.

## 1. Why binary?

Digital computers represent information using combinations of two states, commonly described as **0** and **1**.

A binary digit is called a **bit**.

At the hardware level, digital circuits use physical electrical states and signal ranges to represent logical values. It is useful to imagine a simple switch:

| Logical value | Simple analogy |
|---|---|
| 0 | Off |
| 1 | On |

Real electronic circuits are more sophisticated than a literal on/off switch, but the analogy helps explain binary logic.

```mermaid
flowchart LR
    A[Physical electrical signals] --> B[Digital logic: 0 and 1]
    B --> C[Patterns of bits]
    C --> D[Numbers, text, images, audio and instructions]
```

## 2. Bits and bytes

- **Bit (b):** one binary digit, either 0 or 1.
- **Byte (B):** a group of 8 bits.
- **Nibble:** a group of 4 bits.

Example:

```text
One byte:  01000001
           8 bits
```

Storage and network speeds may use different units:
- 1 byte = 8 bits.
- KB, MB, GB are often used as decimal units.
- KiB, MiB, GiB are binary-based units.

## 3. Binary patterns represent different kinds of data

The same bit pattern can mean different things depending on how software interprets it. A sequence of bits might represent a number, a character, a pixel value, or part of an instruction.

## 4. Representing text: character encoding

A computer does not inherently understand letters such as A or B. Text is represented using numerical codes defined by character-encoding systems.

### ASCII

**ASCII** (American Standard Code for Information Interchange) defines numeric codes for a set of English letters, digits, punctuation marks, and control characters.

For example:
- Uppercase `A` has decimal value 65.
- Decimal 65 is binary `01000001` when represented as an 8-bit byte.

ASCII is a character mapping; it does not independently translate all text into binary. The numeric code is stored or transmitted using bits.

### Unicode

ASCII does not cover the writing systems and symbols used across the world. **Unicode** assigns code points to characters from many scripts and symbol sets. UTF-8 is a widely used way to encode Unicode text as bytes.

## 5. Representing images

Digital images are commonly made from a grid of tiny picture elements called **pixels**.

A 1920 × 1080 image contains:

`1920 × 1080 = 2,073,600 pixels`

Many color images use the RGB model:
- **R:** red
- **G:** green
- **B:** blue

In a common 8-bit-per-channel RGB representation, each channel has a value from 0 to 255.

Example:

| Color | Red | Green | Blue |
|---|---:|---:|---:|
| Red | 255 | 0 | 0 |
| Green | 0 | 255 | 0 |
| Blue | 0 | 0 | 255 |
| White | 255 | 255 | 255 |
| Black | 0 | 0 | 0 |

```mermaid
flowchart TD
    A[Image] --> B[Grid of pixels]
    B --> C[Pixel color values]
    C --> D[Binary data]
    D --> E[Stored or displayed image]
```

Image files may also use compression, metadata, transparency, and color profiles. JPEG and PNG are file formats; they define ways to encode image data, not the basic idea of pixels itself.

## 6. Representing audio

Digital audio represents sound by taking measurements called **samples** at regular time intervals.

Each sample stores a numerical value representing the signal's amplitude at that moment. Sample rate describes how many samples are taken per second; bit depth describes the precision used for each sample.

```mermaid
flowchart LR
    A[Sound wave] --> B[Sampling]
    B --> C[Quantized numerical values]
    C --> D[Binary data]
    D --> E[Digital audio file]
```

Audio formats may store uncompressed samples or use compression to reduce file size.

## 7. Representing video

Digital video is commonly made from a sequence of image frames shown over time, often accompanied by audio.

Important terms:
- **Frame:** one still image in a video sequence.
- **Frame rate:** number of frames displayed per second (FPS).
- **Resolution:** dimensions of each frame in pixels.
- **Codec:** method used to encode and decode video or audio.
- **Container:** file format that can hold video, audio, subtitles, and metadata.

Video files are often compressed because storing every frame in full detail would require a large amount of data.

## 8. Who processes all this data?

The CPU executes instructions that process data. The GPU can accelerate graphics and parallel operations. RAM holds active working data, and storage keeps files when they are not in active use.

No single component handles every stage alone.

## Key takeaway

Computers represent information as bit patterns. Software and encoding rules give those patterns meaning, allowing digital systems to work with numbers, text, images, audio, and video.

---
[← Previous: Memory and Storage](05-Memory-Storage-Power-and-Cooling.md) · [Next: Software →](07-Software.md)
