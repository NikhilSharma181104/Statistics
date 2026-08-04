# Sampling Techniques

Sampling techniques are **methods used to select a sample (subset) from a population**.

---

## Why Do We Need Sampling Techniques?

Choosing the right sampling technique ensures:

- The sample **accurately represents** the population
- Results are **unbiased and reliable**
- Resources (time, cost) are used efficiently

---

## Four Main Sampling Techniques

```
Sampling Techniques
├── 1. Random Sampling
├── 2. Stratified Sampling
├── 3. Systematic Sampling
└── 4. Cluster Sampling
```

---

## 1. Random Sampling (Simple Random Sampling)

### How it works

- Every individual in the population has an **equal chance** of being selected
- Selection is completely random — no system, no pattern

### Visual

```
Population: ● ● ● ● ● ● ● ● ● ● ● ● ● ●

Randomly pick any 5:
Sample:  ●   ●     ●       ●     ●
```

### When to use

- When the population is **homogeneous** (similar characteristics)
- When you want the **simplest** approach

### Pros & Cons

| Pros                      | Cons                                       |
| ------------------------- | ------------------------------------------ |
| Simple and unbiased       | May miss certain subgroups                 |
| Equal chance for everyone | Not ideal for large or diverse populations |

---

## 2. Stratified Sampling

### How it works

1. **Divide** the population into subgroups called **strata** based on a characteristic (e.g., gender, age group)
2. **Randomly select** individuals from **each stratum**

### Visual

```
Population divided by Gender:

Stratum 1 (Males):   ● ● ● ● ● ● ●
                     Select →  ●  ●  ●

Stratum 2 (Females): ● ● ● ● ●
                     Select →  ●  ●

Sample = {3 Males + 2 Females}
```

### When to use

- When the population has **distinct subgroups** that matter for the study
- When you want **proportional representation** of all subgroups

### Pros & Cons

| Pros                                  | Cons                                    |
| ------------------------------------- | --------------------------------------- |
| Ensures all subgroups are represented | Requires knowledge of population strata |
| More accurate for diverse populations | More complex than random sampling       |

---

## 3. Systematic Sampling

### How it works

1. Start from a **random starting point**
2. Select **every k-th element** from the population list

### Example

- Population of 100 people
- Select every 10th person → k = 10
- Start at person #3 → select 3, 13, 23, 33, 43...

### Visual

```
Population: 1  2  [3]  4  5  6  7  8  9  10
           11 12  [13] 14 15 16 17 18 19  20
           21 22  [23] ...

Sample = {3, 13, 23, 33, ...}
```

### When to use

- When a **complete ordered list** of the population is available
- Quick and easy to implement

### Pros & Cons

| Pros                               | Cons                                                |
| ---------------------------------- | --------------------------------------------------- |
| Easy to implement                  | May introduce bias if there's a pattern in the list |
| Spread across the whole population | Not truly random                                    |

---

## 4. Cluster Sampling

### How it works

1. **Divide** the population into groups called **clusters**
2. **Randomly select entire clusters** (not individuals from each cluster)
3. Study all individuals within the selected clusters

### Visual

```
Population divided into 3 Clusters:

Cluster 1: ● ● ● ●    ← Selected (entire cluster)
Cluster 2: ● ● ●
Cluster 3: ● ● ● ●    ← Selected (entire cluster)

Sample = All members of Cluster 1 + Cluster 3
```

### When to use

- When the population is **geographically spread out**
- When it's impractical to list and sample all individuals

### Pros & Cons

| Pros                                 | Cons                                             |
| ------------------------------------ | ------------------------------------------------ |
| Cost-effective for large populations | Less accurate if clusters are not representative |
| Practical when population is spread  | Higher sampling error possible                   |

---

## Stratified vs. Cluster — Key Difference

| Aspect         | Stratified Sampling                           | Cluster Sampling                      |
| -------------- | --------------------------------------------- | ------------------------------------- |
| Division basis | Based on a characteristic (e.g., gender)      | Based on location or natural grouping |
| Selection      | Randomly pick **individuals from each group** | Randomly pick **entire groups**       |
| Coverage       | All subgroups represented                     | Only selected clusters studied        |

---

## Comparison Table

| Technique  | Divides Population? | Selection Method         | Best For                          |
| ---------- | ------------------- | ------------------------ | --------------------------------- |
| Random     | No                  | Completely random        | Homogeneous populations           |
| Stratified | Yes (into strata)   | Random from each stratum | Diverse populations               |
| Systematic | No                  | Every k-th element       | Ordered lists available           |
| Cluster    | Yes (into clusters) | Entire random cluster    | Geographically spread populations |

---

## Factors That Influence Choice of Sampling Technique

1. **Nature of the population** — Is it homogeneous or diverse?
2. **Research objective** — What are you trying to study?
3. **Available resources** — Time, budget, manpower

---

## Summary

```
Need simple & unbiased?           → Random Sampling
Need all subgroups represented?   → Stratified Sampling
Have an ordered list?             → Systematic Sampling
Population spread geographically? → Cluster Sampling
```
