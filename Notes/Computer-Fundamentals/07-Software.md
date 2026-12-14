# 07 — Software

> Hardware provides the physical machinery. Software provides the instructions that tell the machinery what to do.

## 1. What is software?

**Software** is the collection of programs, instructions, and related data that a computer uses to perform tasks.

Software is not a physical component like a CPU or RAM module. It is stored as digital data and executed by hardware.

Examples include operating systems, web browsers, games, code editors, and device-control programs.

## 2. Main categories of software

A useful high-level classification is:

```mermaid
flowchart TD
    S[Software] --> SYS[System software]
    S --> APP[Application software]
    SYS --> OS[Operating systems]
    SYS --> DR[Device drivers and system utilities]
    APP --> GEN[General-purpose applications]
    APP --> SPEC[Special-purpose applications]
    S --> EMB[Embedded software]
    S --> MID[Middleware]
```

These categories can overlap. For example, embedded software may be system software for a device.

## 3. System software

**System software** helps operate the computer and provides a platform for applications. It manages hardware resources and supports the execution of other programs.

Examples include:
- Operating systems
- Device drivers
- System utilities
- Firmware (which is closely related to system software but is often treated separately)

### Kernel

The **kernel** is the core part of an operating system. It manages important resources and provides controlled services to programs.

### Shell

A **shell** is a program that provides a way for users or scripts to interact with the operating system. A command-line shell accepts text commands; graphical environments provide other interaction methods.

A shell is not always the same thing as the kernel. It runs as a program and requests operating-system services.

### Device drivers

A **device driver** is software that allows an operating system to communicate with and control a hardware device through a defined interface.

Examples include drivers for graphics, audio, printers, and network adapters.

### Hardware Abstraction Layer (HAL)

A **Hardware Abstraction Layer** provides a layer of abstraction between parts of an operating system and hardware-specific details. It can help operating-system components work across different hardware platforms.

The exact design and role of a HAL vary by operating system.

## 4. Application software

**Application software** helps users perform tasks.

Examples:
- Web browsers
- Word processors
- Image editors
- Media players
- Games
- Code editors

## 5. Utility software

**Utility software** helps maintain, protect, configure, or manage a computer system.

Examples include:
- Backup tools
- Disk-management tools
- Antivirus and security tools
- File archivers
- Diagnostic utilities

A utility is usually a type of application or system-support program; it is not necessarily a separate layer of software.

## 6. Embedded software

**Embedded software** runs inside a device designed to perform a particular function. Such devices may contain a small computer or microcontroller.

Examples include software in:
- Washing machines
- Cars
- Routers
- Smartwatches
- Elevators
- Industrial control systems

Embedded software may run an operating system, a real-time operating system, or no general-purpose OS at all.

## 7. Middleware

**Middleware** is software that helps different applications, services, or systems communicate and work together.

Examples include message brokers, application servers, and software that connects an application to a database or remote service.

## 8. Firmware

**Firmware** is low-level software stored in non-volatile memory and closely associated with a hardware device. It helps initialize, control, or provide basic functionality for that device.

Firmware is explored in more detail in [Chapter 09 — Firmware](09-Firmware.md).

## Key takeaway

Software is the set of instructions and programs that make computer hardware useful. System software supports the computer itself, while application software helps users accomplish tasks.

---
[← Previous: Binary and Data Representation](06-Binary-and-Data-Representation.md) · [Next: Operating Systems →](08-Operating-Systems.md)
