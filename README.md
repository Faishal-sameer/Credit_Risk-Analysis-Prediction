# Credit_Risk-Analysis-Prediction
Credit risk analysis for Nova Bank using Python &amp; SQL — identifying default patterns across 32.5K borrowers in USA, UK &amp; Canada.

Credit Risk Analysis — Nova Bank

📌 Project Overview
This project presents an end-to-end credit risk analysis for Nova Bank, a financial institution offering personal, medical, education, and business loans across the USA, UK, and Canada. The goal was to identify borrower segments most likely to default, uncover the key factors driving loan non-repayment, and provide actionable recommendations to help the bank balance risk with accessibility.

🎯 Objective

Identify which groups of borrowers are more or less likely to default
Determine the factors that matter most in predicting loan outcomes
Explore how loan size, income, interest rates, and repayment terms affect risk
Spot early warning signs of financial trouble
Suggest policy adjustments to make lending safer and fairer


🗂️ Dataset Summary
MetricValueTotal Loan Borrowers32,500Loan Paid Borrowers25,400Loan Not Paid Borrowers7,000Repayment Ratio78.1%Low Income Customers (<66K/yr)5,744Countries CoveredUSA, UK, Canada

🛠️ Tools & Technologies
ToolPurposePython (Pandas, NumPy)Data cleaning, transformation, handling missing values and outliersJupyter NotebookInitial data exploration and preprocessing environmentMS SQL ServerData migration, centralized storage, and EDA using advanced SQLSQL (Window Functions, Subqueries, CTEs)Isolating high-risk borrower segments and extracting business insights

🔄 Project Workflow
1. Data Collection & Migration
Migrated raw credit risk datasets from a Jupyter Notebook environment into MS SQL Server for centralized, scalable data management.
2. Data Cleaning & Preparation
Removed outliers and duplicate records, imputed null values, and transformed raw data into a structured format ready for analysis.
3. Exploratory Data Analysis (EDA)
Conducted in-depth EDA using advanced SQL — conditional aggregation, subqueries, and window functions — to surface high-risk borrower patterns.

📊 Key Findings
1. Housing Status & Default Risk
Renters have the highest non-repayment rate at 31.57%, compared to homeowners at 7.47% and mortgage holders at 12.57%. Home ownership is a strong predictor of repayment reliability.
2. Education Level
Borrowers with only a Bachelor's degree or High School diploma show a higher tendency to default, likely reflecting income instability at these qualification levels.
3. Loan Purpose
Medical and debt consolidation loans have the highest number of unique defaulting customers, suggesting these borrowers are already under financial stress at the time of borrowing.
4. Debt-to-Income (DTI) Ratio
DTI BandTotal LoansRepaidRepayment RateBelow 20%4,1093,65488.93%20%–40%18,48715,71585.00%40%–60%8,6755,73766.13%60%+1,31036728.00%
Borrowers with DTI above 60% repay at just 28% — a critical red flag.
5. Loan-to-Income (LTI) Ratio
LTI BandTotal LoansRepaidRepayment RateBelow 20%21,6962,87413.2%20%–40%9,5803,26134.0%40%–60%1,25092974.3%60%+554480.0%
Interestingly, borrowers with higher LTI ratios show better repayment — suggesting they may be more financially committed or screened more strictly.
6. Employment Type
EmploymentTotal BorrowersNot Repaid %Full-time19,47321.57%Self-employed4,92622.49%Part-time6,51021.83%Unemployed1,67222.67%
Default rates are relatively consistent across employment types, suggesting employment alone is not a strong standalone predictor.
7. Geographic Distribution
CountryTotal BorrowersRepaidDefaultedUSA10,8528,4802,372UK10,9448,5662,378Canada10,7858,4272,358
Default rates are nearly identical across all three countries, indicating that risk is driven by borrower characteristics — not geography.

✅ Recommendations

Flag renters as higher risk during loan appraisal and apply stricter income verification
Use DTI as a primary filter — borrowers above 60% DTI should require additional collateral or co-signers
Scrutinize medical and debt consolidation loans more carefully, as these often signal pre-existing financial stress
Develop early-intervention programs for low-income borrowers (under 66K annually) before they reach default
Maintain consistent policies across countries since risk patterns are uniform across USA, UK, and Canada
