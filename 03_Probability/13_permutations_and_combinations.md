# Permutations and Combinations

Permutations and Combinations are mathematical techniques used to count the number of possible outcomes in various situations. They are foundational for calculating probabilities.

---

## 1. Permutations (Order Matters!)

> **Where to apply:** Calculating the number of possible secure password combinations where the order of characters matters.

A **permutation** is an arrangement of objects where the **order of the arrangement is important**. 
*(Think "Position" — picking a President, Vice President, and Secretary).*

### Formula
The number of permutations of $n$ distinct objects taken $r$ at a time is:

$$^nP_r = \frac{n!}{(n - r)!}$$

Where:
- $n$ = total number of objects available
- $r$ = number of objects being chosen
- $!$ = factorial (e.g., $4! = 4 \times 3 \times 2 \times 1$)

### Example
You have 10 athletes in a race. How many ways can you award Gold, Silver, and Bronze medals?
- $n = 10$ (athletes)
- $r = 3$ (medals)
- Order matters (getting Gold is different than getting Bronze).
- $^{10}P_3 = \frac{10!}{(10 - 3)!} = \frac{10!}{7!} = 10 \times 9 \times 8 = 720$ ways.

---

## 2. Combinations (Order DOES NOT Matter)

> **Where to apply:** Calculating how many different 5-person project teams can be formed from a 20-person department.

A **combination** is a selection of objects where the **order does not matter**. 
*(Think "Committee" — picking 3 people to form a team).*

### Formula
The number of combinations of $n$ distinct objects taken $r$ at a time is:

$$^nC_r = \frac{n!}{r!(n - r)!}$$

Notice that the combinations formula divides by $r!$ to remove the duplicate arrangements that permutations count. Therefore, **Combinations are always fewer than Permutations**.

### Example
You have 10 people and need to pick a team of 3. How many different teams can you form?
- $n = 10$ (people)
- $r = 3$ (team members)
- Order does not matter (A,B,C is the same team as C,B,A).
- $^{10}C_3 = \frac{10!}{3!(10 - 3)!} = \frac{10!}{3! \times 7!} = \frac{10 \times 9 \times 8}{3 \times 2 \times 1} = 120$ ways.

---

## Summary Cheat Sheet

| Feature | Permutation ($^nP_r$) | Combination ($^nC_r$) |
| :--- | :--- | :--- |
| **Order?** | Matters | Does NOT matter |
| **Keywords** | Arrange, Line up, Assign positions | Select, Choose, Pick a group |
| **Example** | Passwords, Lock codes, Race winners | Lottery tickets, Project teams |
