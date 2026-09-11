# Basic Probability Concepts

## What is Probability?

Probability is a **measure of the likelihood** that a particular event will occur.

> In simple terms: What is the percentage chance that something will happen?

### Key Facts

- Measured between **0 and 1**
- **0** = Impossible (will never happen)
- **1** = Certain (will definitely happen)
- Values in between represent varying degrees of likelihood

```
Impossible ─────────────────────── Certain
     0    0.1  0.2  0.5  0.8  0.9    1
           Low        50%      High
```

### Examples

| Event                        | Probability | Meaning      |
| ---------------------------- | ----------- | ------------ |
| Sun rising tomorrow          | ≈ 1         | Certain      |
| Rolling a 6 on a die         | 1/6 ≈ 0.167 | 16.7% chance |
| Flipping heads on a coin     | 1/2 = 0.5   | 50% chance   |
| Rolling a 7 on a 6-sided die | 0           | Impossible   |

---

## Random Experiment

A **random experiment** is a process whose outcome **cannot be predicted in advance**.

### Examples

- Tossing a coin → can get Head or Tail (can't predict which)
- Rolling a die → can get 1–6 (can't predict which)
- Drawing a card from a deck → 52 possible outcomes

---

## Sample Space

> **Where to apply:** Surveying 500 randomly selected users to estimate the preferences of a 1-million user base.

The **sample space (S)** is the set of **all possible outcomes** of a random experiment.

### Examples

| Experiment      | Sample Space                                 |
| --------------- | -------------------------------------------- |
| Tossing 1 coin  | S = {Head, Tail} → 2 outcomes                |
| Rolling 1 die   | S = {1, 2, 3, 4, 5, 6} → 6 outcomes          |
| Tossing 2 coins | S = {HH, HT, TH, TT} → 4 outcomes            |
| Rolling 2 dice  | S = {(1,1), (1,2), ..., (6,6)} → 36 outcomes |

---

## Event

An **event** is a **subset of the sample space** — specific outcomes or combinations of outcomes we are interested in.

### Example

> Experiment: Rolling a die  
> Sample Space: S = {1, 2, 3, 4, 5, 6}

| Event   | Description            | Outcomes  |
| ------- | ---------------------- | --------- |
| Event A | Getting an even number | {2, 4, 6} |
| Event B | Getting a prime number | {2, 3, 5} |
| Event C | Getting a number > 4   | {5, 6}    |

---

## Probability Function

The probability function **assigns a probability value** to each event in the sample space.

### Basic Formula

```
P(Event) = Number of Favorable Outcomes
           ─────────────────────────────
           Total Number of Outcomes (|S|)
```

### Examples

**Example 1: Probability of getting Heads when tossing a coin**

```
P(Heads) = 1 (favorable: Head) / 2 (total: Head, Tail)
         = 0.5 = 50%
```

**Example 2: Probability of getting an even number when rolling a die**

```
Favorable outcomes = {2, 4, 6} = 3
Total outcomes     = {1, 2, 3, 4, 5, 6} = 6

P(Even) = 3/6 = 1/2 = 0.5 = 50%
```

**Example 3: Probability of rolling a prime number**

```
Favorable outcomes = {2, 3, 5} = 3
Total outcomes     = 6

P(Prime) = 3/6 = 0.5 = 50%
```

---

## Complement of an Event

The **complement** of event A (written as A' or Aᶜ) includes all outcomes in the sample space that are **NOT in event A**.

### Formula

```
P(A') = 1 − P(A)
```

### Example

> Rolling a die:  
> A = Getting an even number = {2, 4, 6}  
> A' = Getting an odd number = {1, 3, 5}

```
P(A)  = 3/6 = 0.5
P(A') = 1 − 0.5 = 0.5

Or directly: P(A') = 3/6 = 0.5
```

### Why Complement is Useful

Sometimes it's easier to calculate the probability of the complement and subtract from 1.

> P(at least one Head in 3 tosses) = 1 − P(no Heads) = 1 − (1/2)³ = 7/8

---

## Summary

| Concept              | Definition                         | Example          |
| -------------------- | ---------------------------------- | ---------------- |
| Probability          | Likelihood of an event (0 to 1)    | P(Heads) = 0.5   |
| Random Experiment    | Process with unpredictable outcome | Tossing a coin   |
| Sample Space (S)     | All possible outcomes              | {Head, Tail}     |
| Event                | A subset of the sample space       | Getting Heads    |
| Probability Function | Formula: Favorable / Total         | 1/2 = 0.5        |
| Complement (A')      | Outcomes NOT in A                  | P(A') = 1 − P(A) |

---

## Key Rules of Probability

```
1. 0 ≤ P(A) ≤ 1             (probability is between 0 and 1)
2. P(S) = 1                  (total probability of all outcomes = 1)
3. P(A') = 1 − P(A)          (complement rule)
4. P(A) = Favorable / Total  (basic probability formula)
```
