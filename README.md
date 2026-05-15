# Digital Logic Design Simulations

> Logisim circuit simulations covering combinational logic, arithmetic, memory elements, and sequential circuits — plus a complete 7-Segment Display driver project implemented six different ways.

## 📖 Overview

This repo contains Logisim Evolution `.circ` files built across 8 labs and a final group project. The work follows the natural progression of digital logic: starting from individual gates and Boolean algebra, building up through minimization techniques and arithmetic circuits, then crossing into sequential logic with flip-flops and clocked state machines.

The project brings it all together — a 7-Segment Display driver designed from scratch using every major method covered (canonical forms, K-maps, universal gates, multiplexers, decoders, and three types of flip-flops) so the tradeoffs between approaches can be directly compared.

## 📂 Contents

```
digital-logic-simulations/
├── simulations/    # Individual lab circuits (LS1–LS8)
└── project/        # 7-Segment Display driver — all implementations + hardware photo
```

## 🔬 Lab Simulations

### LS1 — Digital Logic Gates & Boolean Functions
Basic AND, OR, NOT, NAND, NOR, XOR gates verified against truth tables. Boolean function `F = A'C + AB' + BC` implemented at gate level and simulated.

### LS2 — Universal Gates
Every basic gate (NOT, AND, OR, XOR, XNOR) rebuilt using only NAND gates, then only NOR gates. Demonstrates that any logic function can be realized from a single gate type. Includes conversion of `F = AC + BC'` to its pure-NAND equivalent.

### LS3 — Canonical Forms (SOP / POS)
A 3-variable function implemented in both its first canonical form (Sum of Minterms) and second canonical form (Product of Maxterms). Shows how the same truth table maps to two structurally different but logically equivalent circuits.

### LS4 — Karnaugh Map Minimization — BCD to Excess-3
A BCD-to-Excess-3 code converter: takes a 4-bit BCD digit (0–9) and outputs its Excess-3 representation. K-maps used to minimize all four output functions. Also implemented in universal NAND format for gate-count comparison.

### LS5 — Binary Arithmetic
- Half adder and full adder built from basic gates
- 4-bit adder-subtractor with XOR-controlled mode select (M=0 add, M=1 subtract)
- 8-bit ripple-carry adder using two cascaded 4-bit adder ICs
- BCD adder that detects sums above 9 and corrects back to valid BCD output

### LS6 — Multiplexers & Decoders
- 4:1 MUX built from basic gates, used to implement `F(A,B,C) = Σ(0,1,5,7)`
- 8:1 MUX implementing `F(A,B,C,D) = Σ(0,1,3,5,8,9,14,15)` by treating the 4th variable as a data input
- 3-to-8 line decoder (active-low outputs) — all 8 select combinations verified

### LS7 — Flip-Flops & Shift Registers
- JK flip-flop built from AND and NOR gates — set, reset, hold, and toggle modes verified
- T flip-flop derived from JK by tying J and K to the same input
- D flip-flop derived from JK by connecting K to J'
- 4-bit right-shift register: data bit propagates one stage right per clock pulse

### LS8 — Synchronous Sequential Circuits
The same state machine (2 flip-flops, 1 input X, 1 output Y, state 11 unused/don't-care) implemented three ways:
- **JK flip-flops** — excitation table used to derive J and K equations, then minimized with K-maps
- **T flip-flops** — same process with T excitation table; fewer or more gates depending on the state transitions
- **D flip-flops** — simplest excitation (D = Q_next directly), but may need more logic for complex functions

All three produce identical state transitions. The difference is entirely in the combinational logic needed to drive each flip-flop type.

## 🎯 Project — 7-Segment Display Driver

The goal: given a 4-bit binary input, drive the correct segments of a 7-segment display to show the sequence `57Zen26`. Both the combinational decode logic and a sequential state machine cycling through the display were implemented and compared.

### Phase 1 — Combinational Implementations

The same display function was implemented using every major design method so gate counts and complexity could be compared directly.

| File | Method | Notes |
|------|--------|-------|
| `1st Canonical Form(SOP)_Group 4.circ` | Sum of Minterms | Correct but unminimized — most gates |
| `2nd Canonical_Group 4.circ` | Product of Maxterms | Dual canonical form |
| `2nd Canonical corrected.circ` | Corrected POS | Fixed version after verification |
| `K-map_Group 4.circ` | K-map minimized | Fewest gates among gate-level implementations |
| `Nand_Group 4.circ` | All-NAND | K-map result converted to universal NAND |
| `new NAND.circ` | Revised NAND | Corrected NAND implementation |
| `Universal NOR_Group 4.circ` | All-NOR | NOR-only equivalent |
| `4_1 MUX_Group 4.circ` | 4:1 Multiplexer | Input variable drives data lines |
| `8_1 MUX_Group 4.circ` | 8:1 Multiplexer | One variable per select line |
| `2_1 MUX_Group 4.circ` | 2:1 Multiplexer | Cascaded 2:1 MUX tree |
| `3 to 8 Active High Decoder_Group 4.circ` | Decoder + OR gates | Each minterm is a decoder output |
| `Final_Group 4.circ` | Optimized final circuit | Chosen implementation with lowest cost |

### Phase 2 — Sequential Implementations

The display sequence was modeled as a state machine and implemented with three flip-flop types, using excitation tables and K-map minimization for each.

| File | Method |
|------|--------|
| `JK FF_Group 4.circ` | State machine using JK flip-flops |
| `T FF_Group 4.circ` | Same state machine using T flip-flops |
| `D FF_Group 4.circ` | Same state machine using D flip-flops |

See [`project/docs/project-math.md`](project/docs/project-math.md) for the truth table, Boolean minimization, and sequential logic derivations.





## 🖼️ Screenshots

![Final Project Hardware](project/final.jpg)

## 🛠️ Tools Used

- **Logisim Evolution 3.x** — open-source digital logic simulator
- **7400-series TTL ICs** — 7400, 7402, 7404, 7408, 7432, 7486, 7483, 74107, 74138, 74151, 7474

## 🚀 How to Open

1. Download [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution/releases) (v3.x recommended).
2. **File → Open** any `.circ` file.
3. **Simulate → Go** to run the circuit, then click inputs to toggle values.

> Files were built with Logisim Evolution 3.x. The older original Logisim may show layout warnings on open.

## 📄 License

MIT — see LICENSE. Free for educational reuse.

## 👤 Author

GitHub: [asifulshiam](https://github.com/asifulshiam)
