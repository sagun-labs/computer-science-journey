# Chapter 04 — Anatomy of a Flashlight

> A flashlight is more than a source of light. It is a simple model for understanding circuits, electrons, batteries, and the basic quantities used in electricity.

## 1. Inside a Flashlight

A typical flashlight contains:

- **Batteries** — provide the energy that drives the circuit.
- **Lightbulb** — converts electrical energy into light and heat.
- **Switch** — opens or closes the circuit.
- **Metal contacts and wires** — provide a path for electric current.
- **Case** — holds and protects the components.

The parts must be connected correctly. Having all the components is not enough; they must form a complete circuit.

## 2. What Is an Electrical Circuit?

An **electrical circuit** is a complete, continuous path through which electric current can flow.

A simple flashlight circuit can be represented as:

```text
Battery → Wire → Bulb → Switch → Battery
   ↑__________________________________|
             complete path
```

- **Closed circuit:** the path is complete, so current can flow.
- **Open circuit:** the path is broken, so current stops.

The switch controls whether the path is complete. Even a tiny gap can stop the bulb from lighting.

> **Remember:** A circuit is a loop. Current needs a complete path.

## 3. Matter and Atoms

Everything around us that has mass and occupies space is matter. Matter is made of tiny building blocks called **atoms**.

An atom contains three main subatomic particles:

| Particle | Electric charge | Location |
|---|---|---|
| Proton | Positive (+) | Nucleus |
| Neutron | Neutral (0) | Nucleus |
| Electron | Negative (−) | Regions around the nucleus |

The **nucleus** is the small, dense centre of an atom. Protons and neutrons are found there; electrons occupy regions around it.

The familiar picture of electrons travelling around a nucleus like planets around the Sun is only a simplified model. Real atoms do not look exactly like miniature solar systems.

### Atomic number and neutral atoms

- The **atomic number** of an element is the number of protons in the nucleus of each of its atoms.
- In an electrically neutral atom, the number of electrons equals the number of protons.
- If an atom gains or loses electrons, it becomes an electrically charged particle called an **ion**.

For example, lithium has atomic number 3, so every lithium atom has 3 protons. A neutral lithium atom also has 3 electrons.

## 4. Elements, Molecules, Compounds, and Mixtures

These terms describe different ways matter can be organised.

| Term | Meaning | Example |
|---|---|---|
| **Element** | A pure substance made of one type of atom | Hydrogen, oxygen, sodium |
| **Molecule** | Two or more atoms chemically bonded together | O₂, H₂O |
| **Compound** | A substance containing atoms of two or more different elements chemically combined | Water (H₂O), table salt (NaCl) |
| **Mixture** | Two or more substances physically combined, not chemically joined into one new substance | Salt water |

**Important distinction:**
- Every compound contains more than one element.
- Not every molecule is a compound. An oxygen molecule (O₂), for example, contains only oxygen atoms.
- Salt water is a mixture: salt is dissolved in water, but the two substances are not turned into a new compound.

This vocabulary helps us understand the chemical reactions that take place inside batteries.

## 5. Electric Charge and the Movement of Electrons

In a neutral atom, positive protons and negative electrons balance each other.

Under certain conditions, electrons can move from one atom or material to another:

- An object that **gains electrons** becomes negatively charged.
- An object that **loses electrons** becomes positively charged.

Protons remain in the nucleus during the ordinary charging examples discussed here; it is the electrons that move.

### Static electricity

When certain materials are rubbed together, electrons may transfer from one material to the other. This creates an imbalance of electric charge. When the charges later move to rebalance, a small spark may occur.

The word *electricity* comes from the Greek word for **amber**. Ancient observations showed that rubbing amber with materials such as wool could produce static effects.

### Lightning

Lightning is a large electrical discharge associated with a separation and imbalance of electric charges in a storm. When conditions allow, charge moves rapidly through the air.

Static sparks and lightning are examples of charge moving suddenly. The electricity in a working flashlight is different: it flows continuously around a closed circuit.

## 6. How Does a Battery Produce Electricity?

A battery contains chemicals that undergo reactions. These reactions convert **chemical energy into electrical energy**.

During operation:

1. Chemical reactions create conditions that make electrons available at the negative terminal.
2. The reactions at the positive terminal can accept electrons.
3. When a complete external circuit connects the terminals, electrons can travel through that circuit.
4. The reactions continue while the battery's chemicals can sustain them.

A battery that is not connected to a complete circuit cannot keep supplying current through an external path.

### Two batteries: series and parallel

| Arrangement | How they are connected | Combined voltage (two 1.5 V cells) |
|---|---|---:|
| **Series** | Positive end of one cell connects to the negative end of the next | 3.0 V |
| **Parallel** | Positive ends connect together, and negative ends connect together | 1.5 V |

- In **series**, the voltages add.
- In **parallel**, the voltage stays the same as one cell; the arrangement can provide greater capacity when the cells and circuit are designed for it.

## 7. Conductors and Insulators

Electricity does not travel equally easily through every material.

- A **conductor** allows electric charge to move through it relatively easily.
- An **insulator** strongly resists the movement of electric charge.

| Conductors | Insulators |
|---|---|
| Copper | Rubber |
| Silver | Plastic |
| Gold | Dry air (under ordinary conditions) |

Copper is commonly used for wires because it conducts electricity well. Rubber and plastic are often used around wires to help prevent unwanted current paths.

A material's ability to conduct electricity is related to how easily some of its electrons can move through it.

## 8. Voltage, Current, and Resistance

Three important ideas help describe what happens in a circuit.

### Voltage (V)

**Voltage** is the electrical potential difference between two points. It describes the energy available per unit of charge to drive charge around a circuit.

- Measured in **volts (V)**.
- Named after Alessandro Volta.
- A battery can have a voltage even when it is not connected to a circuit.

### Current (I)

**Current** is the rate at which electric charge flows past a point in a circuit.

- Measured in **amperes**, usually called **amps (A)**.
- One ampere means one coulomb of charge passes a point each second.

### Resistance (R)

**Resistance** is how much a component or material opposes the flow of electric current.

- Measured in **ohms (Ω)**.
- A longer wire generally has more resistance than an otherwise identical shorter wire.
- A thicker wire generally has less resistance than an otherwise identical thinner wire.

### A useful analogy

Imagine water flowing through a pipe:

| Electrical idea | Water analogy |
|---|---|
| Voltage | Water pressure |
| Current | Rate of water flow |
| Resistance | How much the pipe restricts the flow |

The analogy is useful for building intuition, but electricity is not literally water flowing through pipes.

## 9. Ohm's Law

For a component that follows Ohm's law, current is related to voltage and resistance:

$$
I = rac{V}{R}
$$

Where:

- $I$ = current, in amperes (A)
- $V$ = voltage, in volts (V)
- $R$ = resistance, in ohms (Ω)

**Example from the flashlight:**

Two 1.5 V batteries connected in series provide 3 V. If the bulb has a resistance of about 4 Ω:

$$
I = rac{3}{4} = 0.75\text{ A}
$$

So the current is 0.75 A, or 750 mA.

## 10. Short Circuits

A **short circuit** is an unintended path with very low resistance.

From Ohm's law, when resistance becomes very small, the current can become very large. This can overheat wires or damage a battery and other components.

**Safety note:** Never deliberately connect a battery's terminals directly with a wire or metal object. A short circuit can cause burns, fire, or battery damage.

A normal circuit uses components with suitable resistance to control the current.

## 11. How a Lightbulb Produces Light

In a traditional incandescent bulb, a thin wire called a **filament** is heated by the current flowing through it.

- The filament is commonly made of tungsten.
- Its electrical resistance causes it to heat up.
- Inside the bulb, the filament glows and produces light.

The bulb therefore converts electrical energy mainly into light and heat.

## 12. Electrical Power

**Power** describes how quickly energy is transferred or converted.

- Measured in **watts (W)**.
- For a simple electrical circuit:

$$
P = V \times I
$$

For the flashlight example:

$$
P = 3 \times 0.75 = 2.25\text{ W}
$$

The bulb is using electrical power at a rate of 2.25 watts.

## 13. The Switch: Open and Closed

The switch determines whether the circuit is complete.

| Switch state | Circuit | Result |
|---|---|---|
| **Closed (ON)** | Complete path | Current can flow |
| **Open (OFF)** | Broken path | Current cannot flow through the circuit |

The words can feel opposite to the way we describe a door: a **closed switch** completes the path, while an **open switch** breaks it.

This gives us a simple two-state system:

```text
CLOSED switch  →  circuit complete  →  ON
OPEN switch    →  circuit broken    →  OFF
```

## 14. Connection to Binary and Computing

A simple switch has two states: open or closed. A flashlight also has two basic states: off or on.

This is closely related to the binary ideas from the earlier chapters:

- Morse code uses two kinds of signal: dots and dashes.
- Braille uses raised and flat dots.
- A simple electrical switch has two states: open and closed.

Computers use electrical circuits containing components that can represent and manipulate two states. This chapter introduces the connection between physical electrical systems and the binary ideas that make digital computers possible.

---

## Key Takeaways

- A flashlight works only when its components form a complete circuit.
- Atoms contain protons, neutrons, and electrons.
- Ordinary electrical charging involves the movement of electrons.
- Batteries use chemical reactions to convert chemical energy into electrical energy.
- Conductors allow charge to move more easily; insulators resist that movement.
- Voltage, current, and resistance describe different aspects of a circuit.
- Ohm's law relates voltage, current, and resistance: $I = \frac{V}{R}$.
- Electrical power can be calculated with $P = V \times I$.
- An open or closed switch gives a simple two-state system, linking circuits to binary logic.

## Chapter 04 in One Picture

```text
                 BATTERY
          chemical → electrical energy
                    |
                    v
              CLOSED CIRCUIT
                    |
          +---------+---------+
          |                   |
       CURRENT             RESISTANCE
          |                   |
          +------> BULB <-----+
                    |
              light + heat

       SWITCH OPEN  →  no complete path
       SWITCH CLOSED →  complete path
```

*Notes refined from my reading of Chapter Four, “Anatomy of a Flashlight,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold.*
