# 🛒 Online Sales Data — Data Cleaning & Wrangling

A data wrangling project on a real-world online sales dataset covering transactions from a popular marketplace. The goal is to explore, clean, and enrich the raw data to make it ready for analysis and visualization.


## 📁 Project Structure

├── dataset/
│   └── online_sales_Data.csv       # Raw dataset
├── output/
│   └── cleaned_online_sales.csv    # Cleaned & enriched dataset
├── data_dictionary.xlsx            # Column descriptions and business relevance
├── data_cleaning.ipynb             # Main notebook: EDA + cleaning pipeline
└── README.md

## 📊 Dataset Overview

| Property | Value |
|---|---|
| Source | [Kaggle — Online Sales Dataset](https://www.kaggle.com/datasets/shreyanshverma27/online-sales-dataset-popular-marketplace-data) |
| Rows | 240 transactions |
| Columns | 9 (raw) → 12 (cleaned) |
| Period | January 2024 – August 2024 |
| Categories | Electronics, Home Appliances, Sports, Clothing, Beauty Products, Books |
| Regions | North America, Europe, Asia |
| Payment Methods | Credit Card, PayPal, Debit Card |


## What the Notebook Does

1. Exploratory Data Analysis (EDA)
- Displays the first 5 rows, shape, and data types
- Checks for missing values and duplicate records
- Prints a numerical summary (`describe()`)

2. Data Cleaning
- Converts the `Date` column from `object` to `datetime64`
- Validates data types across all columns

3. Feature Engineering
Three new columns are derived from `Date`:

| Column | Description | Example |
|---|---|---|
| `Month` | Full month name | `January` |
| `Year` | Calendar year | `2024` |
| `Quarter` | Quarter number | `1` |

4. Export
Cleaned dataset is saved to `output/cleaned_online_sales.csv`.


📈 Key Insights

- **Electronics** is the top revenue category at **$34,982** (43% of total)
- **North America** leads regionally at **$36,844** (~46% of total revenue)
- **Credit Card** is the most used payment method (50% of transactions)
- Revenue calculation `Units Sold × Unit Price = Total Revenue` holds for **all 240 rows** — no data errors
- No missing values or duplicate records found in the raw data
- 24 high-value unit price outliers identified (e.g. MacBook Pro, Peloton Bike) — legitimate, not errors


🗂️ Data Dictionary

Full column definitions, data types, business relevance, and value ranges are documented in [`data_dictionary.xlsx`](./data_dictionary.xlsx). This covers all 12 columns including the 3 engineered date features.

⚙️ Requirements
pandas
openpyxl
jupyter

Install with this command:

pip install pandas openpyxl jupyter

🚀 How to Run

1. Clone this repository
2. Place the dataset at `dataset/online_sales_Data.csv`
3. Open the notebook:
   jupyter notebook data_cleaning.ipynb

4. Run all cells — the cleaned file will be saved to `output/`

## 👤 Author

Meena
Task 1 — Data Immersion and Wrangling
