# Task 4 – Data Storytelling & Statistical Validation

## Project Overview

Completed Task 4 of the Apex Planet Data Analytics Internship, focusing on transforming analytical findings into a meaningful business narrative and validating selected business patterns using statistical methods.

The objective was to connect the work from data cleaning, exploratory data analysis, and customer segmentation while using hypothesis testing to evaluate important business assumptions.

## Dataset Overview

- **Total Records:** 1,000
- **Total Columns:** 17
- **Distinct Customers:** 947
- **Observation Period:** 01 January 2025 – 01 January 2026
- **Key Variables:** Order Date, Customer ID, Category, Product, City, Quantity, Unit Price, and Total Sales.

*Note: Sales values are reported in dataset units because the source dataset does not specify a currency.*

## Key Activities Performed

### 1. Data Storytelling
- Consolidated findings from Tasks 1, 2, and 3.
- Identified important business trends and performance patterns.
- Connected customer segmentation results with overall sales performance.
- Developed actionable business recommendations.

### 2. Business Insights
- Electronics contributed **36.4% of total sales value**.
- March 2025 recorded the highest monthly sales value at **13.06M**.
- Laptop recorded the highest cumulative product sales value at **25.44M**.
- The two high-value customer segments contributed **82.2% of total sales value**.
- Only 52 customers had multiple recorded sales transactions during the observation period.

### 3. Hypothesis Testing & Statistical Validation

Formulated and tested three business hypotheses using the first recorded transaction of each customer.

| Business Hypothesis | Statistical Test | P-value | Decision |
|---|---|---:|---|
| First-purchase sales value differs by category | Kruskal-Wallis | 0.780 | Fail to reject H0 |
| City and product category are associated | Chi-Square Test | 0.271 | Fail to reject H0 |
| Unit Price and Quantity are associated | Spearman Correlation | 0.493 | Fail to reject H0 |

- Significance Level: 0.05
- Sample Size: 947 customers (936 for the Chi-Square test).
- Holm adjustment applied across the three primary tests.
- All three hypotheses remained statistically non-significant after adjustment.

**Key Observation:** The analysis did not find sufficient statistical evidence to support the proposed differences or associations. This does not prove that the relationships are exactly zero.

## Tools & Technologies

- Python
- Pandas & NumPy
- SciPy
- Matplotlib
- Microsoft Excel
- Claude AI (AI Assistance)

## Project Deliverables

| Deliverable | File |
|---|---|
| Presentation PDF | [PDF](/ApexPlanet_Task_4_Final_Presentation.pdf) |
| Hypothesis Testing Report | [PDF](/ApexPlanet_Task_4_Hypothesis_Testing_Summary.pdf) |
| Statistical Results Workbook | [Excel Workbook](/ApexPlanet_Task_4_Statistical_Results.xlsx) |



## AI Assistance

Claude AI was used as an assisting tool for analytical planning, statistical coding, result interpretation, and presentation preparation.

The numerical statistical results were generated through the Python analysis script using the cleaned dataset.

## Limitations

- The dataset is observational, and a random sampling design is not documented.
- Statistical testing uses each customer's first recorded transaction rather than all transactions.
- `Order_ID` is not a valid unique order key because one ID is reused across nine rows.
- Customer recency labels are historical and should be refreshed before current marketing campaigns.
- City represents the location recorded on the first transaction, not necessarily the customer's residential location.
- Currency information is not available in the source dataset.
- Non-significant statistical results do not establish the absence of an effect or prove causation.

## Learning Outcomes

- Developing business narratives from analytical findings.
- Applying non-parametric statistical tests.
- Understanding p-values, confidence intervals, and hypothesis decisions.
- Interpreting statistical findings in simple business language.
- Converting analytical results into actionable recommendations.
- Creating professional business presentations.

---

**Internship:** Apex Planet Data Analytics Internship  
**Task:** Task 4 – Data Storytelling & Statistical Validation  
**Status:** Completed