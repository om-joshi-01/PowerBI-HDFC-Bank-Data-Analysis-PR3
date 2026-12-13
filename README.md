<div align="center">

# HDFC Bank - Banking & Portfolio Overview Dashboard

### End-to-End Banking Data Analytics & Business Intelligence Project
</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technologies Used](#2-technologies-used)
3. [Database Structure](#3-database-structure)
4. [Data Model & Relationships](#4-data-model--relationships)
5. [Data Cleaning & Power Query](#5-data-cleaning--power-query)
6. [Dashboard Pages](#6-dashboard-pages)
7. [DAX Measures](#7-dax-measures)
8. [Key Business Questions](#8-key-business-questions)
9. [Project Screenshots](#9-project-screenshots)
10. [Repository Structure](#10-Project-Demosiation)

---

## 1. Project Overview

This project is an interactive Power BI dashboard that analyses the performance of a retail banking business. It brings deposits, loans, EMI collections, branch performance, transactions and geography together in one report.

| Item | Details |
|---|---|
| **Project title** | HDFC Bank - Banking & Portfolio Overview Dashboard |
| **Project type** | End-to-end banking data analytics and business intelligence |
| **Primary tool** | Microsoft Power BI |
| **Data as of** | 30 April 2025 |
| **Dashboard pages** | 3 (Deposits vs Targets, Loan Portfolio, Branch Performance) |
| **Data model** | Star schema: 2 fact tables, 4 dimension tables, 1 target table |

### Objectives

- Track deposit performance against targets.
- Understand the composition and exposure of the loan portfolio.
- Monitor EMI collection over time.
- Compare branches, zones, cities and regions on transactions and revenue.
- Give users slicers and drill-down options for self-service analysis.

> **Note:** This is an academic project. The data is a project dataset and does not represent actual figures of HDFC Bank.

---

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) | Data modelling, visuals, interactive dashboards |
| ![Power Query](https://img.shields.io/badge/Power_Query-117865?style=flat-square&logo=powerbi&logoColor=white) | Data loading and preparation |
| ![DAX](https://img.shields.io/badge/DAX-0B3D91?style=flat-square) | Measures and calculations |
| ![Excel / CSV](https://img.shields.io/badge/Excel_%2F_CSV-217346?style=flat-square&logo=microsoftexcel&logoColor=white) | Source data files |
| ![Star Schema](https://img.shields.io/badge/Data_Modelling-Star_Schema-6C3483?style=flat-square) | Dimensional model design |
| ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) | Version control and portfolio hosting |


---

## 3. Database Structure

The project contains **7 tables**: 2 fact tables, 4 dimension tables and 1 targets table.

| # | Table | Type | Purpose |
|---|---|---|---|
| 1 | `BranchDepositTargets` | Target | Monthly deposit target set for each branch |
| 2 | `DimAccount` | Dimension | Customer accounts and their branch and product |
| 3 | `DimBranch` | Dimension | Branch details and geographic hierarchy |
| 4 | `DimDate` | Dimension | Calendar table for time analysis |
| 5 | `DimProduct` | Dimension | Banking product catalogue |
| 6 | `FactLoanRepayments` | Fact | Loan EMI and outstanding balance records |
| 7 | `FactTransactions` | Fact | Individual banking transactions |

<details>
<summary><b>Column details for each table</b></summary>

### BranchDepositTargets
| Column | Description |
|---|---|
| `BranchID` | Branch the target belongs to |
| `Year` | Target year |
| `Month` | Target month |
| `DepositTarget` | Deposit target amount |

### DimAccount
| Column | Description |
|---|---|
| `AccountID` | Unique account identifier (primary key) |
| `BranchID` | Branch holding the account |
| `ProductCode` | Product linked to the account |
| `CustomerName` | Name of the account holder |

### DimBranch
| Column | Description |
|---|---|
| `BranchID` | Unique branch identifier (primary key) |
| `BranchName` | Branch name |
| `City` | City of the branch |
| `Zone` | Zone the branch belongs to |
| `Region` | Region the branch belongs to |

### DimDate
| Column | Description |
|---|---|
| `DateKey` | Unique date key (primary key) |
| `Date` | Calendar date |
| `Year` | Calendar year |
| `Quarter` | Calendar quarter |
| `Month` | Month number |
| `MonthName` | Month name |

### DimProduct
| Column | Description |
|---|---|
| `ProductCode` | Unique product code (primary key) |
| `ProductName` | Product name |

### FactLoanRepayments
| Column | Description |
|---|---|
| `RepaymentID` | Unique repayment record (primary key) |
| `DateKey` | Foreign key to `DimDate` |
| `AccountID` | Foreign key to `DimAccount` |
| `BranchID` | Foreign key to `DimBranch` |
| `ProductCode` | Foreign key to `DimProduct` |
| `EMIAmount` | EMI amount |
| `OutstandingBalance` | Loan balance still outstanding |
| `DaysPastDue` | Days the payment is overdue |

### FactTransactions
| Column | Description |
|---|---|
| `TransactionID` | Unique transaction identifier (primary key) |
| `DateKey` | Foreign key to `DimDate` |
| `AccountID` | Foreign key to `DimAccount` |
| `BranchID` | Foreign key to `DimBranch` |
| `ProductCode` | Foreign key to `DimProduct` |
| `TransactionType` | Type of transaction |
| `Amount` | Transaction amount |

</details>

---

## 4. Data Model & Relationships

The model follows a **star schema**. Fact tables hold measurable events (transactions, repayments). Dimension tables hold descriptive attributes used to slice and filter them. Fact tables are never linked directly to each other; they are compared through shared dimensions.


### Relationship summary
| From (One) | To (Many) | Key |
|---|---|---|
| `DimDate` | `FactTransactions` | `DateKey` |
| `DimDate` | `FactLoanRepayments` | `DateKey` |
| `DimAccount` | `FactTransactions` | `AccountID` |
| `DimAccount` | `FactLoanRepayments` | `AccountID` |
| `DimBranch` | `FactTransactions` | `BranchID` |
| `DimBranch` | `FactLoanRepayments` | `BranchID` |
| `DimBranch` | `BranchDepositTargets` | `BranchID` |
| `DimProduct` | `FactTransactions` | `ProductCode` |
| `DimProduct` | `FactLoanRepayments` | `ProductCode` |

### Modelling concepts used

- **Primary keys** uniquely identify rows in dimension tables (`AccountID`, `BranchID`, `DateKey`, `ProductCode`).
- **Foreign keys** in fact tables point to those dimensions.
- **One-to-many relationships** let one dimension row filter many fact rows.
- **Filter direction** is single, flowing from dimension to fact, which keeps results predictable.
- **Date table** (`DimDate`) supports year, quarter and month analysis and time-intelligence calculations.
- **Benefits:** faster queries, simpler DAX, consistent slicers across pages, and easy extension with new dimensions.

---

## 5. Data Cleaning & Power Query

Clean data is essential in banking analytics: duplicate transactions inflate totals, wrong data types break time analysis, and null keys silently drop rows from reports.

The checklist below covers the preparation steps relevant to this model.

| Area | What to check | Why it matters |
|---|---|---|
| Duplicates | Unique `TransactionID`, `RepaymentID`, `AccountID`, `BranchID` | Prevents double counting |
| Null values | Keys such as `DateKey`, `AccountID`, `BranchID`, `ProductCode` | Avoids orphan rows in relationships |
| Data types | Dates as Date, amounts as Decimal, keys consistent across tables | Enables correct sums and joins |
| Date formatting | `DimDate[Date]` and `DateKey` match fact tables | Needed for time analysis |
| Validation | `DaysPastDue` and balances are non-negative | Keeps overdue analysis reliable |

> **Note:** Edit this section to list the exact Applied Steps shown in your Power Query Editor, so it reflects only what you actually performed.

---

## 6. Dashboard Pages

### Page 1: Deposits vs Targets

**HDFC Bank - Deposits vs Targets Dashboard**

| KPI Card | Description |
|---|---|
| Total Deposits | Total deposits for the selected filters |
| Total Deposit Target | Total target for the selected filters |
| Deposit Achievement % | Deposits as a percentage of target |
| Deposit Growth % | Growth in deposits versus a prior period |

| Visual | Type |
|---|---|
| Actual Deposit vs Target (Monthly) | Clustered column chart |
| Deposit Trend | Line chart |
| Total Deposits by ProductName | Donut chart |
| Deposit Distribution by Geography | Map |
| Branch-wise Deposit Performance | Detailed table |

**Slicers:** Year, Quarter, MonthName, Region, Zone, BranchName, ProductName

**What users can learn:** whether deposits meet targets, how deposits change over time, which products contribute to deposits, and how branches and geographies compare.

---

### Page 2: Loan Portfolio

**HDFC Bank - Loan Portfolio Breakdown**

| KPI Card | Description |
|---|---|
| Total Loan Book | Size of the loan portfolio |
| Active Loans | Number of active loans |
| EMI Collection | Total EMI amount collected |

| Visual | Type |
|---|---|
| Loan Portfolio by Product | Treemap |
| Outstanding Loan Amount by ProductName | Horizontal bar chart |
| EMI Collection Trend | Line chart |
| Loan Exposure by Geography | Map |
| Loan Status Distribution | Donut chart |
| Branch-wise Loan Details | Table |

**Slicers:** Year, Quarter, Region, Zone, BranchName, ProductName

#### DaysPastDue and overdue analysis

`DaysPastDue` records how many days a repayment is overdue. It is used to:

- identify overdue loans,
- group loans into overdue buckets (for example 1-30, 31-60, 61-90, 90+ days),
- flag potential Non-Performing Asset (NPA) indicators.

Under common Indian banking norms, a loan overdue by more than 90 days is classified as an NPA. Any NPA figure in this project should follow the business rule defined in your project brief.

---

### Page 3: Branch Performance

**HDFC Bank - Branch Performance Dashboard**

| KPI Card | Description |
|---|---|
| Total Branches | Number of branches in the selection |
| Total Transactions | Number of transactions |
| Average Transaction Value | Average amount per transaction |

| Visual | Type |
|---|---|
| Branch Network Performance | Map |
| Total Revenue by Region, Zone, City and BranchName | Hierarchical analysis |
| EMI Collection Trend | Line chart |
| Total Revenue by Region | Clustered column chart |
| Transaction / Status Distribution | Donut chart |
| Branch Performance Details | Table |

**Slicers:** Year, Quarter, Region, Zone, City, TransactionType

**Regional and branch comparison:** management can start at region level, drill down through zone and city to individual branches, and compare revenue, transaction counts and average transaction value at each level.

---

## 7. DAX Measures

> **Important:** The formulas below are **illustrative examples** based on the table schema. They are not copied from the `.pbix` file. Replace each formula with the exact DAX from your model (Power BI Desktop > Model view > select measure) before publishing.

| Measure | Example DAX | Plain-English meaning | Business purpose | Used in |
|---|---|---|---|---|
| Total Deposits | `CALCULATE(SUM(FactTransactions[Amount]), FactTransactions[TransactionType] = "Deposit")` | Sums transaction amounts of the deposit type | Measures money brought into the bank | Page 1 KPI, charts, table |
| Total Deposit Target | `SUM(BranchDepositTargets[DepositTarget])` | Adds up all targets in the current filter | Sets the benchmark for performance | Page 1 KPI, column chart |
| Deposit Achievement % | `DIVIDE([Total Deposits], [Total Deposit Target])` | Deposits divided by target | Shows how much of the target is met | Page 1 KPI, table |
| Deposit Growth % | `DIVIDE([Total Deposits] - CALCULATE([Total Deposits], SAMEPERIODLASTYEAR(DimDate[Date])), CALCULATE([Total Deposits], SAMEPERIODLASTYEAR(DimDate[Date])))` | Change versus the same period last year | Shows deposit momentum | Page 1 KPI |
| Total Loan Book | `SUM(FactLoanRepayments[OutstandingBalance])` | Sum of outstanding balances | Sizes the lending portfolio | Page 2 KPI, treemap |
| Active Loans | `CALCULATE(DISTINCTCOUNT(FactLoanRepayments[AccountID]), FactLoanRepayments[OutstandingBalance] > 0)` | Counts accounts with a balance still due | Shows number of live loans | Page 2 KPI |
| EMI Collection | `SUM(FactLoanRepayments[EMIAmount])` | Adds up EMI amounts | Tracks repayment inflow | Page 2 KPI, trend lines |
| Outstanding Loan Amount | `SUM(FactLoanRepayments[OutstandingBalance])` | Balance yet to be repaid | Shows exposure by product | Page 2 bar chart |
| Total Branches | `DISTINCTCOUNT(DimBranch[BranchID])` | Counts unique branches | Shows network size | Page 3 KPI |
| Total Transactions | `COUNTROWS(FactTransactions)` | Counts transaction rows | Shows activity volume | Page 3 KPI |
| Average Transaction Value | `DIVIDE(SUM(FactTransactions[Amount]), COUNTROWS(FactTransactions))` | Total amount per transaction | Shows typical transaction size | Page 3 KPI |
| Total Revenue | _Add the exact definition from your model_ | Depends on your revenue rule | Compares regions and branches | Page 3 charts |
| Overdue / NPA indicator | `CALCULATE(DISTINCTCOUNT(FactLoanRepayments[AccountID]), FactLoanRepayments[DaysPastDue] > 90)` | Counts accounts more than 90 days overdue | Flags potential NPA exposure | Page 2 (if used) |

---

## 8. Key Business Questions

The dashboard is designed to answer:

| Question | Where to look |
|---|---|
| Are deposits meeting their targets? | Page 1: KPI cards, monthly column chart |
| Which products contribute most to deposits? | Page 1: donut chart |
| How is the loan portfolio distributed? | Page 2: treemap, geography map |
| Which products carry higher outstanding loan amounts? | Page 2: horizontal bar chart |
| How does EMI collection change over time? | Page 2 and Page 3: line charts |
| How does overdue loan exposure vary? | Page 2: loan status donut, branch table |
| Which regions and zones perform better? | Page 3: revenue by region, hierarchy |
| How do branches compare on transactions and revenue? | Page 3: map and details table |

> Findings depend on the slicer selection. Add your own verified observations here after reviewing the final dashboard.

---

## 9. Project Screenshots

### Home Page / Project Overview
<img src="assets/dashboard-home.png" alt="Dashboard home page" width="100%">

### Deposits vs Targets Dashboard
<img src="assets/deposits-dashboard.png" alt="Deposits vs Targets dashboard" width="100%">

### Loan Portfolio Dashboard
<img src="assets/loan-portfolio.png" alt="Loan Portfolio dashboard" width="100%">

### Branch Performance Dashboard
<img src="assets/branch-performance.png" alt="Branch Performance dashboard" width="100%">

---

## 10. Project Demotiation




