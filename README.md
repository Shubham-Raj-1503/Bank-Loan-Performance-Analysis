<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Excel"/>
  <img src="https://img.shields.io/badge/Data%20Analysis-FF6F61?style=for-the-badge&logo=databricks&logoColor=white" alt="Data Analysis"/>
</p>

<h1 align="center">🏦 Bank Loan Performance Analysis</h1>

<p align="center">
  <b>A comprehensive data analytics project analyzing loan performance metrics, borrower profiles, and risk assessment using Power BI</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Records-38K+-blue?style=flat-square" alt="Records"/>
  <img src="https://img.shields.io/badge/Features-24-green?style=flat-square" alt="Features"/>
  <img src="https://img.shields.io/badge/Status-Complete-success?style=flat-square" alt="Status"/>
</p>

---

## 📊 Project Overview

This project provides an in-depth analysis of bank loan data to understand lending patterns, assess loan performance, and identify key factors influencing loan outcomes. The analysis helps financial institutions make data-driven decisions for risk management and portfolio optimization.

### 🎯 Key Objectives

| Objective | Description |
|-----------|-------------|
| 📈 **Performance Tracking** | Monitor loan portfolio health through KPIs |
| 🔍 **Risk Assessment** | Identify factors contributing to loan defaults |
| 👥 **Borrower Analysis** | Understand customer demographics and behavior |
| 📉 **Trend Analysis** | Track lending patterns over time |

---

## 📁 Dataset Description

The dataset contains **38,577 loan records** with **24 features** covering various aspects of loan applications and performance.

### 📋 Data Dictionary

| Column | Description | Type |
|--------|-------------|------|
| `id` | Unique loan identifier | Numeric |
| `address_state` | Borrower's state location | Categorical |
| `application_type` | Individual or Joint application | Categorical |
| `emp_length` | Employment length (years) | Categorical |
| `emp_title` | Job title of borrower | Text |
| `grade` | Loan grade (A-G) | Categorical |
| `sub_grade` | Loan sub-grade (A1-G5) | Categorical |
| `home_ownership` | Housing status (RENT/OWN/MORTGAGE) | Categorical |
| `issue_date` | Loan issue date | Date |
| `loan_status` | Current status (Fully Paid/Charged Off/Current) | Categorical |
| `purpose` | Loan purpose | Categorical |
| `term` | Loan term (36/60 months) | Categorical |
| `verification_status` | Income verification status | Categorical |
| `annual_income` | Borrower's annual income | Numeric |
| `dti` | Debt-to-Income ratio | Numeric |
| `installment` | Monthly payment amount | Numeric |
| `int_rate` | Interest rate | Numeric |
| `loan_amount` | Total loan amount | Numeric |
| `total_acc` | Total credit accounts | Numeric |
| `total_payment` | Total amount paid | Numeric |

---

## 📈 Key Performance Indicators (KPIs)

<table>
<tr>
<td align="center" width="25%">

### 💰
**Total Loan Applications**
<br>Track monthly and MTD applications

</td>
<td align="center" width="25%">

### 💵
**Total Funded Amount**
<br>Monitor disbursement trends

</td>
<td align="center" width="25%">

### 📥
**Total Amount Received**
<br>Analyze repayment patterns

</td>
<td align="center" width="25%">

### 📊
**Average Interest Rate**
<br>Assess lending cost metrics

</td>
</tr>
</table>

---

## 🏷️ Loan Classification

### ✅ Good Loans
Loans with status: **Fully Paid** or **Current**
- Indicates healthy portfolio performance
- Lower risk indicators

### ❌ Bad Loans
Loans with status: **Charged Off**
- Represents defaulted loans
- Higher risk category
- Requires deeper analysis for prevention

---

## 📊 Dashboard Views

### 1️⃣ Summary Dashboard
- Overall loan statistics
- Good vs Bad loan comparison
- Key performance metrics

### 2️⃣ Overview Dashboard
- **Monthly Trends**: Line chart showing loan applications over time
- **Regional Analysis**: Map visualization by state
- **Loan Term Distribution**: Donut chart for 36 vs 60 month terms
- **Employee Length Analysis**: Bar chart showing loan distribution
- **Loan Purpose Breakdown**: Bar chart by purpose category
- **Home Ownership Analysis**: Tree map visualization

### 3️⃣ Details Dashboard
- Comprehensive grid view of all loan metrics
- Detailed borrower information
- Drill-down capabilities

---

## 🛠️ Tools & Technologies

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-FF6F00?style=for-the-badge&logo=microsoft&logoColor=white" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power_Query-5E5E5E?style=for-the-badge&logo=microsoft&logoColor=white" alt="Power Query"/>
</p>

---

## 🚀 Getting Started

### Prerequisites
- Microsoft Power BI Desktop
- Access to the dataset (`financial_loan.csv`)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Shubham-Raj-1503/Bank-Loan-Performance-Analysis.git
   ```

2. **Open Power BI Dashboard**
   - Launch Power BI Desktop
   - Open `loan analysis.pbix`

3. **Refresh Data Connection**
   - Update the data source path if needed
   - Click "Refresh" to load the latest data

---

## 📂 Project Structure

```
Bank-Loan-Performance-Analysis/
│
├── 📊 loan analysis.pbix      # Power BI Dashboard
├── 📄 financial_loan.csv      # Raw loan data (38K+ records)
├── 📑 problem statement.pptx  # Project requirements
└── 📖 README.md               # Project documentation
```

---

## 💡 Key Insights

> 🔹 **Loan Grade Distribution**: Higher grades (A, B) show lower default rates
> 
> 🔹 **Employment Impact**: Longer employment tenure correlates with better repayment
> 
> 🔹 **Purpose Analysis**: Debt consolidation is the most common loan purpose
> 
> 🔹 **Regional Trends**: Certain states show higher loan application volumes

---

## 📧 Contact

<p align="center">
  <a href="https://github.com/Shubham-Raj-1503">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://linkedin.com/in/shubham-raj-6a32b3257/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>

---

<p align="center">
  <b>⭐ If you found this project helpful, please give it a star! ⭐</b>
</p>

<p align="center">
  Made with ❤️ for Data Analytics
</p>
