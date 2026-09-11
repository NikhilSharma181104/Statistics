# ANOVA (Analysis of Variance)

## What is ANOVA?

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

**ANOVA** (Analysis of Variance) is used to compare the means of **more than two groups** simultaneously.

> Z-test and t-test → compare 2 groups max.  
> ANOVA → compare 3 or more groups.

ANOVA is also called the **F-test** because it computes an **F-statistic** (just as z-test computes a z-score and t-test computes a t-score).

---

## When to Use ANOVA

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

| Condition                           |       Use       |
| ----------------------------------- | :-------------: |
| Compare 2 groups                    | Z-test / T-test |
| Compare **3 or more** groups        |    **ANOVA**    |
| Numerical response variable         |        ✓        |
| 1 or 2 categorical factor variables |        ✓        |

---

## Hypotheses in ANOVA

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

```
H₀ : μ₁ = μ₂ = μ₃ = ... = μₖ    (all group means are equal)
H₁ : at least one μᵢ ≠ the others (at least one group is different)
```

The alternate hypothesis has multiple cases — any one of these makes it true:

```
μ₁ ≠ μ₂ = μ₃
μ₁ = μ₂ ≠ μ₃
μ₁ ≠ μ₂ ≠ μ₃
```

---

## Types of ANOVA

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

```
ANOVA
├── One-Way ANOVA   → 1 factor variable affecting 1 response variable
└── Two-Way ANOVA   → 2 factor variables affecting 1 response variable
```

---

## One-Way ANOVA

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

### What is it?

One independent variable (factor) with 3+ levels (groups), and one dependent variable (response).

```
Factor Variable (1)  →  Response Variable (1)

Example:
  Factor:   Teaching method  (3 classes = 3 levels)
  Response: Exam score
```

### Example

> 3 classes taught by different teachers. Does the teacher make a significant difference in exam scores?

```
H₀ : μ₁ = μ₂ = μ₃   (all three classes score the same)
H₁ : at least one μ is different

Samples: Class 1 scores, Class 2 scores, Class 3 scores
→ One-Way ANOVA
```

---

## Two-Way ANOVA

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

### What is it?

**Two** independent variables (factors) affect one dependent variable (response).

```
Factor 1  ──┐
            ├──→  Response Variable
Factor 2  ──┘
```

### Example

> Researchers study how **fertilizer type** and **planting density** together affect **crop yield**.

```
Factor 1: Fertilizer type    (independent variable)
Factor 2: Planting density   (independent variable)
Response: Crop yield         (dependent variable)

→ Two-Way ANOVA
```

Both factors are tested simultaneously — you can also detect if there is an **interaction effect** between the two factors.

---

## ANOVA Formula (F-Statistic)

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

```
        MSB
F  =  ──────
        MSW

Where:
  MSB = Mean Square Between groups  (variance due to factor)
  MSW = Mean Square Within groups   (variance due to random error)
```

### Mean Square Between Groups (MSB)

```
        SSB
MSB = ───────
       df_B

SSB = Σᵢ nᵢ × (x̄ᵢ − x̄_grand)²

df_B = k − 1   (k = number of groups)
```

### Mean Square Within Groups (MSW)

```
        SSW
MSW = ───────
       df_W

SSW = Σᵢ Σⱼ (xᵢⱼ − x̄ᵢ)²

df_W = N − k   (N = total observations, k = number of groups)
```

### What F tells us

```
Large F  →  Between-group variance >> Within-group variance
         →  Groups are very different  →  Reject H₀
Small F  →  Between-group variance ≈ Within-group variance
         →  Groups are similar  →  Fail to reject H₀
```

---

## ANOVA vs Z/T Tests

> **Where to apply:** Comparing the average crop yields of three different types of fertilizer at the same time.

| Feature          | Z-Test / T-Test |       ANOVA        |
| ---------------- | :-------------: | :----------------: |
| Number of groups |        2        |     3 or more      |
| Test statistic   |     z or t      |         F          |
| Null hypothesis  |     μ₁ = μ₂     | μ₁ = μ₂ = μ₃ = ... |
| Also known as    |        —        |       F-test       |

---

## Key Points

1. ANOVA = F-test — both names refer to the same thing
2. Use when comparing **3 or more groups**
3. **One-Way** = one factor variable; **Two-Way** = two factor variables
4. H₀ = all means equal; H₁ = at least one is different
5. Large F-value → reject H₀ → at least one group mean is significantly different
6. ANOVA tells you _that_ a difference exists — post-hoc tests (Tukey, Bonferroni) tell you _which_ groups differ
