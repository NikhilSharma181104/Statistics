# Continuous Distributions — Uniform & Normal

## Overview

```
Continuous Distributions
├── Uniform Distribution  → 07 (this file)
├── Normal Distribution   → 07 (this file)
├── Standard Normal       → 08_standard_normal_distribution
├── Standardization &
│   Normalization         → 09_standardization_and_normalization
└── Empirical Rule        → 10_empirical_rule
```

---

## Uniform Distribution

### What is it?

A **Uniform distribution** is a continuous distribution where **every value in an interval has an equal probability** of occurring.

> All values are equally likely — the probability density is constant across the interval.

### Parameters

| Parameter | Meaning                 |
| --------- | ----------------------- |
| a         | Lower bound of interval |
| b         | Upper bound of interval |

### Probability Density Function (PDF)

```
         1
f(x) = ─────   for a ≤ x ≤ b
        b − a

f(x) = 0       outside the interval
```

Since every value has the same probability, the PDF is a **flat horizontal line**.

### Mean and Variance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

| Measure  | Formula       |
| -------- | ------------- |
| Mean     | (a + b) / 2   |
| Variance | (b − a)² / 12 |

### Visualization

```
f(x)
      │    ┌──────────────────────┐
1/b-a │    │  Constant density    │
      │    │                      │
      └────┴──────────────────────┴──── x
           a                      b
```

### Applications

- **Generating random numbers** — every number has equal chance of selection
- **Games** — dice, card games, Ludo (all outcomes equally likely)
- **Simulations** — when no value is more likely than another

### Example: Coffee Shop Arrivals

**Scenario:** A manager wants to predict customer arrival during a specific 1-hour window (9 AM to 10 AM). Customers arrive at a constant rate throughout the hour.

**Given:**

- a = 0 minutes, b = 60 minutes

**PDF:**

```
f(x) = 1/60   for all x within [0, 60]
```

**Interpretation:** For any 1-minute window, the probability of a customer arriving is 1/60 ≈ 1.67%.

```
f(x)
      │    ┌──────────────────────────────────┐ ← 1/60 (uniform)
      │    │                                  │
      └────┴──────────────────────────────────┴── time (mins)
           0                                 60
```

---

## Normal Distribution

> **Where to apply:** Modeling biological measurements like human heights, which naturally form a bell curve.

### What is it?

A **Normal distribution** (also called **Gaussian distribution**) is a continuous distribution characterized by a **symmetric bell-shaped curve**.

It is the most important distribution in statistics — many natural phenomena follow it.

### Key Properties

- Symmetric about the mean
- Mean = Median = Mode (all at the center)
- Tails extend to ±∞ but total area under curve = 1

### Parameters

| Parameter          | Symbol    | Meaning                    |
| ------------------ | --------- | -------------------------- |
| Mean               | μ (mu)    | Center of the distribution |
| Standard Deviation | σ (sigma) | Spread / width             |
| Variance           | σ²        | Square of std deviation    |

### Probability Density Function (PDF)

```
              1           -(x-μ)²
f(x) = ────────────  × e^─────────
        σ × √(2π)           2σ²
```

### Visualization

```
f(x)
     │            ╭───────╮
     │         ╭──╯       ╰──╮
     │      ╭──╯             ╰──╮
     │   ╭──╯                   ╰──╮
     └───────────────────────────────── x
         μ-3σ  μ-2σ  μ-σ   μ  μ+σ  μ+2σ  μ+3σ
```

### Example: Normal Distribution with μ=50, σ=10

> **Where to apply:** Modeling biological measurements like human heights, which naturally form a bell curve.

```
μ - 3σ = 20  |  μ - 2σ = 30  |  μ - σ = 40
μ      = 50  ← center
μ + σ  = 60  |  μ + 2σ = 70  |  μ + 3σ = 80
```

---

## Uniform vs Normal — Comparison

| Feature           | Uniform Distribution     | Normal Distribution          |
| ----------------- | ------------------------ | ---------------------------- |
| Shape             | Flat line (constant)     | Bell curve (symmetric)       |
| PDF               | 1 / (b − a)              | Complex exponential formula  |
| Mean              | (a + b) / 2              | μ                            |
| Variance          | (b − a)² / 12            | σ²                           |
| All values equal? | Yes                      | No — peak at mean            |
| Example           | Random number generation | Heights, test scores, errors |

---

## Key Points

1. **Uniform** → constant PDF → flat chart → all outcomes equally likely
2. **Normal** → bell curve → symmetric → mean = median = mode
3. Normal distribution is the basis for Standard Normal, Z-scores, and the Empirical Rule
4. See `08_standard_normal_distribution` for Z-scores and converting to standard normal
5. See `09_standardization_and_normalization` for scaling techniques
6. See `10_empirical_rule` for the 68-95-99.7 rule
