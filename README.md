# Startup Funding in India — Exploratory Data Analysis

## Overview
This project explores startup funding data in India from 2015 to 2020, aiming to uncover trends in funding amounts, active industries, top cities, common investment stages, and key investors. The analysis focuses on data cleaning, univariate and bivariate exploration, and statistical characterization of the funding landscape.

## Dataset
- **Size:** 3,044 records, 10 columns
- **Columns:** Date, Startup Name, Industry Vertical, SubVertical, City Location, Investors Name, Investment Type, Amount in USD, Remarks
- **Source:** Indian startup funding dataset (2015–2020)
- **Data quality:** Several columns contained missing values (e.g., ~32% missing in "Amount in USD," ~30% missing in "SubVertical"), and funding amounts were stored as comma-separated strings requiring conversion to numeric format.

## Approach
1. **Data Cleaning**
   - Converted comma-separated amount strings to numeric values
   - Standardized inconsistent date formats
   - Identified and handled missing values across multiple columns

2. **Exploratory Data Analysis**
   - Univariate analysis of funding amounts, industries, cities, and investment types
   - Bivariate analysis comparing funding amounts across categories (city, year, industry)
   - Time-based trend analysis across 2015–2020

3. **Statistical Analysis**
   - Computed skewness and kurtosis to characterize the shape of the funding amount distribution
   - Grouped and aggregated data to identify top-funded startups, most active investors, and yearly funding averages

## Tools & Libraries
- Python
- Pandas, NumPy — data manipulation
- Matplotlib, Seaborn — visualization
- SciPy — statistical analysis

## Key Findings
- **Bangalore, Mumbai, and Delhi-NCR** are the top startup hubs by number of funding deals
- **Seed and Series A** rounds are the most common investment types, indicating an early-stage-heavy ecosystem
- A small number of industries and startups (e.g., Flipkart, Paytm, Ola) account for a disproportionate share of total funding
- A handful of investors (e.g., Sequoia Capital, Kalaari Capital, Indian Angel Network) appear repeatedly across deals, indicating high activity levels among certain VC firms

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scipy
jupyter notebook startup_funding_EDA.ipynb
```

## Project Structure
```
├── startup_funding_EDA.ipynb   # Main analysis notebook
├── startup_funding.csv         # Dataset
└── README.md                   # Project documentation
```
