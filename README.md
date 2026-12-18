# AI-Powered-Corporate-Data-Analyzer
Python-based sales data analysis project featuring data cleaning, exploratory data analysis (EDA), data visualization, and actionable business insights.
# 🤖 AI-Powered Corporate Data Analyzer | Python

# 📊 Application Preview

<img src="Master Analyzer Creation.png" width="100%">

---

<img src="Analyzer Project By City Applied Visuals.png" width="100%">

---

<img src="Analyzer Project By State Applied Visuals.png" width="100%">

# Project Overview

> **Course project, built with AI assistance.** I built this desktop app by following a guided course project and used AI tools while writing the code. "AI-powered" in the title refers to that: the app itself does not call an AI model. It runs rule-based Pandas group-by reports. The `.exe` build is not uploaded here; run the script with Python instead (steps below).

The **AI-Powered Corporate Data Analyzer** is a desktop-based Business Intelligence application developed using **Python**, **Tkinter**, **Pandas**, and **Matplotlib** to simplify business data analysis for non-technical users.

The application enables users to import CSV and Excel datasets, perform dynamic Group By analysis, generate summarized reports, create charts, and export analytical outputs through an intuitive graphical interface without writing code.

The project was packaged as a standalone Windows executable using **PyInstaller**, allowing end users to run the application without installing Python.

# Business Problem

Business users frequently receive CSV and Excel datasets but often lack programming or SQL knowledge to analyse them efficiently.

Preparing grouped summaries, calculating business metrics, creating charts, and generating reports manually is repetitive, time-consuming, and error-prone.

This application addresses these challenges by providing an interactive desktop solution that automates business reporting and enables users to analyse datasets through a simple graphical interface.

# Project Objectives

- Build a desktop application for business data analysis.
- Support both CSV and Excel datasets.
- Automatically detect dataset structure.
- Perform dynamic Group By and aggregation analysis.
- Generate business charts.
- Export reports to Excel and CSV.
- Export charts as PNG images.
- Package the application as a standalone Windows executable using PyInstaller.

## Tech Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| GUI Framework | Tkinter |
| Data Analysis | Pandas |
| Data Visualization | Matplotlib |
| File Processing | CSV, Excel |
| Desktop Packaging | PyInstaller |
| Output | Excel, CSV, PNG |


# Application Workflow

1. Import a CSV or Excel dataset.
2. Validate and load the dataset.
3. Display dataset information.
4. Detect categorical and numerical columns automatically.
5. Select Group By column, aggregation function, and value column.
6. Generate summarized business reports using Pandas.
7. Display analytical results inside the application.
8. Create charts.
9. Export reports and visualizations.
10. Run the application as a standalone Windows executable.

# Core Features

##  Dataset Import

- Import CSV datasets
- Import Excel workbooks
- Automatic file validation

## Dataset Information

- Total rows
- Total columns
- Column names
- Automatic data type detection

## Business Report Generation

Supports dynamic aggregations including:

- Sum
- Mean
- Count
- Maximum
- Minimum
- Median

using flexible Group By analysis.

## Charts

Generate professional business visualizations including:

- Bar Charts
- Column Charts
- Pie Charts
- Line Charts

## Export Options

- Export reports to Excel (.xlsx)
- Export reports to CSV (.csv)
- Export charts as PNG images

## Desktop Deployment

The application was packaged as a standalone Windows executable (.exe) using **PyInstaller**, enabling end users to use the software without installing Python.

# How to Run

```bash
pip install pandas matplotlib openpyxl
python Master_Analyzer_AI.py
```

Click **Browse**, then **Read**, and choose a CSV or Excel file (try `cleaned_data.xlsx`, a 25-row sample sales file), then pick Group By, Aggregation and Value columns, preview the report, use Preview Chart and export.

# Business Value

The application reduces manual reporting effort by automating business data analysis through an intuitive desktop interface.

It enables users to transform raw business datasets into summarized reports and visual insights within minutes, supporting faster and data-driven business decisions.

# Skills Demonstrated

- Python Programming
- Object-Oriented Programming (OOP)
- GUI Development using Tkinter
- Data Analysis using Pandas
- Data Visualization using Matplotlib
- File Handling (CSV & Excel)
- Data Aggregation
- Business Reporting
- Desktop Application Development
- Software Packaging using PyInstaller
- Business Intelligence

# Project Outcome

Developed a desktop analytics application capable of importing business datasets, generating summarized reports, creating charts, and exporting analytical outputs through an intuitive graphical interface.

The project demonstrates end-to-end software development by combining desktop application development, business analytics, data visualization, and automation into a working business tool.

# Author

Salil Gokhale 

Aspiring Data Analyst passionate about Business Intelligence, Python, SQL, Power BI, Tableau, Artificial Intelligence, and building data-driven business solutions.

