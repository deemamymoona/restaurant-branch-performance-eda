# Restaurant Branch Performance EDA

A complete Exploratory Data Analysis (EDA) project using Python and Pandas to analyze restaurant branch performance across customers, revenue, profit, marketing spend, staff count, delivery time, and customer ratings.

## Overview

This project performs an Exploratory Data Analysis on the provided **Restaurant Branch Performance Dataset**.

The analysis explores the structure and characteristics of the dataset, summarizes important numerical variables, examines distributions, compares performance across branches, regions, and store types, and investigates relationships between numerical variables using correlation analysis.

This project was completed as part of my **Day 13 Python Programming Internship Assignment**.

---

## Dataset

The dataset contains:

- **350 records**
- **22 columns**
- Restaurant branch and operational performance information

The dataset includes information related to:

- Branch
- Region
- Store Type
- Customers
- Orders
- Revenue
- Profit
- Marketing Spend
- Staff Count
- Average Delivery Time
- Customer Rating
- Food Cost
- Operating Cost
- Average Bill
- Promotions
- Other operational attributes

The dataset contains some missing values, particularly in the `Promotion` field. Since this project focuses on exploratory analysis rather than predictive modeling, missing values are retained and handled appropriately by Pandas analytical functions.

---

## EDA Performed

### 1. Dataset Inspection

The notebook examines:

- Dataset shape
- Column names
- Data types
- First and last records
- Missing values
- Duplicate records
- Dataset information

### 2. Summary Statistics

Descriptive statistics are generated using Pandas `describe()`.

The analysis includes:

- Count
- Mean
- Standard deviation
- Minimum
- Quartiles
- Maximum
- Range

### 3. Distribution Analysis

Histograms are used to examine the distributions of important numerical variables, including:

- Customers
- Revenue
- Profit
- Marketing Spend
- Staff Count
- Average Delivery Time
- Customer Rating

### 4. Branch Performance Analysis

Branches are compared using aggregated measures such as:

- Total customers
- Total orders
- Total revenue
- Total profit
- Average customer rating
- Average delivery time
- Average marketing spend

### 5. Regional Performance Analysis

The analysis compares regions based on:

- Customer volume
- Revenue
- Profit
- Customer ratings
- Delivery time

### 6. Store Type Analysis

Restaurant performance is compared across store types using:

- Total customers
- Total revenue
- Total profit
- Average rating
- Average delivery time

### 7. Customer, Revenue and Profit Analysis

The relationships between:

- Customers
- Orders
- Average bill
- Revenue
- Profit

are examined using descriptive statistics and visual analysis.

### 8. Marketing Spend and Staff Analysis

Marketing spend and staff count are examined alongside customer and revenue measures using summary statistics and scatter plots.

### 9. Delivery Time and Customer Rating

Average delivery time is compared with customer rating to investigate whether delivery performance is associated with customer satisfaction.

### 10. Correlation Analysis

A numerical correlation matrix is generated to identify relationships between important numerical variables.

Selected relationships are also extracted and interpreted individually.

> Correlation indicates association between variables and does not establish causation.

---

## Key Findings

The analysis produced several data-driven findings.

### Branch Performance

**Srinagar** recorded the highest total profit among the branches, at approximately **1.58 million**, while Delhi recorded the lowest branch total at approximately **1.00 million**.

### Regional Performance

The **South region** recorded the highest total revenue and total profit, with approximately:

- **12.10 million revenue**
- **4.20 million profit**

### Store Type Performance

**Standard stores** recorded the highest total profit among the store types, followed by Premium and Express stores.

### Correlation Findings

Some important relationships identified from the numerical correlation matrix include:

- Revenue and Profit: approximately **0.967**
- Customers and Revenue: approximately **0.876**
- Orders and Revenue: approximately **0.858**
- Staff Count and Customers: approximately **0.689**
- Average Delivery Time and Customer Rating: approximately **-0.437**
- Customer Rating and Profit: approximately **-0.005**

These values describe relationships observed in the dataset and should not be interpreted as evidence of causation.

---

## Key Observations

1. Srinagar has the highest total profit among the branches, while Delhi has the lowest branch-level total profit.

2. The South region records the highest total revenue and total profit among the regions.

3. Standard stores generate the highest total profit among the store types in the dataset.

4. Revenue and profit have a very strong positive correlation of approximately 0.967, indicating that higher revenue is strongly associated with higher profit.

5. Customers and revenue have a strong positive correlation of approximately 0.876, while orders and revenue have a correlation of approximately 0.858.

6. Staff count and customers have a positive correlation of approximately 0.689, suggesting that observations with higher staff counts tend to have higher customer volumes.

7. Average delivery time has a moderate negative correlation of approximately -0.437 with customer rating, indicating that longer delivery times tend to be associated with lower ratings in this dataset.

8. Customer rating has almost no linear correlation with profit, with a correlation of approximately -0.005.

---

## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Google Colab
- Jupyter Notebook

---

## Pandas Concepts Demonstrated

The notebook demonstrates:

```text
read_csv()
head()
tail()
shape
columns
dtypes
info()
isnull()
duplicated()
describe()
select_dtypes()
groupby()
agg()
sort_values()
corr()
```

It also demonstrates data visualization and exploratory analysis using Matplotlib.

---

## Project Workflow

```text
Load Dataset
      ↓
Inspect Dataset
      ↓
Check Data Quality
      ↓
Generate Summary Statistics
      ↓
Analyze Distributions
      ↓
Compare Branches
      ↓
Compare Regions
      ↓
Compare Store Types
      ↓
Analyze Customers, Revenue & Profit
      ↓
Analyze Marketing Spend & Staff
      ↓
Analyze Delivery Time & Ratings
      ↓
Generate Correlation Matrix
      ↓
Identify Key Relationships
      ↓
Write Data-Driven Observations
      ↓
Conclusion
```

---

## Project Structure

```text
restaurant-branch-performance-eda/
│
├── day13_restaurant_branch_performance_eda.ipynb
├── Day13_Restaurant_Branch_Performance_Dataset.csv
├── README.md
└── LICENSE
```

---

## How to Run

### Google Colab

1. Open `day13_restaurant_branch_performance_eda.ipynb` in Google Colab.
2. Run the notebook from the beginning.
3. When prompted, upload `Day13_Restaurant_Branch_Performance_Dataset.csv`.
4. Execute all cells sequentially.
5. Review the generated tables, visualizations, correlations, and observations.

### Local Environment

Install the required libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

Then open the notebook using Jupyter Notebook or JupyterLab.

---

## Learning Objectives

This project demonstrates the ability to:

- Explore a real-world dataset using Pandas
- Generate descriptive and summary statistics
- Analyze numerical distributions
- Compare business performance across categories
- Use grouping and aggregation for EDA
- Analyze relationships between numerical variables
- Construct and interpret a correlation matrix
- Extract meaningful insights from data
- Present data-driven observations clearly

---

## Author

**Deema Mymoona**

GitHub: https://github.com/deemamymoona

---

## License

This project is licensed under the Apache License 2.0.
