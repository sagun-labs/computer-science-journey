# Navigating the Linux Filesystem

> Learn where you are, explore directories, move around, and find files — one command at a time.

<p align="center">
  <strong>Know your location · Explore your folders · Find what you need</strong>
</p>

---

## Contents

- [1. `pwd` — Where am I?](#1-pwd--where-am-i)
- [2. `ls` — What's here?](#2-ls--whats-here)
- [3. `cd` — Move between directories](#3-cd--move-between-directories)
- [4. `tree` — See the folder structure](#4-tree--see-the-folder-structure)
- [5. `find` — Search from a directory](#5-find--search-from-a-directory)
- [6. `locate` — Search the file database](#6-locate--search-the-file-database)
- [A beginner's learning tip](#a-beginners-learning-tip)

## 1. `pwd` — Where am I?

**Meaning:** Print Working Directory.

Displays the absolute path of your current working directory — the directory your shell is currently working in.

| Command | What it does |
|---|---|
| `pwd` | Prints the current directory path. |
| `pwd -L` | Prints the logical path, preserving symbolic-link names when possible. |
| `pwd -P` | Prints the physical path, resolving symbolic links. |

**Remember:** `-L` means *logical*; `-P` means *physical*. This is useful when you enter a directory through a symbolic link.

## 2. `ls` — What's here?

**Meaning:** List.

Lists the files and directories inside a location. If you do not specify a location, it lists the current directory.

| Command | What it does |
|---|---|
| `ls` | Lists visible files and directories. |
| `ls -l` | Shows a detailed, long listing. |
| `ls -a` | Includes hidden entries (names beginning with a dot). |
| `ls -la` | Shows a detailed listing, including hidden entries. |
| `ls -lh` | Uses human-readable file sizes in a long listing. |
| `ls -lt` | Sorts the long listing by modification time, newest first. |
| `ls -1` | Shows one entry per line. |
| `ls -R` | Lists directories recursively, including their subdirectories. |
| `ls -lS` | Shows a long listing sorted by file size, largest first. |
| `ls -lhs` | Shows a long listing with file sizes in blocks and human-readable size units; it does **not** sort by size. |

**Useful detail:** Hidden files usually begin with a dot, such as `.bashrc`. Use `ls -a` to see them.

## 3. `cd` — Move between directories

**Meaning:** Change Directory.

Changes your current working directory.

| Command | What it does |
|---|---|
| `cd` | Moves to your home directory. |
| `cd ~` | Also moves to your home directory. |
| `cd ~/notes` | Moves to the `notes` directory inside your home directory. |
| `cd ..` | Moves up one directory level. |
| `cd ../..` | Moves up two directory levels. |
| `cd -` | Returns to the previous working directory. |
| `cd /` | Moves to the filesystem root directory. |

**Path basics**

- An **absolute path** starts from the filesystem root, such as `/home/user/notes`.
- A **relative path** starts from your current directory, such as `notes` or `../Downloads`.
- `~` is shorthand for your home directory.

## 4. `tree` — See the folder structure

Displays files and directories in an indented, tree-like layout. It may need to be installed separately on some distributions.

| Command | What it does |
|---|---|
| `tree` | Displays the directory tree from the current location. |
| `tree -d` | Shows directories only. |
| `tree -a` | Includes hidden files and directories. |
| `tree -h` | Displays file sizes in a human-readable format. |
| `tree -f` | Prints the path for each entry. |

**Tip:** Try `tree -L 2` to limit the display to two directory levels. This helps keep large directory trees readable.

## 5. `find` — Search from a directory

Searches directory trees for files or directories that match conditions you specify. It searches from the starting location you provide.

| Command | What it does |
|---|---|
| `find . -name "*.md"` | Finds Markdown files below the current directory. The name match is case-sensitive. |
| `find . -iname "*note*"` | Finds names containing “note”, ignoring letter case. |
| `find . -type f` | Finds regular files only. |
| `find . -type d` | Finds directories only. |
| `find . -type f -size +10M` | Finds regular files larger than 10 MiB. |
| `find . -type f -mtime -7` | Finds regular files modified within roughly the last seven 24-hour periods. |
| `find . -empty` | Finds empty files and empty directories. |

**Important:** The quotes in `"*.md"` stop the shell from expanding the wildcard before `find` receives it.

## 6. `locate` — Search the file database

Finds paths by searching a database of file names and locations. It can be much faster than scanning directories with `find`, but its results depend on how recently the database was updated.

| Command | What it does |
|---|---|
| `locate notes` | Lists indexed paths containing “notes”. |
| `locate -i notes` | Searches without distinguishing uppercase and lowercase letters. |
| `locate -b notes` | Matches the search term against the basename (the final file or directory name). |
| `locate -c notes` | Prints the number of matching paths. |
| `locate -n 10 notes` | Shows at most the first 10 matches. |
| `locate -e notes` | Shows only matches that currently exist on disk. |

**Good to know:** `locate` may not find a newly created file until its database is refreshed. On systems using `plocate` or `mlocate`, database updates are commonly handled by a scheduled service or an administrator command.

---

## A beginner's learning tip

You do **not** need to memorise every option at the beginning.

Start by understanding what each command is for:

- `pwd` — identify your current location.
- `ls` — inspect what is inside a directory.
- `cd` — move to another directory.
- `tree` — understand a directory's structure.
- `find` — search the filesystem from a chosen starting point.
- `locate` — quickly search an indexed list of paths.

Use the commands regularly, look up options when you need them, and build familiarity through practice. Understanding the purpose of a command matters more than memorising every flag.

---

<p align="center">
  <strong>Explore carefully. Learn consistently. Build confidence one command at a time.</strong>
</p>
