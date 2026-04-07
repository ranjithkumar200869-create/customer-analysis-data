Customer Churn Analysis System (Synthetic Data)

Project Overview

The Customer Churn Analysis System is developed to generate and analyze synthetic customer data to understand churn behavior. The project uses Exploratory Data Analysis (EDA) techniques to identify patterns, trends, and key factors influencing customer churn.

This system simulates real-world customer datasets commonly used in banking, telecom, and subscription-based services.

---

 Problem Statement

Customer churn leads to significant revenue loss and increased customer acquisition costs. Organizations collect large amounts of customer data, but manual analysis is inefficient and error-prone.

Due to privacy concerns, real-world datasets are not easily accessible. This project solves the problem by generating synthetic data and performing automated analysis to detect churn patterns.

---

 Dataset Description

The dataset contains 100,000 synthetic customer records with the following attributes:

| Column Name     | Description                    |
| --------------- | ------------------------------ |
| Customer_ID     | Unique identifier              |
| Age             | Age (18–70)                    |
| Gender          | Male / Female                  |
| Tenure          | Years with company (0–10)      |
| Balance         | Account balance (0–200,000)    |
| CreditScore     | 300–900                        |
| EstimatedSalary | Annual income (10,000–150,000) |
| NumOfProducts   | Number of products (1–4)       |
| IsActiveMember  | Yes / No                       |
| Churn           | 0 = No, 1 = Yes                |

---

Objectives

* Generate realistic synthetic customer dataset
* Perform data cleaning and preprocessing
* Analyze data using descriptive statistics
* Identify churn patterns and high-risk segments
* Perform group-based analysis (age, gender, activity)
* Study relationships between variables
* Visualize data using charts and graphs
* Derive business insights to reduce churn

---

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn

---

 Project Structure

```id="p6x7m9"
Customer-Churn-Analysis/
│
├── customer_data.csv
├── processed_customer_data.csv
├── analysis.py
└── README.md
```

---

 Steps Involved

 1. Data Generation

Synthetic data is generated using NumPy with realistic distributions for customer attributes.

 2. Data Preprocessing

* Handle missing values
* Remove duplicates
* Convert categorical data into numerical format

3. Exploratory Data Analysis (EDA)

* Mean, Median, Mode
* Standard Deviation
* Feature distribution analysis

4. Churn Analysis

* Compare churn vs non-churn customers
* Identify high churn segments

 5. Group-Based Analysis

* Age group vs churn
* Gender vs churn
* Active vs inactive customers
* Product usage vs churn



 7. Visualization

* Bar charts
* Pie charts
* Histograms
* Scatter plots
* Box plots
* Heatmaps

---

 Sample Outputs

* Churn distribution
* Correlation matrix
* Customer segmentation insights



 Conclusion

This project demonstrates how synthetic customer data can be used to analyze churn behavior effectively. The insights derived can help businesses take preventive measures and improve customer retention.

---

 Future Enhancements

* Apply Machine Learning models for churn prediction
* Build interactive dashboards (Power BI / Tableau)
* Integrate real-world datasets
* Develop real-time churn monitoring system

---

How to Run the Project

1. Install required libraries:

```id="k6i0rr"
pip install pandas numpy matplotlib seaborn
```

2. Run the script:

```id="l5m1fs"
python analysis.py
```



