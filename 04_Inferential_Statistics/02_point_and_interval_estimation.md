# Point Estimation and Interval Estimation

## What is Estimation?

**Estimation** is the process of using sample data to approximate the **unknown population parameters**.

> Since we can't measure the entire population, we use a sample to make our best guess about parameters like mean, proportion, etc.

```
Sample Data  ──→  Estimation  ──→  Inference about Population
```

---

## Types of Estimation

```
Estimation
├── Point Estimation    → Single value as the estimate
└── Interval Estimation → Range (interval) as the estimate
```

---

## Point Estimation

### What is it?

**Point estimation** gives a **single best value** as your guess for the unknown population parameter.

> It is the simplest form of estimation — one number represents your estimate.

### Example

> Population mean age = ? (unknown)  
> Sample mean age = 28  
> **Point Estimate = 28**

### Properties of a Good Point Estimator

| Property       | Description                                                                |
| -------------- | -------------------------------------------------------------------------- |
| **Consistent** | As sample size increases, estimate gets closer to actual parameter         |
| **Unbiased**   | The estimate should not consistently over- or under-estimate the parameter |
| **Efficient**  | Should have the smallest possible error for a given sample size            |

> Larger sample size → more accurate, more consistent point estimate.

**Unbiased sampling matters:** If you only sample males to estimate mean height of all people, the estimate will be biased. Include all relevant groups in your sample.

### Methods of Point Estimation

| Method                       | Formula for Proportion (p̂) |
| ---------------------------- | -------------------------- |
| **Maximum Likelihood (MLE)** | s / t                      |
| **Laplace**                  | (s + 1) / (t + 2)          |
| **Wilson**                   | (s + z²/2) / (t + z²)      |
| **Jeffreys**                 | (s + 0.5) / (t + 1)        |

Where:

- s = number of successes
- t = number of trials
- z = z-score (critical value)

### Drawback of Point Estimation

> **No information about reliability.**

- We don't know how close the point estimate is to the true population parameter
- Probability that the point estimate exactly equals the population parameter is very small
- No confidence or margin of error is communicated

**This is why we prefer Interval Estimation in practice.**

---

## Interval Estimation

### What is it?

**Interval estimation** gives a **range of values** (an interval) within which the population parameter is likely to fall.

> Instead of saying "the mean age is 28", we say "the mean age is between 27.5 and 28.5."

### Example

```
Point Estimate:    Mean = 28
Interval Estimate: Mean lies between 27.5 and 28.5

         27.5 ──────────── 28.5
                  ↑
           True parameter lies
             somewhere here
```

### Why Interval Estimation is Better

| Aspect           | Point Estimation  | Interval Estimation             |
| ---------------- | ----------------- | ------------------------------- |
| Output           | Single value      | Range of values                 |
| Reliability info | None              | Yes — expressed as confidence % |
| Accuracy         | No guarantee      | More accurate and reliable      |
| Real-world use   | Rarely used alone | Preferred in practice           |

---

## Confidence Interval

### What is it?

A **Confidence Interval (CI)** is an interval estimate that also tells us **how confident** we are that the true population parameter lies within it.

> "We are 95% confident that the true population mean lies between 27.5 and 28.5."

### Confidence Levels

| Confidence Level | Meaning                                                 | Common Use         |
| :--------------: | ------------------------------------------------------- | ------------------ |
| **95%** (α=0.05) | 95 out of 100 intervals will contain the true parameter | General use        |
| **99%** (α=0.01) | 99 out of 100 intervals will contain the true parameter | Medical, critical  |
|   90% (α=0.10)   | 90 out of 100 intervals will contain the true parameter | Less critical uses |

> **α (alpha)** = significance level = 1 − Confidence Level

### Intuition with 100 Samples

> **Where to apply:** Surveying 500 randomly selected users to estimate the preferences of a 1-million user base.

1. Take 100 different samples from the population
2. Calculate the interval estimate for each
3. How many of those 100 intervals contain the true population parameter?
   - At 95% CI → **95 out of 100** intervals contain the true parameter
   - 5 intervals will miss the true parameter
4. That "95" is your confidence level

### Formula

```
CI = Point Estimate ± Margin of Error

Margin of Error = Critical Value × Standard Error

                      σ
Standard Error = ─────────
                    √n

Where:
  σ = population standard deviation
  n = sample size
```

**Full confidence interval formula:**

```
                σ
x̄  ±  z(α/2) × ───
               √n

Lower bound: x̄ − z(α/2) × σ/√n
Upper bound: x̄ + z(α/2) × σ/√n
```

### Critical Values (Common)

| Confidence Level |  α   |  z(α/2)   |
| :--------------: | :--: | :-------: |
|       90%        | 0.10 |   1.645   |
|     **95%**      | 0.05 | **1.96**  |
|       98%        | 0.02 |   2.326   |
|     **99%**      | 0.01 | **2.576** |

> Memorize 1.96 (for 95%) and 2.576 (for 99%) — used most frequently.

### Visualization

```
Normal Distribution with α = 0.05

         │         ████████████████████████         │
         │      ████                        ████    │
  α/2    │   ███                                ███ │  α/2
 (2.5%)  │ ██                                    ██ │ (2.5%)
         └──────────────────────────────────────────┘
            -z(α/2)          0          +z(α/2)
             -1.96                       +1.96
             ←──────── 95% of data ────────→
```

### Example: Calculate 95% CI

**Given:**

- σ (population std dev) = 40
- n (sample size) = 400
- Confidence level = 95% → z = 1.96

**Margin of Error:**

```
ME = 1.96 × 40 / √400
   = 1.96 × 40 / 20
   = 1.96 × 2
   = 3.92
```

**Confidence Interval:**

```
CI = x̄ ± 3.92

If x̄ = 50:
  Lower bound = 50 − 3.92 = 46.08
  Upper bound = 50 + 3.92 = 53.92

We are 95% confident the true mean lies in [46.08, 53.92]
```

---

## Z-Distribution vs T-Distribution

When to use which for confidence intervals:

| Condition               | Distribution to Use |
| ----------------------- | :-----------------: |
| Sample size n > 30      | **Z-distribution**  |
| Sample size n ≤ 30      | **T-distribution**  |
| Population σ is known   |   Z-distribution    |
| Population σ is unknown |   T-distribution    |

> **Key rule:** n > 30 → use Z; n ≤ 30 → use T (Student's t-distribution)

---

## Summary

```
Estimation
│
├── Point Estimation
│     → Single value (e.g., x̄ = 28)
│     → Simple but no reliability info
│     → Not used alone in real-world
│
└── Interval Estimation
      → Range of values (e.g., [27.5, 28.5])
      → Includes Confidence Level (95%, 99%)
      → Formula: x̄ ± z(α/2) × σ/√n
      → More reliable, preferred in practice
```

---

## Key Points

1. Point estimation gives a single number; interval estimation gives a range
2. Confidence level = probability that the interval captures the true parameter
3. Higher confidence level → wider interval (more conservative)
4. Larger sample size → narrower interval (more precise)
5. Use z-distribution when n > 30, t-distribution when n ≤ 30
6. **95% CI with z = 1.96** is the most commonly used in practice
