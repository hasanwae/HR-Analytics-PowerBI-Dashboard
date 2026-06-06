# HR Analytics - Employee Retention Dashboard 📊

An interactive, end-to-end Power BI dashboard designed to analyze workforce performance and tracking corporate attrition trends. This project simulates how HR leaders and executive stakeholders monitor employee turnover, examine salary distributions, and isolate key operational metrics to optimize workplace culture and talent acquisition strategies.

---

## 🚀 Key Features & Insights

* **Centralized KPI Tracking:** Instant visibility into total headcount, exit volumes, retention health, and financial allocation.
* **Attrition by Department:** Deep-dive column analysis highlighting high-risk departments (e.g., Sales leading turnover rates).
* **Demographic Breakdown:** Interactive Donut chart displaying gender distribution among resigned personnel to identify structural patterns.
* **Granular Performance Slicing:** On-the-fly cross-filtering enabling stakeholders to slice the entire ecosystem by talent evaluation segments (*High, Low, Medium, Outstanding*).

---

## 📊 Dashboard Architecture & Metrics

The project utilizes advanced Data Analysis Expressions (**DAX**) to establish a dedicated measures schema:

| Metric | DAX Formula Implementation | Purpose / Business Value |
| :--- | :--- | :--- |
| **Total Employees** | `Total Employees = COUNT(HR_Raw_Data[Employee_ID])` | Tracks active and historical organizational headcount. |
| **Attrition Count** | `Attrition Count = CALCULATE(COUNT(HR_Raw_Data[Employee_ID]), HR_Raw_Data[Attrition] = "Yes")` | Extracts the exact volume of personnel who separated from the firm. |
| **Attrition Rate** | `Attrition Rate = DIVIDE([Attrition Count], [Total Employees])` | Provides a percentage-based metric representing overall labor turnover. |
| **Average Salary** | `Average Salary = AVERAGE(HR_Raw_Data[Monthly_Salary])` | Evaluates baseline monthly financial compensation across active staff. |

---

## 🛠️ Tech Stack & Methodology

1. **Data Ingestion & Cleaning:** Imported raw organizational records (`HR_Raw_Data`) into Power BI Desktop, verifying data types and column alignment.
2. **Data Modeling:** Constructed a centralized schema by separating core raw metrics from calculated programmatic metrics inside a dedicated `All_Measures` table.
3. **DAX Engineering:** Programmed resilient calculations using logical testing functions (`DIVIDE`, `CALCULATE`, `COUNT`) to avoid zero-division compilation errors.
4. **UI/UX Visualization Design:** 
   * Developed clean, high-contrast Summary Cards for crucial KPIs.
   * Leveraged a `Clustered Column Chart` enhanced with active **Data Labels** for instant insight parsing.
   * Integrated a comprehensive `Slicer` for dynamic, multi-axis report slicing.

---

## 📈 Final Project Deliverables

* **Total Workforce Headcount Analyzed:** 200 Employees
* **Identified Attrition Volume:** 36 Resignations
* **Calculated Turnover Benchmark:** 18.00% Attrition Rate
* **Average Compensational Salary:** $1.49K
* **Highest Attrition Department:** Sales Department (17 Resignations)

---

## 💻 How to Run the Project Locally

1. Clone this repository:
```bash
   git clone [https://github.com/YOUR_USERNAME/HR-Analytics-PowerBI-Dashboard.git](https://github.com/YOUR_USERNAME/HR-Analytics-PowerBI-Dashboard.git)
