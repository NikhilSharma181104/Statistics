# Level of Significance and P-Value

## Level of Significance (α)

### What is it?

The **level of significance (α)** is a **predetermined threshold** that acts as the boundary for deciding whether to reject the null hypothesis.

> It defines how much risk of being wrong we are willing to accept.

```
α = probability of incorrectly rejecting a true H₀
```

### Common Values

|  α   | Confidence | Used In                        |
| :--: | :--------: | ------------------------------ |
| 0.05 |    95%     | Most common — general analysis |
| 0.01 |    99%     | Medical / critical decisions   |
| 0.10 |    90%     | Exploratory research           |

### Rejection Region

The rejection region is the area in the distribution where, if the test statistic falls, we **reject H₀**.

```
Normal Distribution — Rejection Regions

        α/2                         α/2
       (2.5%)                      (2.5%)
  ████████│                        │████████
──────────│────────────────────────│──────────
   Reject │     Accept H₀          │  Reject
    H₀    │   (95% of area)        │   H₀
         -z(α/2)                +z(α/2)
          -1.96                  +1.96
```

For α = 0.05:

- α/2 = 0.025 on each tail (two-tailed test)
- Critical value: z = ±1.96

---

## P-Value

> **Where to apply:** Determining that the probability of a website redesign increasing clicks purely by chance is only 2%, so the redesign is a success.

### What is it?

The **p-value** is the probability of obtaining a result **as extreme or more extreme** than what was observed, **assuming H₀ is true**.

> It measures the **strength of evidence against H₀** — the smaller the p-value, the stronger the evidence to reject H₀.

```
Small p-value  →  Strong evidence against H₀  →  Reject H₀
Large p-value  →  Weak evidence against H₀    →  Fail to reject H₀
```

---

## Decision Rule

Compare the p-value to α:

```
if p-value < α  →  Reject H₀   (result is statistically significant)
if p-value ≥ α  →  Fail to reject H₀  (not enough evidence)
```

### Example

|  α   | p-value | Decision                      |
| :--: | :-----: | ----------------------------- |
| 0.05 |  0.02   | p < α → **Reject H₀**         |
| 0.05 |  0.08   | p ≥ α → **Fail to reject H₀** |
| 0.01 |  0.005  | p < α → **Reject H₀**         |

---

## Visualizing p-value on the Distribution

> **Where to apply:** Determining that the probability of a website redesign increasing clicks purely by chance is only 2%, so the redesign is a success.

```
For a right-tailed test with observed z = 2.5:

          │
          │               ████ ← p-value = area in this tail
          │          █████████
     ─────│─────────────────────
          │    H₀ region
                         z=2.5
                         ↑
                    test statistic
```

If this shaded area (p-value) is less than α, we reject H₀.

---

## α vs p-value — Key Difference

> **Where to apply:** Determining that the probability of a website redesign increasing clicks purely by chance is only 2%, so the redesign is a success.

| Concept     | What it is                               | Set by         |
| ----------- | ---------------------------------------- | -------------- |
| **α**       | Threshold decided before the test        | Researcher     |
| **p-value** | Computed from actual data after the test | Data / formula |

---

## Summary

```
Level of Significance (α)
  → Predetermined threshold (commonly 0.05)
  → Defines the rejection region

P-value
  → Computed from sample data
  → Probability of seeing this result if H₀ were true

Decision Rule:
  p-value < α  →  Reject H₀ (statistically significant)
  p-value ≥ α  →  Fail to reject H₀
```

---

## Key Points

1. α is set **before** the test; p-value is computed **after**
2. Lower α = stricter test = harder to reject H₀
3. p-value < α → **reject H₀** → result is statistically significant
4. "Statistically significant" does NOT mean practically important — it means the result is unlikely due to chance
5. α = 0.05 is the industry standard in most fields; medical fields use 0.01
