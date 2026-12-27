# SAT Lab (Statistical Inference)

## Experiment 1: Mean, Median and Mode

```python
from statistics import median, multimode

d = [10, 20, 20, 25, 30, 40, 45, 50]
print(f"Data is:{d}\nMean: {sum(d)/len(d)}\nMedian: {median(d)}\nMode: {multimode(d)}")
```

**Output:**

```text
Data is:[10, 20, 20, 25, 30, 40, 45, 50]
Mean: 30.0
Median: 27.5
Mode: [20]
```

## Experiment 2: Quartile and Standard Deviation

```python
import numpy as np

d = [12, 15, 14, 10, 18, 20, 22, 25, 30, 35]
q1, q3 = np.percentile(d, [25, 75])
print("Given Data:", d, "\nQ1 (25th percentile):", q1, "\nQ3 (75th percentile):", q3)
print("Quartile Deviation:", (q3 - q1) / 2, f"\nPopulation Standard Deviation: {np.std(d):.2f}")
```

**Output:**

```text
Given Data: [12, 15, 14, 10, 18, 20, 22, 25, 30, 35] 
Q1 (25th percentile): 14.25 
Q3 (75th percentile): 24.25
Quartile Deviation: 5.0 
Population Standard Deviation: 7.63
```

## Experiment 3: Probability Distribution

```python
import numpy as np, matplotlib.pyplot as plt
from scipy.stats import binom, poisson, norm, uniform

f, a = plt.subplots(2, 2, figsize=(10, 7))

a[0,0].hist(uniform.rvs(0, 10, 1000), 20, density=True, ec="k")
a[0,0].set_title("Uniform Distribution (0, 10)")

k = np.arange(11)
a[0,1].stem(k, binom.pmf(k, 10, 0.5))
a[0,1].set_title("Binomial Distribution (n=10, p=0.5)")

k = np.arange(15)
a[1,0].stem(k, poisson.pmf(k, 3))
a[1,0].set_title("Poisson Distribution (lambda=3)")

a[1,1].hist(norm.rvs(0, 1, 1000), 25, density=True, color="lightgreen", ec="k")
a[1,1].set_title("Normal Distribution (mean=0, sd=1)")

plt.tight_layout()
plt.show()
```

**Output:**

![SAT experiment 3 graph](images/SAT-3-1.png)

## Experiment 4: Bayes' Theorem

```python
pa, pb, pba = 0.2, 0.4, 0.85
print(f"P(A|B) = {pa * pba / pb:.3f}")
```

**Output:**

```text
P(A|B) = 0.425
```

## Experiment 5: Variability of Data

```python
from statistics import pvariance, pstdev

d = [4, 8, 6, 5, 3, 2, 8, 9, 2, 5]
print("Data:", d, "\nVariance:", pvariance(d), "\nStandard Deviation:", pstdev(d))
```

**Output:**

```text
Data: [4, 8, 6, 5, 3, 2, 8, 9, 2, 5] 
Variance: 5.76 
Standard Deviation: 2.4
```

## Experiment 6: Correlation of Population

```python
import numpy as np

sets = {"Perfect Positive": ([1,2,3,4,5], [2,4,6,8,10]),
        "Perfect Negative": ([1,2,3,4,5], [10,8,6,4,2]),
        "Strong Positive": ([1,3,4,5,8], [2,5,6,7,9]),
        "No Correlation": ([1,2,3,4,5], [2,5,6,7,9]),
        "Zero Variance": ([2,2,2,2], [1,2,3,4])}

with np.errstate(all="ignore"):
    for k, (x, y) in sets.items():
        print(f"{k} Correlation: {np.corrcoef(x, y)[0,1]:.4f}")
```

**Output:**

```text
Perfect Positive Correlation: 1.0000
Perfect Negative Correlation: -1.0000
Strong Positive Correlation: 0.9776
No Correlation Correlation: 0.9774
Zero Variance Correlation: nan
```

## Experiment 7: Normal and Binomial Distribution

```python
import numpy as np, matplotlib.pyplot as plt
from scipy.stats import norm, binom

d = np.random.randint(40, 100, 100)
m, s = d.mean(), d.std()
print(f"Mean: {m:.2f}\nStandard Deviation: {s:.2f}")

x, k = np.linspace(d.min(), d.max(), 100), np.arange(101)
plt.figure(figsize=(10, 5))

plt.subplot(121)
plt.hist(d, 10, density=True, ec="k")
plt.plot(x, norm.pdf(x, m, s), "r")
plt.title("Normal Distribution Fit")

plt.subplot(122)
plt.bar(k, binom.pmf(k, 100, m/100), color="orange")
plt.title(f"Binomial Distribution (n=100,p={m/100:.2f})")
plt.show()
```

**Output:**

```text
Mean: 68.25
Standard Deviation: 16.38
```

![SAT experiment 7 graph](images/SAT-7-1.png)

## Experiment 8: Hypothesis Testing

```python
from scipy import stats

t, p = stats.ttest_1samp([68, 75, 80, 72, 65, 70, 74, 78, 69, 73], 70)
print(f"T-statistic: {t:.4f}\nP-value: {p:.4f}")

if p < 0.05:
    print("Reject the null hypothesis: The mean score is significantly different from 70.")
else:
    print("Fail to reject the null hypothesis: No significant difference from 70.")
```

**Output:**

```text
T-statistic: 1.6501
P-value: 0.1333
Fail to reject the null hypothesis: No significant difference from 70.
```

## Experiment 9: Linear Regression

```python
import numpy as np, matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

x, y = np.arange(1, 7).reshape(-1, 1), [3, 4, 2, 5, 6, 7]
m = LinearRegression().fit(x, y)
print("Intercept (b0):", m.intercept_, "\nSlope (b1):", m.coef_[0])

plt.scatter(x, y, label="Actual")
plt.plot(x, m.predict(x), "r", label="Predicted Line")
plt.title("Simple Linear Regression")
plt.xlabel("X")
plt.ylabel("Y")
plt.legend()
plt.show()
```

**Output:**

```text
Intercept (b0): 1.6 
Slope (b1): 0.8285714285714285
```

![SAT experiment 9 graph](images/SAT-9-1.png)

## Experiment 10: Chi-Square Test

```python
import numpy as np
from scipy.stats import chi2_contingency

o = np.array([[12, 18], [24, 14]])
chi2, p, dof, e = chi2_contingency(o)
print("Observed Frequencies:\n", o, "\nExpected Frequencies:\n", e)
print("\nChi-square value:", chi2, "\nDegrees of freedom:", dof, "\np-value:", p)

if p < 0.05:
    print("\nResult: Reject H0 - Significant association exists.")
else:
    print("\nResult: Fail to Reject H0 - No significant association.")
```

**Output:**

```text
Observed Frequencies:
 [[12 18]
 [24 14]] 
Expected Frequencies:
 [[15.88235294 14.11764706]
 [20.11764706 17.88235294]]

Chi-square value: 2.739096003898636 
Degrees of freedom: 1 
p-value: 0.09792014667797243

Result: Fail to Reject H0 - No significant association.
```
