# Outliers and Their Impact

## What are Outliers?

Outliers are **data points that are significantly different** from the rest of the data — either very large or very small compared to the normal distribution of values.

> Outliers are extreme values that deviate far from the general pattern of the data.

---

## Visual Identification of Outliers

### In a Distribution Plot

```
Normal data:  ●●●●●●●●●●●●●●●●●●●●
Outlier:                              ●  (far from the rest)
```

### In a Histogram

> **Where to apply:** Visualizing the distribution of customer ages to see which age bracket forms the bulk of your audience.

- **Right skewed** → Outlier appears as a bar on the far right
- **Left skewed** → Outlier appears as a bar on the far left

```
Right Skewed (outlier on right):      Left Skewed (outlier on left):
▲                                     ▲
██                                              ██
████                                        ████
██████                               ██████
████████████────●                ●────████████████
                 ↑ outlier        ↑ outlier
```

### In a Box Plot

> **Where to apply:** Visually comparing the salary distributions of different departments to quickly spot outliers.

- Data points **beyond the whiskers** are outliers
- Plotted as individual dots (●)

```
Upper Whisker ──────────
                 Box (IQR)
Lower Whisker ──────────
    ●   ← Outlier (below lower whisker)
```

---

## Impact of Outliers on Data Analysis

| Measure                | Impact of Outliers                                   |
| ---------------------- | ---------------------------------------------------- |
| **Mean**               | Highly sensitive — gets pulled toward extreme values |
| **Median**             | Robust — not affected by outliers                    |
| **Mode**               | Not affected                                         |
| **Range**              | Directly affected — can be misleading                |
| **Variance / Std Dev** | Inflated by outliers                                 |
| **Correlation**        | Can be distorted                                     |

### Example — Effect on Mean

```
Normal data: 2, 4, 6, 8, 10
Mean = 6  ✓ (correct center)

With outlier: 2, 4, 6, 8, 10, 100
Mean = 21.67  ✗ (misleading — not a true center)
```

---

## Methods to Detect Outliers

### Method 1: IQR Method (Inter-Quartile Range)

> **Where to apply:** Looking at the difference between the highest and lowest daily temperatures in a given month.

The most common method for detecting outliers statistically.

```
Step 1: Calculate Q1 and Q3
Step 2: Calculate IQR = Q3 − Q1
Step 3: Calculate whisker boundaries:
        Upper Whisker = Q3 + 1.5 × IQR
        Lower Whisker = Q1 − 1.5 × IQR
Step 4: Any value beyond these boundaries is an outlier
```

**Rule:**

```
Value < (Q1 − 1.5 × IQR)  → Lower Outlier
Value > (Q3 + 1.5 × IQR)  → Upper Outlier
```

### Method 2: Z-Score Method

> **Where to apply:** Detecting credit card fraud by flagging a transaction that is 4 standard deviations higher than a user's normal spending.

Based on **standard deviations from the mean**. Uses the normal distribution.

```
Z-score = (x − μ) / σ

where:
  x = data point
  μ = mean
  σ = standard deviation
```

**Rule (Empirical / 3-Sigma Rule):**

```
|Z| > 3  → Outlier
```

In a normal distribution:

- 68% of data falls within ±1 standard deviation
- 95% within ±2 standard deviations
- 99.7% within ±3 standard deviations
- Values **beyond ±3σ** are treated as outliers

```
         ←68%→
       ←──95%──→
     ←────99.7%────→
─────┼──┼──┼──┼──┼──┼──────
  -3σ -2σ -1σ  μ +1σ +2σ +3σ
  ↑ Outliers               ↑ Outliers
```

---

## How to Handle Outliers

| Approach                | When to Use                                              |
| ----------------------- | -------------------------------------------------------- |
| **Remove them**         | Confirmed data entry errors or irrelevant extreme values |
| **Keep them**           | Valid extreme values that represent real phenomena       |
| **Cap/Floor them**      | Replace with whisker boundary (winsorization)            |
| **Use robust measures** | Use median instead of mean; IQR instead of std dev       |
| **Analyze separately**  | Sometimes outliers tell an important story               |

> Always **investigate before removing** — an outlier might be the most important data point!

---

## Summary

| Aspect                | Description                                       |
| --------------------- | ------------------------------------------------- |
| Definition            | Data points unusually far from the rest           |
| Visual detection      | Histogram (skew), Box plot (dots beyond whiskers) |
| Statistical detection | IQR method, Z-score method                        |
| Impact                | Distorts mean, range, variance, correlation       |
| Treatment             | Remove, cap, or use robust statistics             |
