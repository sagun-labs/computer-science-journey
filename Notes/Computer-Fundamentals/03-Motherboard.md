# 03 — The Motherboard

> The motherboard is the main circuit board that connects and coordinates many of a computer's components.

## 1. What is a motherboard?

A **motherboard** (also called the mainboard or system board) is a printed circuit board (PCB) that provides electrical connections and communication pathways for the CPU, memory, storage, expansion devices, and other hardware.

It does not make every component communicate through one single chip. Some connections are direct, while others pass through controllers and interfaces.

## 2. A simplified motherboard layout

```mermaid
flowchart TB
    CPU[CPU socket] <--> RAM[Memory slots]
    CPU <--> CHIP[Chipset / platform controller]
    CPU <--> PCIE[PCIe expansion slots]
    CHIP <--> SATA[SATA / additional I/O]
    CHIP <--> M2[M.2 storage]
    CHIP <--> USB[USB and other I/O]
    CHIP <--> NET[Network / audio controllers]
    PWR[Power connectors] --> CPU
    PWR --> CHIP
```

<caption>Conceptual diagram only. Actual layouts and connection paths vary by platform and motherboard.</caption>

## 3. Main motherboard components

### 3.1 CPU socket

The **CPU socket** is the connector that holds a compatible processor and provides electrical connections between the CPU and motherboard.

Socket designs differ by processor family and generation.

- **LGA (Land Grid Array):** contact pins are in the socket; the processor has flat contact pads.
- **PGA (Pin Grid Array):** pins are on the processor and fit into socket holes.
- Some modern designs use other contact arrangements.

Do not assume all Intel processors use LGA or all AMD processors use PGA; both companies' socket designs have changed over time.

### 3.2 Chipset and platform controller

The **chipset** provides or manages various I/O capabilities and connections, such as USB, storage, and expansion connectivity.

Older PC architectures often used two major chipset components:
- **Northbridge:** traditionally handled high-speed communication such as memory and graphics connections.
- **Southbridge:** traditionally handled slower I/O such as USB, audio, and storage interfaces.

In many modern systems, memory-controller and primary PCIe functions are integrated into the CPU. The remaining chipset is often called the **Platform Controller Hub (PCH)** on Intel platforms. AMD uses its own platform terminology and designs.

### 3.3 RAM slots (DIMM slots)

DIMM means **Dual In-line Memory Module**. DIMM slots connect desktop memory modules to the motherboard.

- Slots are arranged into memory channels according to the motherboard and CPU design.
- Two correctly installed modules may enable dual-channel operation on a dual-channel platform.
- Four slots do **not** automatically mean quad-channel memory. Channel count is determined by the memory controller and platform.
- Follow the motherboard manual for the recommended slot arrangement.

### 3.4 Power connectors

- **24-pin ATX:** supplies the motherboard's main power.
- **4-pin / 8-pin CPU power (often EPS12V):** supplies power to the CPU voltage-regulation circuitry.

The power supply unit (PSU) converts wall power into the DC power used by computer components.

### 3.5 PCI Express (PCIe) slots

**PCI Express** is a high-speed serial interface used to connect expansion devices.

Common physical slot sizes include:
- x1
- x4
- x8
- x16

The number indicates the slot's physical lane capacity, but the electrical lane count can differ. A slot that looks like x16 may be wired for fewer lanes.

Examples of PCIe devices include graphics cards, network adapters, capture cards, and storage expansion cards. The required bandwidth depends on the device; not every graphics card needs a full x16 electrical connection.

### 3.6 SATA connectors

**SATA** stands for Serial ATA (Serial Advanced Technology Attachment). It is an interface commonly used to connect storage drives.

A typical SATA data connection uses a 7-pin cable. A separate 15-pin SATA power connector supplies electrical power to the drive.

SATA revisions have different transfer-rate limits. Actual performance depends on the drive and controller.

### 3.7 M.2 slots

**M.2** is a compact form factor for internal expansion devices. It is commonly used for SSDs and wireless cards.

An M.2 storage drive may use:
- SATA protocol, or
- PCIe with the NVMe protocol.

M.2 is not itself a protocol and is not simply another name for PCIe. Check the motherboard specifications to determine which M.2 types and protocols a slot supports.

### 3.8 Rear I/O ports

Common rear motherboard connections include:
- USB ports
- Audio jacks
- Ethernet (LAN) port
- Video outputs, if supported by the installed processor and motherboard
- PS/2 ports on some boards
- Wi-Fi antenna connectors on boards with wireless networking

Video ports on the motherboard only work when the system's graphics solution supports them.

### 3.9 Onboard audio

An onboard audio codec and related circuitry convert digital audio data into signals that can be sent to headphones or speakers. Microphone inputs convert incoming analog signals for digital processing.

### 3.10 USB headers

Internal USB headers connect case front-panel USB ports and certain internal accessories to the motherboard. Different headers support different USB generations and connector shapes.

### 3.11 Integrated graphics

Integrated graphics (iGPU) is a graphics processor built into a CPU or, in some older designs, another chipset component. It can produce display output without a separate graphics card.

Many integrated GPUs use system RAM rather than dedicated VRAM.

### 3.12 Front-panel headers

These small pins connect case controls and indicators to the motherboard, commonly including:
- Power switch
- Reset switch
- Power LED
- Drive activity LED
- Front-panel audio and USB connectors (usually separate headers)

The motherboard manual shows the correct pin arrangement.

### 3.13 CMOS battery and real-time clock

The small coin-cell battery on many desktop motherboards helps maintain the **real-time clock** and, on some designs, settings stored in battery-backed CMOS memory when the computer is unplugged.

It does not store the BIOS/UEFI firmware itself. Modern firmware settings are generally stored in non-volatile memory.

### 3.14 BIOS / UEFI firmware storage

A motherboard contains non-volatile flash memory that stores system firmware. This firmware initializes hardware and starts the boot process.

- **BIOS:** Basic Input/Output System, the name associated with older PC firmware.
- **UEFI:** Unified Extensible Firmware Interface, the modern firmware interface used by most current PCs.

UEFI is not simply a chip; it is a firmware interface specification implemented by the system firmware.

### 3.15 Voltage Regulator Module (VRM)

The **VRM** converts power from the PSU into the low, stable voltages required by the CPU and other components.

Common VRM elements include:
- **MOSFETs / power stages:** switch electrical power.
- **Inductors (chokes):** help smooth current.
- **Capacitors:** help filter and stabilize voltage.
- **PWM controller:** controls switching to regulate output.

VRM designs vary; not every board uses the same component arrangement.

### 3.16 Heatsinks

A heatsink is a metal component designed to transfer heat away from an electronic component and spread it over a larger surface. Airflow from fans then carries heat away.

Some motherboards use heatsinks for VRMs, chipsets, and M.2 SSDs.

### 3.17 Trusted Platform Module (TPM)

A **TPM** is a security component that can securely store cryptographic keys and support platform security features such as measured boot and device encryption.

It may be implemented as a dedicated physical chip or through firmware-based technology, depending on the platform.

### 3.18 Diagnostic LEDs and POST indicators

Some motherboards include status LEDs, numeric displays, or beep-code support to help identify hardware initialization problems during startup. The meaning of each indicator depends on the motherboard manual.

### 3.19 Printed Circuit Board (PCB)

The motherboard is built on a PCB, which mechanically supports components and provides copper pathways that connect them electrically.

Many PCBs use fiberglass-based materials such as FR-4. Motherboards may have multiple conductive layers separated by insulating material.

## Key takeaway

The motherboard is the connection platform for a computer. Its sockets, slots, controllers, power circuitry, and firmware support allow compatible components to work together.

---
[← Previous: Hardware](02-Computer-Hardware.md) · [Next: Processing Components →](04-Processing-Components.md)
