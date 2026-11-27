# 📊 Employee Data Cleaning, Transformation, and Visualization Pipeline

This repository showcases an end-to-end Python data engineering and analysis pipeline. Starting with a highly inconsistent, dirty, and incomplete raw dataset of employee records, this project guides you through automated cleaning, structural data transformation, financial metrics calculations, and insightful visual reporting.

## 🚀 Features

- **Robust Data Cleaning:**
  - Handled missing values (`NaN`/`None`) in critical fields like Names, Cities, and Designations.
  - Extracted missing employee names dynamically from their email addresses.
  - Standardized string casing (Capitalization) across multiple text columns.
- **Feature Engineering & Calculations:**
  - Imputed missing salaries using calculated statistical means.
  - Formulated automated calculations for **Tax** (conditional on salary threshold), **PF** (conditional on department), and resulting **In-Hand Net Salary**.
  - Structured a clean, continuous index and ID sequence.
- **Analytical Visualizations (Matplotlib & Seaborn):**
  - Combined Bar & Line Chart highlighting Salary vs. In-Hand Salary trends per employee.
  - Pie Chart representing corporate Tax contribution breakdown.
  - Histogram depicting Provident Fund (PF) distribution frequency.
- **Automated Data Export:**
  - Compiles the fully optimized dataset into a polished `.csv` file format ready for database ingestion or BI reporting.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Core Libraries:** `Pandas`, `NumPy`
- **Visualization:** `Matplotlib`
- **Environment:** G
