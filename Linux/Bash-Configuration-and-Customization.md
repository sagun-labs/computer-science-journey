# Bash Configuration and Customization

> Learn how Bash starts, where its configuration is stored, and how to customise your terminal with aliases and environment variables.

<p align="center">
  <strong>Understand Bash · Configure your shell · Work comfortably</strong>
</p>

---

## Contents

- [1. What is Bash?](#1-what-is-bash)
- [2. What is `.bashrc`?](#2-what-is-bashrc)
- [3. Bash configuration files](#3-bash-configuration-files)
- [4. Creating aliases](#4-creating-aliases)
- [5. Making aliases permanent](#5-making-aliases-permanent)
- [6. Environment customization](#6-environment-customization)
- [7. Safe `.bashrc` customization](#7-safe-bashrc-customization)
- [8. Useful commands](#8-useful-commands)

## 1. What is Bash?

**Bash** stands for **Bourne Again Shell**. It is a command-line shell that reads commands, interprets them, and asks the operating system to run programs.

Bash is commonly used on Linux systems. It provides features such as:

- Running commands and programs.
- Working with variables.
- Using aliases and functions.
- Combining commands with pipes and redirection.
- Running shell scripts.
- Customising the command-line environment.

**Remember:** The terminal is the interface where you interact with a shell. Bash is one type of shell; other shells include Zsh, Fish, and Dash.

To check which shell is currently running:

```bash
echo "$SHELL"
```

This usually displays your configured login shell. To identify the current Bash process, you can use:

```bash
ps -p $$ -o comm=
```

## 2. What is `.bashrc`?

`.bashrc` is a hidden configuration file in your home directory. Bash reads it when starting an interactive, non-login shell.

It is commonly used to store personal shell settings, such as:

- Aliases.
- Shell functions.
- Prompt customisation.
- Environment variables for interactive sessions.
- Other interactive Bash settings.

The file is located at:

```text
~/.bashrc
```

The `~` symbol represents your home directory. For example, if your home directory is `/home/sagun`, then `~/.bashrc` refers to `/home/sagun/.bashrc`.

To view the file:

```bash
less ~/.bashrc
```

To edit it with Nano:

```bash
nano ~/.bashrc
```

**Important:** `.bashrc` is a configuration file, not a command. You edit it to change how interactive Bash sessions behave.

## 3. Bash configuration files

Bash can read different configuration files depending on how it is started.

| File | Purpose |
|---|---|
| `~/.bashrc` | User configuration for interactive, non-login Bash shells. |
| `~/.bash_profile` | User login-shell configuration when this file exists. |
| `~/.bash_login` | Another possible login configuration file, checked if `.bash_profile` is absent. |
| `~/.profile` | General user login configuration, commonly used by login environments. |
| `/etc/profile` | System-wide login-shell configuration. |
| `/etc/bash.bashrc` | System-wide interactive Bash configuration on many Debian-based distributions, including Ubuntu. |

### Login and interactive shells

A **login shell** is started as part of a login session. An **interactive shell** is one where you type commands and receive a prompt.

These are different properties: a shell can be interactive, login, both, or neither.

For Bash:

- Login shells read the first available user login file from `.bash_profile`, `.bash_login`, or `.profile` (and system login configuration such as `/etc/profile`).
- Interactive non-login shells read `.bashrc`.
- Many Linux user configurations arrange for the login file to load `.bashrc`, so interactive settings are available after login.

On Ubuntu, `~/.profile` commonly checks for and loads `~/.bashrc` when the shell is Bash.

**Remember:** For everyday interactive customisation, `.bashrc` is usually the file you will edit.

## 4. Creating aliases

An **alias** is a shortcut for a command or command sequence. It can save typing when you repeatedly use the same command.

### Basic syntax

```bash
alias name='command'
```

- `alias` creates the shortcut.
- `name` is the shortcut you choose.
- The text inside the quotes is the command that runs.

### Examples

| Alias | What it does |
|---|---|
| `alias ll='ls -lah'` | Lists files, including hidden ones, in a detailed format. |
| `alias la='ls -A'` | Lists entries including hidden ones, except `.` and `..`. |
| `alias grep='grep --color=auto'` | Enables colour for matching text when supported. |
| `alias cls='clear'` | Uses `cls` as a shortcut for clearing the terminal. |

Create an alias directly in the terminal:

```bash
alias ll='ls -lah'
```

Now run:

```bash
ll
```

Bash executes the command associated with that alias.

**Important:** An alias created directly in the terminal normally lasts only for the current shell session. It will not automatically be available in a new terminal window.

### Viewing and removing aliases

| Command | What it does |
|---|---|
| `alias` | Displays currently defined aliases. |
| `alias ll` | Displays the definition of the `ll` alias. |
| `unalias ll` | Removes the `ll` alias from the current shell. |
| `unalias -a` | Removes all aliases from the current shell. |

## 5. Making aliases permanent

To keep an alias available in future interactive Bash sessions, add it to `~/.bashrc`.

### Step 1 — Open the configuration file

```bash
nano ~/.bashrc
```

### Step 2 — Add your aliases

You can place them near the end of the file:

```bash
# Personal aliases
alias ll='ls -lah'
alias la='ls -A'
alias cls='clear'
alias grep='grep --color=auto'
```

### Step 3 — Save the file

In Nano:

1. Press `Ctrl + O` to save.
2. Press `Enter` to confirm the filename.
3. Press `Ctrl + X` to exit.

### Step 4 — Reload the configuration

Run:

```bash
source ~/.bashrc
```

This reads the file into the current Bash session, so you do not need to close and reopen the terminal.

You can now use your aliases:

```bash
ll
la
cls
```

**Remember:** Saving `.bashrc` changes the file. Running `source ~/.bashrc` loads those changes into the current shell.

## 6. Environment customization

Bash can use **environment variables** to store settings that programs and child processes can read.

An environment variable has a name and a value.

### Viewing environment variables

| Command | What it does |
|---|---|
| `printenv` | Displays environment variables. |
| `printenv HOME` | Displays the value of the `HOME` variable. |
| `echo "$USER"` | Displays the current username stored in `USER`. |
| `echo "$PATH"` | Displays the directories Bash searches for executable commands. |
| `env` | Displays the environment passed to the command. |

### Setting a variable

```bash
EDITOR=nano
```

This creates a shell variable in the current shell. To make it available to child processes, export it:

```bash
export EDITOR=nano
```

To make a setting available in future interactive Bash sessions, you can add the export line to `~/.bashrc`:

```bash
export EDITOR=nano
```

### Customising the command prompt

The Bash prompt is controlled by the `PS1` variable. It determines what the shell displays before you type a command.

For example:

```bash
PS1='\u@\h:\w\$ '
```

Common prompt escape sequences include:

| Sequence | Meaning |
|---|---|
| `\u` | Current username. |
| `\h` | Hostname up to the first dot. |
| `\w` | Current working directory. |
| `\W` | Basename of the current working directory. |
| `\$` | Displays `$` for a normal user and `#` for root. |

To keep a prompt setting, add the `PS1` assignment to `~/.bashrc`.

**Remember:** Environment variables and prompt settings affect the shell environment. Keep changes understandable so you can identify and undo them later.

## 7. Safe `.bashrc` customization

Your `.bashrc` runs when an interactive Bash shell starts. A mistake in this file can make new terminal sessions confusing or difficult to use.

Follow these practices before changing it.

### 1. Create a backup

Before editing the file, make a copy:

```bash
cp ~/.bashrc ~/.bashrc.backup
```

The backup gives you a known copy of the previous configuration.

### 2. Read before changing

Inspect the existing file:

```bash
less ~/.bashrc
```

Do not replace the whole file just to add a few aliases. Add your settings in a clearly labelled section.

### 3. Make small changes

Add one or two settings at a time. Open a new terminal or reload the file to check that the changes behave as expected.

### 4. Check Bash syntax

Before loading a modified configuration, check it for syntax errors:

```bash
bash -n ~/.bashrc
```

If Bash reports no syntax errors, the check completes without printing an error message. This checks syntax; it does not guarantee that every command or setting will behave as intended.

### 5. Avoid commands you do not understand

Be careful with configuration lines that:

- Run downloaded scripts automatically.
- Change important system settings.
- Modify the `PATH` without a clear reason.
- Delete or overwrite files.
- Run commands with elevated privileges.

Only add commands you understand and actually need.

### 6. Restore the backup if necessary

If your changes cause problems, you can restore the backup:

```bash
cp ~/.bashrc.backup ~/.bashrc
```

Then start a fresh terminal session or load the restored file:

```bash
source ~/.bashrc
```

**Important:** Do not edit system-wide configuration files such as `/etc/profile` or `/etc/bash.bashrc` for ordinary personal customisation. Start with your own `~/.bashrc`.

## 8. Useful commands

| Command | Purpose |
|---|---|
| `echo "$SHELL"` | Displays the configured login shell. |
| `ps -p $$ -o comm=` | Shows the current shell process name. |
| `less ~/.bashrc` | Reads the Bash configuration file. |
| `nano ~/.bashrc` | Edits the Bash configuration file. |
| `alias` | Lists current aliases. |
| `unalias name` | Removes a selected alias. |
| `source ~/.bashrc` | Loads the configuration into the current shell. |
| `bash -n ~/.bashrc` | Checks the file for Bash syntax errors. |
| `cp ~/.bashrc ~/.bashrc.backup` | Creates a backup copy. |

---

## A beginner's learning tip

Start by understanding what Bash does and when `.bashrc` is read. Then create a few simple aliases, make them permanent, and practise changing one environment variable.

Keep your configuration small and readable. A useful shell setup is one you understand and can maintain.

---

<p align="center">
  <strong>Configure carefully. Keep it simple. Understand your shell.</strong>
</p>
