# 📊 Data Science & Data Wrangling Masterclass - 2nd Semester

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to the **Data Science 2nd Semester Learning Activity** repository. This project serves as a professional portfolio demonstrating practical, hands-on techniques in data wrangling, missing data imputation, targeted filtering, and multi-dimensional data aggregation using Python and `pandas`. 

All exercises and real-world scenarios are built using realistic socio-economic and healthcare datasets from **Nigeria**, modeling complex challenges faced by data analysts and data scientists in developmental economics, healthcare policy, and labor market research.

---

## 📂 Project Structure

```
├── First Live Session - Introduction to Data Wrangling.ipynb
├── Second Live Session - Data Wrangling & Filtering.ipynb
├── Third Live Session - Data Aggregation.ipynb
├── nigeria_economic_data.csv
├── nigeria_nursing_mothers_healthcare.csv
└── nigeria_unemployment_missing_data.csv
```

### Notebooks Overview
* 📘 **`First Live Session - Introduction to Data Wrangling.ipynb`**: Focuses on data auditing, detecting missingness patterns ("rot"), and implementing data cleaning strategies (complete-case analysis, mean imputation, categorical placeholder assignment).
* 📗 **`Second Live Session - Data Wrangling & Filtering.ipynb`**: Focuses on boundary validation, demographic subsetting, and anomaly detection to carve out clean, analysis-ready datasets.
* 📙 **`Third Live Session - Data Aggregation.ipynb`**: Focuses on grouping, summary metrics, multi-level indexing (`groupby`), and statistical reporting (`.agg()`) to extract key business and policy insights.

### Datasets Overview
* 📄 **`nigeria_unemployment_missing_data.csv`** (5,000 records): Captures demographic attributes (Age, Gender, Region, Education Level, Employment Status, Years of Experience, Monthly Income) with intentionally introduced missing values for data cleaning exercises.
* 📄 **`nigeria_economic_data.csv`** (10,000 records): Socio-economic indicators including geopolitical regions, urban/rural residence, monthly income (NGN), occupation type, employment formal/informal status, and poverty status classification.
* 📄 **`nigeria_nursing_mothers_healthcare.csv`** (10,000 records): Key maternal and child healthcare metrics across Nigeria (wealth quintile, skilled birth attendance, healthcare facility delivery, exclusive breastfeeding rates, immunization status, and facility distance in km).

---

## 🛠️ Curriculum & Live Sessions Workflow

### 1️⃣ Live Session 1: Introduction to Data Wrangling

#### 🍳 Conceptual Framework: The Data Kitchen
* **Ingredients** $\rightarrow$ Columns and features in the raw dataset.
* **Prep Work (Washing, Peeling, Slicing)** $\rightarrow$ Preprocessing and cleaning steps.
* **Spoiled Ingredients** $\rightarrow$ Null, missing, or corrupt data values.

#### 🔑 Key Code Workflows
```python
import pandas as pd

# 1. Load & Inspect
unemployment_data = pd.read_csv('nigeria_unemployment_missing_data.csv')
print("Dataset Shape:", unemployment_data.shape)
print("Missing Values per Column:\n", unemployment_data.isnull().sum())

# 2. Strategy A: Complete-Case Analysis (Drop Nulls)
clean_complete_case = unemployment_data.dropna()

# 3. Strategy B: Numerical Mean Imputation
avg_exp = unemployment_data['Years_Of_Experience'].mean()
unemployment_data['Years_Of_Experience'].fillna(avg_exp, inplace=True)

# 4. Strategy C: Categorical Placeholder Imputation
unemployment_data['Education_Level'].fillna('Unknown', inplace=True)
```

---

### 2️⃣ Live Session 2: Data Wrangling & Filtering

#### 🚪 Conceptual Framework: The Nightclub Bouncer
Filtering acts as a gatekeeper to:
1. **Focus Scope**: Restrict analysis strictly to the target population.
2. **Enforce Logic**: Exclude impossible or erroneous data points.
3. **Isolate Demographics**: Carve out precise sub-segments for intervention studies.

#### 🔑 Key Code Workflows
```python
# Activity 1: Filter Working-Age Adults (18 to 65 years)
economy_data = pd.read_csv('nigeria_economic_data.csv')
working_age = economy_data[(economy_data['Age'] >= 18) & (economy_data['Age'] <= 65)]

# Activity 2: Targeted Subsetting (Poorest Rural Nursing Mothers)
health_data = pd.read_csv('nigeria_nursing_mothers_healthcare.csv')
target_mothers = health_data[
    (health_data['Residence'] == 'Rural') & 
    (health_data['Wealth_Quintile'] == 'Poorest')
]

# Activity 3: Detecting Data Anomalies (Minors claiming Tertiary Education)
suspicious_records = unemployment_data[
    (unemployment_data['Age'] < 18) & 
    (unemployment_data['Education_Level'] == 'Tertiary')
]
print(f"Suspicious Anomalies Found: {len(suspicious_records)}")
```

---

### 3️⃣ Live Session 3: Data Aggregation & Summary Metrics

#### 📈 Conceptual Framework: Logical Bucketing & Summarization
Data aggregation transforms thousands of raw rows into concise, decision-ready metrics by categorizing observations into logical buckets and computing statistical summaries.

#### 🔑 Key Code Workflows

##### Scenario A: Single-Variable Grouping (Education vs. Monthly Income)
*Goal: Quantify the financial return on education in Nigeria.*
```python
economy_data = pd.read_csv('nigeria_economic_data.csv')

# Group by Education Level and calculate mean income
income_by_edu = economy_data.groupby('Education_Level')['Monthly_Income_NGN'].mean().round(2)
print(income_by_edu)
# Primary: ₦38,722.55 | Secondary: ₦122,211.60 | Tertiary: ₦348,555.70
```

##### Scenario B: Filtered Demographic Grouping (NGO Resource Allocation)
*Goal: Identify the regional distribution of the poorest nursing mothers for aid distribution.*
```python
health_data = pd.read_csv('nigeria_nursing_mothers_healthcare.csv')

# Filter for poorest quintile and aggregate by Geopolitical Zone
poorest_mothers = health_data[health_data['Wealth_Quintile'] == 'Poorest']
regional_distribution = poorest_mothers.groupby('Geopolitical_Zone').size()
print(regional_distribution)
```

##### Scenario C: Multi-Level Grouping (Employment Status & Gender Dynamics)
*Goal: Investigate whether years of experience differ across employment status and gender.*
```python
# Nested Grouping by Employment Status and Gender
exp_by_status_gender = unemployment_data.groupby(['Employment_Status', 'Gender'])['Years_Of_Experience'].mean().round(2)
print(exp_by_status_gender)
```

##### Scenario D: Comprehensive Reporting with `.agg()`
*Goal: Generate a multi-metric executive report card for income distribution across education levels.*
```python
# Compute min, max, mean, and count simultaneously
full_report = economy_data.groupby('Education_Level')['Monthly_Income_NGN'].agg(
    ['min', 'max', 'mean', 'count']
).round(2)

print("Full Income Report Card:")
print(full_report)
```

---

## 📈 Key Analytical Insights Summary

| Metric / Scenario | Key Finding / Result | Policy / Business Implication |
| :--- | :--- | :--- |
| **Education Return** | Mean monthly income increases from ₦38,722 (Primary) to ₦348,555 (Tertiary). | Higher education shows a strong ~9x positive correlation with income levels. |
| **Healthcare Need** | North West region has the highest concentration of poorest nursing mothers (601 records). | Direct targeted aid and maternal care resources to North West clinics. |
| **Experience vs. Status** | Average experience across Employed (21.7 yrs), Underemployed (22.4 yrs), and Unemployed (20.8 yrs) shows minimal variance. | Unemployment is driven by macro-structural factors rather than lack of candidate experience. |

---

## 💻 How to Run Locally

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/iPablo26/data-sceince-instruction.git
   cd data-sceince-instruction
   ```

2. **Install Dependencies**:
   Ensure you have Python installed, then install required packages:
   ```bash
   pip install pandas jupyterlab
   ```

3. **Launch JupyterLab**:
   ```bash
   jupyter lab
   ```
   Open any of the three live session notebooks and run the cells sequentially.

---

## 📜 License
This project is licensed under the MIT License - see the `LICENSE` file for details.

