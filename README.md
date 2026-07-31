# 📊 Data Science & Data Wrangling Masterclass - 2nd Semester Portfolio

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to the **Data Science 2nd Semester Portfolio** repository. This project showcases advanced techniques in data wrangling, missing data imputation, targeted demographic subsetting, and multi-dimensional data aggregation using Python, `pandas`, `numpy`, `matplotlib`, and `seaborn`.

All analytical workflows are applied to realistic socio-economic and healthcare datasets from **Nigeria**, addressing real-world policy and analytical challenges in developmental economics, maternal healthcare, labor market dynamics, and public policy research.

---

## 📂 Project Architecture

```
├── First Live Session - Introduction to Data Wrangling.ipynb
├── Second Live Session - Data Wrangling & Filtering.ipynb
├── Third Live Session - Data Aggregation.ipynb
├── Fourth Live Session - Data Wrangling & Missing_data.ipynb
├── nigeria_economic_data.csv
├── nigeria_nursing_mothers_healthcare.csv
└── nigeria_unemployment_missing_data.csv
```

### 📘 Notebook Modules

| Module / Notebook | Core Focus & Concepts | Key Methods / Tools |
| :--- | :--- | :--- |
| **`First Live Session - Introduction to Data Wrangling.ipynb`** | Data auditing, missingness detection, baseline imputation, and the "Data Kitchen" mental model. | `.isnull().sum()`, `.dropna()`, `.fillna()` |
| **`Second Live Session - Data Wrangling & Filtering.ipynb`** | Boundary validation, demographic subsetting, anomaly detection, and the "Nightclub Bouncer" framework. | Boolean masking, demographic filters, anomaly tracking |
| **`Third Live Session - Data Aggregation.ipynb`** | Logical bucketing, multi-level indexing, statistical summary cards, and group-wise metrics. | `.groupby()`, `.agg()`, `.size()` |
| **`Fourth Live Session - Data Wrangling & Missing_data.ipynb`** | History of missingness in Python, Sentinel vs. Masking, `NaN` propagation, Pandas nullable types, KDE distribution auditing, and group-based imputation. | `Int32`, `pd.NA`, `np.nansum()`, `sns.histplot()`, group-wise median/mean imputation |

### 📄 Production Datasets

* 📊 **`nigeria_unemployment_missing_data.csv`** (5,000 records): Features demographic attributes (*Age, Gender, Region, Location, Education Level, Employment Status, Years of Experience, Monthly Income NGN*) with intentionally engineered missing patterns for auditing and imputation exercises.
* 📊 **`nigeria_economic_data.csv`** (10,000 records): Socio-economic indicators covering geopolitical zones, urban/rural classification, monthly income (NGN), occupation categories, employment formality, and poverty status classifications.
* 📊 **`nigeria_nursing_mothers_healthcare.csv`** (10,000 records): Maternal and child health indicators across Nigeria (*Wealth Quintile, Skilled Birth Attendance, Healthcare Facility Delivery, Exclusive Breastfeeding Rates, Immunization Status, Facility Distance in km*).

---

## 🛠️ Curriculum & Analytical Workflows

### 1️⃣ Live Session 1: Introduction to Data Wrangling

#### 🍳 Conceptual Framework: The Data Kitchen
* **Raw Ingredients** $\rightarrow$ Unprocessed features and raw tabular records.
* **Prep Work (Washing, Slicing)** $\rightarrow$ Cleaning, casting, and standardizing data structures.
* **Spoiled Ingredients** $\rightarrow$ Null, missing, or corrupt records.

#### 🔑 Code Workflow
```python
import pandas as pd

# Load & Audit
unemp_data = pd.read_csv('nigeria_unemployment_missing_data.csv')
print("Missing Counts:\n", unemp_data.isnull().sum())

# Strategy A: Complete-Case Analysis
clean_cc = unemp_data.dropna()

# Strategy B: Numerical Mean Imputation
avg_exp = unemp_data['Years_Of_Experience'].mean()
unemp_data['Years_Of_Experience'].fillna(avg_exp, inplace=True)

# Strategy C: Categorical Placeholder Imputation
unemp_data['Education_Level'].fillna('Unknown', inplace=True)
```

---

### 2️⃣ Live Session 2: Data Wrangling & Filtering

#### 🚪 Conceptual Framework: The Nightclub Bouncer
Data filtering acts as a critical gatekeeper to:
1. **Define Scope**: Restrict evaluation to target demographic populations.
2. **Enforce Logic**: Filter out impossible, erroneous, or out-of-bounds observations.
3. **Isolate Priority Cohorts**: Carve out actionable sub-segments for policy interventions.

#### 🔑 Code Workflow
```python
# Filter Working-Age Adults (18 to 65 years)
economy_data = pd.read_csv('nigeria_economic_data.csv')
working_age = economy_data[(economy_data['Age'] >= 18) & (economy_data['Age'] <= 65)]

# Subsetting High-Need Cohorts (Poorest Rural Nursing Mothers)
health_data = pd.read_csv('nigeria_nursing_mothers_healthcare.csv')
target_mothers = health_data[
    (health_data['Residence'] == 'Rural') & 
    (health_data['Wealth_Quintile'] == 'Poorest')
]

# Anomaly Detection (Minors declaring Tertiary Education)
anomalies = unemp_data[
    (unemp_data['Age'] < 18) & 
    (unemp_data['Education_Level'] == 'Tertiary')
]
print(f"Detected Anomalies: {len(anomalies)}")
```

---

### 3️⃣ Live Session 3: Data Aggregation & Summary Metrics

#### 📈 Conceptual Framework: Multi-Dimensional Grouping
Aggregation condenses granular records into high-level business intelligence by categorizing observations into logical buckets and computing key summary statistics.

#### 🔑 Code Workflows

```python
# Single-Variable Grouping: Income Return on Education
income_by_edu = economy_data.groupby('Education_Level')['Monthly_Income_NGN'].mean().round(2)
# Primary: ₦38,722.55 | Secondary: ₦122,211.60 | Tertiary: ₦348,555.70

# Demographic Resource Allocation: Regional Distribution of Vulnerable Mothers
poorest_mothers = health_data[health_data['Wealth_Quintile'] == 'Poorest']
regional_dist = poorest_mothers.groupby('Geopolitical_Zone').size()

# Multi-Level Aggregation: Experience by Status & Gender
exp_matrix = unemp_data.groupby(['Employment_Status', 'Gender'])['Years_Of_Experience'].mean().round(2)

# Executive Statistical Summary Card via .agg()
full_report = economy_data.groupby('Education_Level')['Monthly_Income_NGN'].agg(
    ['min', 'max', 'mean', 'count']
).round(2)
```

---

### 4️⃣ Live Session 4: Advanced Missing Data Architectures & Imputation

#### 🔬 Conceptual & Theoretical Framework
* **The Evolution of Missingness in Python**: Masking vs. Sentinel (`-9999` vs `None` vs `NaN`).
* **The "Virus Effect" of `NaN`**: Propagation of `NaN` in floating-point mathematics and using `np.nansum()`, `np.nanmin()`, `np.nanmax()` for mitigation.
* **Modern Pandas Nullable Types**: Utilizing `Int32`, `boolean`, and `pd.NA` to prevent integer-to-float coercion when missing values are present.
* **Taxonomy of Missingness**:
  * **MCAR (Missing Completely at Random)**: Random data loss; suitable for pruning or mean imputation.
  * **MAR (Missing at Random)**: Dependent on observed variables; best addressed via subgroup-based imputation.
  * **MNAR (Missing Not at Random)**: Related to unobserved metrics or sensitive survey evasiveness.
* **Mental Models**: *Jigsaw Puzzle* (Reconstructing missing pieces) vs. *Recipe* (Pruning missing components without compromising logic).

#### 🔑 Code Workflow
```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 1. Auditing & Mitigation of NaN Propagation
vals = np.array([1, np.nan, 3, 4])
safe_sum = np.nansum(vals) # Mitigates Virus Effect

# 2. Modern Nullable Series Initialization
nullable_series = pd.Series([1, np.nan, 2, None, pd.NA], dtype='Int32')

# 3. Structural & Geographical Pruning
clean_location_data = unemp_data.dropna(subset=['Region', 'Location'])

# 4. Distribution-Aware Imputation (Skewness Check via KDE)
plt.figure(figsize=(10, 6))
sns.histplot(unemp_data['Monthly_Income_NGN'].dropna(), kde=True)
plt.title('Monthly Income Distribution Audit')

# 5. Group-Based Subgroup Imputation
group_exp_medians = unemp_data.groupby('Employment_Status')['Years_Of_Experience'].transform('median')
unemp_data['Years_Of_Experience'] = unemp_data['Years_Of_Experience'].fillna(group_exp_medians)
```

---

## 📊 Summary of Analytical Findings

| Analytical Focus | Key Metric / Result | Strategic Policy / Business Impact |
| :--- | :--- | :--- |
| **Education Return** | Mean income scales from ₦38,722 (Primary) to ₦348,555 (Tertiary). | Tertiary education exhibits a strong ~9x income multiplier, emphasizing tertiary funding priority. |
| **Healthcare Priority** | North West zone accounts for the highest count of vulnerable poorest mothers (601 records). | Direct maternal health subsidies, immunization clinics, and skilled birth attendant deployments to North West facilities. |
| **Labor Market Experience** | Experience averages across Employed (21.7 yrs), Underemployed (22.4 yrs), and Unemployed (20.8 yrs) show near parity. | Unemployment is driven by macro-structural economic friction rather than a candidate experience deficit. |
| **Missing Data Imputation** | Distribution-aware group median imputation preserves variance compared to naive global mean substitution. | Prevents artificial variance compression in econometric predictive modeling pipelines. |

---

## 💻 Installation & Local Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/iPablo26/data-sceince-instruction.git
   cd data-sceince-instruction
   ```

2. **Set Up Environment & Install Dependencies**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install pandas numpy matplotlib seaborn jupyterlab
   ```

3. **Launch JupyterLab**:
   ```bash
   jupyter lab
   ```

---

## 📜 License
This project is licensed under the **MIT License** - see the `LICENSE` file for details.
