# 04 — Processing Components

> Learn how the CPU executes instructions and how the GPU handles highly parallel workloads such as graphics.

## 1. Central Processing Unit (CPU)

The **Central Processing Unit (CPU)** is a general-purpose processor that executes program instructions and coordinates many operations in a computer.

It performs arithmetic, logic, control, and data-movement operations. Calling it the “brain” is a useful analogy, but the computer works through cooperation between many components.

### A simplified instruction cycle

```mermaid
flowchart LR
    A[Fetch instruction] --> B[Decode instruction]
    B --> C[Execute operation]
    C --> D[Store / write result]
    D --> A
```

The exact execution process in modern CPUs is more complex, but fetch, decode, and execute are useful foundational stages.

## 2. Important CPU components

### 2.1 Control Unit (CU)

The **Control Unit** coordinates instruction execution. It interprets instruction information and directs control signals and data movement among CPU components.

It helps coordinate operations; it does not independently perform every calculation.

### 2.2 Arithmetic Logic Unit (ALU)

The **Arithmetic Logic Unit** performs arithmetic and logical operations, such as addition, subtraction, comparisons, and Boolean operations.

Modern CPUs may contain multiple execution units rather than one single ALU.

### 2.3 Registers

**Registers** are very small, very fast storage locations inside the CPU. They hold values such as operands, intermediate results, instruction information, and addresses needed during execution.

Examples include:
- General-purpose registers
- Program counter / instruction pointer
- Stack pointer
- Status or flags register

### 2.4 Cache memory

CPU cache is small, high-speed memory that stores copies of data and instructions the CPU may need soon. It reduces the need to wait for slower main memory.

Common cache levels:

| Level | General description |
|---|---|
| L1 | Usually the smallest and fastest; often private to a core |
| L2 | Usually larger than L1 and slower |
| L3 | Often larger and may be shared among CPU cores |

Cache size, layout, and sharing vary by processor design.

### 2.5 Clock

The CPU clock provides timing signals that help coordinate operations. Clock frequency is commonly measured in hertz (Hz), often gigahertz (GHz).

A higher clock frequency does not automatically mean a CPU is faster: architecture, instructions per cycle, core count, cache, power limits, and workload all matter.

### 2.6 Buses and interconnects

A **bus** or interconnect is a communication pathway that carries data, addresses, or control information between components.

Traditional bus categories:

| Type | Role |
|---|---|
| Data bus | Carries data values |
| Address bus | Identifies a location or device being accessed |
| Control bus | Carries control and coordination signals |

These are useful conceptual categories. Modern systems use a mixture of point-to-point links and more advanced interconnects, and signal direction depends on the specific interface.

## 3. CPU cores and threads

- A **CPU core** is an independent processing unit within a processor.
- A **thread** is a sequence of instructions scheduled for execution.
- Some CPUs support simultaneous multithreading (SMT), allowing a physical core to maintain and execute work from more than one hardware thread.

More cores can help with workloads that can run in parallel, but do not guarantee faster performance for every program.

## 4. Graphics Processing Unit (GPU)

A **Graphics Processing Unit (GPU)** is a processor designed to perform many operations in parallel. GPUs are especially useful for graphics and other workloads that can be divided into many similar tasks.

Common uses include:
- Rendering 2D and 3D graphics
- Video processing and playback acceleration
- Scientific and numerical computing
- Machine-learning workloads
- Parallel data processing

The CPU and GPU have different strengths. The CPU is designed for flexible, low-latency execution; the GPU is designed for high-throughput parallel work.

## 5. Types of GPU

### Integrated GPU

An **integrated GPU** is built into a processor or system-on-chip. It commonly shares system memory and is suitable for everyday display and graphics tasks.

### Dedicated GPU

A **dedicated GPU** is a separate graphics processor, often installed on an expansion card. It usually has its own video memory (VRAM) and cooling system.

## 6. Main GPU components

- **GPU chip:** contains the processing units and control logic.
- **Shader / compute cores:** perform graphics and parallel computations. Names and designs differ across manufacturers.
- **VRAM:** stores graphics data such as textures, frame buffers, and other working data.
- **Cooling system:** fans, heatsinks, and sometimes liquid cooling help remove heat.
- **Power circuitry:** supplies stable power to the GPU.

## 7. CPU and GPU compared

| CPU | GPU |
|---|---|
| General-purpose processor | Specialized for parallel workloads |
| Usually fewer, more complex cores | Often many smaller processing units |
| Strong at varied and sequential tasks | Strong at many similar operations at once |
| Runs operating-system and application instructions | Accelerates graphics and parallel computation |

## Key takeaway

The CPU executes general program instructions and coordinates work. The GPU accelerates graphics and other highly parallel tasks. They work together rather than replacing one another.

---
[← Previous: Motherboard](03-Motherboard.md) · [Next: Memory and Storage →](05-Memory-Storage-Power-and-Cooling.md)
