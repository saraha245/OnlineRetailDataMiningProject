# OnlineRetailDataMiningProject
This project analyzes transactional retail data from the UCI Machine Learning Repository to study purchasing patterns using frequent itemset mining and association rule learning.

## Dataset
Online Retail Dataset
Source: https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains over 500,000 transaction rows from a UK-based online retailer between 2010–2011.

-----

## Project Goals
- Perform exploratory data analysis on transactional retail data
- Implement frequent itemset mining
- Generate and evaluate association rules
- Investigate the impact of support thresholds
- Compare unordered frequent itemsets to time-aware extensions

-----

## Key Findings from EDA
- Basket sizes are highly skewed (median = 15, max = 1,110)
- Item frequency follows a strong long-tail distribution
- A significant majority of the transactions originate from the United Kingdom

-----

## Methods
- Data cleaning (removal of returns and cancellations)
- Basket construction at invoice level
- Frequent itemset mining
- Rule evaluation using support, confidence, and lift
- Planned extension: sequential pattern mining
