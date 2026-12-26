# Chapter 06 — Telegraphs and Relays

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Telegraphs and Relays

---

## 1. Samuel Morse and the Telegraph

**Samuel Finley Breese Morse (1791–1872)** is best known for the telegraph and the code that carries his name.

Before the telegraph, long-distance communication was slow. People could communicate instantly only within the distance their voices or visual signals could reach. Messages sent over greater distances usually travelled by horses, trains, or ships.

Earlier systems tried to overcome this problem with visual signals, such as people waving flags from hilltops. The electrical telegraph introduced a different idea:

> **An action at one end of a wire can cause an event at the other end.**

Morse began experimenting with the electrical telegraph in 1832. A public demonstration took place on **May 24, 1844**, when a message was successfully sent between Washington, D.C., and Baltimore.

## 2. The Principle of Electromagnetism

The telegraph needed a way to turn an electrical signal into physical movement. Morse used **electromagnetism**.

An **electromagnet** is created by wrapping insulated wire around an iron core and passing electric current through the wire.

- When current flows through the coil, it produces a magnetic field.
- The iron core becomes magnetised and can attract nearby iron or steel.
- When the current stops, the core loses most of its magnetism.

This gives us a way to control movement electrically: switch the current on, and the electromagnet attracts metal; switch the current off, and the attraction disappears.

### Basic electromagnet

```text
       Battery
      +       -
      |       |
      |     [Coil]
   Switch      |
      |     Iron core
      └────────┘

Current through the coil → magnetic field
No current               → magnetism disappears
```

The electromagnet is the foundation of the telegraph receiver and, later, the relay.

## 3. The Telegraph Key

A **telegraph key** is a manually operated switch used to send electrical signals.

The operator presses and releases its lever to make and break the circuit.

- **Short press** — sends a dot.
- **Long press** — sends a dash.
- **Release** — interrupts the current.

The operator can therefore send Morse code by controlling how long the circuit remains closed.

The key is essentially a switch designed to be operated quickly and repeatedly.

## 4. The Telegraph Receiver: From a Pen to a Sounder

At the receiving station, the incoming current activates an electromagnet.

Morse's early receiver used the electromagnet to move a pen. A mechanism pulled paper through the device, and the pen marked the paper as it moved. The marks could then be read and translated into Morse code.

Telegraph operators discovered that they could recognise the signals by listening to the mechanism. The paper-and-pen arrangement was eventually replaced by a simpler device called a **sounder**.

### How a sounder works

A telegraph sounder contains an electromagnet and a movable metal bar.

1. Current reaches the electromagnet.
2. The electromagnet attracts the movable bar.
3. The bar moves and makes a **click**.
4. When the current stops, the bar returns to its resting position and makes a **clack**.

The timing of these sounds represents Morse code:

- A quick click and clack represents a dot.
- A longer interval represents a dash.

The receiver can listen to the clicks and clacks instead of reading marks on paper.

## 5. Connecting Two Telegraph Stations

A basic telegraph system needs:

- **Telegraph key** — controls the outgoing signal.
- **Battery** — supplies electrical energy.
- **Connecting wire** — carries the signal.
- **Sounder** — receives the signal and produces movement and sound.
- **Return path** — completes the electrical circuit.

When the sender presses the key, current flows through the circuit and activates the receiver's electromagnet. Releasing the key interrupts the current.

This is similar to the electrical communication system from Chapter 5, but the receiver is now an electromagnetic sounder instead of a lightbulb.

### Using the Earth as the return path

The two stations do not always need two connecting wires. In the arrangement described in the book, one wire connects the stations while the **Earth provides the return path**.

Each station has an earth connection. The circuit is completed through the connecting wire, the receiving equipment, and the Earth return path.

This is the same general idea introduced in Chapter 5: the Earth can serve as part of an electrical circuit.

## 6. The Problem: Long-Distance Telegraph Lines

As Chapter 5 explained, longer wires have greater resistance. This makes it harder to maintain enough current at the receiving station.

Telegraph systems could use higher voltages and suitable wires, but the signal still could not be sent indefinitely over one continuous line.

A human operator could solve this by receiving a message at an intermediate station and sending it again from there. This is a **manual relay system**:

```text
Station A
   |
   |  Incoming signal
   v
Intermediate operator
   |
   |  Operator sends the message again
   v
Station B
```

At first, the operator might write down the complete message before sending it again. With practice, the operator could listen and retransmit the message while receiving it.

But this still requires a person at every intermediate station.

Could the equipment do this automatically?

## 7. The Idea Behind an Electrical Relay

The important observation is that the sounder's metal bar moves whenever the incoming signal activates its electromagnet.

If that movement could operate another switch, the incoming signal could control a new electrical circuit.

That is the basic idea of a **relay**.

A **relay** is an electrically controlled switch. Instead of a person moving the switch by hand, an incoming electrical signal activates an electromagnet, which moves a contact and opens or closes another circuit.

### Main parts of a simple relay

- **Electromagnet coil** — receives the incoming electrical signal.
- **Iron core** — becomes magnetised when current flows through the coil.
- **Movable metal contact** — moves when attracted by the electromagnet.
- **Electrical contacts** — connect or disconnect the outgoing circuit.

### How the relay operates

**When there is no incoming current:**

- The electromagnet is not activated.
- The movable contact stays in its resting position.
- The outgoing circuit is open in the arrangement shown in the book.

**When incoming current activates the electromagnet:**

- The iron core becomes magnetised.
- The electromagnet attracts the movable metal contact.
- The contact closes the outgoing circuit.
- Current from a separate supply can flow to the next device.

When the incoming current stops, the contact returns to its resting position and the outgoing circuit opens again.

```text
             INCOMING SIGNAL
                    |
                    v
              Electromagnet
                    |
             attracts contact
                    |
                    v
             Switch changes state
                    |
                    v
             OUTGOING CIRCUIT
             receives fresh current
```

The incoming signal controls the relay, while the outgoing circuit uses its own electrical supply.

## 8. How a Relay Strengthens a Signal

A relay does not simply make the original current travel farther. Instead, it uses the incoming signal to control a separate circuit.

The process is:

1. A weak incoming current activates the relay's electromagnet.
2. The electromagnet moves the relay's contact.
3. The contact connects a separate battery or power supply to the outgoing line.
4. The outgoing circuit receives a fresh electrical signal.

The incoming current only needs to operate the relay. The outgoing current is supplied by the separate circuit.

This is why a relay can be described as strengthening or **amplifying** a weak signal.

### Signal path

```text
Weak incoming signal
        |
        v
  Relay electromagnet
        |
        v
  Mechanically moves
  an electrical contact
        |
        v
  Separate power supply
        |
        v
Strong outgoing signal
```

A relay station can therefore receive a signal from one section of a telegraph line and send a fresh signal into the next section.

## 9. The Relay's Connection to Computers

The most important idea is not only that relays helped telegraph messages travel long distances.

A relay is a **switch controlled by electricity rather than by a person's hand**.

That makes it possible to build systems in which one electrical signal controls another electrical circuit. By connecting many relays, we can create more complex switching arrangements.

This is an important step toward understanding computer hardware:

- A simple switch has two states.
- An electrical signal can control a switch.
- A relay can use one circuit to control another.
- Many controlled switches can be connected to build larger systems.

The relay is one of the historical devices that helps explain how electrical switching can become the foundation of computing.

## 10. Key Takeaways

- Samuel Morse is best known for the electrical telegraph and Morse code.
- An electromagnet becomes magnetic when current flows through a coil around an iron core.
- A telegraph key is a manually operated switch that sends dots and dashes.
- A sounder uses an electromagnet to produce clicks and clacks.
- The Earth can provide the return path in a suitable telegraph circuit.
- Long wires have resistance, which limits how far a signal can travel reliably.
- A manual relay station receives and retransmits a message.
- An electrical relay is a switch operated by an electromagnet.
- The incoming signal controls the relay, while a separate supply provides the outgoing current.
- Relays show how electrical signals can control other electrical circuits.

## 11. Core Concept

**A relay is a switch controlled by an electrical signal.**

It allows a weak incoming signal to control a separate circuit that produces a fresh outgoing signal. This made long-distance telegraph communication more practical and introduced an important building block for electrical computing.

---

<p align="center">
  <sub>Chapter 06 · Telegraphs and Relays · <em>Learning by understanding, not memorising.</em></sub>
</p>

*Notes refined from my reading of Chapter Six, “Telegraphs and Relays,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold.*
