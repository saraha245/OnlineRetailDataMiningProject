# Online Retail Data Mining Project

This project analyzes transactional retail data from the UCI Machine Learning Repository to understand how parameter choices affect the patterns discovered in online retail purchases. Using frequent itemset mining and association rule learning, the project studies how maximum itemset size and minimum support thresholds influence rule quality, interpretability, and business usefulness.

🎥 **Project Video:** https://www.youtube.com/watch?v=AaZLmm2BwRg  
👉 **Start here:** `main_notebook.ipynb`

## Research Questions

1. **How does varying maximum itemset size (k) affect the interpretability and usefulness of association rules?**
2. **What frequent itemsets and association rules emerge under varying minimum support thresholds?**

## Dataset

**Dataset:** Online Retail Dataset  
**Source:** https://archive.ics.uci.edu/dataset/352/online+retail

The xlsx file of the dataset called 'Online Retail.xlsx' is under the 'data/' folder and should be downloaded first. When runnung the main_notebook.ipynb or the checkpoint notebooks from Colab, you need to upload the 'Online Retail.xlsx' dataset file. The dataset contains over 500,000 transaction rows from a UK-based online retailer between 2010 and 2011. Each row represents an item within an invoice.

### Preprocessing

This was included in the main_notebook.ipynb already, but the main preprocessing steps included:

- Converting `InvoiceNo` and `StockCode` to strings because they are identifiers
- Removing cancellation invoices where `InvoiceNo` starts with `"C"`
- Removing return transactions where `Quantity < 0`
- Grouping purchases by `InvoiceNo` to construct transaction baskets
- One-hot encoding baskets for frequent itemset mining

## Methods

This project uses:

- Exploratory data analysis
- Basket construction
- FP-Growth frequent itemset mining
- Association rule generation
- Rule evaluation using support, confidence, and lift
- Parameter sensitivity analysis for itemset size and support threshold
- Planned extension: sequential pattern mining


## How to Reproduce

This project was developed in Google Colab.

1. Download the Online Retail dataset from UCI or from the 'data/' folder in this repository.
2. Place `Online Retail.xlsx` in the project root or update the file path in the notebook.
3. Install dependencies:   pip install -r requirements.txt

4. Open and run notebooks. Recommended order:
- checkpoints/checkpoint_1.ipynb
- checkpoints/checkpoint_2.ipynb
- main_notebook.ipynb


## Key Dependencies

The full environment is listed in 'requirements.txt'.

Main packages:
- Python 3.12.13
- pandas 2.2.2
- numpy 2.0.2
- matplotlib 3.10.0
- mlxtend 0.23.4

## Repository Structure

```text
OnlineRetailDataMiningProject/
│
├── main_notebook.ipynb          # Final curated project notebook
├── requirements.txt             # Python environment
├── README.md                    # Project overview
├── .gitignore                   # Files ignored by Git
│
├── checkpoints/
│   ├── checkpoint_1.ipynb
│   └── checkpoint_2.ipynb
│
├── data/
│   └── Online Retail.xlsx        # dataset
```

## Key Results Summary 

The analysis showed that small itemsets, especially size 2–3, captured most meaningful retail patterns. Increasing itemset size beyond 3 did not add useful new rules. The support threshold had a much larger effect: high thresholds produced broad, obvious patterns, while lower thresholds revealed more specialized product-family relationships with higher lift.

Overall, the project shows that parameter choices are not just technical settings; they directly shape the business insights a retailer would draw from the data.

