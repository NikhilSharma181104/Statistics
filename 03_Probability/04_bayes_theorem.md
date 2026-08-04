# Bayes Theorem

## What is Bayes Theorem?

Bayes Theorem (named after **Reverend Thomas Bayes**) is a mathematical formula used to **update the probability of an event based on new evidence**.

> "As new information becomes available, Bayes Theorem helps us revise our probability estimates."

It is one of the most important and widely used theorems in statistics, machine learning, and data science.

---

## Formula

```
P(A | B) = P(B | A) × P(A)
           ─────────────────
                P(B)
```

### Components Explained

| Term      | Name                    | Meaning                                                      |
| --------- | ----------------------- | ------------------------------------------------------------ |
| P(A \| B) | **Posterior**           | Updated probability of A after observing B                   |
| P(A)      | **Prior**               | Initial belief — probability of A before seeing any evidence |
| P(B \| A) | **Likelihood**          | Probability of evidence B given that A is true               |
| P(B)      | **Marginal / Evidence** | Total probability of observing evidence B                    |

---

## Intuition

```
Prior belief (P(A))
        +
New evidence (B)
        ↓
Updated belief (P(A | B))  ← Posterior
```

Bayes Theorem tells us: **"Given what we already believed AND the new evidence we just observed, what should we believe now?"**

---

## How to Calculate P(B) — Total Probability

When there are two mutually exclusive scenarios (A and A'):

```
P(B) = P(B | A) × P(A) + P(B | A') × P(A')
```

This ensures all possible ways B can occur are accounted for.

---

## Detailed Example — Medical Diagnosis

### Problem Setup

> Population of **1000 people**:
>
> - 100 are **sick** (10%)
> - 900 are **healthy** (90%)
>
> Medical test is **99% accurate**:
>
> - If sick → 99% chance test says Positive (True Positive)
> - If sick → 1% chance test says Negative (False Negative)
> - If healthy → 1% chance test says Positive (False Positive)
> - If healthy → 99% chance test says Negative (True Negative)

### Confusion Matrix

```
              Diagnosed Healthy   Diagnosed Sick
Healthy (900)      891                 9
Sick    (100)        1                99
```

### Given Values

```
P(Sick)             = 100/1000 = 0.1
P(Healthy)          = 900/1000 = 0.9
P(Test+ | Sick)     = 0.99    (test correctly detects sick person)
P(Test+ | Healthy)  = 0.01    (false positive rate)
```

### Question: P(Sick | Test+) = ?

> Given that the test is positive, what is the probability the person is actually sick?

**Step 1: Find P(Test+)**

```
P(Test+) = P(Test+ | Sick) × P(Sick) + P(Test+ | Healthy) × P(Healthy)
         = 0.99 × 0.1 + 0.01 × 0.9
         = 0.099 + 0.009
         = 0.108
```

**Step 2: Apply Bayes Theorem**

```
P(Sick | Test+) = P(Test+ | Sick) × P(Sick) / P(Test+)
               = 0.99 × 0.1 / 0.108
               = 0.099 / 0.108
               ≈ 0.916 (91.6%)
```

### Interpretation

Even with a 99% accurate test, if only 10% of the population is sick, a positive result means ~91.6% probability the person is truly sick.

---

## Applications of Bayes Theorem

| Application                     | How Bayes is Used                                |
| ------------------------------- | ------------------------------------------------ |
| **Medical Diagnosis**           | Update probability of disease given test results |
| **Spam Classification**         | P(spam \| certain words in email)                |
| **Recommendation Systems**      | Update user preference based on behavior         |
| **Fraud Detection**             | P(fraud \| transaction patterns)                 |
| **Machine Learning**            | Naive Bayes classifier — text classification     |
| **Natural Language Processing** | Language models, sentiment analysis              |

---

## Bayes in Machine Learning — Naive Bayes Classifier

The **Naive Bayes classifier** is a direct application of Bayes Theorem used for:

- Spam detection
- Sentiment analysis
- Document classification

It classifies by calculating:

```
P(Class | Features) ∝ P(Features | Class) × P(Class)
```

and choosing the class with the highest posterior probability.

---

## Summary

```
Bayes Theorem:
P(A|B) = P(B|A) × P(A) / P(B)

Prior    → What we believed before evidence
Likelihood → How well evidence supports the hypothesis
Posterior → Updated belief after seeing evidence

Use cases: Medical diagnosis, spam filters, recommendations, fraud detection
```

---

## Key Points

1. Bayes Theorem lets you **update beliefs with new evidence**
2. It combines **prior knowledge** with **observed data**
3. The **posterior** is always more informed than the prior
4. Widely used in **machine learning** (Naive Bayes, Bayesian Networks)
5. Foundation of **conditional probability**
