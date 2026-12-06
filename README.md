
# Banking Fraud Detection & Transaction Analysis | Tableau

## Project Overview

This project analyzes a synthetic banking transaction dataset using Tableau to identify fraudulent activities, evaluate fraud detection performance, and explore transaction patterns.

The goal is to transform transaction data into meaningful insights through data quality checks, calculated fields, visualizations, and an interactive dashboard.

## Business Objectives

- Analyze overall transaction volume and value.
- Identify fraudulent and non-fraudulent transactions.
- Evaluate fraud detection coverage.
- Identify fraudulent transactions that were not flagged.
- Analyze transaction volume and amounts by transaction type.
- Perform data quality and balance reconciliation checks.
- Present findings through an interactive Tableau dashboard.

## Dataset

- Dataset: PaySim Synthetic Financial Dataset
- Total records: 6,362,620
- Data fields: 11
- Data includes transaction types, amounts, account balances, and fraud indicators.

## Tools & Technologies

- Tableau Desktop
- Tableau Public
- Calculated Fields
- Data Visualization
- Interactive Dashboards and Filters

## Key Performance Indicators (KPIs)

- Total Transactions: 6,362,620
- Total Transaction Amount: $1.14 Trillion
- Fraud Rate: 0.13%
- Flagged Transactions: 16
- Fraud Detection Coverage: 0.19%

## Key Findings

- 8,213 fraudulent transactions were identified.
- Only 16 fraudulent transactions were flagged.
- 8,197 fraudulent transactions were not flagged.
- Fraud detection coverage was approximately 0.19% in this synthetic dataset.

## Dashboard Features

- Fraud Detection Overview
- Fraud vs. Non-Fraud Transactions
- Fraud Detection Performance
- Transaction Volume by Type
- Total Transaction Amount by Type
- Interactive filters for transaction type and fraud/flag status

## Interactive Tableau Dashboard

![Banking Fraud Detection Dashboard](tableaudashboard.png)

[View the Banking Fraud Detection Dashboard on Tableau Public](https://public.tableau.com/app/profile/sravanthi.kanna/viz/Banking_Fraud_Detection_Dashboard/BankingOperationsPerformanceDashboard)

## Data Quality Analysis

Performed checks for:
- Missing and blank values
- Exact duplicate rows
- Zero and negative transaction amounts
- Origin balance reconciliation
- Destination balance reconciliation

Balance reconciliation differences are treated as preliminary exceptions, not confirmed data errors.

## Conclusion

This project demonstrates how Tableau can be used to analyze large-scale transaction data, identify fraud patterns, evaluate detection performance, and communicate findings through interactive visualizations.

**Note:** This project uses a synthetic PaySim dataset and does not represent actual bank performance.
