#  Wine Quality Analysis & Prediction

## 📌 Project Overview

Wine quality depends on multiple chemical and physical characteristics. This project focuses on analyzing wine data to identify patterns, relationships, and factors that influence wine quality.

Using Python and exploratory data analysis (EDA), this project investigates feature interactions and generates insights that help explain variations in wine quality scores.

The analysis includes:
- Data Loading & Inspection
- Data Cleaning
- Statistical Analysis
- Correlation Analysis
- Data Visualization
- Feature Relationship Exploration
- Insight Generation

---

# 🎯 Objective

The main objective of this project is to:

- Understand the structure of wine quality data
- Analyze relationships between wine characteristics
- Discover influential factors affecting wine quality
- Extract meaningful insights through visual analysis

---

# 📂 Dataset Information

The dataset contains wine samples with chemical attributes and their quality ratings.

### Features Included:

| Feature | Description |
|----------|-------------|
| Fixed Acidity | Amount of fixed acids |
| Volatile Acidity | Amount of volatile acids |
| Citric Acid | Citric acid content |
| Residual Sugar | Remaining sugar after fermentation |
| Chlorides | Salt concentration |
| Free Sulfur Dioxide | Free SO₂ amount |
| Total Sulfur Dioxide | Total SO₂ content |
| Density | Density of wine |
| pH | Acidity level |
| Sulphates | Sulfate concentration |
| Alcohol | Alcohol percentage |
| Quality | Wine quality score |
| Id | Unique identifier |

---

# 🛠 Technologies Used

## Programming Language
- Python

## Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Environment
- Google Colab

---

# 📊 Project Workflow

## Step 1 — Data Loading

Loaded the Wine Quality dataset into a Pandas DataFrame.

```python
df = pd.read_csv("WineQT.csv")
```

Performed:
- Dataset preview
- Shape analysis
- Column inspection

---

## Step 2 — Data Understanding

Checked:

```python
df.head()
df.info()
df.describe()
```

Verified:
- Data types
- Feature distributions
- Missing values
- Statistical summaries

---

## Step 3 — Data Cleaning

Performed preprocessing steps:

✔ Checked for null values  
✔ Verified consistency  
✔ Prepared dataset for analysis

Example:

```python
df.isnull().sum()
```

---

## Step 4 — Exploratory Data Analysis (EDA)

Performed detailed analysis using visualizations.

### Statistical Summary

Generated descriptive statistics:

```python
df.describe()
```

Analyzed:

- Mean
- Standard deviation
- Minimum values
- Maximum values
- Quartiles

---

## Step 5 — Correlation Analysis

Calculated relationships among features.

```python
correlation_matrix = df.corr()
```

Visualized using:

```python
sns.heatmap()
```

### Insights:
- Alcohol showed positive influence on quality
- Volatile acidity negatively affected quality
- Some features had weak correlations

---

## Step 6 — Feature Relationship Analysis

### Alcohol Content vs Wine Quality

Scatter plot used to observe:

- Higher alcohol → generally better quality

---

### Volatile Acidity vs Wine Quality

Boxplot analysis showed:

- Higher volatile acidity often lowers quality ratings

---

# 📈 Visualizations Included

✔ Dataset Preview  
✔ Statistical Summary  
✔ Correlation Heatmap  
✔ Alcohol vs Quality Scatter Plot  
✔ Volatile Acidity vs Quality Boxplot  

---

# 🔍 Key Findings

### Insight 1
Wine samples with higher alcohol content tend to receive higher quality scores.

### Insight 2
Volatile acidity shows an inverse relationship with wine quality.

### Insight 3
Quality values are concentrated around mid-level ratings.

### Insight 4
Feature correlations help explain wine characteristics more effectively.

---

# 📌 Results

This project successfully:

- Explored wine quality characteristics
- Identified important feature relationships
- Generated actionable analytical insights
- Strengthened understanding of exploratory data analysis

---

# 🚀 Future Improvements

Possible extensions:

- Build Machine Learning prediction model
- Feature Engineering
- Hyperparameter Optimization
- Deploy using Streamlit
- Create Interactive Dashboard

---

# 📁 Project Structure

```
wine-quality-analysis/
│
├── data/
│   └── WineQT.csv
│
├── notebooks/
│   └── wine_quality_analysis.ipynb
│
├── images/
│   ├── heatmap.png
│   ├── alcohol_quality.png
│   └── volatile_acidity.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# ▶ Installation

Clone repository:

```bash
git clone YOUR_REPOSITORY_LINK
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run:

```bash
jupyter notebook
```

---

# 📌 Requirements

```txt
pandas
numpy
matplotlib
seaborn
```

---

# 👨‍💻 Author

### Rajesh Kannan

Aspiring Data Analyst

Focused on:
- Data Analytics
- Data Visualization
- Python
- Machine Learning

---

# ⭐ If you found this project useful

Give this repository a Star ⭐
