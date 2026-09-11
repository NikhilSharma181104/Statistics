# Data Transformations and Normality Checks

In real-world data analytics, datasets are rarely perfectly normally distributed. When data violates the normality assumption required by many statistical tests (like the T-Test or ANOVA), we can use **Data Transformations** to make it more normally distributed.

---

## 1. Common Data Transformations

When data is skewed, applying a mathematical function to all data points can change the shape of the distribution.

### Log Transformation ($\ln(x)$ or $\log_{10}(x)$)
- **Best for:** Heavily right-skewed data (e.g., income, prices, website dwell time).
- **How it works:** It compresses high values and stretches out low values, pulling the long right tail inward.
- **Note:** Cannot be applied to zero or negative numbers.

### Square Root Transformation ($\sqrt{x}$)
- **Best for:** Moderately right-skewed data or count data (e.g., number of accidents, defects).
- **Note:** Can be applied to zero, but not negative numbers.

### Reciprocal / Inverse Transformation ($1/x$)
- **Best for:** Extremely right-skewed data.
- **How it works:** It heavily compresses large values.
- **Note:** Cannot be applied to zero. Reverses the order of the data (large numbers become small).

### Exponential Transformation ($x^2$ or $e^x$)
- **Best for:** Left-skewed data (where the tail is on the left).
- **How it works:** It stretches out high values, pulling the left tail inward.

---

## 2. Box-Cox Transformation

> **Where to apply:** Transforming heavily skewed website dwell-time data so that it can be used in a standard linear regression model.

The **Box-Cox Transformation** is a more advanced, automated technique that tests a range of transformations and selects the mathematically optimal one for your specific dataset.

### How it works
It uses a parameter called **$\lambda$ (lambda)**, which ranges from -5 to 5. The algorithm finds the $\lambda$ that makes the data as close to a normal distribution as possible.

- If $\lambda = 1$: No transformation is needed ($x^1 = x$).
- If $\lambda = 0.5$: It applies a Square Root transformation.
- If $\lambda = 0$: It applies a Log transformation.
- If $\lambda = -1$: It applies a Reciprocal transformation.

**Important:** Box-Cox only works on strictly positive data ($x > 0$). If your data contains zeros or negative numbers, you must use the closely related **Yeo-Johnson Transformation**.

---

## 3. Q-Q Plots (Quantile-Quantile Plot)

> **Where to apply:** Visually checking if the residuals of your regression model follow a normal distribution.

How do you know if your data is normally distributed (or if your transformation worked)? You use a **Q-Q Plot**.

### What is a Q-Q Plot?

> **Where to apply:** Visually checking if the residuals of your regression model follow a normal distribution.
A Q-Q plot is a visual tool used to compare the distribution of your data against an ideal theoretical normal distribution.

### How to interpret it
1. **The Straight Line:** A red diagonal line represents a perfect normal distribution.
2. **The Data Points:** Blue dots represent your actual data quantiles.
3. **The Test:** If your blue dots fall exactly along the straight red line, your data is perfectly normally distributed.
4. **Deviations:** 
   - If the dots curve away from the line at the top right, your data is right-skewed.
   - If the dots curve away from the line at the bottom left, your data is left-skewed.

### Why not just use a Histogram?

> **Where to apply:** Visualizing the distribution of customer ages to see which age bracket forms the bulk of your audience.
Histograms can be misleading depending on how many "bins" you choose. A Q-Q plot is mathematically robust and much easier to read for normality testing.
