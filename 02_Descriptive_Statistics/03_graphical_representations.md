# Graphical Representations

Graphical representation is a key part of descriptive statistics. Plots allow you to **visually** understand:

- Distribution and spread of data
- Central tendency
- Frequency
- Relationships between variables
- Presence of outliers

Three main statistical plots: **Histogram**, **Box Plot**, **Scatter Plot**

---

## 1. Histogram

> **Where to apply:** Visualizing the distribution of customer ages to see which age bracket forms the bulk of your audience.

### What is it?

A histogram displays the **distribution of continuous data** by dividing it into intervals called **bins** and showing the **frequency** (count) of data in each bin.

```
Y-axis → Frequency (count of data points)
X-axis → Intervals / Bins
```

### How it works

- Data is divided into continuous intervals (bins)
- Each bar represents one bin
- Height of bar = number of data points in that interval

### Example

> Data values between 0–6:

```
Frequency
   |
40 |        ████
30 |   ████ ████
20 | ████ ████ ████
10 | ████ ████ ████ ████ ████
    0-1  1-2  2-3  3-4  4-5  5-6
         Bins (intervals)
```

### Key properties

- Bins are **adjacent** (touching) — unlike bar charts which have gaps
- You can increase or decrease the number of bins
- More bins = finer granularity; fewer bins = broader view
- Shows **shape, center, and spread** of data
- Useful for **outlier detection** (unusual bars far from the main distribution)

---

## Types of Histograms — Based on Skewness

> **Where to apply:** Visualizing the distribution of customer ages to see which age bracket forms the bulk of your audience.

### 1. Symmetric (Normal Distribution)

> **Where to apply:** Modeling biological measurements like human heights, which naturally form a bell curve.

- Bell-shaped curve
- Data is **evenly distributed** on both sides of center
- **Mean ≈ Median ≈ Mode** (all at the center)

```
      ▲
   ███████
  █████████
 ███████████
█████████████
─────────────
   Mean=Median=Mode
```

### 2. Right Skewed (Positive Skew)

- Tail extends to the **right**
- Outliers are on the **right side**
- **Mean > Median** (mean is pulled toward the outliers)

```
▲
██
████
██████
████████
██████████████─────
         outliers →
```

### 3. Left Skewed (Negative Skew)

- Tail extends to the **left**
- Outliers are on the **left side**
- **Median > Mean** (mean is pulled toward the outliers)

```
                    ▲
                   ██
                 ████
               ██████
─────────████████████
← outliers
```

### Summary: Mean vs Median in Skewed Distributions

> **Where to apply:** Finding the typical household income in a city where a few billionaires heavily skew the average.

| Distribution       | Relationship         |
| ------------------ | -------------------- |
| Symmetric (Normal) | Mean ≈ Median ≈ Mode |
| Right Skewed       | Mean > Median        |
| Left Skewed        | Median > Mean        |

---

## Types of Histograms — Based on Number of Peaks (Modes)

> **Where to apply:** Identifying the most frequently sold shoe size in a retail store to optimize inventory.

| Type       | Description | Peaks |
| ---------- | ----------- | ----- |
| Unimodal   | Single peak | 1     |
| Bimodal    | Two peaks   | 2     |
| Multimodal | Many peaks  | 3+    |

---

## 2. Box Plot (Whisker Plot)

> **Where to apply:** Visually comparing the salary distributions of different departments to quickly spot outliers.

### What is it?

A box plot (also called a **whisker plot**) visually shows the **spread** of data using five summary statistics and identifies **outliers**.

### Five-Number Summary

| Value       | Description                       |
| ----------- | --------------------------------- |
| Minimum     | Lower whisker boundary            |
| Q1          | 25th percentile (bottom of box)   |
| Q2 (Median) | 50th percentile (line inside box) |
| Q3          | 75th percentile (top of box)      |
| Maximum     | Upper whisker boundary            |

### Anatomy of a Box Plot

> **Where to apply:** Visually comparing the salary distributions of different departments to quickly spot outliers.

```
         ┌──────────┐
         │          │  ← Q3 (75th percentile)
         │          │
    ─────┼──────────┼─────  ← Median (Q2)
         │          │
         │          │  ← Q1 (25th percentile)
         └──────────┘
              │
              │  ← Lower Whisker = Q1 − 1.5 × IQR

    ●          ← Outlier (below lower whisker)
```

### Whisker Calculations

```
Upper Whisker = Q3 + 1.5 × IQR
Lower Whisker = Q1 − 1.5 × IQR

IQR = Q3 − Q1
```

Any value **beyond the whiskers** is an **outlier** and plotted as a dot (●).

### What Box Plot tells you

> **Where to apply:** Visually comparing the salary distributions of different departments to quickly spot outliers.

- **Box** = middle 50% of the data (IQR)
- **Line in box** = Median
- **Whiskers** = range of non-outlier data
- **Dots beyond whiskers** = Outliers

### When to use

- Comparing spread across groups
- Identifying outliers quickly
- Showing distribution without assuming a shape

---

## 3. Scatter Plot

> **Where to apply:** Visualizing the relationship between marketing spend and sales revenue to see if they move together.

### What is it?

A scatter plot visualizes the **relationship between two continuous (numerical) variables**.

```
Y-axis → Variable 2
X-axis → Variable 1
Each point → One observation (joint value of both variables)
```

### How it works

- Each data point is plotted as a dot at (x, y) coordinates
- You look at the **pattern** of dots to understand the relationship

### Types of Correlation Shown by Scatter Plots

> **Where to apply:** Visualizing the relationship between marketing spend and sales revenue to see if they move together.

#### Positive Correlation

- As Variable 1 increases → Variable 2 also increases
- Points go **upward left to right**

```
Y  ●
   │    ●
   │  ●
   │●
   └──────X
```

#### Negative Correlation

- As Variable 1 increases → Variable 2 decreases
- Points go **downward left to right**

```
Y ●
  │●
  │  ●
  │    ●
  └──────X
```

#### No Correlation

- No visible pattern
- Points are **randomly scattered**

```
Y    ●  ●
  ●     ●
     ●    ●
  ●    ●
  └──────X
```

### Scatter Plot with Regression Line

> **Where to apply:** Visualizing the relationship between marketing spend and sales revenue to see if they move together.

Adding a **regression line** (line of best fit) makes trends easier to see:

- Upward slope → positive correlation
- Downward slope → negative correlation
- Flat/random → no correlation

### Uses of Scatter Plot

> **Where to apply:** Visualizing the relationship between marketing spend and sales revenue to see if they move together.

- Identify **type of relationship** (positive/negative/none)
- Identify **outliers** (points far from the main cluster)
- Assess **strength** of relationship visually
- Explore data before applying correlation/regression analysis

---

## Comparison of the Three Plots

| Plot         | Best For                           | Shows                              |
| ------------ | ---------------------------------- | ---------------------------------- |
| Histogram    | Distribution of one variable       | Shape, frequency, skewness         |
| Box Plot     | Spread and outliers                | IQR, median, outliers              |
| Scatter Plot | Relationship between two variables | Correlation direction and strength |

---

## Quick Reference

```
Want to see data distribution?     → Histogram
Want to find outliers easily?      → Box Plot
Want to see relationship?          → Scatter Plot
```
