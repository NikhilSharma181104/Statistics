# Empirical Rule (68-95-99.7 Rule)

## What is the Empirical Rule?

The **Empirical Rule** (also called the **68-95-99.7 Rule**) states that for any **normal distribution**, data is distributed around the mean as follows:

> **Applies only to normal (bell-shaped) distributions.**

---

## The Rule

|   Range    | % of Data | Description                                     |
| :--------: | :-------: | ----------------------------------------------- |
|   μ ± 1σ   |  **68%**  | 68% of data lies within 1 standard deviation    |
|   μ ± 2σ   |  **95%**  | 95% of data lies within 2 standard deviations   |
|   μ ± 3σ   | **99.7%** | 99.7% of data lies within 3 standard deviations |
| Beyond ±3σ | **0.3%**  | Considered **outliers**                         |

Each side of the mean contributes equally (the distribution is symmetric):

- Between μ and μ+1σ = **34%**, and between μ−1σ and μ = **34%** → total **68%**

---

## Visualization

```
                        99.7%
     ┌──────────────────────────────────────────┐
                       95%
          ┌──────────────────────────────┐
                      68%
               ┌──────────────┐
               │  34%  │  34% │
               │       │      │
─────┴─────┴──┴──┴──┴──┴──┴──┴──┴──┴──────
  -3σ   -2σ   -1σ   μ=0  +1σ  +2σ  +3σ

←0.15%→                              ←0.15%→
(outliers)                         (outliers)
```

---

## Example: Plant Heights (μ = 47.4 inches, σ = 2.4 inches)

First, find the boundaries for each standard deviation:

| Boundary | Calculation                   | Value (inches) |
| :------: | ----------------------------- | :------------: |
|  μ − 3σ  | 47.4 − (3 × 2.4) = 47.4 − 7.2 |    **40.2**    |
|  μ − 2σ  | 47.4 − (2 × 2.4) = 47.4 − 4.8 |    **42.6**    |
|  μ − 1σ  | 47.4 − (1 × 2.4) = 47.4 − 2.4 |    **45.0**    |
|  **μ**   | **47.4**                      |    **47.4**    |
|  μ + 1σ  | 47.4 + 2.4                    |    **49.8**    |
|  μ + 2σ  | 47.4 + 4.8                    |    **52.2**    |
|  μ + 3σ  | 47.4 + 7.2                    |    **54.6**    |

### Using the Rule to Answer Questions

**Q: What % of plants are shorter than 54.6 inches?**

```
54.6 = μ + 3σ  → this is the +3σ boundary

Everything to the LEFT of +3σ:
  = 99.7% (within ±3σ)  +  0.15% (left tail beyond −3σ)
  = 99.85%

Or simply:  100% − 0.15% (right tail) = 99.85%
```

**Answer: 99.85%** of plants are shorter than 54.6 inches.

**Q: What % of plants are between 45.0 and 49.8 inches?**

```
45.0 = μ − 1σ
49.8 = μ + 1σ

P(μ−1σ to μ+1σ) = 68%
```

**Answer: 68%**

---

## Outliers and the Empirical Rule

Values beyond **±3σ** are considered outliers:

- They make up only **0.3%** of the data (0.15% on each side)
- In a dataset of 1000 values, only ~3 would be outliers

```
Total data = 100%
Within ±3σ = 99.7%
Outliers   = 0.3%  (0.15% on left + 0.15% on right)
```

---

## Summary

```
Empirical Rule — Quick Reference

68%   → within ±1σ  from mean
95%   → within ±2σ  from mean
99.7% → within ±3σ  from mean
0.3%  → beyond ±3σ  → outliers

Condition: ONLY applies to Normal Distribution
```

---

## Key Points

1. The empirical rule **only works for normal distributions**
2. Easy way to estimate probabilities without calculations
3. ~68% is a rough "most of the data" range (±1σ)
4. ~95% is a "nearly all" range (±2σ)
5. Beyond ±3σ = practically guaranteed to be an outlier
6. The distribution is symmetric — each side of the mean gets equal percentages
