# 📊 README 1: Excel + AI — Complete Learning Guide

---

## 🗺️ Learning Roadmap (Flowchart)

```
START
  │
  ▼
[1. Excel Basics]
  ├── Cells, Rows, Columns
  ├── Formulas (SUM, IF, VLOOKUP)
  └── Charts & Formatting
  │
  ▼
[2. Excel Intermediate]
  ├── Pivot Tables
  ├── Power Query (ETL)
  └── Conditional Formatting
  │
  ▼
[3. Excel Advanced]
  ├── VBA / Macros
  ├── Dynamic Arrays
  └── Power BI Integration
  │
  ▼
[4. Excel + AI Integration]
  ├── Copilot in Excel (Microsoft 365)
  ├── ChatGPT for formula generation
  └── Python in Excel (Preview)
  │
  ▼
[5. Real Projects]
  └── Sales Dashboard, Budget Tracker
END
```

---

## 📚 Stage 1: Excel Basics (Week 1–2)

### What to Learn
- Workbook, Worksheet, Cell References (A1, $A$1)
- Basic Formulas: `=SUM()`, `=AVERAGE()`, `=COUNT()`
- Logical: `=IF()`, `=AND()`, `=OR()`
- Lookup: `=VLOOKUP()`, `=HLOOKUP()`, `=INDEX/MATCH()`

### Practical Example
```
Sales Data Table:
| Month | Sales | Target | Status               |
|-------|-------|--------|----------------------|
| Jan   | 5000  | 4000   | =IF(B2>C2,"Hit","Miss") |
| Feb   | 3500  | 4000   | =IF(B3>C3,"Hit","Miss") |
```

### Exercise
1. Create a student marks sheet
2. Calculate Average, Grade using IF
3. Find Top Scorer using MAX + INDEX/MATCH

---

## 📚 Stage 2: Pivot Tables & Power Query (Week 3–4)

### Pivot Table Steps
```
Raw Data → Insert → PivotTable → Choose Fields → Drag & Drop
    ↓
Group by Region, Month, Category
    ↓
Add Calculated Fields
    ↓
Create Pivot Chart
```

### Power Query (ETL)
```
Data → Get Data → From File/Web/Database
    ↓
Transform: Remove columns, Filter rows, Change types
    ↓
Load to Excel Sheet or Data Model
```

### Practical Example
- Import sales CSV → Clean with Power Query → Build Pivot Dashboard

---

## 📚 Stage 3: Excel + AI (Week 5–6)

### Tools to Use

| AI Tool | Purpose | How to Use |
|---------|---------|------------|
| Microsoft Copilot | Auto-generate formulas & charts | Type in natural language |
| ChatGPT | Formula help, VBA code | Paste question + context |
| Python in Excel | ML models inside Excel | Insert Python cell |

### ChatGPT + Excel Workflow
```
You: "Write an Excel formula to find top 5 sales values from column B"
ChatGPT: =LARGE(B:B, {1,2,3,4,5})

You: "Write VBA macro to highlight cells > 1000"
ChatGPT: [provides VBA code]
    ↓
Paste in Excel → Run → Done!
```

### Python in Excel Example
```python
# In Excel Python cell (Microsoft 365 Preview)
import pandas as pd
import matplotlib.pyplot as plt

df = xl("A1:C100", headers=True)
df.groupby("Region")["Sales"].sum().plot(kind="bar")
```

---

## 🛠️ Projects to Build

1. **Sales Dashboard** — Pivot + Charts + KPI cards
2. **Budget Tracker** — Income/Expense with AI formulas
3. **Employee Performance** — Conditional formatting + Scoring
4. **Inventory Manager** — VLOOKUP + Auto alerts

---

## 📖 Free Resources

- Microsoft Learn: https://learn.microsoft.com/en-us/office/client-developer/excel/
- ExcelJet (formulas): https://exceljet.net
- YouTube: "Excel Campus", "Leila Gharani"

---

## ✅ Checklist

- [ ] Know 20+ Excel formulas
- [ ] Build 1 Pivot Dashboard
- [ ] Use Power Query once
- [ ] Generate formula with AI (ChatGPT/Copilot)
- [ ] Complete 2 projects
