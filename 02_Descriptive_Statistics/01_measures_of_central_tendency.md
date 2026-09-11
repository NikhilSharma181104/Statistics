# Measures of Central Tendency

## What is Central Tendency?

Measures of central tendency describe the **center of a dataset** — a single representative value around which data points tend to cluster.

> These measures answer: "What is the typical or central value in this dataset?"

---

## Three Measures of Central Tendency

```
Central Tendency
├── Mean   (Average)
├── Median (Middle Value)
└── Mode   (Most Frequent Value)
```

---

## 1. Mean (Average)

### Definition

The **mean** is the sum of all values divided by the total number of values.

### Formula

```
Mean (x̄) = (Sum of all values) / (Number of values)
         = (x₁ + x₂ + ... + xₙ) / n
```

### Example

> Data: 2, 4, 6, 8, 10

```
Mean = (2 + 4 + 6 + 8 + 10) / 5
     = 30 / 5
     = 6
```

### When to use

- Numerical variables
- Data **without outliers or extreme values**

### Limitation — Effect of Outliers

> Data: 2, 4, 6, 8, 10, **100**

```
Mean = (2 + 4 + 6 + 8 + 10 + 100) / 6
     = 130 / 6
     = 21.67  ← Misleading! True center should be ~6
```

**The outlier (100) has skewed the mean significantly.**  
In such cases, the mean is not a reliable measure.

---

## 2. Median

> **Where to apply:** Finding the typical household income in a city where a few billionaires heavily skew the average.

### Definition

The **median** is the **middle value** of an ordered dataset.

### How to Calculate

1. **Sort** the data in ascending order
2. Find the middle value:
   - If **odd** number of values → middle value is the median
   - If **even** number of values → average of the two middle values

### Formula

- For odd n: `Median = value at position (n+1)/2`
- For even n: `Median = average of values at positions n/2 and (n/2)+1`

### Example — Odd Count

> Data: 3, 7, 5, 9, 1 → Sorted: 1, 3, **5**, 7, 9

```
n = 5 (odd)
Median = value at position (5+1)/2 = 3rd position = 5
```

### Example — Even Count

> Data: 1, 3, **5, 7**, 9, 11

```
n = 6 (even)
Two middle values: 5 and 7
Median = (5 + 7) / 2 = 6
```

### When to use

- Numerical variables
- When **outliers or extreme values are present**
- When data is **skewed**

### Why Median is Better with Outliers

> **Where to apply:** Finding the typical household income in a city where a few billionaires heavily skew the average.

> Data: 2, 4, 6, 8, 10, 100 → Sorted: 2, 4, **6, 8**, 10, 100

```
Median = (6 + 8) / 2 = 7  ← Reasonable center, unaffected by 100
Mean   = 21.67            ← Skewed by the outlier
```

**Median is not affected by extreme values** because outliers fall at the ends of the sorted data, not in the middle.

---

## 3. Mode

> **Where to apply:** Identifying the most frequently sold shoe size in a retail store to optimize inventory.

### Definition

The **mode** is the value that appears **most frequently** in a dataset.

### When to use

- **Categorical variables** (most useful)
- Numerical variables with **small number of unique values**

### Types of Mode

> **Where to apply:** Identifying the most frequently sold shoe size in a retail store to optimize inventory.

| Type       | Description                      | Example                                          |
| ---------- | -------------------------------- | ------------------------------------------------ |
| No mode    | All values appear once           | {1, 2, 3, 4, 5}                                  |
| Unimodal   | One value appears most           | {1, **2**, **2**, **2**, 3, 4} → Mode = 2        |
| Bimodal    | Two values tie for most frequent | {**2**, **2**, 3, **4**, **4**} → Mode = 2 and 4 |
| Multimodal | More than two modes              | Multiple values with same highest frequency      |

### Example

> Data: 1, 2, 2, 2, 3, 4, 4, 5, 7, 7

```
Frequency:
1 → 1 time
2 → 3 times  ← Most frequent
3 → 1 time
4 → 2 times
5 → 1 time
7 → 2 times

Mode = 2
```

---

## When to Use Which Measure?

| Condition                           | Best Measure |
| ----------------------------------- | ------------ |
| Numerical data, no outliers         | **Mean**     |
| Numerical data, with outliers       | **Median**   |
| Numerical data, skewed distribution | **Median**   |
| Categorical variable                | **Mode**     |
| Numerical with few unique values    | **Mode**     |

---

## Summary Comparison

| Measure | Definition    | Affected by Outliers?  | Best For                     |
| ------- | ------------- | ---------------------- | ---------------------------- |
| Mean    | Sum / Count   | Yes — highly sensitive | Numerical, symmetric data    |
| Median  | Middle value  | No — robust            | Numerical with outliers/skew |
| Mode    | Most frequent | No                     | Categorical data             |

---

## Key Insight

> Just knowing the center is not enough to fully understand a dataset.  
> You also need to understand the **spread** of the data — which is covered by **Measures of Dispersion**.
