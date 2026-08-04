# Types of Events

Events in probability are classified into four main types:

```
Types of Events
├── Joint (Non-Disjoint / Non-Mutually Exclusive)
├── Disjoint (Mutually Exclusive)
├── Independent
└── Dependent
```

---

## 1. Joint Events (Non-Disjoint / Non-Mutually Exclusive)

### Definition

Two or more events that **can occur at the same time** and have **common outcomes** between them.

### Venn Diagram

```
    Sample Space
  ┌──────────────────┐
  │  ┌────┐  ┌────┐  │
  │  │ A  │██│ B  │  │
  │  │    │██│    │  │
  │  └────┘  └────┘  │
  └──────────────────┘
         ↑
   Common outcomes (A ∩ B)
```

### Probability Formula

```
P(A ∪ B) = P(A) + P(B) − P(A ∩ B)
```

> We subtract P(A ∩ B) to avoid counting the common outcomes twice.

### Example

> Rolling a die:  
> Event A = Getting an even number = {2, 4, 6}  
> Event B = Getting a prime number = {2, 3, 5}  
> Common outcome = {2}

```
P(A) = 3/6,  P(B) = 3/6,  P(A ∩ B) = 1/6

P(A ∪ B) = 3/6 + 3/6 − 1/6 = 5/6
```

These are **joint events** because there is a common outcome (2 is both even and prime).

---

## 2. Disjoint Events (Mutually Exclusive)

### Definition

Two events that **cannot occur at the same time** — they have **no common outcomes**.

### Venn Diagram

```
    Sample Space
  ┌──────────────────┐
  │  ┌────┐  ┌────┐  │
  │  │ A  │  │ B  │  │
  │  │    │  │    │  │
  │  └────┘  └────┘  │
  └──────────────────┘
   No overlap (A ∩ B = ∅)
```

### Probability Formula

```
P(A ∩ B) = 0              (no common outcomes)
P(A ∪ B) = P(A) + P(B)    (no need to subtract anything)
```

### Examples

| Event A              | Event B                | Why Disjoint?                  |
| -------------------- | ---------------------- | ------------------------------ |
| Rolling even {2,4,6} | Rolling odd {1,3,5}    | No number is both even and odd |
| Drawing a Red card   | Drawing a Club (Black) | No card is both red and a club |
| Getting King         | Getting Queen          | A card cannot be both          |

```
P(King ∪ Queen) = P(King) + P(Queen) = 4/52 + 4/52 = 8/52 = 2/13
```

---

## 3. Independent Events

### Definition

Two events where the **occurrence of one does NOT affect the probability** of the other.

### Probability Formula

```
P(A ∩ B) = P(A) × P(B)
```

### Examples

| Event A                           | Event B               | Why Independent?                            |
| --------------------------------- | --------------------- | ------------------------------------------- |
| Tossing coin 1                    | Tossing coin 2        | Outcome of first flip doesn't change second |
| Rolling die 1                     | Rolling die 2         | Outcomes don't influence each other         |
| Drawing a card (with replacement) | Drawing a second card | Card was put back, so deck is unchanged     |

### Example Calculation

> Tossing two coins:

```
P(H on coin 1) = 1/2
P(H on coin 2) = 1/2

P(both Heads) = 1/2 × 1/2 = 1/4
```

---

## 4. Dependent Events

### Definition

Two events where the **occurrence of one AFFECTS the probability** of the other.

### Probability Formula

```
P(A ∩ B) = P(A) × P(B | A)

where P(B | A) = probability of B given that A has already occurred
```

### Example — Drawing Cards WITHOUT Replacement

> Event A = Drawing a Red card  
> Event B = Drawing a Black card (after A, without replacing)

**For Event A:**

```
P(A) = 26/52 = 1/2
```

**For Event B (after A has occurred, one red card removed):**

```
Deck now has 51 cards remaining
Black cards still = 26

P(B | A) = 26/51
```

**Joint probability:**

```
P(A ∩ B) = P(A) × P(B | A) = (26/52) × (26/51)
```

Event B is **dependent** on Event A because removing the red card changed the deck.

---

## Summary Comparison

| Type                          | Common Outcomes? | Affect Each Other? | Formula                   |
| ----------------------------- | ---------------- | ------------------ | ------------------------- |
| Joint (Non-Disjoint)          | Yes              | —                  | P(A∪B) = P(A)+P(B)−P(A∩B) |
| Disjoint (Mutually Exclusive) | No               | —                  | P(A∪B) = P(A)+P(B)        |
| Independent                   | —                | No                 | P(A∩B) = P(A)×P(B)        |
| Dependent                     | —                | Yes                | P(A∩B) = P(A)×P(B\|A)     |

---

## Quick Decision Guide

```
Do both events share any outcome?
  YES → Joint Events
  NO  → Disjoint Events

Does knowing one event happened change probability of the other?
  NO  → Independent Events
  YES → Dependent Events
```

---

## Practice Examples

| Scenario                                           | Type        |
| -------------------------------------------------- | ----------- |
| Rolling even AND rolling odd (same die)            | Disjoint    |
| Rolling even AND rolling prime (same die)          | Joint       |
| Tossing coin 1 AND tossing coin 2                  | Independent |
| Drawing card 1 AND drawing card 2 (no replacement) | Dependent   |
| Drawing Red card AND drawing Face card (same deck) | Joint       |
