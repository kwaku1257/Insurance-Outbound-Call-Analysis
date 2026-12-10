# Insurance Outbound Call Analysis

## Overview

This project analyses the outbound calling process of an insurance company to understand its effectiveness, the challenges encountered during customer interactions and opportunities for improvement.

The idea for this project came from my experience working in insurance sales, where I observed some of the challenges employees faced in meeting their daily sales targets. I wanted to use data to better understand these challenges and identify areas where the existing process could be improved.

## Dashboard Overview

![Overall Performance](dashboards/Overall%20Performance.png)

## Project Objectives

The objectives of this project were to:

- Assess the effectiveness of the outbound calling process.
- Examine the relationship between contact frequency and recorded outcomes.
- Evaluate conversion performance across insurance products.
- Identify recurring challenges from customer feedback.
- Assess the quality of the existing data collection process.
- Provide recommendations based on the findings.

## Dataset

The analysis was conducted using 48,840 cleaned call records representing 29,792 identifiable contacts across six insurance products, with some records having missing product information.

The dataset required extensive cleaning due to inconsistent classifications, duplicate records, missing values and date formatting issues.

## Tools Used

- Python (Pandas and NumPy)
- Jupyter Notebook
- Tableau
- Microsoft Excel

## Analysis

The project involved data cleaning, feature engineering, exploratory data analysis and thematic analysis of customer feedback.

Tableau was used to develop four dashboards covering overall performance, contact and call performance, product performance and customer feedback.

## Key Findings

- Only 37.20% of retained call records indicated that contact was established.
- There were 747 recorded closures, representing an overall closure rate of 1.53%.
- Records where contact was indicated had a closure rate of 4.11%.
- Contacts with multiple records had higher contact rates but lower recorded conversion rates than contacts with a single record.
- Higher tier insurance products recorded higher closure rates.
- Callback requests and customer unavailability were the most frequently identified feedback themes.
- Approximately 59.73% of records had missing or invalid dates, limiting the scope of the analysis.

## Dashboards

### Overall Performance

![Overall Performance](dashboards/Overall%20Performance.png)

### Contact and Call Performance

![Contact and Call Performance](dashboards/Contact%20%26%20Call%20Performance%20Analysis.png)

### Product and Closure Performance

![Product and Closure Performance](dashboards/Product%20%26%20Closure%20Performance.png)

### Customer Feedback and Barriers

![Customer Feedback and Barriers](dashboards/Customer%20Feedback%20And%20Barriers.png)

## Recommendations

Based on the findings, I recommended evaluating automated dialling, introducing a structured callback management system, improving customer communication and standardising data collection.

The detailed recommendations and reasoning behind them are provided in the project reports.

## Project Files

- [Analysis Notebook](notebooks/Insurance_Outbound_Call_Analysis.ipynb)
- [Beyond the Call](reports/Beyond_the_Call.pdf)
- [Detailed Analytical Findings](reports/Insurance_Analytical_Findings.pdf)

## Data Confidentiality

The datasets used for this project contain confidential business and customer information and have therefore been excluded from this repository.

Customer identifiers were replaced with generated identifiers during portfolio preparation. Access to the datasets is required to reproduce the analysis.

## Limitations

The dataset represents outbound calling records and not the company's entire sales activity.

Recorded closures represent completed registration and payment authorisation, rather than confirmed premium payments.

Missing dates, inconsistent classifications and incomplete customer feedback also limited certain aspects of the analysis.