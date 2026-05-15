# Data Analysis with Pandas

## Overview
This project demonstrates **practical data analysis workflows using pandas** on real-world tabular datasets.
The focus is on **data cleaning, aggregation, segmentation, and analytical reasoning**, rather than visualization or machine learning.

Each script analyzes a separate dataset while following consistent pandas patterns.

---

## Projects Included

### 1. Amazon Sales Analysis
Analyzes transactional sales data to extract business-relevant insights.

Key objectives:
- Compute revenue and order-level metrics
- Analyze performance by category, product, customer, and location
- Identify high- and low-performing products
- Segment markets using quantile-based thresholds

---

### 2. Movie Ratings Analysis
Analyzes movie ratings and voting patterns from an IMDB-style dataset.

Key objectives:
- Rank movies by ratings and votes
- Analyze genre performance and popularity
- Compare critic ratings vs audience ratings
- Segment genres using rating and vote distributions
- Study demographic and regional voting behavior

---

## Key Pandas Concepts Covered
- Reading and indexing CSV data
- Data cleaning and type conversion
- Handling missing values
- GroupBy aggregations
- Multi-index analysis
- Sorting and ranking
- Quantile-based segmentation
- Feature derivation
- Reshaping data with melt

---

## Project Structure
```text
pandas_for_git/
│
├── amazon_sales_analysis.py
├── movies_analysis.py
├── data/
│   ├── amazon_sales_data.csv
│   └── IMDBTop100.csv
├── README.md
└── requirements.txt
