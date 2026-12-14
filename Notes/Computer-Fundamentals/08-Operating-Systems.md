# 08 — Operating Systems

> An operating system manages computer resources and provides services that applications use.

## 1. What is an operating system?

An **operating system (OS)** is system software that manages hardware resources, provides common services to programs, and offers ways for users to interact with a computer.

Examples include Windows, Linux distributions, macOS, Android, and iOS.

The OS is not simply “the boss” of the computer: it is a collection of components and services that coordinate access to resources.

## 2. A simplified view

```mermaid
flowchart TD
    U[User] --> APP[Applications]
    APP --> OS[Operating system]
    OS --> K[Kernel and system services]
    K --> H[Hardware: CPU, RAM, storage, devices]
```

Applications generally request operating-system services rather than directly controlling all hardware themselves. Some specialized programs and drivers have different levels of access.

## 3. User interfaces

A **user interface (UI)** is the means through which a person interacts with a computer or application.

### Graphical User Interface (GUI)

A GUI uses visual elements such as windows, icons, menus, buttons, and pointers.

Examples include the Windows desktop and graphical Linux desktop environments.

### Command-Line Interface (CLI)

A CLI lets users interact by entering text commands into a command interpreter or shell.

Examples include Bash, Zsh, and PowerShell.

A terminal is an application or environment that provides access to a command-line session; the shell is the program that interprets commands.

## 4. Main responsibilities of an operating system

### 4.1 Process management

A **process** is a running instance of a program. The OS creates and manages processes, schedules CPU time, and coordinates their execution.

### 4.2 Memory management

The OS manages memory allocation and protection. It gives processes controlled access to memory and helps prevent one process from improperly accessing another process's memory.

### 4.3 File-system management

The OS provides ways to organize, name, read, write, and manage files and directories on storage devices.

### 4.4 Device and I/O management

The OS coordinates input/output operations and uses device drivers and other system components to communicate with hardware.

### 4.5 Security and access control

The OS provides mechanisms such as user accounts, permissions, process isolation, and authentication integration to help protect system resources.

### 4.6 Multitasking and scheduling

The OS schedules processes and threads so that multiple tasks can make progress. On a single CPU core, tasks may take turns; on multicore systems, some tasks can execute simultaneously.

### 4.7 Networking

The OS provides networking capabilities that allow applications to communicate over local networks and the internet.

### 4.8 User interaction

The OS supports interfaces such as graphical desktops, command-line shells, accessibility tools, and system settings.

## 5. Kernel

The **kernel** is the central component of an operating system. It typically handles:
- Process and thread scheduling
- Memory management
- System calls
- Device and I/O coordination
- Security and access-control mechanisms

Different operating systems use different kernel architectures, such as monolithic, microkernel, or hybrid designs.

## 6. Shell

A **shell** provides an interface for users and scripts to request operations from the operating system.

Examples:
- Bash
- Zsh
- PowerShell

A shell is not the kernel. It runs as a program and uses operating-system interfaces to carry out tasks.

## 7. Device drivers

Drivers provide software interfaces for hardware devices. They allow the OS to use a device without requiring every application to know its low-level hardware details.

## 8. Hardware Abstraction Layer (HAL)

A HAL hides or standardizes some hardware-specific details behind common interfaces. This can make operating-system code more portable across hardware platforms.

The implementation differs between operating systems; not all systems use a separately named HAL component.

## Key takeaway

The operating system coordinates processes, memory, files, devices, security, and networking. It provides common services that allow applications and users to work with hardware.

---
[← Previous: Software](07-Software.md) · [Next: Firmware →](09-Firmware.md)
