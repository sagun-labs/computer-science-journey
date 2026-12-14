# Introduction to Linux

> **The foundation of the Linux command line, system tools, and the wider Linux ecosystem.**

<p align="center"><strong>LINUX</strong> &nbsp;·&nbsp; Kernel &nbsp;·&nbsp; Distributions &nbsp;·&nbsp; Shell</p>

---

## Contents
- [1. What is Linux?](#1-what-is-linux)
- [2. Linux distributions](#2-linux-distributions)
- [3. The Linux kernel](#3-the-linux-kernel)
- [4. Shell and terminal](#4-shell-and-terminal)
- [5. Bash](#5-bash)
- [6. Setting up a Linux environment](#6-setting-up-a-linux-environment)
- [7. Linux learning roadmap](#7-linux-learning-roadmap)

## 1. What is Linux?

**Linux is a free and open-source, Unix-like operating-system kernel** created by **Linus Torvalds** and first released in **1991**.

In everyday conversation, people often use *Linux* to mean a complete operating system built around the Linux kernel. Technically, the kernel is only the core; a complete Linux operating system also includes system tools, libraries, applications, and other components.

### Why is Linux important?
- **Open source:** Its source code can be studied, modified, and redistributed under its licence.
- **Customizable:** Distributions can be configured for different needs, from minimal systems to full desktop environments.
- **Multi-user and permission-based:** User accounts and permissions help control access to files and system resources.
- **Flexible:** Linux can run on devices with very different hardware capabilities.
- **Widely used:** Linux-based systems power many web servers, cloud platforms, supercomputers, Android devices, routers, embedded systems, and developer workstations.

> **Remember:** Linux is technically the kernel. A Linux distribution combines it with the tools and software needed to form a complete operating system.

## 2. Linux distributions

A **Linux distribution** (often called a *distro*) is a complete operating-system package made by combining the Linux kernel with system tools, libraries, software, and a package manager.

Different distributions make different choices. Some prioritize stability and long-term support; others focus on newer software, a small footprint, or a particular use case.

### Common distribution models

| Model | How it works | Examples |
|---|---|---|
| **Point release / LTS** | Software is organized into releases. LTS versions receive support and updates for a longer period. | Ubuntu LTS, Debian, Rocky Linux |
| **Rolling release** | Updates arrive continuously, rather than waiting for a new major-version release. | Arch Linux, openSUSE Tumbleweed |
| **Specialized / minimal** | Designed around a particular purpose, such as small container images or security testing. This describes a use case, not a release schedule. | Alpine Linux, Kali Linux |

> **Remember:** These categories are not all mutually exclusive. A distribution can be specialized and also follow a rolling-release model.

## 3. The Linux kernel

The **Linux kernel** is the core component of a Linux-based operating system. It acts as the intermediary between software and computer hardware, such as the CPU, memory, storage, and connected devices.

### What does the kernel manage?

| Responsibility | What it means |
|---|---|
| **Process scheduling** | Shares CPU time among processes and threads. |
| **Memory management** | Manages physical memory and virtual memory. |
| **Filesystems** | Provides interfaces that let software work with filesystems and stored data. |
| **Networking** | Handles core network operations and communication. |
| **Device drivers** | Provides software interfaces for hardware devices. |

### Kernel space and user space
- **Kernel space:** The privileged environment where the kernel performs core operating-system work.
- **User space:** The environment where ordinary applications and many system programs run with restricted privileges.

Applications request services from the kernel through **system calls**. This controlled interface allows programs to request operations such as reading files or creating processes without directly managing hardware.

The kernel also supports **loadable kernel modules**. These allow supported functionality, such as certain drivers, to be loaded or unloaded while the system is running.

## 4. Shell and terminal

The **terminal** and the **shell** work together, but they are not the same thing.

> **Terminal = the interface you interact with.**  
> **Shell = the program that interprets your commands.**

### Terminal
A **terminal emulator** is an application that provides a text-based interface. It displays output and sends your keyboard input to a shell.

Examples include GNOME Terminal, Konsole, Alacritty, and Kitty. Linux also provides virtual text consoles, commonly called **TTYs**.

### Shell
A **shell** is a command-line interpreter. It reads commands, processes features such as variables and wildcards, and starts programs or scripts.

Examples include **Bash**, **Zsh**, and **Fish**.

### What happens when you enter a command?
1. You type a command in the terminal.
2. The terminal sends your input to the shell.
3. The shell interprets the command and starts the requested program when appropriate.
4. The program runs and produces output.
5. The terminal displays that output.

**A terminal does not normally interpret Linux commands itself; the shell does that job.**

## 5. Bash

**Bash** stands for **Bourne Again SHell**. It is a widely used command-line shell on Linux.

Bash reads and interprets commands, starts programs, supports shell scripting, and provides features that help automate repetitive tasks.

### What can Bash do?
- Run commands interactively in a terminal.
- Execute saved shell scripts, commonly using the .sh extension.
- Work with variables, conditions, loops, functions, and command-line arguments.
- Connect commands using pipes and redirection.
- Customize the command-line environment.

### Login and non-login shells
A **login shell** starts a login session. It reads the applicable login startup files to initialize that session.

A **non-login shell** starts within an existing session, such as a new terminal window or a shell launched from another program. It does not read login startup files in the same way.

Bash also distinguishes **interactive** shells (where a user can enter commands) from **non-interactive** shells (often used to run scripts). Login status and interactive status are separate properties.

## 6. Setting up a Linux environment

There are several ways to start using Linux. Choose an environment that fits your computer and learning goals.

| Option | What it does | Useful when |
|---|---|---|
| **Ubuntu** | Installs Linux as a main operating system or alongside another OS. | You want a full Linux desktop. |
| **WSL** | Runs a Linux environment directly on Windows. | You use Windows and want Linux tools without dual-booting. |
| **VirtualBox** | Runs another operating system inside a virtual machine. | You want an isolated environment for experiments. |
| **Browser-based terminal** | Provides a terminal through a web browser. | You want to practise basic commands without installing Linux. |

### Useful links
- [Download Ubuntu Desktop](https://ubuntu.com/download/desktop)
- [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [LinuxOnTab](https://linuxontab.com/)
- [Webminal](https://www.webminal.org/)

> **Note:** Browser-based terminals may have limited features or storage. They are useful for basic practice, but may not replace a Linux environment on your own computer.

## 7. Linux learning roadmap

The roadmap below outlines the topics covered in this learning journey.

1. Understanding Linux
2. Navigating the filesystem
3. Creating, removing, and managing files
4. Reading and viewing files
5. Searching and processing text
6. Understanding files and directories
7. Bash configuration and customization
8. Bash fundamentals
9. Streams, redirection, and pipes
10. Permissions and ownership
11. Package management
12. Users and groups
13. Resource monitoring
14. System logs
15. Networking fundamentals
16. Remote management
17. File transfer
18. Archiving and compression

---

<p align="center">
<strong>Learn the fundamentals. Practise the commands. Understand the system.</strong><br>
<sub>One concept at a time.</sub>
</p>
