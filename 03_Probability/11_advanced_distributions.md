# Advanced Distributions

Beyond the standard normal and binomial distributions, several other distributions are highly relevant in data analytics and real-world scenarios.

---

## 1. Log-Normal Distribution

> **Where to apply:** Modeling biological measurements like human heights, which naturally form a bell curve.

### Definition
A random variable $X$ has a **log-normal distribution** if its natural logarithm, $\ln(X)$, is normally distributed. 

- If $Y \sim \text{Normal}(\mu, \sigma^2)$, then $X = e^Y$ is Log-Normally distributed.
- It is always **positive** ($X > 0$) and **right-skewed** (a long tail to the right).

### Real-World Examples
The log-normal distribution perfectly models variables that are a product of many small independent positive factors.
- **Income distribution:** Most people earn around a median amount, but a few earn exponentially more.
- **Stock prices:** Prices cannot go below zero but can grow exponentially.
- **Time spent on a website:** Most visits are short, but a few are extremely long.

---

## 2. Pareto Distribution (Power Law)

> **Where to apply:** Identifying the 20% of high-value customers who generate 80% of your business revenue.

### Definition
The Pareto distribution is a skewed, heavy-tailed distribution that describes situations where a small portion of items accounts for a large proportion of the total effect. It is the mathematical formulation behind the famous **80-20 Rule**.

### The 80-20 Rule
Vilfredo Pareto originally observed that 80% of the land in Italy was owned by 20% of the population. In business analytics:
- 80% of revenue comes from 20% of customers.
- 80% of software bugs are caused by 20% of the code.

### When to use
Use the Pareto distribution when analyzing extreme inequality in data, such as wealth distribution, frequency of words in a language, or city populations.

---

## 3. Poisson Distribution

> **Where to apply:** Estimating the probability of a call center receiving exactly 50 calls in the next hour.

### Definition
The Poisson distribution is a discrete probability distribution that expresses the **probability of a given number of events occurring in a fixed interval of time or space**, assuming these events happen with a known constant mean rate ($\lambda$) and independently of the time since the last event.

### Formula
$$P(X = k) = \frac{\lambda^k e^{-\lambda}}{k!}$$
Where:
- $k$ = number of occurrences (0, 1, 2...)
- $\lambda$ (lambda) = average number of events in the interval
- $e$ = Euler's number (~2.718)

### Real-World Examples
- The number of emails you receive between 9 AM and 10 AM.
- The number of calls arriving at a customer service center in an hour.
- The number of typos per page in a book.

### Key Property
For a Poisson distribution, the **Mean = Variance** ($\mu = \sigma^2 = \lambda$).
