# 📈 README 2: Data Analysis — Complete Learning Guide

---

## 🗺️ Learning Roadmap (Flowchart)

```
START
  │
  ▼
[1. Statistics Basics]
  ├── Mean, Median, Mode
  ├── Standard Deviation
  └── Probability
  │
  ▼
[2. Python for Data Analysis]
  ├── NumPy (Arrays)
  ├── Pandas (DataFrames)
  └── Matplotlib / Seaborn (Visualization)
  │
  ▼
[3. Data Wrangling]
  ├── Cleaning Missing Values
  ├── Merging Datasets
  └── Feature Engineering
  │
  ▼
[4. Exploratory Data Analysis (EDA)]
  ├── Descriptive Stats
  ├── Correlation Matrix
  └── Distribution Plots
  │
  ▼
[5. Storytelling with Data]
  └── Dashboards, Reports, Presentations
  │
  ▼
[6. Real Projects]
  └── Kaggle Datasets → Insights
END
```

---

## 📚 Stage 1: Statistics Basics (Week 1)

### Key Concepts
| Concept | Formula | Meaning |
|---------|---------|---------|
| Mean | Sum / Count | Average value |
| Median | Middle value | Center of sorted data |
| Std Dev | √(variance) | Spread of data |
| Correlation | r (-1 to 1) | Relationship between 2 variables |

### Python Example
```python
import numpy as np

data = [10, 20, 30, 40, 50]
print("Mean:", np.mean(data))       # 30
print("Median:", np.median(data))   # 30
print("Std Dev:", np.std(data))     # 14.14
```

---

## 📚 Stage 2: Pandas — Data Analysis Engine (Week 2–3)

### Core Operations
```python
import pandas as pd

# Load Data
df = pd.read_csv("sales.csv")

# Explore
df.head()         # First 5 rows
df.info()         # Column types
df.describe()     # Stats summary

# Filter
df[df["Sales"] > 1000]

# Group By
df.groupby("Region")["Sales"].sum()

# Handle Missing Values
df.fillna(0)
df.dropna()
```

### Data Cleaning Flowchart
```
Raw CSV
  │
  ▼
Load with pd.read_csv()
  │
  ▼
Check nulls → df.isnull().sum()
  │
  ▼
Fill/Drop nulls
  │
  ▼
Fix data types → df["Date"] = pd.to_datetime(df["Date"])
  │
  ▼
Remove duplicates → df.drop_duplicates()
  │
  ▼
Export Clean Data → df.to_csv("clean.csv")
```

---

## 📚 Stage 3: Visualization (Week 4)

### Tools Comparison
| Library | Best For | Complexity |
|---------|----------|------------|
| Matplotlib | Basic plots | Low |
| Seaborn | Statistical charts | Medium |
| Plotly | Interactive charts | Medium |
| Power BI / Tableau | Dashboards | Low-Medium |

### Examples
```python
import seaborn as sns
import matplotlib.pyplot as plt

# Distribution
sns.histplot(df["Sales"], bins=20)
plt.title("Sales Distribution")
plt.show()

# Correlation Heatmap
sns.heatmap(df.corr(), annot=True, cmap="coolwarm")

# Box Plot (Outliers)
sns.boxplot(x="Region", y="Sales", data=df)
```

---

## 📚 Stage 4: EDA — Exploratory Data Analysis (Week 5)

### EDA Steps
```
Step 1: Understand the dataset (shape, columns, types)
    ↓
Step 2: Univariate Analysis (each column alone)
    ↓
Step 3: Bivariate Analysis (2 columns together)
    ↓
Step 4: Multivariate Analysis (3+ variables)
    ↓
Step 5: Outlier Detection
    ↓
Step 6: Document Findings
```

### Full EDA Template
```python
# 1. Shape
print(df.shape)

# 2. Describe
print(df.describe())

# 3. Correlation
print(df.corr())

# 4. Outlier Detection (IQR Method)
Q1 = df["Sales"].quantile(0.25)
Q3 = df["Sales"].quantile(0.75)
IQR = Q3 - Q1
outliers = df[(df["Sales"] < Q1 - 1.5*IQR) | (df["Sales"] > Q3 + 1.5*IQR)]
print(outliers)
```

---

## 🛠️ Projects to Build

1. **COVID Dataset EDA** — Trends by country
2. **E-Commerce Sales Analysis** — Revenue, top products
3. **Stock Price Analysis** — Trends over time
4. **IPL Cricket Analytics** — Player stats

---

## 📖 Free Resources

- Pandas docs: https://pandas.pydata.org/docs/
- Kaggle Learn: https://www.kaggle.com/learn
- Seaborn Gallery: https://seaborn.pydata.org/examples/

---

## ✅ Checklist

- [ ] Know Pandas operations (filter, groupby, merge)
- [ ] Complete 1 full EDA project
- [ ] Create 5 different chart types
- [ ] Handle real messy dataset
- [ ] Publish notebook on Kaggle/GitHub
