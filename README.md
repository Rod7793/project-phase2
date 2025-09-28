# 🎬 Film Budget and Box Office Analysis

## 📌 Project Overview
This project analyzes the relationship between film production budgets and box office revenues (domestic, foreign, and worldwide). The goal is to understand how investment levels affect profitability and to identify key trends in the film industry.

## 📊 Dataset
The analysis uses a merged dataset containing:
- *Production Budget* (cleaned and standardized)
- *Domestic Gross Revenue*
- *Foreign Gross Revenue*
- *Worldwide Gross Revenue*
- *Release Year*

Data preprocessing was performed to ensure consistency (numeric conversion, handling missing values, and merging across multiple sources).

## 🛠 Tools & Libraries
- SQLite3
- Python
- Pandas– data manipulation and cleaning
- *Matplotlib / Seaborn* – data visualization
- *Jupyter Notebook* – documentation and analysis

## 🔎 Key Analyses
1. *Data Cleaning & Preparation*
   - Standardized column names (production budget, gross revenues).
   - Converted data types to numeric formats.
   - Removed inconsistencies across merged datasets.

2. *Descriptive Statistics*
   - Summary of budgets and revenues by year.
   - Distribution of film budgets and their impact on revenues.

3. *Visualizations*
   - Budget vs Worldwide Gross (scatter plots, log scaling).
   - Domestic vs Foreign revenue comparisons.
   - Yearly trends in budgets and revenues.
   - Correlation heatmaps to explore relationships.

4. *Business Insights*
   - Higher production budgets generally lead to higher worldwide revenue, but profitability is not guaranteed.
   - Some low-budget films achieved strong returns, highlighting the importance of market positioning.
   - The gap between domestic and foreign revenues varies significantly by year.

## ✅ Results & Recommendations
- *Invest strategically*: While bigger budgets correlate with higher gross revenues, risk is also greater. Producers should balance scale with market demand.
- *Leverage foreign markets*: In many cases, foreign box office earnings surpass domestic, making international strategies crucial.
- *Focus on ROI, not only budget size*: Some smaller productions achieve disproportionately high returns, suggesting efficiency and niche targeting can outperform raw spending.

## 📂 Repository Structure
