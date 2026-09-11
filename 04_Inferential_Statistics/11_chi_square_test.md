# Chi-Square Test

## What is Chi-Square Test?

> **Where to apply:** Testing if there is a relationship between a customer's gender and their preferred product color.

The **Chi-Square (χ²) test** is used when the data is **categorical** (not numerical). It tests for associations or distributions within categorical variables.

> All tests covered so far (z, t, ANOVA) work on numerical data.  
> Chi-square works on **category data**.

---

## Types of Chi-Square Test

> **Where to apply:** Testing if there is a relationship between a customer's gender and their preferred product color.

```
Chi-Square Test
├── Test for Independence  → association between two categorical variables
└── Goodness of Fit Test   → whether one variable follows an expected distribution
```

---

## Chi-Square Test for Independence

> **Where to apply:** Testing if there is a relationship between a customer's gender and their preferred product color.

### When to Use

- You have **two categorical variables**
- You want to test whether they are **related (associated)** or **independent**

### Example

> **Dataset:** 200 employees, categorized by **Gender** (Male/Female) and **Job Satisfaction** (Satisfied/Not Satisfied).
> **Question:** Is there an association between gender and job satisfaction?

```
H₀ : Gender and Job Satisfaction are independent (no association)
H₁ : There is a significant association between them
```

### Contingency Table (Observed Frequencies)

|           | Satisfied | Not Satisfied | Row Total |
| --------- | :-------: | :-----------: | :-------: |
| Male      |    50     |      30       |  **80**   |
| Female    |    20     |      100      |  **120**  |
| Col Total |  **70**   |    **130**    |  **200**  |

### Step 1: Calculate Expected Frequencies

Under H₀ (no association), expected frequency for each cell:

```
Expected = (Row Total × Column Total) / Grand Total
```

| Cell               | Formula           | Expected |
| ------------------ | ----------------- | :------: |
| Male + Satisfied   | (80 × 70) / 200   |    28    |
| Male + Not Sat.    | (80 × 130) / 200  |    52    |
| Female + Satisfied | (120 × 70) / 200  |    42    |
| Female + Not Sat.  | (120 × 130) / 200 |    78    |

### Step 2: Calculate Chi-Square Statistic

```
         (O − E)²
χ² = Σ  ─────────
            E

Where O = Observed frequency, E = Expected frequency
```

```
χ² = (50−28)²/28  +  (30−52)²/52  +  (20−42)²/42  +  (100−78)²/78
   = 484/28       +  484/52       +  484/42        +  484/78
   = 17.29        +  9.31        +  11.52          +  6.21
   = 44.33
```

### Step 3: Decision

Compare χ² to critical value from χ²-table with:

- df = (rows − 1) × (columns − 1) = (2−1) × (2−1) = 1
- At α = 0.05: critical χ² = 3.841

```
44.33 > 3.841  →  Reject H₀
Conclusion: There IS a significant association between gender and job satisfaction.
```

---

## Chi-Square Goodness of Fit Test

### When to Use

- You have **one categorical variable**
- You want to test whether its observed frequencies match an **expected distribution**

### Example

> **Variable:** Gender with observed frequencies: Male = 30, Female = 50
> **Expected:** Male = 25, Female = 40 (from some theoretical distribution)
> **Question:** Do the observed counts fit the expected distribution?

```
H₀ : The observed frequencies fit the expected distribution
H₁ : The observed frequencies do NOT fit the expected distribution
```

### Formula (same as independence test)

```
         (O − E)²
χ² = Σ  ─────────
            E

= (30−25)²/25  +  (50−40)²/40
= 25/25        +  100/40
= 1.0          +  2.5
= 3.5
```

### Step 3: Decision

- df = k − 1 = 2 − 1 = **1**
- Critical value at α = 0.05, df = 1: **χ²_critical = 3.8415**
- p-value = **0.0614**

```
χ² = 3.5  <  3.8415 (critical value)  →  Fail to Reject H₀
p-value = 0.0614  ≥  α = 0.05         →  Fail to Reject H₀
```

**Conclusion:** The observed gender frequencies **fit** the expected distribution — the difference is not statistically significant at α = 0.05.

> Note: At α = 0.10, p = 0.0614 < 0.10, so we _would_ reject H₀. This is why significance level must be chosen **before** running the test.

---

## Independence vs Goodness of Fit

| Feature        |     Test for Independence      |         Goodness of Fit          |
| -------------- | :----------------------------: | :------------------------------: |
| Variables      |   Two categorical variables    |     One categorical variable     |
| Table used     |  Contingency table (O values)  |      Single column (O vs E)      |
| Expected freq. | Calculated from row/col totals |       Given or from theory       |
| df             |           (r−1)(c−1)           | k − 1 (k = number of categories) |
| Question       |      Are the two related?      | Does data fit expected pattern?  |

---

## Chi-Square Test Formula Summary

> **Where to apply:** Testing if there is a relationship between a customer's gender and their preferred product color.

```
         (O − E)²
χ² = Σ  ─────────
            E

O = Observed frequency
E = Expected frequency
```

Both types use the **same formula** — only the way E is calculated differs.

---

## Key Points

1. Chi-square is for **categorical data** — not numerical
2. **Independence test** → two variables → are they related?
3. **Goodness of fit** → one variable → does it follow expected distribution?
4. Both use the same formula: Σ (O − E)² / E
5. Expected frequencies must be calculated first — from row/col totals (independence) or theory (goodness of fit)
6. Small χ² → observed ≈ expected → fail to reject H₀
7. Large χ² → observed differs from expected → reject H₀
