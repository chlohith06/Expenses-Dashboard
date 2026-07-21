Expenses Dashboard
Data analysis project — Excel expense analytics dashboard with VBA-automated dashboard generation.
📊 Expenses Dashboard | Excel Data Analytics Project
Overview
This project demonstrates an end-to-end Excel Data Analytics workflow for analyzing organizational expense data and building an interactive dashboard. The process includes importing and preparing raw data, performing Exploratory Data Analysis (EDA), cleaning the dataset, and building a custom VBA automation module that programmatically generates the entire dashboard — PivotTables, KPI cards, charts, and slicers — from raw data with a single macro call. AI-assisted prompt engineering (Claude) was used to accelerate parts of the development workflow, with all logic reviewed and validated manually.
The dashboard enables users to monitor expenses, compare budgets with actual spending, analyze trends, and make data-driven financial decisions.
Dashboard
Key Performance Indicators (KPIs)
💰 Total Expenses
📌 Budget Allocated
💵 Budget Remaining
📋 Total Transactions
✅ Approval Rate
📈 Average Expense
Visualizations
Expense by Department
Expense by Category
Monthly Expense Trend
Budget vs Actual Comparison
Payment Method Analysis
Interactive Features
Month Slicer
Department Slicer
Dynamic KPI Cards
Auto-updating Charts and Metrics
VBA Automation
This project includes a custom VBA module — ExpensesDashboard_Builder.bas — that programmatically builds the entire dashboard from raw data with a single macro call. It:
Creates and formats an Excel Table from the raw expense data
Generates 7 PivotTables (by Department, Category, Month, Approval Status, Payment Method, Budget vs Actual, and overall KPIs)
Builds 6 dynamic KPI cards with custom shapes, gradients, and formula-linked values
Inserts 5 formatted charts (clustered column, doughnut, line, bar)
Adds 2 interactive slicers (Month, Department) wired to all PivotTables
Includes error handling and a live build-progress status bar
To run it: open 0_data-file.xlsm, press Alt + F11 to view the code in the VBA editor, or go to Developer tab → Macros → BuildExpensesDashboard to run it and regenerate the entire dashboard from scratch.
Results
Cleaned and standardized the raw expense dataset.
Performed Exploratory Data Analysis (EDA) to identify spending patterns and trends.
Built a VBA automation module to programmatically generate the full dashboard — PivotTables, KPI cards, charts, and slicers — from raw data.
Used AI-assisted prompt engineering (Claude) to accelerate parts of the development workflow, with all logic reviewed and validated manually.
Developed a professional Excel dashboard with interactive filters and dynamic charts.
Created meaningful business insights for expense monitoring, budget tracking, and departmental performance analysis.
Tools & Technologies
Microsoft Excel
VBA (Automated Dashboard Builder)
Pivot Tables
Pivot Charts
Excel Dashboard
Excel Formulas
Data Cleaning
Exploratory Data Analysis (EDA)
AI-Assisted Prompt Engineering (Claude)
How to Run
Clone this repository.
Open the Excel workbook (0_data-file.xlsm) in Microsoft Excel (2019 or later recommended, with macros enabled).
To rebuild the dashboard from scratch, run the BuildExpensesDashboard macro (Developer tab → Macros), or explore the code directly via Alt + F11.
Use the Month and Department slicers to interact with the dashboard.
Explore KPIs and charts for expense analysis and business insights.
Project Highlights
End-to-End Excel Data Analytics Project
VBA-Automated Dashboard Generation (7 PivotTables, 6 KPI cards, 5 charts, 2 slicers)
Real-world Expense Analysis
Interactive Dashboard Design
AI-Assisted Development Workflow
Business-Focused Insights with Dynamic Visualizations
