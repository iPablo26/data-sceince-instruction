# 📊 Data Science & Data Wrangling Masterclass - 2nd Semester Portfolio

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Statistical%20Inference-8CAAE6.svg)](https://scipy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626.svg)](https://jupyter.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c.svg)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Viz-388e3c.svg)](https://seaborn.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to the **Data Science 2nd Semester Portfolio** repository. This project showcases an advanced, end-to-end data science portfolio covering data engineering, data wrangling, missing data imputation architectures, demographic subsetting, multi-dimensional data aggregation, statistical outlier removal, data governance frameworks, and inferential hypothesis testing pipelines using Python, `pandas`, `numpy`, `scipy.stats`, `matplotlib`, and `seaborn`.

All analytical workflows are applied to realistic socio-economic and healthcare datasets from **Nigeria** as well as real-estate structural data and educational performance datasets, addressing real-world policy and analytical challenges in developmental economics, maternal healthcare, labor market dynamics, property valuation modeling, enterprise data governance compliance, and empirical hypothesis testing.

> [!IMPORTANT]
> **Educational Disclaimer & Policy Caveat:**
> The datasets utilized across this repository (covering Nigerian socio-economic indicators, maternal healthcare, labor market metrics, real estate properties, and American educational system structures) are synthetically curated, modeled, and engineered exclusively for **educational, instructional, and pedagogical demonstration purposes**. They do not reflect real-world administrative records, official census metrics, or ground-truth institutional realities of the Nigerian or American systems.

---

## 📂 Project Architecture

```
├── Eight Live Session - Inferential Statistics(t-test).ipynb
├── Fifth Live Session - Outlier & Outlier Detection.ipynb
├── First Live Session - Introduction to Data Wrangling.ipynb
├── Fourth Live Session - Data Wrangling & Missing_data.ipynb
├── Nineth Live Session - Inferential Statistics(t_test) PT 2.ipynb
├── README.md
├── Second Live Session - Data Wrangling & Filtering.ipynb
├── Seventh Live Session - Data Governance & Inferential Statistics.ipynb
├── Sixth Live Session - Outlier & Outlier Detection Part 2.ipynb
├── Third Live Session - Data Aggregation.ipynb
├── house_prices.csv
├── nigeria_economic_data.csv
├── nigeria_nursing_mothers_healthcare.csv
├── nigeria_unemployment_missing_data.csv
├── us_education_system_data_dictionary.md
└── us_education_system_dataset.csv
```

### 📘 Notebook Modules

| Module / Notebook | Core Focus & Concepts | Key Methods / Tools |
| :--- | :--- | :--- |
| **`First Live Session - Introduction to Data Wrangling.ipynb`** | Data auditing, missingness detection, baseline imputation, and the "Data Kitchen" mental model. | `.isnull().sum()`, `.dropna()`, `.fillna()` |
| **`Second Live Session - Data Wrangling & Filtering.ipynb`** | Boundary validation, demographic subsetting, anomaly detection, and the "Nightclub Bouncer" framework. | Boolean masking, demographic filters, anomaly tracking |
| **`Third Live Session - Data Aggregation.ipynb`** | Logical bucketing, multi-level indexing, statistical summary cards, and group-wise metrics. | `.groupby()`, `.agg()`, `.size()` |
| **`Fourth Live Session - Data Wrangling & Missing_data.ipynb`** | History of missingness in Python, Sentinel vs. Masking, `NaN` propagation, Pandas nullable types, KDE distribution auditing, and group-based imputation. | `Int32`, `pd.NA`, `np.nansum()`, `sns.histplot()`, group-wise median/mean imputation |
| **`Fifth Live Session - Outlier & Outlier Detection.ipynb`** | Exploratory Data Analysis for Outlier Detection, bad vs. good outliers, string feature extraction, ranged metric parsing, custom pipeline checkpoints, and domain-driven threshold filtering. | `custom parser functions`, `is_float()`, `convert_sqft_to_num()`, `.apply()`, boolean masking (`total_sqft/bhk < 300`) |
| **`Sixth Live Session - Outlier & Outlier Detection Part 2.ipynb`** | Advanced Statistical Outlier Removal, Empirical Gaussian Distribution filtering ($\mu \pm 1\sigma$), Location-grouped price-per-sqft cleaning, Cross-BHK pricing anomaly elimination, and scatter plot cluster auditing. | `remove_pps_outliers()`, `remove_bhk_outliers()`, `plot_scatter_chart()`, location-based `.groupby()`, pipeline checkpoints (`housing_data_six` to `eight`) |
| **`Seventh Live Session - Data Governance & Inferential Statistics.ipynb`** | Enterprise Data Governance vs. Data Management, The Six Pillars of Governance, Inferential Statistics foundations (Population vs. Sample, $H_0$ vs. $H_a$, p-values, Confidence Intervals), and the role of inference in Machine Learning. | Strategic frameworks, 6 Pillars audit, inference theory, initial dataset exploration |
| **`Eight Live Session - Inferential Statistics(t-test).ipynb`** | Two-Sample Independent Hypothesis Testing, A/B Testing campaign spend simulation, $p$-value decision rules, and US Educational System graduation rate disparity analysis across public vs. private non-profit institutions. | `scipy.stats.ttest_ind`, `np.random.normal()`, hypothesis decision logic ($\alpha = 0.05$), distribution analysis |
| **`Nineth Live Session - Inferential Statistics(t_test) PT 2.ipynb`** | Advanced Inferential Hypothesis Testing Suite: One-Way ANOVA across NCES locales, Chi-Square Test of Independence for Title I vs. STEM certification, Pearson Correlation significance testing, and Data Governance consolidation. | `scipy.stats.f_oneway`, `scipy.stats.chi2_contingency`, `scipy.stats.pearsonr`, `pd.crosstab`, hypothesis decision engine ($\alpha = 0.05$) |

### 📄 Production Datasets & Documentation

* 📊 **`house_prices.csv`** (13,320 records): Real-estate structural dataset containing property features (*area_type, availability, location, size, society, total_sqft, bath, balcony, price*) used for exploratory outlier detection, ranged numeric conversion, feature extraction (`bhk`), statistical distribution pruning, and location-aware pricing cleaning.
* 📊 **`nigeria_unemployment_missing_data.csv`** (5,000 records): Features demographic attributes (*Age, Gender, Region, Location, Education Level, Employment Status, Years of Experience, Monthly Income NGN*) with intentionally engineered missing patterns for auditing and imputation exercises.
* 📊 **`nigeria_economic_data.csv`** (10,000 records): Socio-economic indicators covering geopolitical zones, urban/rural classification, monthly income (NGN), occupation categories, employment formality, and poverty status classifications.
* 📊 **`nigeria_nursing_mothers_healthcare.csv`** (10,000 records): Maternal and child health indicators across Nigeria (*Wealth Quintile, Skilled Birth Attendance, Healthcare Facility Delivery, Exclusive Breastfeeding Rates, Immunization Status, Facility Distance in km*).
* 📊 **`us_education_system_dataset.csv`** (5,000 records): Comprehensive educational institution metrics across US public, private religious, private for-profit, and private non-profit schools (*institution_name, state, county, level, control, total_enrollment, student_teacher_ratio, percent_free_reduced_lunch, racial demographics, funding percentages, per_pupil_expenditure_usd, math/reading proficiency, graduation_rate_pct*), utilized for empirical independent two-sample t-test hypothesis validation, multi-group ANOVA, categorical independence testing, and expenditure correlation modeling.
* 📑 **[`us_education_system_data_dictionary.md`](us_education_system_data_dictionary.md)**: Standardized data dictionary and schema documentation defining all 35 institutional variables, NCES alignment, SES indicators, funding mechanics, and analytical use cases.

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

### 5️⃣ Live Session 5: Exploratory Data Analysis for Outliers & Outlier Detection (Part 1)

#### 🐑 Conceptual Framework: Spotting the Black Sheep
* **Bad Outliers vs. Good Outliers**: Distinguishing measurement errors/data typos (bad outliers) from authentic high-value structural anomalies (good outliers).
* **Sensitivity of Central Tendency**: Understanding how extreme value anomalies heavily skew parameter estimates (sample mean/average) and why outlier detection is vital prior to predictive modeling.
* **Domain-Guided Boundary Thresholds**: Collaborating with real-estate domain experts to establish physical domain constraints (e.g., minimum standard living area of 300 sqft per bedroom/BHK).
* **Sequential DataFrame Checkpointing**: Implementing defensive data pipeline architecture using incremental DataFrame checkpoints (`housing_data_one` through `housing_data_five`) to maintain complete audit traceability.

#### 🔑 Code Workflow
```python
import pandas as pd
import numpy as np

# Load & Initialize Pipeline Checkpoint
housing_data = pd.read_csv('house_prices.csv')
housing_data_one = housing_data.copy()

# Feature Pruning & Missing Data Pruning
housing_data_one.drop(columns=['area_type', 'availability', 'society', 'balcony'], inplace=True)
housing_data_two = housing_data_one.dropna()

# 1. Feature Engineering: Extract Bedrooms, Hall & Kitchen (BHK) from String
housing_data_two['bhk'] = housing_data_two['size'].apply(lambda x: int(x.split(' ')[0]))

# 2. Ranged Value Parsing (Converting Range Expressions like '520 - 645' to Numeric Mean)
def convert_sqft_to_num(x):
    tokens = str(x).split('-')
    if len(tokens) == 2:
        return (float(tokens[0]) + float(tokens[1])) / 2
    try:
        return float(x)
    except:
        return None

housing_data_three = housing_data_two.copy()
housing_data_three['total_sqft'] = housing_data_three['total_sqft'].apply(convert_sqft_to_num)

# 3. Metric Feature Engineering: Price per Square Foot
housing_data_four = housing_data_three.copy()
housing_data_four['price_per_sqft(100)'] = housing_data_four['price'] * 100 / housing_data_four['total_sqft']

# 4. Domain Outlier Detection & Removal (Pruning rooms under 300 sqft/BHK)
housing_data_five = housing_data_four[~(housing_data_four['total_sqft'] / housing_data_four['bhk'] < 300)]
print(f"Cleaned DataFrame Shape: {housing_data_five.shape}") # 744 anomalous records removed
```

---

### 6️⃣ Live Session 6: Outlier & Outlier Detection (Part 2 - Statistical Distribution & Location Pruning)

#### 🎯 Conceptual Framework: Empirical Distribution & Neighborhood Price Normalization
* **Standard Deviation Boundary Filtering ($\mu \pm 1\sigma$)**: Assuming normal distribution characteristics within localized neighborhood clusters, price-per-square-foot values outside 1 standard deviation of the location mean are removed as statistical noise or erroneous listings.
* **Cross-BHK Pricing Anomaly Elimination**: In real-estate markets, a property with fewer bedrooms (e.g., 2 BHK) should not cost more per sqft than a larger property (e.g., 3 BHK) within the exact same location and square footage profile. Properties breaking this real-world constraint are identified and removed.
* **Scatter Plot Auditing**: Generating scatter plot visualizations (`plot_scatter_chart`) to inspect distribution clusters across major real-estate sub-markets ('Rajaji Nagar', 'Whitefield', 'Hebbal') before and after filtering.
* **Multi-Stage Pipeline Traceability**: Continuing the sequential DataFrame pipeline methodology (`housing_data_six`, `housing_data_seven`, `housing_data_eight`) for auditability and verification.

#### 🔑 Code Workflow
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Load Checkpoint 5 (from Session 5 with physical domain filter applied)
# housing_data_five shape: (12502, 6)

# 1. Location-Grouped Price per Sqft Outlier Removal (Mean +/- 1 Standard Deviation)
def remove_pps_outliers(df):
    df_outcome = pd.DataFrame()
    for key, subdf in df.groupby('location'):
        mean = np.mean(subdf['price_per_sqft(100)'])
        std = np.std(subdf['price_per_sqft(100)'])
        extract_df = subdf[
            (subdf['price_per_sqft(100)'] > (mean - std)) & 
            (subdf['price_per_sqft(100)'] <= (mean + std))
        ]
        df_outcome = pd.concat([df_outcome, extract_df], ignore_index=True)
    return df_outcome

housing_data_six = remove_pps_outliers(housing_data_five.copy())
# Result: 3,241 location price outliers removed (12,502 -> 9,261 records)

# 2. Scatter Visualization Diagnostic Function
def plot_scatter_chart(df, location):
    bhk2 = df[(df['location'] == location) & (df['bhk'] == 2)]
    bhk3 = df[(df['location'] == location) & (df['bhk'] == 3)]
    plt.figure(figsize=(10, 6))
    plt.scatter(bhk2['total_sqft'], bhk2['price_per_sqft(100)'], color='blue', label='2 BHK', s=50)
    plt.scatter(bhk3['total_sqft'], bhk3['price_per_sqft(100)'], color='green', marker='+', label='3 BHK', s=50)
    plt.xlabel("Total Square Feet Area")
    plt.ylabel("Price Per Square Feet (x100)")
    plt.title(f"Location Scatter Analysis: {location}")
    plt.legend()

# 3. Cross-BHK Pricing Anomaly Pruning (Remove 2 BHKs priced higher than 1 BHK mean in same location)
def remove_bhk_outliers(df):
    exclude_indices = np.array([])
    for location, location_df in df.groupby('location'):
        bhk_stats = {}
        for bhk, bhk_df in location_df.groupby('bhk'):
            bhk_stats[bhk] = {
                'mean': np.mean(bhk_df['price_per_sqft(100)']),
                'std': np.std(bhk_df['price_per_sqft(100)']),
                'count': bhk_df.shape[0]
            }
        for bhk, bhk_df in location_df.groupby('bhk'):
            stats = bhk_stats.get(bhk - 1)
            if stats and stats['count'] > 5:
                exclude_indices = np.append(
                    exclude_indices, 
                    bhk_df[bhk_df['price_per_sqft(100)'] < stats['mean']].index.values
                )
    return df.drop(exclude_indices, axis='index')

housing_data_eight = remove_bhk_outliers(housing_data_six.copy())
# Result: 1,750 cross-BHK pricing anomalies removed (9,261 -> 7,511 records)
```

---

### 7️⃣ Live Session 7: Enterprise Data Governance Frameworks & Foundations of Statistical Inference

#### 🛡️ Conceptual Framework A: Data Governance vs. Data Management
* **Data Management**: Tactical technical execution — writing Python code, performing data wrangling, cleaning datasets, and constructing ETL pipelines.
* **Data Governance**: Strategic enterprise policy framework defining data stewardship, security protocols, authorized data usage, quality compliance, and retention lifecycles ("The restaurant's food safety code").

##### The Six Pillars of Data Governance:
1. **Accountability**: Designating explicit data stewards and business owners responsible for data assets.
2. **Transparency**: Maintaining complete data lineage, source documentation, and clear disclosures for users and regulatory bodies.
3. **Data Quality**: Establishing strict standards for accuracy, consistency, timeliness, and completeness across datasets.
4. **Security**: Enforcing role-based access controls (RBAC), data encryption, and authorized user permissions.
5. **Purpose Limitation**: Restricting data consumption strictly to declared operational purposes unless explicit re-consent is granted.
6. **Data Retention**: Enforcing strict retention schedules and automated purging policies once data lifecycle limits expire.

#### 🎲 Conceptual Framework B: Inferential Statistics — Backbone of Machine Learning
* **Descriptive vs. Inferential**: Descriptive statistics summarize observed sample data; Inferential statistics leverage sample data to make mathematically sound deductions about an unobserved broader population ("Testing a single spoonful to evaluate the entire pot of soup").
* **Machine Learning Applications**:
  * **Feature Selection**: Identifying statistically significant predictor variables versus non-informative noise.
  * **A/B Testing**: Evaluating structural differences in conversion or performance between variant strategies.
  * **Model Validation**: Utilizing hypothesis testing to confirm that model performance gains are statistically significant rather than artifacts of random sampling.

##### The Four Pillars of Inferential Testing:
1. **Population vs. Sample**: Inferring parameters of a complete population from a representative sample subset.
2. **Null ($H_0$) vs. Alternative ($H_a$) Hypothesis**:
   * **$H_0$ (Status Quo / Presumption of Innocence)**: Assumes no effect, no difference, or independence.
   * **$H_a$ (Claim / Proof Beyond Reasonable Doubt)**: Assumes a statistically significant effect or structural difference exists.
3. **p-Value & Decision Threshold**: The probability of observing sample results assuming $H_0$ is true. If $p \le \alpha$ (typically $\alpha = 0.05$), reject $H_0$ (*"If p is low, $H_0$ must go"*).
4. **Confidence Intervals**: A calibrated mathematical net capturing the true population parameter at a specified certainty level (e.g., 95%).

---

### 8️⃣ Live Session 8: Inferential Statistics & Two-Sample Independent t-Test Applications

#### ⚖️ Conceptual Framework: The Independent Two-Sample $t$-Test
* **Independent $t$-Test vs. Paired $t$-Test**:
  * **Independent $t$-Test**: Compares means between two distinct, non-overlapping groups (e.g., Public Schools vs. Private Non-Profit Schools; Treatment Group vs. Control Group).
  * **Paired $t$-Test**: Compares means from the exact same cohort measured across two distinct time points (e.g., Pre-training vs. Post-training scores).
* **Correct vs. Incorrect $p$-Value Interpretation**:
  * ❌ *Incorrect*: "There is a $0.01\%$ probability that the null hypothesis is true."
  *  *Correct*: "Assuming there is truly no difference between the two groups, the probability of observing a difference this large purely by random chance is $0.01\%$."
* **The Decision Rule ($\alpha = 0.05$)**:
  * If $p < 0.05 \implies$ **Reject $H_0$**: The observed difference is statistically significant.
  * If $p \ge 0.05 \implies$ **Fail to Reject $H_0$**: Insufficient evidence to establish divergence beyond random variation.

#### 🔑 Code Workflow A: Marketing Campaign A/B Test Simulation
```python
import numpy as np
from scipy.stats import ttest_ind

# 1. Simulate Realistic A/B Experiment
np.random.seed(42)
control = np.random.normal(loc=500, scale=100, size=100)    # Non-campaign recipients
treatment = np.random.normal(loc=550, scale=100, size=100)  # Campaign recipients

# 2. Evaluate Sample Means & Lift
diff = treatment.mean() - control.mean()
print(f"Control Mean: ${control.mean():.2f} | Treatment Mean: ${treatment.mean():.2f}")
print(f"Observed Customer Spending Difference: ${diff:.2f}")

# 3. Independent Two-Sample t-Test
t_stat, p_val = ttest_ind(treatment, control)
print(f"t-statistic: {t_stat:.4f} | p-value: {p_val:.4e}")
# Result: t = 3.8737, p = 0.000146 -> Significant spend increase due to campaign
```

#### 🔑 Code Workflow B: US Educational System Graduation Disparity Analysis
```python
import pandas as pd
from scipy.stats import ttest_ind

# 1. Ingest Institution-Level Performance Dataset (5,000 records)
us_edu_data = pd.read_csv('us_education_system_dataset.csv')

# 2. Extract Target Cohorts for Comparison
public_grads = us_edu_data[us_edu_data['control'] == 'Public']['graduation_rate_pct']
private_grads = us_edu_data[us_edu_data['control'] == 'Private Non-Profit']['graduation_rate_pct']

# 3. Compute Group Metrics
print(f"Public Schools Mean Graduation Rate: {public_grads.mean():.2f}%")
print(f"Private Non-Profit Schools Mean Graduation Rate: {private_grads.mean():.2f}%")

# 4. Execute Independent Two-Sample t-Test
t_stat, p_val = ttest_ind(public_grads, private_grads)
print(f"Calculated t-statistic: {t_stat:.4f}")
print(f"Calculated p-value: {p_val:.4f}")

# 5. Strategic Decision Engine
alpha = 0.05
if p_val < alpha:
    print("Decision: Reject Null Hypothesis (H0). Statistically significant graduation rate difference exists.")
else:
    print("Decision: Fail to Reject Null Hypothesis (H0). Difference is within random sampling variation.")
```

---

### 9️⃣ Live Session 9: Advanced Inferential Hypothesis Testing Suite (ANOVA, Chi-Square, & Pearson Correlation)

#### 🥫 Conceptual Framework A: One-Way ANOVA — Comparing Multiple Groups (*The Tomato Factory Analogy*)
* **The Core Problem & Type I Error Inflation**: Comparing means across 3 or more groups (e.g., testing 3 brands of canned tomatoes, or comparing student-teacher ratios across City, Suburban, and Rural schools) cannot be achieved via multiple pairwise $t$-tests without rapidly compounding the family-wise false positive rate ($\alpha_{\text{family}} = 1 - (1 - 0.05)^k$).
* **The ANOVA Principle ($F$-Statistic)**: One-Way Analysis of Variance evaluates whether the variance *between* group means is significantly larger than the variance *within* individual groups:
  $$F = \frac{\text{MS}_{\text{between}}}{\text{MS}_{\text{within}}} = \frac{\text{Explained Variance}}{\text{Unexplained Variance}}$$
* **Hypothesis Formulation**:
  * **$H_0$**: Average student-teacher staffing ratios are equal across all geographic locales ($\mu_{\text{city}} = \mu_{\text{suburban}} = \mu_{\text{rural}}$).
  * **$H_a$**: At least one geographic locale exhibits a statistically different average staffing ratio.
* **Empirical Result**: $F = 0.7063, p = 0.4936$. Since $p \ge 0.05$, we **Fail to Reject $H_0$**. Staffing ratios across city, suburban, and rural districts do not demonstrate statistically significant divergence.

#### 🍿 Conceptual Framework B: The Chi-Square Test of Independence — Connecting Categorical Dimensions (*The Movie Theatre Snack Bar Analogy*)
* **The Core Problem**: Evaluating whether two categorical variables share an underlying structural connection (e.g., whether a moviegoer's snack preference—popcorn, fish pie, or donuts—depends on movie genre: Action vs. Comedy).
* **Educational Equity Application**: Investigating whether an educational institution's federal Title I economic disadvantage classification (`title_i_status`) structurally influences its likelihood of offering state- or nationally-certified STEM programming (`stem_certified_flag`).
* **Contingency Matrix & Expected Frequencies**: Constructing cross-tabulation matrices comparing observed sample counts ($O$) against theoretical expected counts ($E$) under the assumption of complete statistical independence:
  $$\chi^2 = \sum \frac{(O - E)^2}{E}$$
* **Hypothesis Formulation**:
  * **$H_0$**: STEM certification is completely independent of federal Title I economic disadvantage status.
  * **$H_a$**: STEM certification is structurally associated with Title I eligibility.
* **Empirical Result**: $\chi^2 = 3.7630, p = 0.2882 (\text{df} = 3)$. Since $p \ge 0.05$, we **Fail to Reject $H_0$**. STEM certification offerings are distributed independently of Title I funding classifications.

#### 🎯 Conceptual Framework C: Correlation Coefficient Significance — The Smoking Gun (*Height vs. Weight Analogy*)
* **The Core Problem**: Pearson's correlation coefficient ($r$) condenses multi-point scatterplots into a standardized metric $[-1, 1]$. On finite sample data, an observed correlation ($r \approx 0.20$) could simply represent random sampling artifact. We must compute standard errors and evaluate the probability of observing such correlation under a zero-effect null.
* **Real-World Educational Application**: Does annual institutional per-pupil operating expenditure (`per_pupil_expenditure_usd`) correlate with student 4-year cohort graduation rates (`graduation_rate_pct`)?
* **Hypothesis Formulation**:
  * **$H_0: \rho = 0$**: Zero linear correlation exists between per-pupil expenditure and graduation rates in the population.
  * **$H_a: \rho \neq 0$**: A statistically significant linear correlation exists between financial investment and graduation rates.
* **Empirical Result**: $r = 0.1997, p < 0.0001$. Since $p < 0.05$, we **Reject $H_0$**. A statistically robust, positive linear relationship confirms that higher per-pupil funding correlates with higher graduation rates.

#### 🔑 Code Workflows

```python
import pandas as pd
from scipy import stats

# 1. Ingest Institution Dataset
us_edu_data = pd.read_csv('us_education_system_dataset.csv')

# ==============================================================================
# WORKFLOW A: ONE-WAY ANOVA (Locale Staffing Ratio Comparison)
# ==============================================================================
city_ratios = us_edu_data[us_edu_data['nces_locale'] == 'City - Large']['student_teacher_ratio']
suburban_ratios = us_edu_data[us_edu_data['nces_locale'] == 'Suburban - Large']['student_teacher_ratio']
rural_ratios = us_edu_data[us_edu_data['nces_locale'] == 'Rural - Fringe']['student_teacher_ratio']

f_stat, p_val_anova = stats.f_oneway(city_ratios, suburban_ratios, rural_ratios)
print(f"One-Way ANOVA F-stat: {f_stat:.4f} | p-value: {p_val_anova:.4f}")

alpha = 0.05
if p_val_anova < alpha:
    print("Decision: Reject H0. Staffing ratios differ significantly across locales.")
else:
    print("Decision: Fail to Reject H0. Geographic ratio differences are consistent with random sampling noise.")

# ==============================================================================
# WORKFLOW B: CHI-SQUARE TEST OF INDEPENDENCE (Title I vs. STEM Certification)
# ==============================================================================
contingency_table = pd.crosstab(us_edu_data['title_i_status'], us_edu_data['stem_certified_flag'])
print("Contingency Matrix:\n", contingency_table)

chi2_stat, p_val_chi2, dof, expected = stats.chi2_contingency(contingency_table)
print(f"Chi-Square Stat: {chi2_stat:.4f} | p-value: {p_val_chi2:.4f} | Degrees of Freedom: {dof}")

if p_val_chi2 < alpha:
    print("Decision: Reject H0. STEM certification is structurally associated with Title I status.")
else:
    print("Decision: Fail to Reject H0. STEM certification is distributed independently of Title I status.")

# ==============================================================================
# WORKFLOW C: CORRELATION COEFFICIENT SIGNIFICANCE (Expenditure vs. Graduation)
# ==============================================================================
grad_rate = us_edu_data['graduation_rate_pct']
spending = us_edu_data['per_pupil_expenditure_usd']

r_coeff, p_val_corr = stats.pearsonr(grad_rate, spending)
print(f"Pearson r: {r_coeff:.4f} | p-value: {p_val_corr:.4e}")

if p_val_corr < alpha:
    print("Decision: Reject H0. Statistically significant positive correlation between spending and graduation.")
else:
    print("Decision: Fail to Reject H0. Linear association is not statistically distinguishable from zero.")
```

---

## 📊 Summary of Analytical Findings

| Analytical Focus | Key Metric / Result | Strategic Policy / Business Impact |
| :--- | :--- | :--- |
| **Education Return** | Mean income scales from ₦38,722 (Primary) to ₦348,555 (Tertiary). | Tertiary education exhibits a strong ~9x income multiplier, emphasizing tertiary funding priority. |
| **Healthcare Priority** | North West zone accounts for the highest count of vulnerable poorest mothers (601 records). | Direct maternal health subsidies, immunization clinics, and skilled birth attendant deployments to North West facilities. |
| **Labor Market Experience** | Experience averages across Employed (21.7 yrs), Underemployed (22.4 yrs), and Unemployed (20.8 yrs) show near parity. | Unemployment is driven by macro-structural economic friction rather than a candidate experience deficit. |
| **Missing Data Imputation** | Distribution-aware group median imputation preserves variance compared to naive global mean substitution. | Prevents artificial variance compression in econometric predictive modeling pipelines. |
| **Domain Outlier Pruning** | Pruned 744 anomalous property records with physically impossible dwelling sizes (< 300 sqft/BHK; 13,246 $\rightarrow$ 12,502 records). | Eliminates extreme structural skew, preventing severe distortion in real-estate automated valuation modeling (AVM) algorithms. |
| **Statistical Outlier Cleaning** | Filtered 3,241 price-per-sqft extreme outliers outside $\mu \pm 1\sigma$ per location cluster (12,502 $\rightarrow$ 9,261 records). | Normalizes location pricing variance for stable Gaussian feature modeling. |
| **Cross-BHK Pricing Hygiene** | Pruned 1,750 cross-BHK pricing anomalies where smaller units exceeded larger unit price averages (9,261 $\rightarrow$ 7,511 records). | Achieves a high-fidelity dataset (7,511 clean records, 43.6% total noise reduction from 13,320 initial records) ready for machine learning model training. |
| **Enterprise Data Governance** | Strategic 6-Pillar Governance framework (Accountability, Transparency, Quality, Security, Purpose, Retention). | Establishes organizational data safety standards, prevents compliance violations, and ensures regulatory alignment. |
| **Educational Hypothesis Testing** | Independent 2-Sample $t$-Test ($t = -12.0869, p < 0.0001$) on US school graduation rates (Public: 84.40% vs. Private Non-Profit: 87.83%). | Rejects $H_0$ with extreme statistical significance ($p < 10^{-4}$), demonstrating how inferential testing validates structural institutional disparities over random sampling noise. |
| **Geographic Staffing Parity (ANOVA)** | One-Way ANOVA ($F = 0.7063, p = 0.4936$) across City, Suburban, and Rural student-teacher ratios. | Fails to reject $H_0$; demonstrates staffing parity across primary geographic archetypes without statistically significant locale-driven ratio disparities. |
| **STEM & Equity Independence (Chi-Square)** | Chi-Square Test of Independence ($\chi^2 = 3.7630, p = 0.2882, \text{df}=3$) between Title I tiers and STEM certification flags. | Fails to reject $H_0$; indicates that institutional STEM certification offerings are distributed independently of federal Title I economic disadvantage classifications. |
| **Expenditure-Graduation Dynamic (Pearson $r$)** | Pearson Correlation ($r = 0.1997, p < 0.0001$) between per-pupil expenditure and graduation rates. | Rejects $H_0$; confirms a statistically significant, positive linear association validating that capital investments structurally correlate with student completion outcomes. |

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
   pip install pandas numpy scipy matplotlib seaborn jupyterlab
   ```

3. **Launch JupyterLab**:
   ```bash
   jupyter lab
   ```

---

## 📜 License
This project is licensed under the **MIT License** - see the `LICENSE` file for details.
