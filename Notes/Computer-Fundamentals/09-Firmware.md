# 09 — Firmware

> Firmware is low-level software closely connected to a hardware device. It helps the device start, operate, and provide its basic functions.

## 1. What is firmware?

**Firmware** is software stored in non-volatile memory and designed to control or support a hardware device.

It is commonly stored in flash memory, though the storage technology depends on the device.

Examples include firmware in:
- Motherboards
- SSDs and hard drives
- Routers
- Printers
- Cameras
- Microcontrollers and embedded devices

Firmware is not necessarily impossible to update. Many devices support firmware updates that fix bugs, improve compatibility, or address security issues.

## 2. Firmware, software, and hardware

| Term | What it means | Example |
|---|---|---|
| Hardware | Physical electronic components | CPU, motherboard, SSD |
| Firmware | Low-level software associated with a device | UEFI firmware, router firmware |
| Operating system | Software that manages system resources and provides services | Windows, Linux |
| Application | Software used to perform a task | Browser, text editor |

```mermaid
flowchart TD
    APP[Applications] --> OS[Operating system]
    OS --> FW[Firmware and device interfaces]
    FW --> HW[Hardware]
```

<caption>This is a conceptual relationship, not a strict call path for every operation. Operating systems and drivers also communicate with hardware through multiple interfaces.</caption>

## 3. BIOS and UEFI

### BIOS

**BIOS** stands for Basic Input/Output System. It refers to the traditional firmware interface used by older IBM PC-compatible systems.

### UEFI

**UEFI** stands for Unified Extensible Firmware Interface. It is the modern firmware interface used by most current PCs.

UEFI supports modern boot features and is designed to replace the limitations of traditional BIOS interfaces. People often say “BIOS” informally when they mean the motherboard's firmware setup screen, even on UEFI systems.

## 4. What happens when a computer starts?

A simplified startup sequence looks like this:

```mermaid
flowchart TD
    A[Power is applied] --> B[CPU begins executing firmware]
    B --> C[Hardware initialization and checks]
    C --> D[Find a bootable device]
    D --> E[Start the bootloader]
    E --> F[Load the operating system]
    F --> G[OS initializes services and devices]
    G --> H[Login screen or user environment]
```

The exact process differs between firmware types, operating systems, and device designs.

### POST

**POST** stands for Power-On Self-Test. It is a set of startup checks and initialization steps used to detect or report certain hardware problems.

POST indicators, beep codes, or diagnostic LEDs can help identify issues, but their meanings are motherboard-specific.

## 5. Embedded firmware

Many devices use firmware to perform dedicated tasks. Some devices run firmware directly on a microcontroller; others run a small operating system as well.

Examples:
- A washing machine controller manages wash cycles.
- A router firmware manages networking functions.
- A car control module runs software for a specific vehicle function.
- A smartwatch uses firmware and software to manage sensors and device functions.

Some embedded systems have strict timing requirements and may use a real-time operating system.

## 6. Firmware updates

Firmware updates can:
- Fix bugs and reliability problems.
- Improve hardware compatibility.
- Add or change features.
- Address security vulnerabilities.

Updates should come from the device manufacturer or another trusted source and follow the device's documented process. An interrupted or incorrect update can make a device unusable.

## 7. Firmware security

Firmware is an important part of a device's security because it runs close to the hardware and may operate before the main operating system starts.

Security concerns can include:
- Vulnerabilities in firmware code.
- Weak or missing update-verification mechanisms.
- Outdated firmware.
- Unauthorized changes to device firmware.
- Poorly protected configuration and boot settings.

Security measures include signed firmware updates, Secure Boot where supported, TPM-backed measurements, strong device configuration, and timely vendor updates.

Firmware is not automatically a “hacker goldmine,” but it is an important area for defensive security research because problems at this layer can affect the trustworthiness of the entire system.

## Key takeaway

Firmware provides low-level control for hardware. On PCs, motherboard firmware initializes the platform and begins the boot process, allowing the operating system to load.

---
[← Previous: Operating Systems](08-Operating-Systems.md) · [Back to contents](README.md)
