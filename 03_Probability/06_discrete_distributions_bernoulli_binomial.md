# Discrete Distributions — Bernoulli & Binomial

## Overview

```
Discrete Distributions
├── Bernoulli Distribution  (single trial, 2 outcomes)
└── Binomial Distribution   (multiple trials, 2 outcomes each)
```

---

## Bernoulli Distribution

### What is it?

A **Bernoulli distribution** is a discrete distribution where the outcome of a **single trial** is either:

- **1 → Success** (with probability p)
- **0 → Failure** (with probability 1 − p = q)

Such an experiment is called a **Bernoulli trial**.

> Any event with only two possible outcomes (success/failure, yes/no, heads/tails) follows a Bernoulli distribution.

### Probability Mass Function (PMF)

```
       ┌ p      if x = 1  (success)
f(x) = │
       └ 1 − p  if x = 0  (failure)
```

Can also be written compactly as:

```
f(x; p) = p^x × (1−p)^(1−x)    where x ∈ {0, 1}
```

### Mean and Variance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

| Measure  | Formula   |
| -------- | --------- |
| Mean     | p         |
| Variance | p × (1−p) |

### Visualization

```
P(X)
  p  |         ████
     |
1−p  | ████
     └──────────── X
       0    1
```

### Examples

- Tossing a coin once (Heads = success)
- Whether a customer makes a purchase (Yes/No)
- Whether an email is spam or not

---

## Binomial Distribution

### What is it?

A **Binomial distribution** is a discrete distribution that models the number of **successes in n independent Bernoulli trials**.

> If Bernoulli = one trial, then Binomial = multiple (n) Bernoulli trials.

**Key condition:** Each trial must be independent with the same probability p.

### Relationship to Bernoulli

```
Bernoulli Distribution  =  Binomial Distribution where n = 1
```

When n = 1, the Binomial PMF reduces to the Bernoulli PMF.

### Parameters

| Parameter | Meaning                              |
| --------- | ------------------------------------ |
| n         | Number of trials                     |
| p         | Probability of success in each trial |
| x         | Number of successes (what we want)   |

### Probability Mass Function (PMF)

```
         n!
f(x) = ─────────  × p^x × (1−p)^(n−x)
        x!(n−x)!

Where:
  n!        = n factorial (combinations)
  x         = number of successes
  p^x       = probability of x successes
  (1−p)^(n−x) = probability of (n−x) failures
```

The first part `n! / x!(n-x)!` is the **binomial coefficient** — the number of ways to get x successes in n trials.

### Mean and Variance

> **Where to apply:** Measuring how widely investment returns fluctuate to assess financial risk.

| Measure  | Formula                   |
| -------- | ------------------------- |
| Mean     | n × p                     |
| Variance | n × p × q = n × p × (1−p) |

---

## Example: E-commerce Conversion Rate

**Scenario:** You are an e-commerce business owner analyzing the number of customers who make a purchase.

**Given:**

- n = 100 website visits (number of trials)
- p = 0.75 (conversion rate — probability of purchase on each visit)
- x = 75 (number of purchases we want to find probability for)

**Question:** What is the probability that exactly 75 out of 100 visitors make a purchase?

**Solution using PMF:**

```
         100!
f(75) = ────────────  × 0.75^75 × (1−0.75)^(100−75)
         75! × 25!

      = C(100, 75) × 0.75^75 × 0.25^25

      ≈ 0.0917  →  9.17%
```

**Interpretation:** There is a ~9.17% probability that exactly 75 out of 100 visitors will make a purchase.

### Visualization

```
P(X)
      ↑
 0.09 |              ████  ← P(75) ≈ 0.09
      |         ████      ████
      |    ████                ████
0.015 | ████                       ████
      └──────────────────────────────── X
        55   60   65   70  75  80   85
                 Number of Purchases
```

The distribution looks like a **bell-shaped curve** (normal-like) for large n.

---

## Bernoulli vs Binomial — Comparison

| Feature          | Bernoulli                | Binomial                    |
| ---------------- | ------------------------ | --------------------------- |
| Number of trials | 1 (single trial)         | n (multiple trials)         |
| Outcomes         | 0 or 1                   | 0, 1, 2, ..., n             |
| Parameter        | p                        | n, p                        |
| Mean             | p                        | n×p                         |
| Variance         | p(1−p)                   | np(1−p)                     |
| Relationship     | Special case of Binomial | Generalization of Bernoulli |

---

## Key Points

1. Bernoulli = **one** trial with binary outcome
2. Binomial = **n repeated** independent Bernoulli trials
3. Binomial with n=1 becomes Bernoulli
4. Both are **discrete distributions**
5. Binomial PMF uses combinations — order doesn't matter, only count of successes
