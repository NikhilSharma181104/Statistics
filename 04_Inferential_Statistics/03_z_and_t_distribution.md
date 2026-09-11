# Z-Distribution and Student's T-Distribution

## Quick Decision Rule

```
Sample Size n > 30  →  Use Z-distribution (Standard Normal)
Sample Size n ≤ 30  →  Use T-distribution (Student's t)
```

---

## Z-Distribution (Standard Normal)

### What is it?

The **Z-distribution** is simply the **standard normal distribution** — a normal distribution with:

- Mean (μ) = 0
- Standard Deviation (σ) = 1

### Z-Score Formula

> **Where to apply:** Detecting credit card fraud by flagging a transaction that is 4 standard deviations higher than a user's normal spending.

```
      x − μ
z  = ───────
        σ

Where:
  x = data point value
  μ = population mean
  σ = population standard deviation
```

### When to Use Z-Distribution

- Sample size **n > 30**
- Population standard deviation **σ is known**

### Z-Distribution for Confidence Intervals

```
CI = x̄ ± z(α/2) × σ/√n
```

| Confidence Level | z(α/2) |
| :--------------: | :----: |
|       90%        | 1.645  |
|       95%        |  1.96  |
|       99%        | 2.576  |

---

## Student's T-Distribution

### What is it?

The **Student's t-distribution** is used when:

1. Sample size is **small (n ≤ 30)**
2. Population standard deviation **σ is unknown** (we only have sample std dev s)

> Named "Student's" after William Sealy Gosset who published under the pseudonym "Student."

### Why a Different Distribution?

With a small sample:

- We **cannot reliably estimate** the population standard deviation
- We use **sample standard deviation (s)** instead of σ
- This adds more uncertainty → the distribution has **heavier tails** than normal

As sample size increases, the t-distribution approaches the z-distribution.

### T-Distribution Formula for CI

```
CI = x̄ ± t(α/2, df) × s/√n

Where:
  t(α/2, df) = critical value from t-table
  s          = sample standard deviation
  df         = degrees of freedom = n − 1
```

### Degrees of Freedom (df)

```
df = n − 1
```

- Represents how many values in the sample are free to vary
- As df increases → t-distribution gets closer to z-distribution

### Visualization — Effect of Degrees of Freedom

```
f(x)
     │     df = ∞ (= Normal distribution)
     │        ╭────╮
     │    df=5╭╯    ╰╮
     │   ╭────╯      ╰────╮
     │df=1╭╯              ╰╮
     │────╯                ╰────
     └──────────────────────────── x
        -3   -2   -1   0   1   2   3
```

| Degrees of Freedom | Shape                                 |
| :----------------: | ------------------------------------- |
|       df = 1       | Very wide, heavy tails                |
|       df = 5       | Somewhat wide, lighter tails          |
|      df = 30+      | Very close to normal (z) distribution |
|       df = ∞       | Exactly normal distribution           |

**Key insight:** As df (sample size) increases, t-distribution → z-distribution.

### T-Distribution Properties

- **Symmetric** about 0 (like normal distribution)
- **Heavier tails** than normal → more probability in the extremes
- Shape depends on **degrees of freedom**
- Mean = 0
- Variance = df / (df − 2) for df > 2 (greater than 1 for normal)

---

## Z vs T — Comparison

| Feature                 | Z-Distribution     | T-Distribution             |
| ----------------------- | ------------------ | -------------------------- |
| Also called             | Standard Normal    | Student's t                |
| Mean                    | 0                  | 0                          |
| Standard Deviation      | 1                  | > 1 (depends on df)        |
| Shape                   | Bell curve (fixed) | Bell curve (wider tails)   |
| Use when n              | **n > 30**         | **n ≤ 30**                 |
| σ known?                | Yes                | No (use sample s)          |
| Degrees of freedom      | Not applicable     | df = n − 1                 |
| Critical value (95% CI) | 1.96               | Depends on df (from table) |
| Convergence             | —                  | Approaches z as df → ∞     |

---

## Practical Workflow for Confidence Intervals

```
Step 1: Check sample size n
          ↓
n > 30?
  Yes → Use Z-distribution
          CI = x̄ ± z(α/2) × σ/√n
          Use z = 1.96 for 95% CI

  No  → Use T-distribution
          CI = x̄ ± t(α/2, n-1) × s/√n
          Look up t-table with df = n-1
```

### Example (Z-Distribution): n = 400

```
x̄ = 50,  σ = 40,  n = 400,  CI = 95%

z = 1.96 (for 95%)
ME = 1.96 × 40/√400 = 1.96 × 2 = 3.92

CI = [50 − 3.92,  50 + 3.92] = [46.08,  53.92]
```

### Example (T-Distribution): n = 15

```
x̄ = 50,  s = 8 (sample std dev),  n = 15,  CI = 95%

df = 15 − 1 = 14
t(0.025, 14) = 2.145  (from t-table)

ME = 2.145 × 8/√15 = 2.145 × 2.066 ≈ 4.43

CI = [50 − 4.43,  50 + 4.43] = [45.57,  54.43]
```

Notice: T-distribution gives a **wider interval** (more uncertainty with small sample).

---

## Summary

```
Z-distribution
  → Standard Normal (μ=0, σ=1)
  → Use for n > 30 or σ known
  → CI: x̄ ± 1.96 × σ/√n (at 95%)

T-distribution (Student's t)
  → Use for n ≤ 30 or σ unknown
  → Heavier tails → wider CIs → more uncertainty
  → Degrees of freedom: df = n − 1
  → As n increases → t approaches z
  → CI: x̄ ± t(α/2, df) × s/√n
```

---

## Key Points

1. **n > 30** → Z-distribution; **n ≤ 30** → T-distribution
2. T-distribution has **heavier tails** — accounts for extra uncertainty with small samples
3. **Degrees of freedom** = n − 1; more df = closer to normal distribution
4. With small n, use **sample std dev (s)** instead of population std dev (σ)
5. T-distribution becomes the z-distribution as sample size grows toward infinity
6. Always use **n > 30** as a rule of thumb before deciding which distribution to apply
