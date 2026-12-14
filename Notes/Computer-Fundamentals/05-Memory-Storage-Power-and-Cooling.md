# 05 — Memory, Storage, Power and Cooling

> Understand where a computer keeps active data, how it saves files, and how it receives and manages electrical power and heat.

## 1. Memory and storage are different

**Memory** usually refers to fast working space used while the computer is operating. **Storage** keeps data for longer periods, including when power is off.

```mermaid
flowchart TD
    CPU[CPU] <--> CACHE[CPU cache]
    CACHE <--> RAM[Main memory: RAM]
    RAM <--> SSD[(Long-term storage: SSD / HDD)]
```

This is a simplified view of the memory hierarchy. Real systems include additional levels and controllers.

## 2. Random Access Memory (RAM)

**RAM** is working memory that holds data and instructions currently needed by running programs.

Main system RAM is generally **volatile**: its contents are lost when power is removed.

### Types of RAM

| Type | Description / common use |
|---|---|
| SRAM | Very fast memory commonly used for CPU cache; does not need periodic refresh |
| DRAM | Requires periodic refreshing; commonly used as main system memory |
| DDR4 | A generation of Double Data Rate synchronous DRAM |
| DDR5 | A newer DDR generation with changes to speed, organization, and power management |
| LPDDR | Low-power DDR memory commonly used in mobile and compact devices |
| ECC memory | Memory with error-correction capability; commonly used in servers and workstations |

DDR4 and DDR5 are generations of DRAM technology, while SRAM and DRAM describe different memory cell designs. ECC describes an error-correction capability, not a separate memory cell type.

## 3. Read-Only Memory (ROM) and non-volatile memory

**ROM** originally refers to memory designed to be read rather than routinely rewritten. In modern computers, firmware is commonly stored in rewritable non-volatile flash memory.

- **Volatile memory:** requires power to retain its contents (for example, normal DRAM).
- **Non-volatile memory:** retains stored data without power (for example, flash memory).

Firmware storage is not the same as main RAM. During startup, firmware uses memory and hardware resources to initialize the system.

## 4. Storage devices

### Hard Disk Drive (HDD)

An HDD stores data magnetically on rotating platters. Read/write heads access data on the disk.

- Often offers large capacity at a lower cost per gigabyte.
- Has moving mechanical parts.
- Generally has higher access latency than an SSD.

### Solid-State Drive (SSD)

An SSD stores data in flash memory and has no spinning disks.

- Usually much faster at accessing data than an HDD.
- Has no moving mechanical parts.
- Common interfaces include SATA and PCIe/NVMe.

### Hybrid drive (SSHD)

A solid-state hybrid drive combines a hard disk with a smaller flash cache. The flash portion may keep frequently used data to improve responsiveness. These drives are less common today than separate HDDs and SSDs.

### Flash storage

Examples include:
- USB flash drives
- SD and microSD memory cards
- Embedded flash storage

### Cloud storage

Cloud storage keeps data on remote systems accessed over a network, usually the internet.

It enables access from multiple devices, but depends on network availability, service policies, account security, and the provider's infrastructure.

## 5. Power Supply Unit (PSU)

The **Power Supply Unit (PSU)** converts alternating current (**AC**) from a wall outlet into regulated direct-current (**DC**) power used by computer components.

It supplies suitable power through connectors to the motherboard, CPU, GPU, and storage devices.

A PSU also includes protection features against certain electrical faults. The exact protections vary by model.

### Common PSU terms

- **ATX PSU:** a common desktop power-supply form factor and standard family.
- **Modular PSU:** allows some or all power cables to be detached.
- **Non-modular PSU:** cables are permanently attached.
- **Semi-modular PSU:** some cables are fixed and others detachable.
- **SMPS:** Switched-Mode Power Supply; a power-conversion design used in modern PC PSUs. It is not a separate cable type or simply another PSU form factor.

## 6. Cooling systems

Computer components generate heat while operating. Cooling systems move heat away from components and help keep temperatures within safe operating limits.

Without adequate cooling, components may reduce performance through thermal throttling, become unstable, or suffer damage.

### Common cooling methods

- **Air cooling:** heatsinks transfer heat to air, and fans move that air through the case.
- **Liquid cooling:** a liquid carries heat from a component to a radiator, where fans release it into the air.
- **Passive cooling:** uses heatsinks and natural airflow without a dedicated fan.

### Basic airflow concept

```mermaid
flowchart LR
    A[Cool air enters case] --> B[Air moves across components]
    B --> C[Heated air leaves case]
```

Good airflow depends on case design, fan placement, dust control, and component layout.

## Quick comparison

| Component | Main purpose |
|---|---|
| RAM | Holds active data and instructions |
| ROM / flash firmware memory | Retains firmware without power |
| HDD / SSD | Stores files and applications long-term |
| PSU | Converts and distributes electrical power |
| Cooling system | Removes heat from components |

## Key takeaway

RAM provides fast temporary working space; storage keeps data for later. The PSU supplies regulated power, while cooling systems help components operate within safe temperature limits.

---
[← Previous: Processing Components](04-Processing-Components.md) · [Next: Binary and Data Representation →](06-Binary-and-Data-Representation.md)
