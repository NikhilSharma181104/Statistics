# Random Variables and Probability Distributions

## What is a Random Variable?

A **random variable** is a variable that represents the **numerical outcome of a random experiment**.

> All the possible outcomes in a random experiment are captured through random variables.

---

## Types of Random Variables

```
Random Variables
├── Discrete Random Variable
└── Continuous Random Variable
```

### 1. Discrete Random Variable

- Takes a **finite (countable) number of values**
- You can list out every possible outcome
- Values are whole numbers (integers)

**Examples:**

- Number of heads when tossing 4 coins → {0, 1, 2, 3, 4}
- Number showing on a die → {1, 2, 3, 4, 5, 6}
- Number of defective items in a batch

```
Discrete: 0  1  2  3  (finite, countable)
```

### 2. Continuous Random Variable

- Takes **infinitely many values** within an interval
- Values are **uncountable** — any value in a range is possible
- Represented as an interval like [0, 1]

**Examples:**

- Wait time at a call centre → can be 1.5, 2.37, 4.001 minutes
- Height of a person → any value between say 4.5 ft to 7 ft
- Temperature reading

```
Continuous: [0 ─────────────────── 1]
             0.1, 0.001, 0.05, ...  (infinite values possible)
```

---

## Comparison

| Feature       | Discrete              | Continuous               |
| ------------- | --------------------- | ------------------------ |
| Values        | Finite / countable    | Infinite / uncountable   |
| Form          | Whole numbers         | Any value in an interval |
| Visualization | Bar chart             | Histogram / smooth curve |
| Example       | Coin toss heads count | Customer wait time       |

---

## Probability Distributions

A **probability distribution** describes how probabilities are distributed over the values of a random variable.

```
Random Variable Type → Probability Distribution Type
─────────────────────────────────────────────────────
Discrete   →  Probability Mass Function (PMF)
Continuous →  Probability Density Function (PDF)
```

---

## Probability Mass Function (PMF)

Used for **discrete random variables**.

> PMF gives the probability that a discrete random variable takes exactly a specific value.

### Example: Tossing 4 Fair Coins

Total outcomes in sample space = 2⁴ = **16**

| Number of Heads (X) | Ways it can happen | PMF = P(X) |
| :-----------------: | :----------------: | :--------: |
|      0 (TTTT)       |         1          |    1/16    |
|          1          |         4          |    4/16    |
|          2          |         6          |    6/16    |
|          3          |         4          |    4/16    |
|      4 (HHHH)       |         1          |    1/16    |

**Visualization:** Bar chart (because discrete values)

```
P(X)
6/16 |         ████
4/16 |    ████      ████
1/16 | ████              ████
      ──────────────────────── X
       0    1    2    3    4
            Number of Heads
```

---

## Probability Density Function (PDF)

Used for **continuous random variables**.

> PDF does not give the probability at a single point (that would be 0). Instead, the **area under the curve** over an interval gives the probability.

### Formula for Probability using PDF

```
P(a ≤ X ≤ b) = ∫[a to b] f(x) dx
             = Area under the curve from a to b
```

### Example: Call Centre Wait Time

- Mean wait time: **5 minutes**
- Standard deviation: **2 minutes**
- Interval: **0 to 10 minutes**

> To find probability of wait time less than 5 minutes:

```
P(X < 5) = ∫[0 to 5] f(x) dx = Area under curve from 0 to 5
```

**Visualization:** Histogram with a smooth probability density curve

```
PDF
│       ╭─────╮
│      ╭╯     ╰╮
│    ╭─╯       ╰─╮
│───╯             ╰───
└────────────────────── Wait Time (minutes)
  0    5    10
  ←area→ = P(X < 5)
```

---

## Summary

| Concept         | Description                                  |
| --------------- | -------------------------------------------- |
| Random Variable | Numerical outcome of a random experiment     |
| Discrete RV     | Countable, finite values                     |
| Continuous RV   | Uncountable values in an interval            |
| PMF             | Probability at exact values (discrete)       |
| PDF             | Probability as area under curve (continuous) |

---

## Key Points

1. **Discrete** → PMF → **Bar chart**
2. **Continuous** → PDF → **Histogram / Bell curve**
3. For continuous variables, probability of a single exact value = 0
4. Always use **area under the curve** for continuous probabilities
5. Sum of all probabilities in PMF = 1; Total area under PDF = 1
