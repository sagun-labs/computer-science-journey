# Reading and Viewing Files

> Learn how to display file contents, navigate long text, inspect specific sections, and edit files directly from the Linux terminal.

<p align="center">
  <strong>Read efficiently · Navigate confidently · Edit with the right tool</strong>
</p>

---

## Contents

- [1. `cat` — Display and concatenate files](#1-cat--display-and-concatenate-files)
- [2. `less` — View files interactively](#2-less--view-files-interactively)
- [3. `more` — View files page by page](#3-more--view-files-page-by-page)
- [4. `head` — Display the beginning of files](#4-head--display-the-beginning-of-files)
- [5. `tail` — Display the end of files](#5-tail--display-the-end-of-files)
- [6. `tac` — Display files in reverse](#6-tac--display-files-in-reverse)
- [7. `nl` — Number lines](#7-nl--number-lines)
- [8. Terminal text editors](#8-terminal-text-editors)
- [9. Choosing the right command](#9-choosing-the-right-command)

## 1. `cat` — Display and concatenate files

**Meaning:** Concatenate.

Displays file contents in the terminal. It can also combine the contents of multiple files and send the result somewhere else.

| Command | What it does |
|---|---|
| `cat file.txt` | Displays the contents of `file.txt`. |
| `cat file1.txt file2.txt` | Displays the contents of both files sequentially. |
| `cat file1.txt file2.txt > combined.txt` | Combines both files into `combined.txt`. |
| `cat -n file.txt` | Numbers all output lines, including blank lines. |
| `cat -b file.txt` | Numbers non-empty output lines only. |
| `cat -s file.txt` | Squeezes consecutive blank lines into a single blank line. |

**Important:** The `>` operator is shell output redirection, not a `cat` option. It creates the destination file or overwrites it if it already exists. Use `>>` to append output instead of replacing the existing contents.

**Good to know:** `cat` is useful for short files. For long files, use a pager such as `less` so that the output does not rush past the screen.

## 2. `less` — View files interactively

Displays a file in an interactive pager. You can move both forward and backward through the content without loading the entire output into your terminal at once.

| Command | What it does |
|---|---|
| `less file.txt` | Opens the file in a scrollable pager. |
| `less +G file.txt` | Opens the file at the end. |
| `less -N file.txt` | Displays line numbers. |

**Useful keys inside `less`:**

| Key | What it does |
|---|---|
| `Space` | Moves forward one screen. |
| `b` | Moves backward one screen. |
| `Enter` | Moves down one line. |
| `g` | Jumps to the beginning. |
| `G` | Jumps to the end. |
| `/` | Searches forward for text. |
| `?` | Searches backward for text. |
| `n` | Moves to the next search match. |
| `N` | Moves to the previous search match. |
| `q` | Quits the pager. |

**Remember:** `less` is especially useful for reading long configuration files, logs, and documentation.

## 3. `more` — View files page by page

Displays file contents one screen at a time. It is a simple pager that mainly moves forward through the file.

| Command | What it does |
|---|---|
| `more file.txt` | Displays the file one screen at a time. |
| `more +10 file.txt` | Starts displaying from line 10. |
| `more -d file.txt` | Displays helpful prompt instructions instead of only using a terminal bell. |

**Useful keys inside `more`:**

| Key | What it does |
|---|---|
| `Space` | Moves forward one screen. |
| `Enter` | Moves forward one line. |
| `b` | Moves backward one screen on supported implementations and terminals. |
| `/` | Searches forward for text. |
| `q` | Quits the pager. |

**Good to know:** Unlike `less`, `more` traditionally offers more limited backward navigation. For everyday interactive reading, `less` is generally more flexible.

## 4. `head` — Display the beginning of files

Displays the first part of a file. By default, it prints the first 10 lines.

| Command | What it does |
|---|---|
| `head file.txt` | Displays the first 10 lines. |
| `head -n 20 file.txt` | Displays the first 20 lines. |
| `head -c 100 file.txt` | Displays the first 100 bytes. |

**Remember:** Lines and bytes are different. A byte count does not necessarily correspond to the same number of visible characters, especially in UTF-8 text.

## 5. `tail` — Display the end of files

Displays the last part of a file. By default, it prints the last 10 lines. It is especially useful when checking the newest entries in log files.

| Command | What it does |
|---|---|
| `tail file.txt` | Displays the last 10 lines. |
| `tail -n 20 file.txt` | Displays the last 20 lines. |
| `tail -n 5 file.txt` | Displays the last 5 lines. |
| `tail -c 100 file.txt` | Displays the last 100 bytes. |
| `tail -f logfile.txt` | Keeps the file open and displays new lines as they are added. |

**Remember:** `head` shows the beginning of a file, while `tail` shows the end. The `-f` option is useful for monitoring a log while it is being updated. Press `Ctrl + C` to stop following the file.

## 6. `tac` — Display files in reverse

**Meaning:** `cat` written backwards.

Displays input records in reverse order. By default, a record is a line, so the last line appears first.

| Command | What it does |
|---|---|
| `tac file.txt` | Displays the file's lines from last to first. |
| `tac -s "---" file.txt` | Uses `---` as the record separator instead of the default newline separator. |

**Good to know:** `tac` reverses the order of records; it does not reverse the characters inside each line.

## 7. `nl` — Number lines

**Meaning:** Number Lines.

Reads a file and adds line numbers to its output. By default, `nl` numbers non-empty lines in the body section.

| Command | What it does |
|---|---|
| `nl file.txt` | Numbers non-empty body lines by default. |
| `nl -ba file.txt` | Numbers all body lines, including blank lines. |
| `nl -w 3 file.txt` | Sets the line-number field width to 3 characters. |

**Important:** `nl` has separate page sections (header, body, and footer). Its default numbering behaviour applies to the body section. The `-b a` option tells it to number all body lines.

---

## 8. Terminal text editors

A text editor lets you create and modify files instead of only viewing their contents. Linux provides several terminal-based editors, each with a different workflow.

### `nano` — Simple terminal text editor

A beginner-friendly, modeless terminal editor. You can type directly into the file without switching between editing modes.

| Command / Shortcut | What it does |
|---|---|
| `nano file.txt` | Opens the file or creates it if it does not exist. |
| `Ctrl + O` | Writes (saves) the file; press Enter to confirm the filename. |
| `Ctrl + X` | Exits Nano. |
| `Ctrl + W` | Searches for text. |
| `Ctrl + K` | Cuts the current line. |
| `Ctrl + U` | Pastes (uncuts) previously cut text. |

**Remember:** Nano displays many of its shortcuts at the bottom of the editor. In its shortcut notation, `^` means the Ctrl key.

### `vim` — Vi Improved

A modal terminal text editor. Its modes separate typing text from issuing editing commands.

| Command / Shortcut | What it does |
|---|---|
| `vim file.txt` | Opens the file or creates it when saved if it does not exist. |
| `i` | Enters Insert mode so you can type text. |
| `Esc` | Returns to Normal mode. |
| `:w` | Saves changes. |
| `:q` | Quits Vim if there are no unsaved changes. |
| `:q!` | Quits without saving changes. |
| `:wq` | Saves changes and quits. |
| `dd` | Deletes the current line in Normal mode. |
| `u` | Undoes the last change in Normal mode. |

**Understanding Vim modes:**

- **Normal mode:** Navigate and run editing commands.
- **Insert mode:** Type and edit text.
- **Command-line mode:** Enter commands such as `:w`, `:q`, and `:wq`.

**Remember:** Press `Esc` before entering Vim commands such as `:wq`.

### `nvim` — Neovim

Neovim is a modern fork of Vim. It retains Vim's modal editing approach and adds extensibility, including Lua-based configuration and built-in language-server support.

| Command / Shortcut | What it does |
|---|---|
| `nvim file.txt` | Opens the file or creates it when saved if it does not exist. |
| `i` / `Esc` / `:wq` | Uses the same core modes and commands as Vim. |
| `:checkhealth` | Checks Neovim configuration and available components, providers, and integrations. |
| `:terminal` | Opens an interactive terminal buffer inside Neovim. |

**Good to know:** Neovim shares many commands with Vim, so the Vim fundamentals are useful when learning Neovim. Some features and configuration details differ.

### `emacs` — GNU Emacs

GNU Emacs is an extensible text editor with a large set of built-in features and customisation options.

| Command / Shortcut | What it does |
|---|---|
| `emacs file.txt` | Opens the file or creates it if it does not exist. |
| `emacs -nw file.txt` | Opens Emacs inside the terminal without a graphical window. |
| `Ctrl + X`, then `Ctrl + S` | Saves the current file. |
| `Ctrl + X`, then `Ctrl + C` | Exits Emacs. |
| `Ctrl + S` | Searches forward for text. |
| `Ctrl + G` | Cancels the current command or prompt. |
| `Ctrl + /` | Undoes the last change in the usual editing context. |

**Remember:** Emacs shortcuts often use key sequences. For example, `Ctrl + X` followed by `Ctrl + S` means press the first combination, release it, and then press the second.

---

## 9. Choosing the right command

You do not need to use every command for every file. Choose based on what you want to do.

| Goal | Useful command |
|---|---|
| Quickly display a short file | `cat` |
| Read a long file and move in both directions | `less` |
| View a file page by page | `more` |
| Inspect the beginning of a file | `head` |
| Inspect the end of a file or follow new log entries | `tail` |
| Display records in reverse order | `tac` |
| Add line numbers to output | `nl` |
| Make a quick terminal edit | `nano` |
| Use modal editing | `vim` or `nvim` |
| Use an extensible editing environment | `emacs` |

## A beginner's learning tip

Start with the commands you will use most often:

- Use `cat` for short files.
- Use `less` for long files.
- Use `head` when you only need the beginning.
- Use `nano` or `vim` when you need to edit.

Practise opening, reading, saving, and closing a test file. Understanding the difference between viewing a file and editing it is an important part of working comfortably in the Linux terminal.

---

<p align="center">
  <strong>Read carefully. Edit deliberately. Understand your tools.</strong>
</p>
