# Standardization and Normalization

## What Are They?

Both are **scaling techniques** used to transform numerical data before analysis or machine learning. They are needed when variables in a dataset are measured on very different scales.

> Example problem: Salary (in lakhs: 3–50) and Age (in years: 20–60) in the same dataset — their scales are very different, which can bias machine learning models.

```
Scaling Techniques
├── Standardization  → converts to z-scores  (mean=0, std=1)
└── Normalization    → scales to [0, 1] range  (min-max scaling)
```

---

## Standardization

### What is it?

**Standardization** converts a normal distribution into a **standard normal distribution** — making its mean 0 and standard deviation 1.

### Formula

```
      x − μ
z  = ───────
        σ

Where:
  x = original value
  μ = mean of the variable
  σ = standard deviation of the variable
  z = standardized value (z-score)
```

### What the result means

| z-score value | Interpretation          |
| :-----------: | ----------------------- |
|   Positive    | Value is above the mean |
|   Negative    | Value is below the mean |
|     Zero      | Value equals the mean   |

### Example

Salary data: μ = 20 lakhs, σ = 5 lakhs

```
x = 25 → z = (25 − 20) / 5 = +1.0   (1 std dev above mean)
x = 20 → z = (20 − 20) / 5 =  0.0   (at the mean)
x = 10 → z = (10 − 20) / 5 = −2.0   (2 std devs below mean)
```

---

## Normalization (Min-Max Scaling)

### What is it?

**Normalization** re-scales every value so it falls **between 0 and 1**, using the minimum and maximum of the variable.

### Formula

```
            x − x_min
x_new  =  ─────────────
           x_max − x_min

Where:
  x       = original value
  x_min   = minimum value of the variable
  x_max   = maximum value of the variable
  x_new   = scaled value (between 0 and 1)
```

### Example

Salary data: min = 3 lakhs, max = 50 lakhs

```
x = 4  → x_new = (4 − 3) / (50 − 3)  = 1/47  ≈ 0.021
x = 3  → x_new = (3 − 3) / (50 − 3)  = 0/47  = 0.000  (minimum → 0)
x = 50 → x_new = (50 − 3) / (50 − 3) = 47/47 = 1.000  (maximum → 1)
```

---

## Standardization vs Normalization — Key Differences

| Feature                 | Normalization (Min-Max)                            | Standardization (Z-score)                             |
| ----------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| Formula                 | (x − min) / (max − min)                            | (x − μ) / σ                                           |
| Output range            | **[0, 1]** — always bounded                        | **Any value** — unbounded                             |
| Values used in formula  | Min and max of variable                            | Mean and standard deviation                           |
| Preserves distribution? | **No** — ignores shape                             | **Yes** — shape is preserved                          |
| Affected by outliers?   | **Yes** — min/max are sensitive                    | Less affected                                         |
| Use when                | Features on different scales; distribution unknown | Converting to standard normal; distribution is normal |
| Risk                    | Outliers compress all other values toward 0        | None — distribution preserved                         |

---

## When to Use Which?

```
Has outliers?
  Yes → Standardization (robust to extremes)
  No  → Either works

Know the distribution?
  Yes, it's Normal → Standardization
  No / Unknown     → Normalization

Need values in [0, 1] range?
  Yes → Normalization
  No  → Either works

Applying ML algorithms?
  Distance-based (KNN, SVM, KMeans) → Normalization or Standardization
  Tree-based (Random Forest, XGBoost) → Neither needed
```

---

## Visual Intuition

```
Original Distribution (μ=50, σ=10):

        ╭───────╮
     ╭──╯       ╰──╮
  ╭──╯             ╰──╮
  20  30  40  50  60  70  80

After Standardization (μ=0, σ=1):
Same shape, re-labeled axis:
  -3  -2  -1   0   1   2   3

After Normalization:
Different shape if outliers exist — values squeezed into [0, 1].
```

---

## In Python

```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler

# Standardization
scaler = StandardScaler()
X_standardized = scaler.fit_transform(X)
# Result: mean ≈ 0, std ≈ 1

# Normalization
scaler = MinMaxScaler()
X_normalized = scaler.fit_transform(X)
# Result: all values in [0, 1]
```

---

## Summary

| Technique       | Output  | Preserves Shape | Outlier Effect | Best For                               |
| --------------- | :-----: | :-------------: | :------------: | -------------------------------------- |
| Standardization | z-score |       Yes       |      Low       | Normal data, unknown outlier risk      |
| Normalization   | [0, 1]  |       No        |      High      | Different scales, unknown distribution |

---

## Key Points

1. Both are **preprocessing steps** — applied before ML or analysis
2. Standardization → mean=0, std=1 — **shape preserved**
3. Normalization → [0, 1] — **shape not preserved**
4. Outliers hurt normalization more (they become min/max and crush other values)
5. Standardization is preferred when the data is known to be normally distributed
6. In Python: `StandardScaler` for standardization, `MinMaxScaler` for normalization
