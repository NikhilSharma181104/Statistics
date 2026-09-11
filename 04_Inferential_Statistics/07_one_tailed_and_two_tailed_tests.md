# One-Tailed and Two-Tailed Tests

## Overview

The **tail** of a test refers to where the rejection region sits on the distribution. This is determined by the direction of the hypothesis.

```
Hypothesis Tests by Direction
├── One-Tailed Test  → directional (> or <)
│   ├── Right-Tailed (upper tail)
│   └── Left-Tailed  (lower tail)
└── Two-Tailed Test  → non-directional (≠)
```

---

## One-Tailed Test

> **Where to apply:** Testing specifically if a new manufacturing process reduces defect rates, without caring if it increases them.

### What is it?

Used when the effect or result is **directional** — we are testing whether a parameter is specifically **greater than** or **less than** a value.

The entire rejection region (α) sits on **one side** of the distribution.

### Right-Tailed Test (Upper Tail)

Used when H₁ states the parameter is **greater than** a value.

```
H₀ : μ = 170
H₁ : μ > 170   ← right tail

                               ████ α
     ──────────────────────────────────
                            critical
                             value
```

All of α is in the **right tail**.

### Left-Tailed Test (Lower Tail)

Used when H₁ states the parameter is **less than** a value.

```
H₀ : p = 99%
H₁ : p < 99%   ← left tail

  ████ α
──────────────────────────────────────
  critical
   value
```

All of α is in the **left tail**.

### Example: Average Height

**Claim:** Average height of India is more than 170 cm.

```
H₀ : μ = 170 cm
H₁ : μ > 170 cm   → Right-tailed test
```

Only looking in one direction (greater than), so all of α = 0.05 sits in the right tail.

---

## Two-Tailed Test

> **Where to apply:** Testing if a machine needs recalibration because it is producing parts that are either too big OR too small.

### What is it?

Used when we are testing whether a parameter is **different from** a value (either higher or lower). No specific direction.

The rejection region is **split equally across both tails** — α/2 on each side.

```
H₀ : μ = 170
H₁ : μ ≠ 170   ← two tails

    α/2                          α/2
   (2.5%)                       (2.5%)
  ████│                          │████
──────│──────────────────────────│──────
      │       Accept H₀          │
   -z(α/2)                   +z(α/2)
    -1.96                      +1.96
```

### Example

**Claim:** A new drug has a different effect than the existing one (not specifying more or less).

```
H₀ : μ_new = μ_old
H₁ : μ_new ≠ μ_old   → Two-tailed test
```

---

## How to Decide: One-Tailed or Two-Tailed?

Look at the **alternate hypothesis (H₁)**:

| H₁ contains... |  Test type   |   Rejection region    |
| :------------: | :----------: | :-------------------: |
|      `>`       | Right-tailed |    Right tail only    |
|      `<`       | Left-tailed  |    Left tail only     |
|      `≠`       |  Two-tailed  | Both tails (α/2 each) |

---

## Critical Values Comparison

For α = 0.05:

| Test Type    |   Critical Value(s)   | Rejection region              |
| ------------ | :-------------------: | :---------------------------- |
| Right-tailed |       z > 1.645       | Right tail                    |
| Left-tailed  |      z < −1.645       | Left tail                     |
| Two-tailed   | z < −1.96 or z > 1.96 | Both tails (α/2 = 0.025 each) |

> Two-tailed uses ±1.96 (stricter per tail) vs one-tailed uses ±1.645.

---

## Summary

```
One-Tailed:
  H₁ has > or <
  All of α on one side
  Less strict per tail
  Use when direction is known

Two-Tailed:
  H₁ has ≠
  α/2 on each side
  More strict per tail
  Use when direction is unknown
```

---

## Key Points

1. The tail type is determined by the **alternate hypothesis**, not the null
2. `H₁: > ` → right-tailed; `H₁: <` → left-tailed; `H₁: ≠` → two-tailed
3. Two-tailed splits α across both sides, making it harder to reject H₀
4. One-tailed has more power to detect an effect in a specific direction
5. When in doubt, use a **two-tailed test** — it is more conservative
