# T-Test

## When to Use T-Test

> **Where to apply:** Testing if a small sample of 15 patients shows significant blood pressure reduction after taking a new drug.

| Condition                     |    Requirement     |
| ----------------------------- | :----------------: |
| Sample size                   | **n ≤ 30** (small) |
| Population standard deviation |    **Unknown**     |
| Uses instead                  | Sample std dev (s) |

T-test is the opposite of z-test — used when sample size is small and population σ is unknown.

---

## Types of T-Test

> **Where to apply:** Testing if a small sample of 15 patients shows significant blood pressure reduction after taking a new drug.

```
T-Test
├── Independent T-Test  → compare means of two independent groups
└── Paired T-Test       → compare same group before and after a condition
```

---

## Independent T-Test (Two-Sample T-Test)

> **Where to apply:** Surveying 500 randomly selected users to estimate the preferences of a 1-million user base.

### When to Use

- Two **independent groups** (e.g. males vs females, two different classes)
- Compare their means to see if there is a significant difference
- Population σ is unknown → use sample standard deviation (s)

### Formula

```
       x̄₁ − x̄₂
t  = ───────────────────
      √(s₁²/n₁ + s₂²/n₂)

Where:
  x̄₁, x̄₂ = sample means of group 1 and group 2
  s₁, s₂   = sample standard deviations (not population σ)
  n₁, n₂   = sample sizes
  df        = n₁ + n₂ − 2  (degrees of freedom)
```

Notice: same structure as two-sample z-test but uses **s** (sample std dev) instead of **σ** (population std dev).

### Example

> **Scenario:** Two groups of students studied the same subject under different teachers. Compare their average exam scores to see if the teaching method made a significant difference.

```
H₀ : μ₁ = μ₂   (no significant difference in scores)
H₁ : μ₁ ≠ μ₂   (there is a significant difference)

Groups are independent (different students in each group) → Independent t-test
```

---

## Paired T-Test

> **Where to apply:** Testing if a small sample of 15 patients shows significant blood pressure reduction after taking a new drug.

### When to Use

- The **same group** is measured **twice** — before and after a condition
- You compare the mean of measurements taken before vs after
- Tests whether the condition had a significant effect

### Formula

```
      d̄
t  = ─────
     sd / √n

Where:
  d̄  = mean of differences between paired observations (after − before)
  sd  = standard deviation of the differences
  n   = number of pairs
  df  = n − 1
```

### Example

> **Scenario:** Measure the performance of a group of employees before and after a training program. Did the training significantly improve their scores?

```
H₀ : μ_d = 0    (no difference — training had no effect)
H₁ : μ_d ≠ 0    (training changed performance)

Same group, measured twice → Paired t-test
```

---

## Independent vs Paired T-Test

> **Where to apply:** Testing if a small sample of 15 patients shows significant blood pressure reduction after taking a new drug.

| Feature         |  Independent T-Test  |         Paired T-Test          |
| --------------- | :------------------: | :----------------------------: |
| Groups          | Two different groups |  Same group, two measurements  |
| Example         |   Males vs Females   |    Before vs After training    |
| What's compared |       x̄₁ vs x̄₂       | Differences d = after − before |
| Formula uses    |    s₁, s₂, n₁, n₂    |        d̄, sd, n (pairs)        |
| df              |     n₁ + n₂ − 2      |             n − 1              |

---

## Z-Test vs T-Test — When to Use Which

> **Where to apply:** Testing if a large sample (n > 30) of students' test scores significantly differs from the known national average.

| Condition                    |          Test to Use          |
| ---------------------------- | :---------------------------: |
| n > 30, σ known              |          **Z-test**           |
| n ≤ 30, σ unknown            |          **T-test**           |
| Comparing to population mean |       One-sample z or t       |
| Two independent groups       | Two-sample z or independent t |
| Same group before/after      |    **Paired t-test** only     |

---

## T-Test Decision Procedure

> **Where to apply:** Testing if a small sample of 15 patients shows significant blood pressure reduction after taking a new drug.

```
Step 1: State H₀ and H₁
Step 2: Choose α (typically 0.05)
Step 3: Calculate t-statistic using formula
Step 4: Find degrees of freedom (df)
Step 5: Look up t-critical from t-table (or compute p-value)
Step 6: Compare:
          |t| > t_critical  →  Reject H₀
          p-value < α        →  Reject H₀
Step 7: Conclude in context
```

---

## Key Points

1. Use t-test when **n ≤ 30** or **σ is unknown**
2. **Independent t-test** → two different groups, compared to each other
3. **Paired t-test** → same group, before vs after
4. T-test uses **s** (sample std dev); z-test uses **σ** (population std dev)
5. As n increases, t-distribution → z-distribution (they converge)
