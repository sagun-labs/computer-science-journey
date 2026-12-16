# Creating, Removing, and Managing Files

> Learn how Linux creates directories, handles files, copies data, moves entries, and connects files through links.

<p align="center">
  <strong>Create carefully · Manage confidently · Understand what changes on disk</strong>
</p>

---

## Contents

- [1. Understanding directory entries and inodes](#1-understanding-directory-entries-and-inodes)
- [2. `mkdir` — Create directories](#2-mkdir--create-directories)
- [3. `touch` — Create files and update timestamps](#3-touch--create-files-and-update-timestamps)
- [4. `rmdir` — Remove empty directories](#4-rmdir--remove-empty-directories)
- [5. `rm` — Remove files and directories](#5-rm--remove-files-and-directories)
- [6. `cp` — Copy files and directories](#6-cp--copy-files-and-directories)
- [7. `mv` — Move or rename files and directories](#7-mv--move-or-rename-files-and-directories)
- [8. `ln` — Create links](#8-ln--create-links)
- [9. Important safety notes](#9-important-safety-notes)

## 1. Understanding directory entries and inodes

Before using file-management commands, it helps to understand how Linux represents files.

- A **directory** is a special type of file that stores directory entries.
- A **directory entry** associates a filename with an inode number.
- An **inode** stores information about a filesystem object, such as its type, permissions, ownership, timestamps, and references to its data.
- The filename itself is stored in the directory entry, not inside the inode.

A simplified view:

```text
Directory entry
  "notes.txt" ──────> inode
                       ├── File metadata
                       └── References to file data
```

The exact on-disk implementation depends on the filesystem, but this model helps explain links and deletion.

**Why this matters:** A filename is a name used to reach an inode. Removing a directory entry does not always mean the underlying data becomes immediately unavailable. For example, a hard link may still refer to the same inode.

## 2. `mkdir` — Create directories

**Meaning:** Make Directory.

Creates one or more directories.

| Command | What it does |
|---|---|
| `mkdir dir` | Creates a directory named `dir`. |
| `mkdir dir1 dir2` | Creates two directories in the current location. |
| `mkdir -p dir/subdir` | Creates the parent directory and nested directory as needed. |
| `mkdir -m 755 dir` | Creates `dir` with the requested permission mode, subject to system permission rules and the umask. |
| `mkdir -v dir` | Prints a message for each directory created. |

**Important:** Without `-p`, the parent directory must already exist. The `-p` option also avoids an error when the requested directory already exists.

## 3. `touch` — Create files and update timestamps

Creates an empty file if it does not exist, or updates timestamps if it already exists.

| Command | What it does |
|---|---|
| `touch notes.txt` | Creates an empty file, or updates its access and modification timestamps. |
| `touch file1.txt file2.txt` | Creates multiple empty files if they do not exist. |
| `touch -c notes.txt` | Does not create the file if it is missing. |
| `touch -a notes.txt` | Updates the access timestamp (atime). |
| `touch -m notes.txt` | Updates the modification timestamp (mtime). |

**Timestamp basics**

- **Access time (atime):** Records when file content was last accessed, subject to filesystem and mount options.
- **Modification time (mtime):** Records when file content was last modified.
- **Change time (ctime):** Records when inode metadata last changed. It is not a file-creation timestamp.

By default, `touch` updates both access and modification timestamps. It does not change the file's contents.

## 4. `rmdir` — Remove empty directories

**Meaning:** Remove Directory.

Removes directories only when they are empty.

| Command | What it does |
|---|---|
| `rmdir dir` | Removes the empty directory `dir`. |
| `rmdir -p dir/subdir` | Removes the specified empty directory and then attempts to remove its empty parent directories. |
| `rmdir -v dir` | Prints a message for each directory removed. |

**Remember:** `rmdir` will not remove a directory that contains files or other directories. Use it when you specifically want empty-directory removal.

## 5. `rm` — Remove files and directories

**Meaning:** Remove.

Removes directory entries for files and, with the appropriate option, directories.

| Command | What it does |
|---|---|
| `rm notes.txt` | Removes the file entry named `notes.txt`. |
| `rm -i notes.txt` | Prompts before each removal. |
| `rm -f notes.txt` | Ignores missing files and does not prompt. |
| `rm -r folder` | Removes a directory and its contents recursively. |
| `rm -d folder` | Removes an empty directory. |
| `rm -v notes.txt` | Prints what is being removed. |

**Important:** `rm` normally does not move items to a desktop Trash folder. Recursive removal can delete many files, so check the path carefully before running it. The `-f` option suppresses prompts; it does not make a command safer.

## 6. `cp` — Copy files and directories

**Meaning:** Copy.

Creates a copy of a file or directory at a destination.

| Command | What it does |
|---|---|
| `cp file.txt file-copy.txt` | Copies a file to a new filename. |
| `cp file.txt /home/` | Copies the file into `/home/`. |
| `cp -r folder backup/` | Copies a directory and its contents recursively. |
| `cp -i file.txt backup/` | Prompts before overwriting a destination file. |
| `cp -v file.txt backup/` | Displays what is being copied. |
| `cp -u file.txt backup/` | Copies when the destination is missing or the source is newer. |

**Good to know:** If the destination name already exists, `cp` can overwrite it unless an option such as `-i` prevents that. The `-r` option is needed when copying directories; GNU `cp -a` is another option when preserving attributes and symbolic links is important.

## 7. `mv` — Move or rename files and directories

**Meaning:** Move.

Moves a file or directory to another location. It is also commonly used to rename items.

| Command | What it does |
|---|---|
| `mv file.txt /home/` | Moves the file into `/home/`. |
| `mv old.txt new.txt` | Renames `old.txt` to `new.txt`. |
| `mv folder /home/` | Moves the directory into `/home/`. |
| `mv -i file.txt backup/` | Prompts before overwriting a destination. |
| `mv -n file.txt backup/` | Does not overwrite an existing destination. |
| `mv -v file.txt backup/` | Displays what is being moved. |

**Good to know:** A move within the same filesystem is generally performed by changing directory entries. Moving across filesystems may require copying the data and then removing the original entry.

## 8. `ln` — Create links

**Meaning:** Link.

Creates another name or path that refers to a filesystem object.

Linux commonly uses two kinds of links: **hard links** and **symbolic links**.

### Hard links

A hard link is another directory entry that refers to the same inode as the original name.

| Command | What it does |
|---|---|
| `ln file.txt hardlink.txt` | Creates a hard link named `hardlink.txt` to the same inode as `file.txt`. |
| `ln -v file.txt hardlink.txt` | Creates the hard link and reports the operation. |

**Key points:**

- Both names refer to the same underlying file data and inode.
- Changes made through one name are visible through the other.
- Removing one name does not remove the file data while another hard link still refers to that inode.
- Hard links generally cannot be created for directories and cannot cross filesystem boundaries.

### Symbolic links (soft links)

A symbolic link is a separate filesystem object that stores a path to another file or directory.

| Command | What it does |
|---|---|
| `ln -s target.txt symlink.txt` | Creates a symbolic link named `symlink.txt` pointing to `target.txt`. |
| `ln -sf target.txt symlink.txt` | Forces replacement of an existing destination path when permitted, then creates the symbolic link. |
| `ln -sv target.txt symlink.txt` | Creates the symbolic link and displays the operation. |

**Key points:**

- A symbolic link has its own inode.
- It can point to a file or directory.
- It can point across filesystem boundaries.
- If its target is moved or removed, the link may become a **dangling link**.

### Hard link vs. symbolic link

| Feature | Hard link | Symbolic link |
|---|---|---|
| Refers to | The same inode | A stored pathname |
| Separate inode | No | Yes |
| Can point to directories | Normally no | Yes |
| Can cross filesystems | No | Yes |
| Can become dangling if target name is removed | No, while another hard link remains | Yes |

## 9. Important safety notes

File-management commands can make permanent changes. Build the habit of checking before you act.

- Use `pwd` and `ls` to confirm your current location and the target.
- Be especially careful with `rm -r` and `rm -f`.
- Use interactive options such as `rm -i`, `cp -i`, and `mv -i` when you want confirmation.
- Remember that a trailing slash or an unexpected destination path can change what a command acts on.
- Practise with test files and directories rather than important data.

---

<p align="center">
  <strong>Create with intention. Verify your paths. Manage files safely.</strong>
</p>
