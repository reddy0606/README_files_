# 🤖 README 3: Machine Learning (ML) — Complete Learning Guide

---

## 🗺️ ML Learning Roadmap (Flowchart)

```
START
  │
  ▼
[Math Foundations]
  ├── Linear Algebra (Vectors, Matrices)
  ├── Calculus (Gradients)
  └── Statistics (Probability, Distributions)
  │
  ▼
[Python + Libraries]
  ├── NumPy, Pandas
  └── Scikit-learn
  │
  ▼
[ML Types]
  ├──► Supervised Learning
  │       ├── Regression (predict numbers)
  │       └── Classification (predict categories)
  │
  ├──► Unsupervised Learning
  │       ├── Clustering
  │       └── Dimensionality Reduction
  │
  └──► Reinforcement Learning (advanced)
  │
  ▼
[Model Pipeline]
  Data → Preprocess → Train → Evaluate → Tune → Deploy
  │
  ▼
[Projects & Kaggle]
END
```

---

## 📚 Stage 1: Supervised Learning (Week 1–3)

### A. Regression (Predict Numbers)

#### Linear Regression Example
```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
import pandas as pd

df = pd.read_csv("housing.csv")
X = df[["area", "rooms"]]
y = df["price"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

model = LinearRegression()
model.fit(X_train, y_train)

predictions = model.predict(X_test)
print("Score:", model.score(X_test, y_test))
```

### B. Classification (Predict Categories)

#### Decision Tree Example
```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

clf = DecisionTreeClassifier(max_depth=5)
clf.fit(X_train, y_train)

y_pred = clf.predict(X_test)
print("Accuracy:", accuracy_score(y_test, y_pred))
print("Confusion Matrix:\n", confusion_matrix(y_test, y_pred))
```

### Algorithm Comparison Table
| Algorithm | Type | Best For |
|-----------|------|----------|
| Linear Regression | Regression | Price prediction |
| Logistic Regression | Classification | Yes/No problems |
| Decision Tree | Both | Easy to interpret |
| Random Forest | Both | High accuracy |
| SVM | Classification | Text, Images |
| KNN | Both | Small datasets |
| XGBoost | Both | Competitions |

---

## 📚 Stage 2: Unsupervised Learning (Week 4)

### Clustering (K-Means)
```python
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt

kmeans = KMeans(n_clusters=3)
df["Cluster"] = kmeans.fit_predict(X)

plt.scatter(df["x"], df["y"], c=df["Cluster"], cmap="viridis")
plt.title("Customer Segments")
plt.show()
```

### PCA — Dimensionality Reduction
```python
from sklearn.decomposition import PCA

pca = PCA(n_components=2)
X_reduced = pca.fit_transform(X)
# Reduces 100 features → 2 for visualization
```

---

## 📚 Stage 3: Full ML Pipeline (Week 5)

### Pipeline Steps Diagram
```
Raw Data
    │
    ▼
[Data Preprocessing]
    ├── Handle Nulls
    ├── Encode Categorical (OneHotEncoder)
    └── Scale Features (StandardScaler)
    │
    ▼
[Feature Selection]
    ├── Correlation Analysis
    └── Feature Importance
    │
    ▼
[Model Training]
    ├── Split: 80% Train / 20% Test
    └── Cross Validation (5-fold)
    │
    ▼
[Model Evaluation]
    ├── Regression: MAE, RMSE, R²
    └── Classification: Accuracy, F1, AUC-ROC
    │
    ▼
[Hyperparameter Tuning]
    └── GridSearchCV / RandomSearchCV
    │
    ▼
[Model Deployment]
    └── Save with joblib → Flask API / Streamlit App
```

### Full Pipeline Code
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("model", RandomForestClassifier(n_estimators=100))
])

pipe.fit(X_train, y_train)
print("Score:", pipe.score(X_test, y_test))
```

---

## 🛠️ Projects to Build

1. **House Price Prediction** — Linear Regression
2. **Titanic Survival** — Classification
3. **Customer Segmentation** — K-Means Clustering
4. **Spam Email Detector** — Naive Bayes / SVM
5. **Iris Flower Classification** — Multi-class

---

## 📖 Free Resources

- Scikit-learn docs: https://scikit-learn.org
- Andrew Ng ML Course: https://www.coursera.org/learn/machine-learning
- Kaggle Competitions: https://kaggle.com

---

## ✅ Checklist

- [ ] Understand Supervised vs Unsupervised
- [ ] Build Regression project
- [ ] Build Classification project
- [ ] Perform full pipeline (clean → train → evaluate)
- [ ] Submit 1 Kaggle competition
