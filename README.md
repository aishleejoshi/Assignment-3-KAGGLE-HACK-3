

## Assignment: Learning Probability Density Function using Roll-Number-Parameterized Non-Linear Model

---

## 1. Objective

The objective of this assignment is to learn a **probability density function (PDF)** for air-pollution data by applying a **roll-number-dependent non-linear transformation** and estimating the parameters of a Gaussian-like distribution.
The feature considered is **NO₂ concentration**, which is a continuous variable.

---

## 2. Dataset Description

* **Dataset:** India Air Quality Dataset
* **Feature used:** `no2`
* **Nature of data:** Continuous numerical values representing NO₂ concentration
* Missing values are removed before further processing.

---

## 3. Methodology

### 3.1 Data Loading and Preprocessing

The dataset is loaded using Pandas.
Only the `no2` column is selected, and missing values are dropped.
All values are converted to floating-point numbers to ensure numerical consistency.

---

### 3.2 Roll-Number-Based Transformation

Each NO₂ value (x) is transformed into a new variable (z) using the given non-linear transformation:

[
z = x + a_r \sin(b_r x)
]

where:

* (r) is the university roll number
* (a_r = 0.05 \times (r \bmod 7))
* (b_r = 0.3 \times (r \bmod 5 + 1))

This transformation introduces roll-number-specific non-linearity while preserving continuity.

---

### 3.3 Probability Density Function Model

A Gaussian-like probability density function is assumed for the transformed variable (z):

[
p(z) = c , e^{-\lambda (z - \mu)^2}
]

where:

* (\mu) is the mean of the distribution
* (\lambda) controls the spread of the distribution
* (c) is the normalization constant

---

### 3.4 Parameter Estimation (Direct Estimation / MLE-like Method)

The parameters are estimated using sample statistics:

* Mean:
  [
  \mu = \frac{1}{N} \sum z_i
  ]

* Variance:
  [
  \sigma^2 = \frac{1}{N} \sum (z_i - \mu)^2
  ]

* Relationship with model parameters:
  [
  \lambda = \frac{1}{2\sigma^2}, \quad
  c = \sqrt{\frac{\lambda}{\pi}}
  ]

This method is equivalent to maximum likelihood estimation for the assumed PDF and provides stable, data-driven parameter values.

---

## 4. Results

### 4.1 Estimated Parameters

| Parameter | Description              | Value    |
| --------- | ------------------------ | -------- |
| (\mu)     | Mean of transformed data | ~21.14   |
| (\lambda) | Spread parameter         | ~0.00230 |
| (c)       | Normalization constant   | ~0.02704 |

*(Exact values may vary slightly depending on dataset version and preprocessing.)*

---

### 4.2 Result Graph

A histogram of the transformed data (z) is plotted using density normalization.
The learned PDF is overlaid on the histogram.

* The histogram represents the **empirical distribution** of the data.
* The smooth curve represents the **learned probability density function**.
* The distribution appears **right-skewed**, which is expected due to high NO₂ outliers in air-quality data.
* The learned PDF accurately captures the **central tendency** of the data.

---

## 5. Discussion

* NO₂ concentration is a continuous variable; therefore, modeling it using a PDF is appropriate.
* The roll-number-based transformation ensures uniqueness across students.
* Direct estimation is preferred over curve fitting due to its analytical correctness and numerical stability.
* The fitted PDF aligns well with the main mass of the data, while extreme values contribute to skewness.

---

## 6. Conclusion

The assignment successfully demonstrates learning a probability density function for transformed NO₂ data using a roll-number-parameterized non-linear model.
The parameters (\mu), (\lambda), and (c) are estimated using a statistically sound method, and the resulting PDF provides a meaningful representation of the data distribution.
## 7. Author:
AISHLEE JOSHI(102316083)

