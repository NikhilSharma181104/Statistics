# Hypothesis Testing — Introduction

## What is a Hypothesis?

A **hypothesis** is a tentative statement or claim that needs to be proved or disproved using data.

> In statistics, a hypothesis is a statement about a **population parameter** that we test using sample data.

---

## What is Hypothesis Testing?

> **Where to apply:** Scientifically proving whether a new drug actually cures a disease better than a placebo.

**Hypothesis testing** is a statistical method used to evaluate a claim about a population parameter by comparing sample data against that claim.

```
Claim / Statement
       ↓
Collect Sample Data
       ↓
Analyze the Data
       ↓
Accept or Reject the Hypothesis
```

> Without hypothesis testing, conclusions drawn from analysis could be wrong — leading to bad decisions.

---

## Why It Matters

- In data analysis and data science, you often give conclusions based on data
- If you cannot statistically prove your claim, the conclusion may be incorrect
- Hypothesis testing gives a **rigorous, evidence-based** way to validate findings
- Very common in **interviews** — understanding when and how to apply it is essential

---

## Types of Hypothesis

There are exactly **two** hypotheses in every test:

```
Hypothesis Testing
├── Null Hypothesis (H₀)       — the default position
└── Alternate Hypothesis (H₁)  — the opposite claim
```

### Null Hypothesis (H₀)

> **Where to apply:** Assuming a new marketing campaign had NO effect on sales, until proven otherwise by data.

- The **baseline / default statement** you are trying to test
- States there is **no significant difference or effect**
- Represented as: **H₀**
- We either accept or reject this

> Example: "The sanitizer kills 99% of germs" → H₀: p = 99%

### Alternate Hypothesis (H₁)

> **Where to apply:** Proving that a new algorithm is statistically faster than the old one.

- The **logical opposite** of the null hypothesis
- States there **is** a significant difference or effect
- Represented as: **H₁**
- Accepted automatically if H₀ is rejected

> Example: H₁: p < 99%

### Key Rule

```
Only one can be true at a time — they are mutually exclusive.

Reject H₀   →  Accept H₁
Accept H₀   →  H₁ is false
```

---

## Example 1: Average Height of India

**Claim:** The average height of people in India is more than 170 cm.

```
H₀ : μ = 170 cm   (no difference — height equals 170)
H₁ : μ > 170 cm   (the claim we want to prove)
```

---

## Example 2: Sanitizer Effectiveness

**Claim:** A sanitizer company claims their product kills 99% of germs.

```
H₀ : p = 99%   (the claim is true — sanitizer kills 99%)
H₁ : p < 99%   (the claim is false — kills less than 99%)
```

We collect sample data (test the sanitizer), analyze results, then decide:

- Do the results support H₀ (accept) — sanitizer works as claimed
- Or do they contradict H₀ (reject) — the claim is false

---

## How Hypothesis Testing Relates to Estimation

> **Where to apply:** Scientifically proving whether a new drug actually cures a disease better than a placebo.

| Concept             | Purpose                                                             |
| ------------------- | ------------------------------------------------------------------- |
| Point Estimation    | Give a single estimate of a population parameter                    |
| Interval Estimation | Give a range for the population parameter                           |
| Hypothesis Testing  | Decide if a specific claim about the parameter is supported by data |

---

## Summary

```
Hypothesis Testing
│
├── H₀ (Null)      → Default statement → "no effect / no difference"
├── H₁ (Alternate) → Opposite claim    → "significant effect / difference"
│
├── Based on: Sample data evidence
├── Decision: Accept H₀  OR  Reject H₀ (→ Accept H₁)
└── Mutually exclusive: only one can be true
```

---

## Key Points

1. A hypothesis is a **testable claim** about a population parameter
2. **H₀** = null (default), **H₁** = alternate (opposite)
3. We never "prove" H₁ directly — we either reject or fail to reject H₀
4. Decision is always **based on data** (sample evidence)
5. Hypothesis testing prevents wrong conclusions in data analysis
