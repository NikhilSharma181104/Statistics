# Type I and Type II Errors

## Overview

Hypothesis testing is never 100% certain. Even with good data, there is always a small chance the decision is wrong. These mistakes are called **Type I** and **Type II errors**.

```
Errors in Hypothesis Testing
├── Type I Error  — False Positive  (rejected H₀ when it was true)
└── Type II Error — False Negative  (accepted H₀ when it was false)
```

---

## Decision Matrix

|                 |    **Reject H₀**    | **Fail to Reject H₀** |
| --------------- | :-----------------: | :-------------------: |
| **H₀ is TRUE**  | ❌ Type I Error (α) |  ✅ Correct Decision  |
| **H₀ is FALSE** | ✅ Correct Decision | ❌ Type II Error (β)  |

---

## Type I Error (False Positive)

> **Where to apply:** A spam filter incorrectly flagging a crucial work email as spam (False Positive).

**Definition:** Rejecting H₀ when it is actually **true**.

```
Reality:   H₀ is TRUE
Decision:  Rejected H₀  ← WRONG
Result:    Type I Error
```

- Also called **α (alpha)** — the significance level is literally the probability of Type I error
- Setting α = 0.05 means a 5% chance of committing a Type I error
- **False alarm** — you concluded an effect exists when it doesn't

---

## Type II Error (False Negative)

> **Where to apply:** A medical test failing to detect a disease that the patient actually has (False Negative).

**Definition:** Failing to reject H₀ when it is actually **false**.

```
Reality:   H₀ is FALSE
Decision:  Failed to reject H₀  ← WRONG
Result:    Type II Error
```

- Also called **β (beta)**
- **Missed detection** — you concluded no effect when there actually is one

---

## Medical Diagnosis Example

**H₀:** Patient is healthy
**H₁:** Patient has a disease

| Patient's Reality       | Test says "Healthy"  | Test says "Diseased" |
| ----------------------- | :------------------: | :------------------: |
| **Patient is Healthy**  |      ✅ Correct      | ❌ **Type I Error**  |
| **Patient has Disease** | ❌ **Type II Error** |      ✅ Correct      |

**Type I Error:** You tell a healthy patient they have a disease → unnecessary treatment, panic
**Type II Error:** You tell a sick patient they are healthy → disease goes untreated ← more dangerous

### COVID-19 Example

| Situation                                         | Error Type |
| ------------------------------------------------- | :--------: |
| Healthy person tests **Positive** (false alarm)   |   Type I   |
| COVID-positive person tests **Negative** (missed) |  Type II   |

---

## Trade-off Between Type I and Type II

Reducing one type of error increases the other — there is always a trade-off:

```
Lower α  →  Harder to reject H₀  →  Fewer Type I errors  →  More Type II errors
Higher α →  Easier to reject H₀  →  More Type I errors   →  Fewer Type II errors
```

### Which error is worse?

It depends on the application:

| Domain        | More Dangerous Error | Why                                    |
| ------------- | :------------------: | -------------------------------------- |
| Medical tests |       Type II        | Missing a disease is dangerous         |
| Spam filter   |        Type I        | Blocking real emails is more annoying  |
| Criminal law  |        Type I        | Convicting an innocent person is worse |

---

## Summary

| Error   |  Also Called   | What Happened                         | Probability |
| ------- | :------------: | ------------------------------------- | :---------: |
| Type I  | False Positive | Rejected H₀ when H₀ was true          |      α      |
| Type II | False Negative | Failed to reject H₀ when H₀ was false |      β      |

---

## Key Points

1. Type I = **false positive** — α = the risk you set when choosing significance level
2. Type II = **false negative** — β = missed detection
3. You cannot eliminate both errors simultaneously
4. In medical/safety contexts, Type II errors are usually worse
5. Lowering α reduces Type I error but increases Type II error risk
