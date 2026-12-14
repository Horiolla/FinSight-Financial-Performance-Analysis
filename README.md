# FinSight | Financial Performance Analysis

**A Business Intelligence Case Study Using Microsoft Excel and Power BI**

## 1. Project Overview

FinSight is a financial performance analysis project developed to demonstrate how business financial data can be transformed into meaningful insights using Microsoft Excel and Power BI.

The project is based on a fictional FMCG distribution business. It explores financial performance across reporting periods, with particular attention to revenue, profitability, operating expenses, and departmental cost efficiency.

The objective was to develop an analytical solution that enables management to monitor financial performance, understand cost behaviour, and make more informed business decisions.

## 2. Business Problem

The business required a clearer understanding of its financial performance and the factors influencing its profitability.

Management needed answers to questions such as:

- How is revenue performing across reporting periods?
- How profitable is the business?
- What are the major contributors to operating expenses?
- How do costs vary across departments and branches?
- How has monthly financial performance changed?
- Which areas require management attention to improve cost efficiency?

The project addresses these questions through structured financial analysis and an interactive Power BI dashboard.

## 3. Project Objectives

The main objectives were to:

- Evaluate revenue and profitability performance.
- Analyse cost of sales and operating expenses.
- Examine monthly profit and loss performance.
- Identify major departmental expense contributors.
- Compare financial performance across reporting periods.
- Develop an interactive dashboard for management reporting.

## 4. Data Source and Excel Workbook Structure

The project began with an Excel workbook containing approximately 4,500 financial transaction records and supporting reference tables.

The workbook contained eight worksheets, each serving a specific purpose in organising and understanding the financial data.

| Worksheet | Purpose |
|---|---|
| `FactFinancialTransactions` | Contains the financial transaction records used for the analysis. |
| `ChartOfAccounts_PL` | Provides the profit and loss account structure and account classifications. |
| `DimAccount` | Contains account-level information used to classify financial transactions. |
| `DimDepartment` | Contains department information for departmental expense analysis. |
| `DimBranch` | Provides branch-related information for branch-level analysis. |
| `DimCostCentre` | Contains cost centre reference information. |
| `DataDictionary` | Provides descriptions and explanations of the dataset fields. |
| `CaseStudy` | Provides the business scenario and project requirements. |

The workbook served as the primary source for the financial analysis. Its structure provided the transaction data and supporting reference information required for data preparation, modelling, and reporting.

## 5. Tools and Technologies

The following tools were used throughout the project:

- **Microsoft Excel:** Initial data inspection and understanding of the source workbook.
- **Microsoft Power BI:** Financial analysis, data modelling, and interactive dashboard development.
- **Power Query:** Data cleaning, transformation, and preparation.
- **DAX:** Creation of calculated columns, financial measures, and performance indicators.

## 6. Data Preparation and Transformation

The data preparation stage focused on ensuring that the financial information was properly structured for analysis.

Key activities included:

- Inspecting the source tables and understanding their relationships.
- Reviewing data types and identifying inconsistencies.
- Cleaning and transforming the data using Power Query.
- Preparing the financial transaction data for reporting.
- Ensuring that the relevant account and departmental information could be used in the analysis.

## 7. Data Modelling

A structured data model was developed in Power BI using fact and dimension tables.

The `FactFinancialTransactions` table served as the central transaction table, while supporting dimension tables provided additional context for financial analysis.

The model incorporated account, department, branch, cost centre, and date information.

A date dimension was also used to support time-based analysis, including monthly and yearly comparisons.

This structure enabled financial transactions to be analysed across different business dimensions.

## 8. DAX Measures and Financial Calculations

DAX was used to develop the calculations required for the financial performance analysis.

Key financial measures included:

- Revenue
- Cost of Sales
- Gross Profit
- Operating Expenses
- Operating Profit
- Other Income
- Other Expenses
- Profit Before Tax
- Gross Profit Margin
- Revenue Year-over-Year Change
- Revenue Year-over-Year Growth

These calculations provided the foundation for the dashboard's key performance indicators, financial statements, and comparative analysis.

## 9. Power BI Dashboard Development

The final Power BI report was organised into three analytical pages.

### Page 1: Executive Business Dashboard

This page provides management with a high-level overview of the business's financial performance.

Key elements include:

- Revenue
- Cost of Sales
- Gross Profit
- Profit Margin
- Operating Profit
- Profit Before Tax
- Revenue performance by branch
- Profitability trends
- Revenue and cost comparisons across reporting periods
- Major operating expense contributors

The page was designed to help management quickly assess the organisation's financial position and identify areas requiring further investigation.
![Executive Business Dashboard](images/01-executive-dashboard.png)
### Page 2: Monthly Profit and Loss Analysis

This page presents the business's financial performance through a monthly profit and loss analysis.

The report covers:

- Revenue
- Cost of Sales
- Gross Profit
- Operating Expenses
- Operating Profit
- Other Income
- Other Expenses
- Profit Before Tax

A monthly revenue trend is also included to support the assessment of revenue performance over time.
![Monthly Profit and Loss Analysis](images/02-monthly-profit-and-loss.png)
### Page 3: Departmental Expense Analysis

This page focuses on expenditure patterns across departments and branches.

Key analytical components include:

- Departmental expense comparisons
- Departmental expense growth
- Cost of Sales by department
- Top departments by operating expenses
- Branch operating expense ratios

The analysis helps highlight how expenditure is distributed across different areas of the business.
![Departmental Expense Analysis](images/03-departmental-expense-analysis.png)
## 10. Key Financial Observation

One important result from the analysis was the reported FY2024 Profit Before Tax of approximately **-₦691.10 million**.

This highlights the importance of examining profitability alongside revenue performance and understanding how the business's costs and other financial items affect its overall results.

The dashboard provides a structured way to investigate these financial relationships.

## 11. Skills Demonstrated

This project provided practical experience in:

- Financial Data Analysis
- Microsoft Excel
- Power Query
- Data Cleaning and Transformation
- Data Modelling
- DAX Calculations
- Microsoft Power BI
- Financial Reporting
- Business Intelligence
- Data Visualisation
- Analytical Problem-Solving

## 12. Project Outcome

FinSight demonstrates an end-to-end Business Intelligence workflow, beginning with the inspection and preparation of financial data and progressing through data modelling, DAX development, financial analysis, and dashboard presentation.

The completed report provides management with a consolidated view of revenue, profitability, operating expenses, and departmental efficiency.

It also demonstrates how data analysis and visualisation can support business performance monitoring and decision-making.

## 13. Project Files and Visuals

The original Excel workbook and Power BI report are not included in this repository. Instead, the project documentation explains the source workbook, analytical process, data model, and dashboard development.

Screenshots of the completed dashboard will be presented in this section to demonstrate the final analytical output.

---

**Project:** FinSight – Financial Performance Analysis  
**Category:** Business Intelligence | Financial Analytics  
**Tools:** Microsoft Excel | Power BI | Power Query | DAX
