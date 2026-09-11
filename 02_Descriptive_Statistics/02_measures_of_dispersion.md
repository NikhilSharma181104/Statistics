# Measures of Dispersion

## What is Dispersion?

Measures of dispersion (also called **spread or variability**) describe **how spread out** the data points are from the center (mean/median).

> Two datasets can have the **same mean but very different spreads**.

### Example

```
Dataset A: 4, 5, 5, 6       → Mean = 5, small spread
Dataset B: 1, 3, 7, 9       → Mean = 5, large spread

Both have mean = 5, but the distribution is very different!
```

This is why we need measures of dispersion alongside measures of central tendency.

---

## Measures of Dispersion

```
Measures of Dispersion
├── Range
├── Quartiles (Q1, Q2, Q3)
├── Percentiles
├── Inter-Quartile Range (IQR)
├── Variance
└── Standard Deviation
```

---

## 1. Range

> **Where to apply:** Looking at the difference between the highest and lowest daily temperatures in a given month.

### Definition

The difference between the **maximum** and **minimum** value in the dataset.

### Formula

```
Range = Maximum Value − Minimum Value
```

### Example

> Data: 1, 2, 3, 4, 5

```
Range = 5 − 1 = 4
```

### Limitation — Sensitive to Outliers

> Data: 1, 2, 3, 4, **50**

```
Range = 50 − 1 = 49  ← Misleading due to outlier
```

### Properties

| Property                       | Description                                       |
| ------------------------------ | ------------------------------------------------- |
| Sensitive to extreme values    | One outlier can completely change the range       |
| Does not consider distribution | Tells nothing about how data is spread internally |
| Best for                       | Small datasets, quick overview                    |

---

## 2. Quartiles

### Definition

Quartiles **divide your dataset into four equal parts** using three cut points: Q1, Q2, Q3.

```
Min ──── Q1 ──── Q2 ──── Q3 ──── Max
     25%     25%     25%     25%
```

| Quartile | Also Called              | Position                |
| -------- | ------------------------ | ----------------------- |
| Q1       | 25th Percentile          | Below this: 25% of data |
| Q2       | 50th Percentile / Median | Below this: 50% of data |
| Q3       | 75th Percentile          | Below this: 75% of data |

### Formulas

```
Q1 = value at position (n + 1) / 4
Q2 = value at position (n + 1) / 2
Q3 = value at position 3(n + 1) / 4
```

> The formula gives the **term (position)**, not the value directly. Go to that position in the sorted data.

### Example

> Data: 3, 5, 7, 8, 9, 11, 13 → n = 7

```
Q1 position = (7+1)/4  = 2   → Q1 = 5
Q2 position = (7+1)/2  = 4   → Q2 = 8
Q3 position = 3(7+1)/4 = 6   → Q3 = 11
```

---

## 3. Percentiles

> **Where to apply:** Determining that a student's test score is in the 90th percentile, meaning they scored better than 90% of the class.

### Definition

Percentiles divide your data into **100 equal parts**.

> The **p-th percentile** is the value below which **p%** of the data falls.

### Relationship to Quartiles

| Quartile | Percentile Equivalent |
| -------- | --------------------- |
| Q1       | 25th Percentile       |
| Q2       | 50th Percentile       |
| Q3       | 75th Percentile       |

### General Formula

```
Position = (P / 100) × (n + 1)

where P = desired percentile (e.g., 25, 50, 75, 90)
      n = number of observations
```

### Example

To find the 30th percentile of 7 data points:

```
Position = (30/100) × (7+1) = 0.3 × 8 = 2.4
→ Interpolate between 2nd and 3rd values
```

---

## 4. Inter-Quartile Range (IQR)

> **Where to apply:** Looking at the difference between the highest and lowest daily temperatures in a given month.

### Definition

The IQR is the **range of the middle 50% of the data**.

### Formula

```
IQR = Q3 − Q1
```

### Why IQR is Better than Range

> **Where to apply:** Looking at the difference between the highest and lowest daily temperatures in a given month.

- IQR is **not sensitive to outliers**
- Outliers fall in the extreme ends (below Q1 or above Q3)
- IQR focuses only on the middle portion

### Example

> Q1 = 5, Q3 = 11

```
IQR = 11 − 5 = 6
```

### Use of IQR

- Detecting outliers: values below `Q1 − 1.5×IQR` or above `Q3 + 1.5×IQR` are outliers
- Used in **Box Plots**

---

## 5. Variance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

### Definition

Variance measures the **average squared deviation of each data point from the mean**.

> In simple terms: How far are the data points from the mean, on average?

### Formula

```
Variance (σ²) = Σ(xᵢ − μ)² / n

where:
  xᵢ = individual data point
  μ  = mean of the dataset
  n  = total number of data points
```

### Steps to Calculate Variance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

1. Find the **mean** of the dataset
2. For each value, calculate `(value − mean)²`
3. Sum all squared differences
4. Divide by `n`

### Example

> Data: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10

```
Mean = 5.5

Squared differences:
(1-5.5)² = 20.25
(2-5.5)² = 12.25
(3-5.5)² = 6.25
(4-5.5)² = 2.25
(5-5.5)² = 0.25
(6-5.5)² = 0.25
(7-5.5)² = 2.25
(8-5.5)² = 6.25
(9-5.5)² = 12.25
(10-5.5)²= 20.25

Sum = 82.5
Variance = 82.5 / 10 = 8.25
```

### Limitation

- Variance is in **squared units** (e.g., if data is in kg, variance is in kg²)
- Harder to interpret directly → use **Standard Deviation** instead

---

## 6. Standard Deviation

> **Where to apply:** Setting quality control limits on a factory floor to see if part sizes are deviating too much from the blueprint.

### Definition

Standard deviation is the **square root of variance**.

```
Standard Deviation (σ) = √Variance = √(Σ(xᵢ − μ)² / n)
```

### Why Standard Deviation is preferred over Variance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

| Aspect           | Variance                 | Standard Deviation         |
| ---------------- | ------------------------ | -------------------------- |
| Unit             | Squared units (kg²)      | Same as original data (kg) |
| Interpretability | Hard to interpret        | Easy to interpret          |
| Usage            | Intermediate calculation | Final spread measure       |

### Example (from above)

```
Variance = 8.25
Standard Deviation = √8.25 ≈ 2.87
```

> The data points are on average **~2.87 units away** from the mean.

---

## Summary Table

| Measure              | Formula        | Sensitive to Outliers? | Use Case                             |
| -------------------- | -------------- | ---------------------- | ------------------------------------ |
| Range                | Max − Min      | Yes                    | Quick overview                       |
| IQR                  | Q3 − Q1        | No                     | Middle 50% spread, outlier detection |
| Variance             | Σ(x−μ)²/n      | Yes                    | Intermediate calculation             |
| Standard Deviation   | √Variance      | Yes                    | Most common spread measure           |
| Quartiles (Q1,Q2,Q3) | Position-based | No                     | Data segmentation                    |
| Percentiles          | (P/100)×(n+1)  | No                     | Data position analysis               |

---

## Key Insight

> Measures of central tendency tell you **where** the center of data is.  
> Measures of dispersion tell you **how spread out** the data is around that center.  
> **Always use both together** to get a complete picture of the dataset.
