# Sales Data Analysis & Monthly Growth Dashboard

End-to-end data analyst project: cleaning a raw sales dataset with Python (Pandas), loading it into MySQL, and building a Power BI dashboard to track monthly sales growth.

## Project Overview

| Item | Detail |
|---|---|
| Raw records | 520 rows (20 exact duplicates, 18 invalid/missing dates) |
| Clean records | 482 rows |
| Period covered | Jan 2023 to Mar 2024 |
| Columns | Order_ID, Order_Date, Customer, Region, Product, Sales, Cost (+ Profit, year, Month added) |

## Tools Used

- **Python (Pandas)**: data cleaning and feature creation
- **Jupyter Notebook**: documented workflow
- **MySQL (SQLAlchemy + PyMySQL)**: storing the cleaned data
- **Power BI**: monthly sales growth dashboard

## Project Steps

1. **Load** the raw CSV (`data/raw/sales_raw_500.csv`)
2. **Remove duplicates**: 20 duplicate rows dropped (520 → 500)
3. **Fix dates**: converted `Order_Date` to datetime; 18 rows with invalid dates removed (500 → 482)
4. **Feature engineering**: added `Profit = Sales - Cost`, `year`, and `Month`
5. **Save** the cleaned data (`data/cleaned/Sales_cleaned.csv`)
6. **Load into MySQL** table `sales_data`
7. **Visualize** monthly sales growth in Power BI

## Key Insights

- **Total sales: ₹1.98 crore (₹19.81M) with ₹49.9 lakh profit, a 25.2% overall profit margin.** No order was sold at a loss.
- **Best month: August 2023 (₹17.03 lakh). Weakest month: April 2023 (₹9.98 lakh).** Sales fell 38.4% from March to April 2023, the sharpest monthly drop in the data.
- **Sales are seasonal, not a steady climb.** Monthly growth swings between about -38% and +53%, so a single month-over-month number can be misleading.
- **Q1 2024 sales were 10.0% lower than Q1 2023** (₹36.77 lakh vs ₹40.85 lakh). Data ends in March 2024, so only like-for-like quarters are compared.
- **Printers are the top product** with ₹45.63 lakh (23.0% of sales). Mobile is the lowest at ₹35.44 lakh (17.9%).
- **Profit margins are similar across products (24.6% to 25.8%)**, so the product ranking is driven by volume, not pricing.
- **Regions are evenly balanced.** South leads in sales (26.1%), but North has the best margin (26.3%). East has the lowest sales share (23.6%).
- **Sales are spread across customers.** The top customer (Suresh) contributes 11.6% of sales, so there is no heavy dependence on one buyer.

## Business Recommendations

- Focus marketing and stock on **Printers**, the best-selling product, and look for ways to lift **Mobile** sales.
- Investigate what happened in **April 2023** and run promotions in similar slow months to reduce the dip.
- Study what drove **August 2023** and **March 2023** and repeat those campaigns.
- Review why Q1 2024 is behind Q1 2023 before planning next year's targets.
- Grow **East** region sales, and replicate North's higher-margin practices in other regions.

## Dashboard Preview
![Dashboard](dashboard/dashboard_screenshot.png)

## Repository Structure

```
sales-data-analysis/
├── data/
│   ├── raw/sales_raw_500.csv
│   └── cleaned/Sales_cleaned.csv
├── notebooks/
│   └── Cleaning.ipynb
├── dashboard/
│   ├── monthly_sales_growth.pbix
│   └── dashboard_screenshot.png
└── README.md
```

## How to Run

1. Install dependencies: `pip install pandas sqlalchemy pymysql`
2. Open `notebooks/Cleaning.ipynb` in Jupyter and run all cells (update the file paths to match your machine).
3. Open `dashboard/monthly_sales_growth.pbix` in Power BI Desktop.

## Author

Abhishek Patil
GitHub :- https://github.com/abhishekpatil7275-source