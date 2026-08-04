# Conditional Probability

## What is Conditional Probability?

Conditional probability is the probability of an event occurring **given that another event has already occurred**.

> "What is the probability of A, knowing that B has already happened?"

---

## Notation

```
P(A | B) = Probability of event A given that event B has occurred
```

Read as: "Probability of A **given** B"

---

## Formula

```
P(A | B) = P(A ∩ B) / P(B)

where:
  P(A ∩ B) = probability of both A and B occurring
  P(B)     = probability of event B (must be > 0)
```

---

## Intuition

When we know B has already occurred:

- The **sample space is now restricted** to outcomes in B
- We look at what fraction of those outcomes also belong to A

```
Full Sample Space S          After knowing B occurred
┌─────────────────┐          ┌──────────┐
│   A    A∩B   B  │    →     │  A∩B  B  │
│                 │          │          │
└─────────────────┘          └──────────┘
                              Sample space = B
                              Favorable = A∩B
```

---

## Example 1: Medical Diagnosis

**Setup:**

- Event A = Patient actually **has the disease**
- Event B = Patient **tests positive** in the medical test

**Given:**

```
P(A)       = 0.01  → 1% of population has the disease
P(B | A)   = 0.99  → If sick, 99% chance of testing positive
P(B | A')  = 0.05  → If healthy, 5% chance of false positive
```

**Question:** Given that a patient tests positive, what is the probability they actually have the disease?

```
P(A | B) = P(B | A) × P(A) / P(B)

First find P(B):
P(B) = P(B|A)×P(A) + P(B|A')×P(A')
     = 0.99×0.01 + 0.05×0.99
     = 0.0099 + 0.0495 = 0.0594

P(A | B) = (0.99 × 0.01) / 0.0594
         = 0.0099 / 0.0594 ≈ 0.167 (16.7%)
```

Even with a positive test, only ~16.7% chance of actually having the disease (because disease is rare).

---

## Example 2: Card Drawing

**Setup:**

> Drawing 2 cards without replacement from a deck.

- Event A = 2nd card is Black
- Event B = 1st card drawn is Red

```
P(B) = 26/52 = 1/2

P(A | B) = ?
After drawing a Red card, deck has 51 cards, 26 are still Black.

P(A | B) = 26/51
```

---

## Example 3: Rolling a Die

> What is P(getting a 6 | the number is even)?

```
Sample space restricted to even numbers: {2, 4, 6}
Favorable outcomes (getting 6): {6}

P(6 | even) = 1/3
```

---

## Relationship to Dependent Events

Conditional probability is always used with **dependent events**:

- If events are **independent**: P(A | B) = P(A) — knowing B doesn't change A's probability
- If events are **dependent**: P(A | B) ≠ P(A) — knowing B changes A's probability

---

## Conditional Probability and Bayes Theorem

Conditional probability is the foundation of **Bayes Theorem**:

```
P(A | B) = P(B | A) × P(A) / P(B)
```

This allows us to **update** our probability estimate for A when we receive new evidence B.

---

## Summary

| Concept                              | Formula                                   |
| ------------------------------------ | ----------------------------------------- |
| Conditional Probability              | P(A\|B) = P(A∩B) / P(B)                   |
| Joint Probability (from conditional) | P(A∩B) = P(A\|B) × P(B)                   |
| Independence check                   | If P(A\|B) = P(A), events are independent |

---

## Key Points

1. Conditional probability **restricts the sample space** to the given event
2. It applies to **dependent events** where one event influences another
3. The formula is: `P(A|B) = P(A∩B) / P(B)`
4. It is the **building block of Bayes Theorem**
