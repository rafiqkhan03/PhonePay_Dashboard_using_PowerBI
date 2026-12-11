# Phonepay Dashboard using PowerBI

# Digital Payments Transaction Analysis Dashboard

## 📌 Project Overview

This project focuses on analyzing digital payment transactions and user activity using **Microsoft Power BI**. The dashboard provides insights into transaction performance, payment success rates, service-wise trends, failed transactions, and user behavior.

The goal is to transform raw transaction data into meaningful insights that can help identify performance trends, understand transaction failures, and support data-driven decision-making.

## 🎯 Objectives

- Analyze overall transaction volume and transaction value.
- Monitor successful and failed transactions.
- Evaluate transaction performance across different services.
- Identify common reasons for failed transactions.
- Analyze monthly transaction trends.
- Understand user activity and transaction patterns.
- Build an interactive dashboard for exploring key business metrics.

## 📂 Dataset Description

The project uses an Excel workbook containing two sheets:

### 1. All_Users

Contains user-related information.

| Column | Description |
|---|---|
| User_ID | Unique identifier for each user |
| Name | User's name |
| Age | User's age |
| Join_Date | Date the user joined |

### 2. All_Transactions

Contains transaction-level information.

| Column | Description |
|---|---|
| Transaction_ID | Unique transaction identifier |
| Amount | Transaction amount |
| User_ID | Identifier linking a transaction to a user |
| Service | Main service category |
| Service Type | Specific type of service |
| Payment_Status | Status of the transaction |
| Reason | Reason or outcome associated with the transaction |
| Date | Transaction date |

**Dataset size:** Approximately 107,658 user records and 300,000 transaction records.

## 🛠️ Tools and Technologies

- **Microsoft Power BI** — Dashboard development and interactive reporting
- **Microsoft Excel** — Source data
- **Power Query** — Data preparation and transformation
- **DAX** — Calculated measures and business metrics
- **Data Visualization** — KPI cards, charts, slicers, and trend analysis

## 📊 Dashboard Features

The report includes visualizations and metrics covering:

- **Key Performance Indicators:** Total transactions, transaction value, successful transactions, success rate, and total users.
- **Transaction Performance:** Analysis of transaction volume and value across service categories.
- **Payment Status Analysis:** Comparison of successful and failed transactions.
- **Failure Analysis:** Identification of common reasons behind failed transactions.
- **Monthly Trends:** Analysis of transaction activity across different months.
- **User Analysis:** Exploration of user activity and transaction patterns.
- **Interactive Filtering:** Slicers to explore the report by relevant transaction attributes.

## 🔍 Key Insights

The dashboard highlights several business observations:

- Loans contribute significantly to overall transaction value.
- Money Transfer records the highest number of transactions among the analyzed services.
- Server Error is identified as a leading reason for failed transactions.
- May records the highest transaction count, while February is identified as a weaker month in the report.
- The analysis helps identify transaction failure patterns and areas where payment reliability could be improved.

*These observations reflect the findings displayed in the current Power BI report.*

## 📈 Business Value

This dashboard can help stakeholders:

- Monitor transaction performance through key metrics.
- Identify services generating higher transaction activity and value.
- Investigate recurring transaction failures.
- Understand monthly variations in transaction volume.
- Make informed decisions to improve payment reliability and user experience.

## 🚀 How to Use the Project

1. Download or clone this repository.
2. Open `Datasets.xlsx` to review the source data.
3. Open `Analyzed.pbix` using Microsoft Power BI Desktop.
4. Explore the dashboard pages and visualizations.
5. Use the available slicers to filter the data and investigate specific transaction patterns.

## 📁 Project Structure

```text
Digital-Payments-Transaction-Analysis/
│
├── Datasets.xlsx
├── Analyzed.pbix
└── README.md
```

## 💡 Conclusion

This project demonstrates the use of Power BI for analyzing large-scale transaction data and presenting business insights through interactive visualizations. It showcases practical skills in data analysis, DAX measures, dashboard design, KPI tracking, and business-oriented reporting.

---

**Project Type:** Data Analytics & Business Intelligence  
**Primary Tool:** Microsoft Power BI  
**Dataset Format:** Excel (.xlsx)  
**Report Format:** Power BI (.pbix)
