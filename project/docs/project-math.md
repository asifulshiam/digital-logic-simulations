# 7-Segment Display — Design Math & Derivations

This document preserves the key mathematical work behind the project:
truth table, Boolean minimization, and sequential logic derivations.
The display sequence is `57Zen26` (inputs 0–6; input 7 is don't-care).

---

## Truth Table (Phase 1 — Combinational)

3-bit input (x, y, z) → 7 segment outputs (a–g)

| N | x | y | z | Display | a | b | c | d | e | f | g |
|---|---|---|---|---------|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0 | 1 | 0 | Z | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0 | 1 | 1 | e | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | n | 0 | 0 | 1 | 0 | 1 | 0 | 1 |
| 5 | 1 | 0 | 1 | 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 6 | 1 | 1 | 0 | 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 1 | 1 | 1 | X (don't-care) | X | X | X | X | X | X | X |

---

## Canonical Forms (SOP / POS)

| Segment | SOP (minterms) | POS (maxterms) |
|---------|----------------|----------------|
| a | Σ(0,1,2,3,5,6) | Π(4) |
| b | Σ(1,2,3,5) | Π(0,4,6) |
| c | Σ(0,1,4,6) | Π(2,3,5) |
| d | Σ(0,2,3,5,6) | Π(1,4) |
| e | Σ(2,3,4,5,6) | Π(0,1) |
| f | Σ(0,3,6) | Π(1,2,4,5) |
| g | Σ(0,2,3,4,5,6) | Π(1) |

---

## K-Map Minimized Expressions

Used for the K-map and gate-level simulation implementations.

```
a = x' + xz + xy
b = x'y + z
c = y'z' + xy + x'y'z
d = y + x'y'z' + xy'z
e = y + xy'
f = x'y'z' + x'yz + xy
g = y + y'z' + xy'
```

> Notation: `x'` means NOT x, `xy` means x AND y.

---

## Further Simplified (Final NAND Implementation)

After applying De Morgan's Law for all-NAND realization:

```
a = x' + z + y
b = x'y + z         (NAND form: double-invert each product term)
c = x'y' + xz'      (or y'z' + x'y' + xy with don't-care)
d = y + xz + x'z'
e = x' + y          (simplifies to just two terms)
f = x'y'z' + yz + x'yz
g = y + y'z' + x
```

> The NAND equivalent circuit was determined to be the cheapest implementation.
> Cost: 4× 7400 (2-input NAND) + 2× 7410 (3-input NAND) = **160–175 Tk total**.

---

## Phase 2 — Sequential Logic

The display sequence is modeled as a **MOD-7 up counter**
cycling through states: 000 → 001 → 010 → 011 → 100 → 101 → 110 → 000.
State 111 is unused (don't-care).

### State Table

| Current State (Qx Qy Qz) | Next State (Qx1 Qy1 Qz1) |
|--------------------------|--------------------------|
| 000 | 001 |
| 001 | 010 |
| 010 | 011 |
| 011 | 100 |
| 100 | 101 |
| 101 | 110 |
| 110 | 000 |
| 111 | X (don't-care) |

### Flip-Flop Excitation Equations

**JK Flip-Flops** (derived via excitation table + K-map):

```
Jx = Qy·Qz        Kx = Qy
Jy = Qz            Ky = Qz + Qx
Jz = Qx' + Qy'    Kz = 1
```

**T Flip-Flops:**

```
Tx = Qy·Qz + Qx·Qy
Ty = Qz + Qx·Qy
Tz = Qx' + Qy'
```

**D Flip-Flops:**

```
Dx = Qx·Qy' + Qy·Qz
Dy = Qy'·Qz + Qx'·Qy·Qz'
Dz = Qy'·Qz' + Qx'·Qz'
```

### Cost Conclusion

Sequential part uses JK flip-flops (74107 IC, dual JK) — most efficient for a 3-variable MOD-7 counter.
2× 74107 = **60 Tk**. Combined with combinational NAND part: **total ≈ 220 Tk**.

---

*Derivations done by hand using K-maps and excitation tables. Verified in Logisim Evolution.*
