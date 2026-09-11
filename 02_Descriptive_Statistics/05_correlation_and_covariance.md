# Correlation and Covariance

---

## Covariance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

### What is it?

Covariance is a statistic that describes **how two variables change together** — whether they move in the same direction or opposite directions.

> Covariance tells you the **direction** of the relationship between two variables.

### What it tells you

| Covariance Value | Meaning                                                      |
| ---------------- | ------------------------------------------------------------ |
| Positive         | Both variables increase together (same direction)            |
| Negative         | One increases while the other decreases (opposite direction) |
| Zero             | No linear relationship                                       |

### Formula

```
Cov(X, Y) = Σ[(xᵢ − x̄)(yᵢ − ȳ)] / n

where:
  xᵢ = individual value of variable X
  ȳ  = mean of X
  yᵢ = individual value of variable Y
  ȳ  = mean of Y
  n  = number of data points
```

### Limitation of Covariance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

- Only tells **direction** (positive/negative) — not the **strength**
- Value depends on the **scale/units** of the variables
- Hard to interpret: a covariance of 54 doesn't tell you if the relationship is strong or weak

---

## Correlation (Correlation Coefficient)

### What is it?

Correlation measures the **strength AND direction** of the linear relationship between two variables.

> Correlation is a **standardized** version of covariance.

### Key Properties

- Always between **−1 and +1**
- Unitless — not affected by scale of data

### Interpretation of Correlation Values

| Value        | Interpretation                |
| ------------ | ----------------------------- |
| +1.0         | Perfect positive correlation  |
| +0.7 to +1.0 | Strong positive correlation   |
| +0.3 to +0.7 | Moderate positive correlation |
| 0 to +0.3    | Weak positive correlation     |
| 0            | No correlation                |
| −0.3 to 0    | Weak negative correlation     |
| −0.7 to −0.3 | Moderate negative correlation |
| −1.0 to −0.7 | Strong negative correlation   |
| −1.0         | Perfect negative correlation  |

### Formula (Pearson Correlation Coefficient)

> **Where to apply:** Proving a strong linear relationship between the square footage of a house and its sale price.

```
r = Cov(X, Y) / (σₓ × σᵧ)

  = Σ[(xᵢ − x̄)(yᵢ − ȳ)] / n
    ─────────────────────────
           σₓ × σᵧ

where:
  σₓ = standard deviation of X = √Var(X)
  σᵧ = standard deviation of Y = √Var(Y)
```

---

## Positive, Negative, and No Correlation

### Positive Correlation (r close to +1)

- Variable X increases → Variable Y also increases
- Scatter plot shows **upward trend**

```
Y  ●
   │    ●
   │  ●
   │●
   └──────X
  r = +0.998 → Strong positive
```

### Negative Correlation (r close to −1)

- Variable X increases → Variable Y decreases
- Scatter plot shows **downward trend**

```
Y ●
  │●
  │  ●
  │    ●
  └──────X
  r = −0.9 → Strong negative
```

### No Correlation (r close to 0)

- No pattern between variables
- Scatter plot shows **random scatter**

```
Y    ●  ●
  ●     ●
     ●    ●
  ●    ●
  └──────X
  r ≈ 0 → No relation
```

---

## Covariance vs Correlation

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

| Aspect           | Covariance                  | Correlation           |
| ---------------- | --------------------------- | --------------------- |
| What it measures | Direction only              | Direction + Strength  |
| Range            | −∞ to +∞                    | −1 to +1              |
| Unit             | Has units (scaled to data)  | Unitless              |
| Interpretability | Hard to interpret magnitude | Easy to interpret     |
| Effect of scale  | Changes with scale          | Not affected by scale |

---

## Correlation vs Causation

This is a critical distinction in data analysis:

### Correlation

- Two variables **move together**
- Does NOT mean one causes the other

### Causation

- A change in one variable **directly causes** a change in the other
- One variable influences the other

> **"Correlation does not imply causation"**

### Example

> Ice cream sales and drowning rates are positively correlated.  
> But eating ice cream does NOT cause drowning.  
> The hidden cause is **hot weather** — which increases both independently.

---

## Limitations of Correlation

| Limitation                         | Description                                            |
| ---------------------------------- | ------------------------------------------------------ |
| Sensitive to outliers              | Extreme values can distort the correlation coefficient |
| Only measures linear relationships | Cannot detect non-linear relationships                 |
| Does not imply causation           | Correlation ≠ cause and effect                         |

---

## Real-World Example

> **Stock Market Analysis**: Comparing daily closing prices of Company A and Company B over a year.

```
Company A:  100, 102, 105, 108, 110 ...
Company B:   82,  85,  88,  90,  92 ...
```

- Scatter plot shows an upward trend
- Correlation r = 0.998 → **Very strong positive correlation**
- Covariance = ~54 → **Positive direction** (both move together)

Interpretation: When Company A's stock price rises, Company B's price also tends to rise.

---

## Summary

```
Covariance → Direction only (positive / negative / zero)
Correlation → Direction + Strength (−1 to +1)

Strong correlation: |r| > 0.7
Weak correlation:   |r| < 0.3
No correlation:      r ≈ 0
```
