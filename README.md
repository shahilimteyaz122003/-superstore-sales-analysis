[README.md](https://github.com/user-attachments/files/29942245/README.md)
# Superstore Sales & Profit Analysis

Exploratory Data Analysis of a US retail superstore's order data to identify sales trends, profit drivers, and loss-making segments.

## Dataset
- **Source:** [Sample Superstore dataset - Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) (also bundled as a Tableau sample dataset)
- **Size:** 9,994 orders, 21 original columns
- **Fields:** Order ID, Order/Ship Date, Ship Mode, Customer info, Segment, Region, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit

## Data Cleaning
- Verified no missing values and no duplicate rows (dataset arrived clean).
- Standardized column names to lowercase/underscore format for consistent coding.
- Parsed `Order Date` and `Ship Date` into proper datetime format.
- Validated no negative or zero values in `Sales`/`Quantity` (data integrity check).

## Feature Engineering
- `order_year`, `order_month`, `order_month_name` — for time-based trend analysis
- `shipping_days` — days between order and shipment
- `profit_margin` — profit as a percentage of sales, per order

## Key Insights
- **Total Sales:** $2,297,200.86 | **Total Profit:** $286,397.02 | **Overall Margin:** 12.47%
- **West region** is the top performer by sales ($725,457.82); **California** is the top state.
- **Tables** is the biggest loss-making sub-category (-$17,725.48), driven by high discount rates on Furniture items — discounting strategy is actively hurting margins here.
- **Consumer segment** drives the most sales and profit, followed by Corporate and Home Office.
- Average shipping time across all orders is **4 days**.
- Scatter analysis shows a clear pattern: **discounts above ~30% consistently push orders into a loss**, especially in Furniture.

## Visuals
| Chart | Insight |
|---|---|
| Sales & Profit by Category | Category-level performance comparison |
| Profit by Sub-Category | Highlights loss-making sub-categories (red) |
| Sales by Region | Regional performance ranking |
| Monthly Sales Trend | Seasonality and growth over time |
| Discount vs Profit | Shows discounting's direct impact on margins |
| Top 10 States by Sales | Geographic concentration of revenue |
| Segment Performance | Consumer vs Corporate vs Home Office |
| Ship Mode Distribution | Order fulfillment method breakdown |

All visuals are in the `/visuals` folder.

## Business Recommendation
Reduce discounts on Tables and Bookcases (Furniture sub-categories) beyond the 20-30% range, as this is where profit consistently turns negative — reallocate discount budget toward high-margin categories like Technology instead.

## Tools Used
- **Python:** Pandas (cleaning & analysis), Matplotlib & Seaborn (visualization)
- **Power BI:** Interactive dashboard (see `/dashboard` folder, if included)

## Project Structure
```
├── data/
│   ├── superstore_raw.csv
│   └── superstore_cleaned.csv
├── notebooks/
│   └── clean_and_analyze.py
├── visuals/
│   └── (8 chart images + insights_summary.txt)
└── README.md
```

## How to Run
```bash
pip install pandas matplotlib seaborn
python clean_and_analyze.py
```
