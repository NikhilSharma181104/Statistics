# Z-Test

## When to Use Z-Test

> **Where to apply:** Testing if a large sample (n > 30) of students' test scores significantly differs from the known national average.

| Condition                     |    Requirement     |
| ----------------------------- | :----------------: |
| Sample size                   | **n > 30** (large) |
| Population standard deviation |   **Known (σ)**    |
| Goal                          |   Compare means    |

Use z-test to compare a **sample mean to a population mean**, or to compare **two independent sample means**.

---

## Types of Z-Test

> **Where to apply:** Testing if a large sample (n > 30) of students' test scores significantly differs from the known national average.

```
Z-Test
├── One-Sample Z-Test   → compare single sample mean vs population mean
└── Two-Sample Z-Test   → compare means of two independent samples
```

---

## One-Sample Z-Test

> **Where to apply:** Surveying 500 randomly selected users to estimate the preferences of a 1-million user base.

### When to Use

- You have **one sample**
- You want to compare its mean (x̄) to a known **population mean (μ)**
- Population standard deviation σ is known

### Formula

```
      x̄ − μ
z  = ─────────
      σ / √n

Where:
  x̄ = sample mean
  μ  = population mean (claimed value)
  σ  = population standard deviation
  n  = sample size
```

### Example

> **Scenario:** A university claims the average exam score of all its students (population) is μ = 70 with σ = 10. You take a sample of 100 students from one affiliated college and find x̄ = 73. Is the college sample significantly different?

```
H₀ : μ = 70  (no significant difference)
H₁ : μ ≠ 70  (there is a significant difference)
α  = 0.05    (two-tailed test)

z = (73 − 70) / (10 / √100)
  = 3 / 1
  = 3.0

Critical value: ±1.96 (two-tailed, α=0.05)
z = 3.0 > 1.96  →  Reject H₀

Conclusion: The college sample mean is significantly different from the population mean.
```

---

## Two-Sample Z-Test

> **Where to apply:** Surveying 500 randomly selected users to estimate the preferences of a 1-million user base.

### When to Use

- You have **two independent samples**
- You want to compare their means to each other (no population mean involved)
- Both population standard deviations are known

### Formula

```
       x̄₁ − x̄₂
z  = ──────────────────
      √(σ₁²/n₁ + σ₂²/n₂)

Where:
  x̄₁, x̄₂ = means of sample 1 and sample 2
  σ₁, σ₂  = population std devs of group 1 and group 2
  n₁, n₂  = sample sizes
```

### Example

> **Scenario:** Compare the mean salary of male employees (sample 1) and female employees (sample 2) in a company.

```
H₀ : μ₁ = μ₂   (no salary difference between genders)
H₁ : μ₁ ≠ μ₂   (there is a salary difference)
```

Both males and females are **independent groups** — two-sample z-test applies.

---

## One-Sample vs Two-Sample

> **Where to apply:** Surveying 500 randomly selected users to estimate the preferences of a 1-million user base.

| Feature          |      One-Sample Z-Test      |   Two-Sample Z-Test   |
| ---------------- | :-------------------------: | :-------------------: |
| Number of groups | 1 sample vs population mean | 2 independent samples |
| Compared to      |  Known population mean (μ)  | Each other (x̄₁ vs x̄₂) |
| Formula uses     |     μ (population mean)     | No μ — just x̄₁ and x̄₂ |

---

## Z-Test Decision Procedure

> **Where to apply:** Testing if a large sample (n > 30) of students' test scores significantly differs from the known national average.

```
Step 1: State H₀ and H₁
Step 2: Choose α (typically 0.05)
Step 3: Determine test type (one/two-tailed)
Step 4: Compute z-statistic using formula
Step 5: Find critical value from z-table (or compute p-value)
Step 6: Compare:
          |z| > z_critical  →  Reject H₀
          p-value < α        →  Reject H₀
Step 7: Draw conclusion in context
```

---

## Key Points

1. Z-test requires **n > 30** and **σ known**
2. One-sample: compare x̄ to population μ
3. Two-sample: compare x̄₁ to x̄₂ (two independent groups)
4. Same critical values as confidence intervals (1.96 for 95%, 2.576 for 99%)
5. If σ is unknown or n ≤ 30 → use **t-test** instead
