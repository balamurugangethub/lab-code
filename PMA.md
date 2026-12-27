# PMA Lab

## Experiment 1: Statistical Measures

```python
import numpy as np, pandas as pd

d = np.array([10, 20, 30, 40, 50, 60, 70, 80, 90, 100])
print(f"Min: {d.min()}, Max: {d.max()}, Mean: {d.mean()}, Median: {np.median(d)}")
print(f"25th Percentile: {np.percentile(d, 25)}, 75th Percentile: {np.percentile(d, 75)}")
print(f"Variance: {d.var()}, Std Dev: {d.std()}\n\nSummary:\n{pd.Series(d, dtype=float).describe()}")
```

**Output:**

```text
Min: 10, Max: 100, Mean: 55.0, Median: 55.0
25th Percentile: 32.5, 75th Percentile: 77.5
Variance: 825.0, Std Dev: 28.722813232690143

Summary:
count     10.000000
mean      55.000000
std       30.276504
min       10.000000
25%       32.500000
50%       55.000000
75%       77.500000
max      100.000000
dtype: float64
```

## Experiment 2: Visualisation Techniques

```python
import pandas as pd, matplotlib.pyplot as plt

w = pd.read_csv("weather_data.csv")
w["Date"] = pd.to_datetime(w["Date"])
d = w["Date"].dt.strftime("%Y-%m-%d")

plots = [("scatter", w.Temperature, w.Humidity, "Temperature vs. Humidity", "blue"),
         ("barh", d, w.WindSpeed, "Average Wind Speed by Day", "green"),
         ("hist", w.Temperature, 10, "Temperature Distribution", "purple"),
         ("plot", d, w.Temperature, "Temperature over Time", "red")]

for kind, x, y, title, c in plots:
    plt.figure(figsize=(10, 6))
    getattr(plt, kind)(x, y, color=c)
    plt.title(title)
    plt.grid(True)
    plt.xticks(rotation=45)
    plt.show()
```

**Output:**

![PMA experiment 2 graph](images/PMA-2-1.png)

![PMA experiment 2 graph](images/PMA-2-2.png)

![PMA experiment 2 graph](images/PMA-2-3.png)

![PMA experiment 2 graph](images/PMA-2-4.png)

## Experiment 3: Chi-Square and ANOVA Test

```python
import pandas as pd
from scipy.stats import chi2_contingency, f_oneway

df = pd.read_csv("airtravel.csv")
print(df)

chi2, p = chi2_contingency(df[["1958", "1959"]])[:2]
print("\nChi-Square Test\nChi2 Stat:", chi2, "\nP-Value:", p)

f, p = f_oneway(df["1958"], df["1959"], df["1960"])
print("\nANOVA F-Test\nF-Statistic:", f, "\nP-Value:", p)
```

**Output:**

```text
   Month  1958  1959  1960
0    JAN   340   360   417
1    FEB   318   342   391
2    MAR   362   406   419
3    APR   348   396   461
4    MAY   363   420   472
5    JUN   435   472   535
6    JUL   491   548   622
7    AUG   505   559   606
8    SEP   404   463   508
9    OCT   359   407   461
10   NOV   310   362   390
11   DEC   337   405   432

Chi-Square Test
Chi2 Stat: 2.65662593261134 
P-Value: 0.9945303675402242

ANOVA F-Test
F-Statistic: 5.40398991471708 
P-Value: 0.009329358259748734
```

## Experiment 4: Principal Component Analysis

```python
import pandas as pd
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

data = pd.read_csv("airtravel.csv").select_dtypes("number")
pca = PCA(2)
r = pca.fit_transform(StandardScaler().fit_transform(data))

print("Explained Variance Ratio:", pca.explained_variance_ratio_)
print("PCA Components:\n", pca.components_)
print("PCA Transformed Data:\n", r)
```

**Output:**

```text
Explained Variance Ratio: [0.98549023 0.00806818]
PCA Components:
 [[ 0.577536    0.57764096  0.57687354]
 [-0.45191096 -0.36227657  0.81518843]]
PCA Transformed Data:
 [[-1.43224228  0.02212931]
 [-1.99493273 -0.00418859]
 [-0.81365329 -0.36614164]
 [-0.70538787  0.25046358]
 [-0.27255436  0.13117927]
 [ 1.33806185  0.01279205]
 [ 3.19249076  0.14425476]
 [ 3.29438601 -0.19299721]
 [ 0.76124985 -0.00741642]
 [-0.50752319  0.11039926]
 [-1.90466741 -0.06499887]
 [-0.95522734 -0.0354755 ]]
```

## Experiment 5: Random Forest Classifier (RFE)

```python
import pandas as pd, matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.feature_selection import RFE

d = pd.read_csv("airtravel.csv")
print(d.head())

X = pd.get_dummies(d.drop(columns="1960"), drop_first=True)
Xtr, Xte, ytr, yte = train_test_split(X, d["1960"], test_size=0.2, random_state=42)
rfe = RFE(RandomForestClassifier(random_state=42), n_features_to_select=1).fit(Xtr, ytr)

r = pd.DataFrame({"Feature": X.columns, "Ranking": rfe.ranking_, "Support": rfe.support_}).sort_values("Ranking")
print(r)

plt.figure(figsize=(10, 6))
plt.barh(r.Feature, r.Ranking)
plt.xlabel("Feature Importance Ranking")
plt.title("Feature Importance based on RFE")
plt.show()
```

**Output:**

```text
  Month  1958  1959  1960
0   JAN   340   360   417
1   FEB   318   342   391
2   MAR   362   406   419
3   APR   348   396   461
4   MAY   363   420   472
      Feature  Ranking  Support
1        1959        1     True
0        1958        2    False
6   Month_JUL        3    False
8   Month_MAR        4    False
9   Month_MAY        5    False
2   Month_AUG        6    False
3   Month_DEC        7    False
12  Month_SEP        8    False
7   Month_JUN        9    False
4   Month_FEB       10    False
11  Month_OCT       11    False
10  Month_NOV       12    False
5   Month_JAN       13    False
```

![PMA experiment 5 graph](images/PMA-5-1.png)

## Experiment 6: Decision Tree

```python
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, plot_tree

iris = load_iris()
Xtr, Xte, ytr, yte = train_test_split(iris.data, iris.target, test_size=0.2, random_state=42)
clf = DecisionTreeClassifier(random_state=42).fit(Xtr, ytr)
print(f"Model Accuracy: {clf.score(Xte, yte) * 100:.2f}%")

plt.figure(figsize=(12, 8))
plot_tree(clf, filled=True, feature_names=iris.feature_names, class_names=iris.target_names, rounded=True)
plt.title("Decision Tree Visualization for Iris Dataset")
plt.show()
```

**Output:**

```text
Model Accuracy: 100.00%
```

![PMA experiment 6 graph](images/PMA-6-1.png)

## Experiment 7: K-Nearest Neighbor

```python
import matplotlib.pyplot as plt, seaborn as sns
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report

iris = load_iris()
Xtr, Xte, ytr, yte = train_test_split(iris.data, iris.target, test_size=0.2, random_state=42)
p = KNeighborsClassifier(3).fit(Xtr, ytr).predict(Xte)
cm = confusion_matrix(yte, p)

print(f"Accuracy: {accuracy_score(yte, p):.2f}\nConfusion Matrix:\n{cm}")
print(f"\nClassification Report:\n{classification_report(yte, p)}")

sns.heatmap(cm, annot=True, cmap="Blues", xticklabels=iris.target_names, yticklabels=iris.target_names)
plt.xlabel("Predicted")
plt.ylabel("Actual")
plt.title("Confusion Matrix")
plt.show()
```

**Output:**

```text
Accuracy: 1.00
Confusion Matrix:
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]

Classification Report:
              precision    recall  f1-score   support

           0       1.00      1.00      1.00        10
           1       1.00      1.00      1.00         9
           2       1.00      1.00      1.00        11

    accuracy                           1.00        30
   macro avg       1.00      1.00      1.00        30
weighted avg       1.00      1.00      1.00        30
```

![PMA experiment 7 graph](images/PMA-7-1.png)

## Experiment 8: Naive Bayes

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score, classification_report

Xtr, Xte, ytr, yte = train_test_split(*load_iris(return_X_y=True), test_size=0.3, random_state=42)
p = GaussianNB().fit(Xtr, ytr).predict(Xte)

print(f"Accuracy of the Naive Bayes model: {accuracy_score(yte, p):.2f}")
print("Classification Report:\n", classification_report(yte, p))
```

**Output:**

```text
Accuracy of the Naive Bayes model: 0.98
Classification Report:
               precision    recall  f1-score   support

           0       1.00      1.00      1.00        19
           1       1.00      0.92      0.96        13
           2       0.93      1.00      0.96        13

    accuracy                           0.98        45
   macro avg       0.98      0.97      0.97        45
weighted avg       0.98      0.98      0.98        45
```

## Experiment 9: Simple Linear Regression

```python
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

d = load_iris().data
Xtr, Xte, ytr, yte = train_test_split(d[:, [0]], d[:, 2], test_size=0.2, random_state=42)
p = LinearRegression().fit(Xtr, ytr).predict(Xte)
print(f"Mean Squared Error: {mean_squared_error(yte, p):.2f}\nR2 Score: {r2_score(yte, p):.2f}")

plt.scatter(Xte, yte, label="Actual Values")
plt.plot(Xte, p, "r", label="Regression Line")
plt.xlabel("Sepal Length (cm)")
plt.ylabel("Petal Length (cm)")
plt.title("Simple Linear Regression on Iris Dataset")
plt.legend()
plt.show()
```

**Output:**

```text
Mean Squared Error: 0.60
R2 Score: 0.82
```

![PMA experiment 9 graph](images/PMA-9-1.png)

## Experiment 10: Multivariate Linear Regression

```python
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

d = load_iris().data
Xtr, Xte, ytr, yte = train_test_split(d[:, :3], d[:, 3], test_size=0.2, random_state=42)
p = LinearRegression().fit(Xtr, ytr).predict(Xte)
print(f"Mean Squared Error (MSE): {mean_squared_error(yte, p):.2f}")
print(f"R-squared (Coefficient of Determination): {r2_score(yte, p):.2f}")

plt.scatter(yte, p, color="blue")
plt.xlabel("Actual Petal Width")
plt.ylabel("Predicted Petal Width")
plt.title("Actual vs Predicted Petal Width")
plt.show()
```

**Output:**

```text
Mean Squared Error (MSE): 0.05
R-squared (Coefficient of Determination): 0.93
```

![PMA experiment 10 graph](images/PMA-10-1.png)

## Experiment 11: Distributed Decision Trees

```python
import dask.dataframe as dd
from dask import delayed
from sklearn.tree import DecisionTreeRegressor
from sklearn.model_selection import train_test_split

d = dd.read_csv("airtravel.csv")
print(d.head())
d = d.compute()

X = d["Month"].astype("category").cat.codes.to_frame()
y = d[["1958", "1959", "1960"]].mean(axis=1)
Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, random_state=42)

model = delayed(DecisionTreeRegressor().fit)(Xtr, ytr)
print("Predictions from CSV data:", delayed(lambda m, x: m.predict(x))(model, Xte).compute())
```

**Output:**

```text
  Month  1958  1959  1960
0   JAN   340   360   417
1   FEB   318   342   391
2   MAR   362   406   419
3   APR   348   396   461
4   MAY   363   420   472
Predictions from CSV data: [418.33333333 458.33333333 350.33333333]
```
