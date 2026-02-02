

### Assignment: Learning Probability Density Function

This code learns a probability density function (PDF) for **NO₂ concentration data** using a roll-number-parameterized non-linear transformation.

### Dataset

* Source: India Air Quality Dataset
* Feature used: `no2` (continuous variable)

### Methodology

1. **Data Loading**
   NO₂ values are read from the dataset and missing values are removed.

2. **Transformation**
   Each NO₂ value (x) is transformed to (z) using:
   [
   z = x + a_r \sin(b_r x)
   ]
   where (a_r) and (b_r) depend on the university roll number.

3. **PDF Parameter Estimation**
   A Gaussian-like PDF is assumed:
   [
   p(z) = c , e^{-\lambda (z-\mu)^2}
   ]
   Parameters (\mu), (\lambda), and (c) are estimated using the sample mean and variance (direct estimation / MLE-like method).

4. **Visualization**
   The learned PDF is plotted along with the histogram of transformed data.

### Output

* Estimated parameters: **μ**, **λ**, **c**
* Histogram of transformed data with the fitted PDF curve


