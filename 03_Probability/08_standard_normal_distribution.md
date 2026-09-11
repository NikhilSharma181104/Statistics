# Standard Normal Distribution

## What is Standard Normal Distribution?

> **Where to apply:** Modeling biological measurements like human heights, which naturally form a bell curve.

The **Standard Normal Distribution** (also called **Z-distribution**) is a special type of normal distribution where:

- **Mean (μ) = 0**
- **Standard Deviation (σ) = 1**

> Any normal distribution can be converted to standard normal by calculating z-scores.

---

## Why Do We Need It?

Normal distributions can have any mean and standard deviation (μ=50 σ=10, μ=100 σ=25, etc.). Comparing values across different distributions is hard. The standard normal gives us a **common reference scale** — expressed in standard deviations from zero.

---

## The Z-Score

> **Where to apply:** Detecting credit card fraud by flagging a transaction that is 4 standard deviations higher than a user's normal spending.

A **z-score** tells you how many standard deviations a value lies from the mean.

### Formula

```
      x − μ
z  = ───────
        σ

Where:
  x = original value
  μ = mean of the distribution
  σ = standard deviation
```

### Interpreting Z-scores

> **Where to apply:** Detecting credit card fraud by flagging a transaction that is 4 standard deviations higher than a user's normal spending.

| Z-score | Meaning                                       |
| :-----: | --------------------------------------------- |
|  z > 0  | Value is **above** the mean                   |
|  z < 0  | Value is **below** the mean                   |
|  z = 0  | Value equals the mean                         |
|  z = 2  | Value is 2 standard deviations above the mean |
| z = −1  | Value is 1 standard deviation below the mean  |

---

## Visualization

```
Standard Normal Distribution (μ=0, σ=1)

f(z)
     │         ╭───────╮
     │      ╭──╯       ╰──╮
     │   ╭──╯             ╰──╮
     │╭──╯                   ╰──╮
     └──────────────────────────────── z
    -3   -2   -1    0    1    2    3
                    ↑
               Mean = 0
          (each tick = 1 std dev)
```

---

## Example: Converting Normal → Standard Normal

Normal distribution: **μ = 50, σ = 10**

| Original (x) | Z-score = (x−50)/10 | Location              |
| :----------: | :-----------------: | --------------------- |
|      30      |        −2.0         | 2 std devs below mean |
|      40      |        −1.0         | 1 std dev below mean  |
|      50      |         0.0         | At the mean           |
|      60      |        +1.0         | 1 std dev above mean  |
|      70      |        +2.0         | 2 std devs above mean |
|      80      |        +3.0         | 3 std devs above mean |

The distribution **shape does not change** — only the scale of the x-axis shifts and rescales.

```
Before (Normal):      After (Standard Normal):
x-axis: 30,40,50,60   z-axis: -2,-1, 0,+1
Same bell curve shape, just re-labeled.
```

---

## Finding Probabilities Using Z-scores

> **Where to apply:** Detecting credit card fraud by flagging a transaction that is 4 standard deviations higher than a user's normal spending.

Once a value is converted to a z-score, you can look up its probability using:

1. **Z-table** (standard normal table)
2. **`scipy.stats.norm.cdf(z)`** in Python

### Example: Plant Heights (μ=47.4, σ=2.4)

**Question:** What % of plants are shorter than 54.6 inches?

```
Step 1: Calculate z-score
  z = (54.6 − 47.4) / 2.4
  z = 7.2 / 2.4
  z = 3.0

Step 2: P(X < 54.6) = P(Z < 3.0)
  From z-table: P(Z < 3.0) ≈ 0.9985 = 99.85%
```

**Answer:** 99.85% of plants are shorter than 54.6 inches.

---

## Key Properties

1. Total area under the curve = **1**
2. Symmetric about **z = 0**
3. P(Z < 0) = P(Z > 0) = **0.5** (50% on each side)
4. Values beyond ±3 are extremely rare (only 0.3% of data)

---

## Summary

| Property        |        Value         |
| --------------- | :------------------: |
| Mean (μ)        |          0           |
| Std Dev (σ)     |          1           |
| Variance (σ²)   |          1           |
| Shape           | Symmetric bell curve |
| Z-score formula |     (x − μ) / σ      |

---

## Key Points

1. Standard Normal = Normal distribution with μ=0 and σ=1
2. Any normal distribution → standard normal using z-scores
3. Z-score = number of standard deviations from the mean
4. Positive z = above mean, negative z = below mean, zero = at mean
5. Probabilities are found from the area under the standard normal curve
