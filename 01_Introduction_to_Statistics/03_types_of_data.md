# Types of Data and Variables

Data can be categorized in multiple ways based on its **nature**, **structure**, and **measurement level**.

---

## Part 1: Types of Data (Based on Structure/Time)

### Type 1: Structured vs. Unstructured Data

> **Where to apply:** Customer transaction records stored in an SQL database.

#### Structured Data

- Data that is organized in **rows and columns**
- Has a well-defined schema/format
- Easy to query and analyze

**Examples:**

- Excel spreadsheets
- Database tables (SQL/Relational databases)
- CSV files

#### Unstructured Data

- Data with **no fixed format or structure**
- Harder to process without special tools (NLP, Computer Vision, etc.)

**Examples:**

- Images, Audio, Video (Multimedia)
- Emails, Articles, Blog posts
- Web pages, Social media posts

---

### Type 2: Cross-Sectional vs. Time Series Data

> **Where to apply:** Tracking the daily closing price of a stock over a 5-year period.

#### Cross-Sectional Data

- Data collected at a **single point in time**
- Represents a snapshot

**Examples:**

- Survey responses collected on a specific date
- Student exam marks from a single test

#### Time Series Data

- Data collected **over a sequence of time intervals**
- Tracks how something changes over time

**Examples:**

- Daily stock prices over 5 years
- Monthly sales data over several years

---

### Type 3: Univariate vs. Multivariate Data

#### Univariate Data

- Dataset contains only **one variable**
- Analysis focuses on that single variable

#### Multivariate Data

- Dataset contains **two or more variables**
- Analysis explores relationships between variables

---

## Part 2: Types of Variables

Variables in a dataset can be classified into **6 types**:

```
Variables
├── Categorical
│   ├── Nominal
│   └── Ordinal
└── Numerical
    ├── Discrete
    ├── Continuous
    ├── Interval
    └── Ratio
```

---

### 1. Nominal Variable

- Categories/labels with **no particular order**
- Only used for naming/labeling — no mathematical meaning

**Examples:**
| Column | Categories |
|---|---|
| Gender | Male, Female |
| Colors | Blue, Red, Yellow, Green |
| Country | India, USA, UK |

---

### 2. Ordinal Variable

- Categories that have a **meaningful order or rank**
- But the **intervals between categories are not uniform** (not meaningful)

**Examples:**
| Column | Order |
|---|---|
| Education Level | 10th < 12th < Graduation < Post Graduation |
| Customer Rating | 1 < 2 < 3 < 4 < 5 |
| Satisfaction Level | Poor < Average < Good < Excellent |

> Note: We know 12th comes after 10th, but we cannot say the "gap" between them is the same as between Graduation and Post Graduation.

---

### 3. Numerical Variable

- Values are in **numeric form** (integers or floats)
- Can be further divided into:

#### Discrete

- Countable whole numbers (integers)
- Example: Number of students, Number of cars

#### Continuous

- Can take **any value** within a range, including decimals
- Example: Height, Weight, Temperature

**Examples of Numerical Variables:**

- Income
- Age
- Price

---

### 4. Category Variable

- Similar to Nominal and Ordinal combined
- Includes any column with **distinct categories**

**Examples:**

- Types of cars
- Product category (Clothing, Accessories, Electronics)

---

### 5. Interval Variable

- A type of numerical data
- **Differences between values are meaningful**
- But **no true zero point** (zero does not mean "none")

**Examples:**
| Variable | Why Interval? |
|---|---|
| Temperature (°C) | Difference of 10°C is meaningful, but 0°C ≠ no temperature |
| IQ Score | Difference is meaningful, but IQ 0 doesn't mean no intelligence |

---

### 6. Ratio Variable

- Numerical data where differences are meaningful **AND** there is a **true zero point**
- Zero means "none" or "absence" of the quantity

**Examples:**
| Variable | Why Ratio? |
|---|---|
| Height | 0 cm = no height (meaningful) |
| Weight | 0 kg = no weight (meaningful) |
| Age | 0 years = just born |
| Income | 0 income = no income |

---

## Summary Table

| Variable Type | Has Order? | Uniform Intervals? | True Zero? | Example                 |
| ------------- | ---------- | ------------------ | ---------- | ----------------------- |
| Nominal       | No         | No                 | No         | Gender, Colors          |
| Ordinal       | Yes        | No                 | No         | Education Level, Rating |
| Interval      | Yes        | Yes                | No         | Temperature, IQ         |
| Ratio         | Yes        | Yes                | Yes        | Height, Weight, Age     |
| Discrete      | Yes        | Yes                | Yes        | Count of items          |
| Continuous    | Yes        | Yes                | Yes        | Measurements            |

---

## Quick Reference

```
Numerical Data  →  Can be Interval or Ratio
Categorical Data  →  Can be Ordinal or Nominal
```
