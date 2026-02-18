# 👥 IBM HR Analytics Dashboard — Power BI Project

## Overview
Interactive dashboard analyzing employee attrition patterns using IBM HR Analytics data.
The goal was to identify key factors contributing to employee turnover and provide
actionable insights for HR retention strategies.

## Dataset
- Source: Kaggle — IBM HR Analytics Employee Attrition & Performance
- Records: 1,470 employees
- Fields: 35 variables including demographics, job details, satisfaction, performance

## Tools Used
- Power BI Desktop
- Power Query (ETL)
- DAX (Data Analysis Expressions)

## Data Cleaning
- Removed unnecessary columns in Power Query
- Created calculated columns for Age Groups
- Verified data quality (no null values or errors)
- Standardized column names

## DAX Measures Created
```dax
Total Employees = COUNTROWS(HR_Attrition)
Attrition Count = CALCULATE(COUNT(HR_Attrition[Attrition]), HR_Attrition[Attrition] = "Yes")
Attrition Rate = DIVIDE([Attrition Count], [Total Employees], 0)
```

## Dashboard Structure

### Page 1: General Overview
- Total employees, attrition count, and attrition rate KPIs
- Attrition breakdown by department
- Attrition distribution by age group

### Page 2: Attrition Analysis
- Attrition rate by job role
- Impact of business travel on turnover
- Gender and marital status attrition patterns

### Page 3: Satisfaction & Performance
- Job satisfaction vs attrition
- Environment satisfaction impact
- Work-life balance correlation
- Overtime effect on attrition

## Key Findings

| Factor | Insight |
|--------|---------|
| **Overtime** | Employees working overtime have ~30% attrition rate vs 10% for non-overtime |
| **Job Role** | Sales Representatives show highest attrition at ~40% |
| **Marital Status** | Single employees have nearly 2x the attrition rate of married employees |
| **Business Travel** | Frequent travelers show 25% attrition vs 8% for non-travelers |
| **Job Satisfaction** | Employees with satisfaction level 1 have 23% attrition |
| **Age Group** | 25-34 age group shows highest absolute attrition count |

## Business Recommendations
1. **Reduce mandatory overtime** or provide compensation/time-off for overtime work
2. **Focus retention efforts on Sales roles** through career development and support
3. **Implement work-life balance programs** especially for single employees
4. **Review travel requirements** and provide better support for frequent travelers
5. **Address job satisfaction** proactively through regular check-ins and improvements

## Screenshots

### General Overview
![General Overview](General Overview.png)

### Attrition Analysis
![Attrition Analysis](Attrition Analysis.png)

### Satisfaction & Performance
![Satisfaction Performance](Satisfaction & Performance.png)
