# CS301 – Chapter 7 Notes: Building a Computing Device

These are my personal notes on Chapter 7 of *Introduction to Programming in Java* (Sedgewick and Wayne), focusing on how to build a computer from simple logical components.

---

## Big picture

- The goal of the chapter is to show how a real computer can be assembled out of:
  1. Bits and Boolean logic  
  2. Logic gates  
  3. Combinational circuits  
  4. Sequential circuits with memory  
  5. Full digital devices like CPUs and memory

- This builds directly on Chapter 6 (TOY machine) by answering:  
  **How would you actually wire up a physical device that behaves like the TOY model?**

```mermaid
flowchart LR
  bits[Bits & Boolean logic]
  gates[Logic gates]
  comb[Combinational circuits]
  seq[Sequential circuits]
  arch[CPU + memory + I/O]

  bits --> gates --> comb --> seq --> arch
```

---

## 7.1 Boolean Logic

### 7.1.1 Boolean functions and basic operators

- A **Boolean function** maps one or more input bits to a single output bit.
- Inputs and outputs live in the set {0, 1} (or {false, true}).
- Classic one– and two–input functions:
  - **NOT**: flips a single bit (0 becomes 1, 1 becomes 0).
  - **AND**: output is 1 only when all inputs are 1.
  - **OR**: output is 1 if at least one input is 1.
  - **XOR**: output is 1 when inputs are different.

You can define any Boolean function as a table that lists the output for every possible input combination.

### 7.1.2 Truth tables

- A **truth table** is a systematic way to specify a Boolean function:
  - One column per input variable.
  - One row for each possible pattern of input bits.
  - A final column that shows the function’s output for that row.
- If there are **n** input variables, there are **2ⁿ** rows.  
  Example:
  - 1 variable → 2 rows  
  - 2 variables → 4 rows  
  - 3 variables → 8 rows, etc.

Truth tables are the main bridge between abstract Boolean functions and actual gate-level designs.

### 7.1.3 Boolean algebra

- **Boolean algebra** is the system for manipulating expressions built out of:
  - Boolean variables (x, y, z, …)
  - Operators such as AND, OR, NOT
- Many familiar algebra rules carry over in adapted form:
  - Identity laws, commutative laws, associative laws, distributive laws.
  - Complement and double complement (x AND NOT x is always 0, NOT (NOT x) is x).
- **De Morgan’s laws** are especially important:
  - Negation of an AND turns into OR of negations.
  - Negation of an OR turns into AND of negations.

Boolean algebra gives you a toolkit for simplifying or transforming logical expressions, which translates directly into simpler, cheaper circuits.

### 7.1.4 Boolean algebra in Java

Two main ways Boolean logic shows up in Java:

1. **Boolean type and logical operators**
   - Values: `true` and `false`
   - Operators: `&&` (and), `||` (or), `!` (not)
   - These operate on logical conditions in `if`, `while`, etc.

2. **Bitwise operators on integers**
   - Operate on each bit of integer types independently.
   - Operators: `&` (bitwise and), `|` (bitwise or), `~` (bitwise not), `^` (bitwise xor)
   - Useful when you treat integers as bit patterns, for example for masks, flags, or simple digital logic simulations.

### 7.1.5 Boolean functions of many variables

- As the number of inputs grows, the number of different possible Boolean functions grows extremely fast:
  - 3 variables → 2⁸ = 256 different Boolean functions.
  - 4 variables → 2¹⁶ = 65,536 functions.
  - 5 variables → 2³² functions, and so on.
- Multi-input AND and OR generalize naturally:
  - AND of many variables is 1 when all of them are 1.
  - OR of many variables is 1 when at least one is 1.

Two important multi-input functions:

- **Majority function**:
  - Output is 1 if strictly more inputs are 1 than 0.
  - Example: for 3 inputs, output is 1 when at least two inputs are 1.
- **Odd parity function**:
  - Output is 1 when an odd number of inputs are 1.
  - Used for simple error detection (parity bit).

### 7.1.6 Boolean expressions and sum-of-products

- Instead of using truth tables, we often describe Boolean functions with **Boolean expressions**.
  - Concatenation (xy) often means x AND y.
  - Plus sign (x + y) often means x OR y.
  - Prime or bar (x′) means NOT x.

**Sum-of-products representation (disjunctive normal form):**

1. Start from a truth table.
2. For every row where the function output is 1:
   - Build a term that is 1 exactly on that row:
     - Use the variable itself if the row has a 1 there.
     - Use its negation if the row has a 0 there.
   - Multiply these pieces together with AND.
3. OR together all such terms for all rows with output 1.

Result: any Boolean function can be written as a sum (OR) of products (ANDs) of variables or negated variables using only AND, OR, and NOT.

This fact is the core reason that certain small sets of gates are **universal**.

---

## 7.2 Basic Circuit Model

### 7.2.1 Circuits as geometric objects

- A **circuit** is modeled as a 2D picture:
  - Wires are drawn as line segments.
  - Controlled switches are certain crossings of wires.
  - The whole thing sits inside a rectangle.
- Inputs are wires that enter the rectangle and terminate at the boundary.
- Outputs are wires that start inside and stick out past the boundary.

This geometric picture lets you reason about circuit behavior visually.

### 7.2.2 Wires

- Each wire carries a single bit value, 0 or 1.
- When wires are connected, they must share the same value.
- In diagrams:
  - Wires with value 1 are often drawn thicker.
  - Wires with value 0 are often drawn thinner.
- Some wires are designated as inputs, others as outputs.

### 7.2.3 Power sources

- We assume a dedicated input that is always 1.
- A **power dot** indicates a place where a wire taps into this constant 1.
- Any wire connected to a power dot is treated as carrying value 1, unless the connection is broken by a switch.

This implicit constant 1 line is how we build things like fixed logical TRUE, pull-up behavior, and so on.

### 7.2.4 Controlled switches

A **controlled switch** is the key element that turns the static wiring into logic.

- It appears where a **control line** crosses another wire and then ends.
- Changing the control line can connect or disconnect the underlying wire from power or from another wire.

Two useful mental models:

1. **On/off switch**
   - Think of an input wire permanently tied to 1.
   - Control line = 0 → output wire is connected to that 1 (output is 1).
   - Control line = 1 → connection is broken (output is 0).

2. **Input/off general switch**
   - Input can be either 0 or 1.
   - Control line = 0 → input and output wires are connected, so they share the same bit value.
   - Control line = 1 → connection breaks, and output is forced to 0 regardless of input.

**Layout convention:** diagrams normally do not mark “input” versus “output” for the switch box itself. The direction is determined by how the wires tie back to power dots or other components.

### 7.2.5 Physical example: relay

- A **relay** is a real device that behaves like a controlled switch:
  - The control line energizes an electromagnet.
  - The magnet pulls a small metal piece that either connects or disconnects two conductors.
  - A spring restores the default connection when the magnet is off.

Thinking in terms of relays helps connect the abstract circuit diagrams to real hardware behavior.

### 7.2.6 Circuits and logical gates

- By combining power, wires, and controlled switches, you can build the familiar logical gates:
  - Multiway NOR: output is 1 only when all inputs are 0.
  - Multiway OR: output is 1 when any input is 1.
  - Multiway AND: output is 1 when all inputs are 1.
  - Multiway NAND: output is 0 only when all inputs are 1.
- The same switching rules apply; only the way wires are connected changes.

This is how we move from Boolean algebra into concrete circuit diagrams.

### 7.2.7 Combinational vs sequential in the circuit model

Even at this stage, the circuit model distinguishes two broad classes:

- **Combinational circuits**
  - No internal storage.
  - Output bits are pure functions of current input bits.
- **Sequential circuits**
  - Include feedback or explicit storage.
  - Outputs depend on both current input and previous state.

Later sections formalize this difference in terms of memory and state machines.

---

## 7.3 Combinational Circuits

### 7.3.1 What is a combinational circuit?

- A **combinational circuit** is a circuit with:
  - No stored state.
  - No feedback loops that depend on previous outputs.
- Every output bit is an immediate function of the current inputs only.
- Examples:
  - Adders, decoders, multiplexers, comparators, parity generators.

Essential idea: a combinational circuit is just a hardware implementation of some Boolean function.

### 7.3.2 Building combinational circuits from gates

- Any Boolean function can be built from AND, OR, and NOT gates, using sum-of-products.
- In practice:
  1. Start from a truth table.
  2. Derive a sum-of-products or product-of-sums expression.
  3. Replace each logical operation with the corresponding gate.
- Simplifying Boolean expressions can significantly reduce gate count and wiring complexity.

### 7.3.3 Example: ripple-carry adder

The chapter points to a 4–bit **ripple-carry adder** example:

- Each bit position uses a **full adder** that takes two input bits and a carry in, and produces a sum bit and a carry out.
- The carry out from bit i becomes the carry in for bit i+1.
- As a result, carries “ripple” from least significant bit to most significant bit.

This is a classic example of a combinational circuit that directly implements arithmetic.

### 7.3.4 Universality of gate sets

A central theme is which sets of gates are **universal**, meaning they can implement any Boolean function.

Universal sets include:

- {AND, NOT}
- {OR, NOT}
- {NAND} alone
- {NOR} alone
- {XOR, AND}

Non-universal examples:

- {AND} by itself cannot produce NOT or OR.
- {OR} by itself cannot produce NOT or AND.
- {XOR} by itself cannot generate all functions.

NAND and NOR are especially important in practice because they are easy to build physically and can serve as the only gate type in a technology.

### 7.3.5 Normal forms and algebra tricks

The exercises emphasize several algebraic tools:

- **Sum-of-products (disjunctive normal form)**:
  - OR of AND terms.
  - Derived from rows where output is 1.
- **Product-of-sums (conjunctive normal form)**:
  - AND of OR terms.
  - Derived from rows where output is 0.
- **De Morgan’s laws**:
  - Turn ANDs into ORs and vice versa under negation.
- **Duality principle**:
  - Many Boolean identities have a dual form where you swap AND with OR and 0 with 1.
- **Consensus theorems**:
  - Special identities that let you remove redundant terms from expressions.

These tools are used to minimize gate counts and simplify real designs.

### 7.3.6 Circuit complexity and lower bounds

One exercise notes a deep fact:

- If you look at all Boolean functions of n variables:
  - Most of them require circuits with size that grows exponentially in n.
- Reason: there are far more possible functions than small circuits, so most functions cannot have tiny implementations.

This gives a theoretical lower bound on circuit complexity for “typical” functions.

---

## 7.4 Sequential Circuits

*(The online chapter stub is very short; these notes also reflect the textbook and standard definitions.)*

### 7.4.1 Why combinational logic is not enough

- Combinational circuits have no memory:
  - They cannot remember past inputs.
  - They cannot implement counters, registers, or stateful protocols.
- Real computers must:
  - Store values across time (registers, memory).
  - React differently depending on previously observed inputs (state machines).

This motivates **sequential circuits**, which add state.

### 7.4.2 Core ideas

A **sequential circuit**:

- Has a set of internal state bits.
- Receives inputs and produces outputs.
- Updates its state on clock ticks or according to feedback wiring.

At each step:

1. The current state and current inputs feed a combinational block.
2. That combinational block produces outputs and next-state bits.
3. The next-state bits are stored back into state-holding elements for the next step.

This is exactly the structure of a finite state machine implemented in hardware.

```mermaid
flowchart LR
  state[Current state bits]
  input[Current inputs]
  comb[Combinational
logic]
  next[Next state bits]
  output[Outputs]

  state --> comb
  input --> comb
  comb --> next
  comb --> output
  next --> state
```

### 7.4.3 State-holding elements (latches and registers)

Basic building blocks for sequential circuits:

- **Latches**:
  - Simple 1–bit memories.
  - SR latch, D latch, etc.
  - Store a bit as long as power is applied, with control lines for “set” and “reset” or “load”.
- **Flip flops**:
  - Edge–triggered versions of latches that update exactly on a clock edge.
  - More robust to timing issues in synchronous designs.
- **Registers**:
  - Bundles of flip flops that store multi–bit words (for example, 16 or 32 bits).
  - Used for CPU registers, counters, and small temporary storage.

### 7.4.4 Counters and simple state machines

Common sequential building blocks:

- **Binary counters**:
  - Count up or down on each clock tick.
  - Implemented by connecting adders and registers in a loop.
- **Finite state machines**:
  - Small sets of abstract states with transitions driven by inputs.
  - Implemented by encoding states into bits, then using combinational logic to compute next state and outputs.

These patterns are used everywhere: from timers to protocols to instruction decoders.

---

## 7.5 Digital Devices

*(The online page is also under construction; these notes summarize the usual content for this section and its connection to Chapter 6.)*

### 7.5.1 From circuits to architecture

At this point, the chapter zooms out:

- You can now build:
  - Basic logic gates from controlled switches.
  - Combinational blocks like adders and decoders from gates.
  - Sequential blocks like registers and counters from combinational logic plus storage.
- The next step is to assemble these into full **digital devices**:
  - CPUs, memories, and input/output controllers.

### 7.5.2 CPU building blocks

A simple CPU (like the TOY machine from Chapter 6) is composed of:

- **Register file**:
  - Small, fast storage for a handful of registers.
- **Arithmetic logic unit (ALU)**:
  - Combinational circuit that can add, subtract, compare, and apply bitwise logic operations.
- **Program counter (PC)**:
  - Register that holds the address of the next instruction.
- **Instruction register and decoder**:
  - Latches the current instruction.
  - Uses combinational logic to figure out what control signals to assert.
- **Control unit**:
  - Generates control signals that tell everything else what to do (select operands, write back results, update PC, etc.).

All of these are built from the gates and sequential logic covered earlier.

### 7.5.3 Memory and I/O

- **Main memory**:
  - Large array of words.
  - Each word is stored in an array of latches or cells (for example, DRAM or SRAM implementations).
  - Address decoders and control logic select which word to read or write.
- **Input/output devices**:
  - Keyboard, display, disk, network interfaces, and so on.
  - From the CPU’s perspective, these are just registers and memory locations wired up to external hardware.

### 7.5.4 Fetch–decode–execute cycle

The TOY machine (and real CPUs) follow a repeating sequence:

1. **Fetch**:
   - Use the PC to read the next instruction from memory.
2. **Decode**:
   - Instruction bits go into a combinational decoder.
   - The decoder enables the right ALU operations, register reads, and writes.
3. **Execute**:
   - ALU performs the operation.
   - Results are stored back to registers or memory.
   - PC is updated to point at the next instruction (or a branch target).

```mermaid
flowchart LR
  pc[Program Counter]
  mem[Memory]
  ir[Instruction Register]
  dec[Decoder & Control]
  regs[Register File]
  alu[ALU]

  pc --> mem
  mem --> ir
  ir --> dec
  dec --> regs
  regs --> alu
  dec --> alu
  alu --> regs
  dec --> pc
```

### 7.5.5 Connecting back to Java

- Your Java code eventually compiles down to machine instructions that drive a CPU built out of:
  - Gates and combinational circuits.
  - Sequential logic and registers.
  - Memory arrays and I/O interfaces.
- This chapter completes the chain of abstractions:
  - High–level Java programs
  - Bytecode or machine code
  - Instruction set architecture (Chapter 6, TOY)
  - Digital circuits and devices (Chapter 7)

The key insight: **everything your code does ultimately reduces to patterns of bits flowing through circuits governed by Boolean logic**.

