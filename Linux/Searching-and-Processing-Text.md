# Searching and Processing Text

> Learn how to search through text, extract useful information, transform content, and process structured data directly from the Linux command line.

<p align="center">
  <strong>Search precisely · Process efficiently · Understand the output</strong>
</p>

---

## Contents

- [1. `grep` — Search for text](#1-grep--search-for-text)
- [2. `wc` — Count lines, words, and bytes](#2-wc--count-lines-words-and-bytes)
- [3. `sort` — Sort lines of text](#3-sort--sort-lines-of-text)
- [4. `uniq` — Find repeated or unique lines](#4-uniq--find-repeated-or-unique-lines)
- [5. `cut` — Extract selected parts](#5-cut--extract-selected-parts)
- [6. `tr` — Translate or delete characters](#6-tr--translate-or-delete-characters)
- [7. `sed` — Edit text from the command line](#7-sed--edit-text-from-the-command-line)
- [8. `awk` — Process text by fields and patterns](#8-awk--process-text-by-fields-and-patterns)
- [9. Combining commands with pipes](#9-combining-commands-with-pipes)
- [10. Choosing the right command](#10-choosing-the-right-command)

## 1. `grep` — Search for text

**Meaning:** Global Regular Expression Print.

Searches input for lines that match a pattern and prints the matching lines. It is useful for finding words, messages, and patterns inside files.

| Command | What it does |
|---|---|
| `grep "error" file.txt` | Displays lines containing `error`. |
| `grep -i "error" file.txt` | Searches without distinguishing uppercase and lowercase. |
| `grep -n "error" file.txt` | Displays matching lines with their line numbers. |
| `grep -v "error" file.txt` | Displays lines that do not match the pattern. |
| `grep -w "root" file.txt` | Matches the whole word `root`. |
| `grep -r "TODO" ./project` | Searches recursively through files in a directory. |
| `grep -l "main" *.c` | Prints the names of files containing a match. |
| `grep -E "error|warning" file.txt` | Uses extended regular expressions to match either pattern. |

**Useful idea:** A search pattern can be a simple word or a regular expression. Regular expressions let you describe patterns rather than only exact text.

**Remember:** `grep` normally prints matching lines, not just the matching word. Use options such as `-n` or `-l` when you need extra information.

## 2. `wc` — Count lines, words, and bytes

**Meaning:** Word Count.

Counts lines, words, bytes, or characters in a file or input.

| Command | What it does |
|---|---|
| `wc file.txt` | Displays line, word, and byte counts. |
| `wc -l file.txt` | Counts lines. |
| `wc -w file.txt` | Counts words. |
| `wc -c file.txt` | Counts bytes. |
| `wc -m file.txt` | Counts characters according to the current locale. |
| `wc -l *.txt` | Counts lines in matching text files and gives a total. |

**Important:** Bytes and characters are not always the same. In UTF-8, one character can use more than one byte. Use `-c` for bytes and `-m` for characters.

## 3. `sort` — Sort lines of text

Arranges lines in a chosen order. By default, `sort` uses a lexicographical order based on the current locale; it does not automatically treat every value as a number.

| Command | What it does |
|---|---|
| `sort names.txt` | Sorts lines in the default order. |
| `sort -r names.txt` | Sorts in reverse order. |
| `sort -n numbers.txt` | Sorts values numerically. |
| `sort -u names.txt` | Sorts and removes duplicate lines. |
| `sort -k 2 data.txt` | Sorts using the second field as the sort key. |
| `sort -t, -k 2 data.csv` | Uses a comma as the field separator and sorts by the second field. |

**Remember:** Use `-n` when sorting numbers. Without it, values such as `100` and `20` may be ordered as text rather than by numeric value.

## 4. `uniq` — Find repeated or unique lines

Checks adjacent lines for duplicates. It is commonly used after `sort`, because sorting places identical lines next to each other.

| Command | What it does |
|---|---|
| `uniq names.txt` | Removes repeated adjacent lines from the output. |
| `uniq -c names.txt` | Displays each adjacent line with its repetition count. |
| `uniq -d names.txt` | Displays only lines that are repeated adjacently. |
| `uniq -u names.txt` | Displays only lines that are not repeated adjacently. |
| `sort names.txt | uniq -c` | Sorts lines first, then counts each distinct line. |

**Important:** `uniq` only compares neighbouring lines. If duplicates are separated by other lines, it will not group them unless you sort the input first.

**Common combination:**

```bash
sort names.txt | uniq -c
```

This sorts the names and then displays how many times each name appears.

## 5. `cut` — Extract selected parts

Extracts specific sections from each line. You can select characters, bytes, or fields.

| Command | What it does |
|---|---|
| `cut -c 1-5 file.txt` | Displays characters 1 through 5 from each line. |
| `cut -d: -f1 /etc/passwd` | Extracts the first colon-separated field. |
| `cut -d, -f2 data.csv` | Extracts the second comma-separated field. |
| `cut -d, -f1,3 data.csv` | Extracts the first and third fields. |
| `cut -d, -f2- data.csv` | Extracts the second field and all fields after it. |

**Understand the options:**

- `-d` sets the delimiter — the character separating fields.
- `-f` selects fields.
- `-c` selects character positions.
- `-b` selects byte positions.

**Remember:** `cut` works well with simple, consistently separated text. It is not a full CSV parser, so files containing quoted fields with embedded commas need a CSV-aware tool.

## 6. `tr` — Translate or delete characters

**Meaning:** Translate.

Reads from standard input and translates, deletes, or squeezes characters. It does not normally take a filename as an input argument; use input redirection or a pipe.

| Command | What it does |
|---|---|
| `tr 'a-z' 'A-Z' < file.txt` | Converts lowercase letters to uppercase. |
| `tr 'A-Z' 'a-z' < file.txt` | Converts uppercase letters to lowercase. |
| `tr -d '0-9' < file.txt` | Deletes digits from the input. |
| `tr -s ' ' < file.txt` | Squeezes repeated spaces into a single space. |
| `tr ' ' '\\n' < words.txt` | Replaces spaces with newline characters. |

**Useful options:**

- `-d` deletes characters from the first character set.
- `-s` squeezes repeated occurrences of translated characters.
- `-c` uses the complement of the first character set.

**Remember:** `tr` processes characters, not complete words or fields. For more complex text transformations, look at `sed` or `awk`.

## 7. `sed` — Edit text from the command line

**Meaning:** Stream Editor.

Reads text, applies editing instructions, and writes the result to standard output by default. It is useful for substitutions, selecting lines, and simple automated text changes.

| Command | What it does |
|---|---|
| `sed 's/old/new/' file.txt` | Replaces the first occurrence of `old` on each line. |
| `sed 's/old/new/g' file.txt` | Replaces every occurrence of `old` on each line. |
| `sed -n '5p' file.txt` | Prints only line 5. |
| `sed -n '2,6p' file.txt` | Prints lines 2 through 6. |
| `sed '/error/d' file.txt` | Removes lines containing `error` from the output. |
| `sed 's/[0-9]/*/g' file.txt` | Replaces each digit with an asterisk. |

**Understand the syntax:**

```bash
sed 's/old/new/g' file.txt
```

- `s` means substitute.
- `old` is the pattern to find.
- `new` is the replacement.
- `g` applies the replacement globally on each line.

**Important:** These examples print modified text; they do not change the original file. In-place editing uses `-i`, but its behaviour and backup options can vary between GNU and BSD versions. Practise on a copy before using it on important files.

## 8. `awk` — Process text by fields and patterns

`awk` is a text-processing language. It reads input line by line, splits each line into fields, and performs actions based on patterns or conditions.

By default, fields are separated by whitespace.

| Expression / Command | What it does |
|---|---|
| `awk '{print $1}' file.txt` | Prints the first field of every line. |
| `awk '{print $1, $3}' file.txt` | Prints the first and third fields. |
| `awk '{print $NF}' file.txt` | Prints the last field. |
| `awk '{print NR, $0}' file.txt` | Prints the line number and the complete line. |
| `awk -F: '{print $1}' /etc/passwd` | Uses a colon as the field separator and prints the first field. |
| `awk 'NR > 1 {print $2}' data.txt` | Prints the second field, skipping the first line. |
| `awk '{count += 1} END {print count}' file.txt` | Counts input lines. |

**Important terms:**

- `$0` — the entire current line.
- `$1`, `$2`, and so on — individual fields.
- `NF` — number of fields in the current line.
- `NR` — current record (usually line) number.
- `-F` — sets the input field separator.
- `BEGIN` — runs before input is read.
- `END` — runs after all input has been processed.

**Example:**

Suppose `marks.txt` contains:

```text
Asha 82
Ravi 91
Mina 76
```

Run:

```bash
awk '{print $1 " scored " $2}' marks.txt
```

Output:

```text
Asha scored 82
Ravi scored 91
Mina scored 76
```

**Remember:** `awk` is especially useful when you need to work with columns, calculate values, or apply conditions to lines.

---

## 9. Combining commands with pipes

Linux commands become more useful when their output is passed to another command. The pipe operator `|` sends the standard output of one command to the standard input of the next.

**Example — count repeated words in a file:**

```bash
tr ' ' '\\n' < words.txt | sort | uniq -c
```

This pipeline:

1. Converts spaces into line breaks.
2. Sorts the resulting words.
3. Counts adjacent repeated words.

**Example — find how often a message appears:**

```bash
grep -i "error" system.log | wc -l
```

This searches for lines containing `error`, ignoring case, and counts the matching lines.

**Remember:** A pipe passes output between commands. It does not automatically save the result to a file. Use `>` to write output to a file or `>>` to append it.

## 10. Choosing the right command

| Goal | Useful command |
|---|---|
| Search for matching lines | `grep` |
| Count lines, words, or bytes | `wc` |
| Arrange lines in order | `sort` |
| Count or remove adjacent duplicate lines | `uniq` |
| Extract characters or fields | `cut` |
| Translate or delete characters | `tr` |
| Make simple stream-based text edits | `sed` |
| Process fields, patterns, and calculations | `awk` |

## A beginner's learning tip

Start by understanding what each command receives as input and what it sends as output.

- Use `grep` to find information.
- Use `wc` to measure text.
- Use `sort` and `uniq` to organise repeated data.
- Use `cut` and `tr` for simple extraction and character changes.
- Use `sed` for substitutions and line-based editing.
- Use `awk` when you need to work with fields or apply logic.

Practise these commands on sample text files first. When you combine them with pipes, you begin to see how small Linux tools can solve larger text-processing tasks.

---

<p align="center">
  <strong>Find the information. Shape the text. Understand the result.</strong>
</p>
