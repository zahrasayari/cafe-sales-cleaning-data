## 📂 Repository Structure
```text
project-3-cleaning-data/
├── data/
│   ├── raw/                  # Unmodified original dataset
│   └── processed/            # Cleaned CSV exported for Power BI (cafe_sales_cleaned.csv)
├── notebooks/
│   └── project3-cafe-cleaning.ipynb
├── .gitignore
├── requirements.txt
└── README.md

🧹 Data Cleaning Pipeline
To ensure full reproducibility, raw data was kept intact on disk while all transformations were applied programmatically:
1. Standardization & Type Casting: Stripped leading/trailing whitespaces, normalized text casing, converted numeric columns (Quantity, Price Per Unit, Total Spent), and parsed Transaction Date into proper datetime objects.
2. Logical Imputation:
Bullet Recovered missing Total Spent values using Quantity * Price Per Unit.
Bullet Recovered missing Price Per Unit values using Total Spent / Quantity.
Bullet Mapped missing Item names deterministically from their unique unit prices (e.g., $5.00 \rightarrow Salad).
3. Handling Remaining Missing Values:
Bullet Dropped records missing critical numerical/temporal fields (Quantity, Price Per Unit, Total Spent, Transaction Date), retaining 9,485 valid transactions.
Bullet Imputed missing categorical attributes (Item, Payment Method, Location) as "UNKNOWN" to preserve valid financial records without distorting revenue totals.
📊 Key Exploratory Data Analysis (EDA) Insights
1. Top Revenue-Generating Products (Excluding UNKNOWN)
Bullet Highest Revenue Drivers: Salad led all items with $18,175.00 in total sales (7,595 units sold), followed by Sandwich at $12,996.00 (5,844 units) and Smoothie at $12,736.00 (4,729 units).
Bullet Lowest Revenue Item: Cookie generated the lowest revenue at $3,403.00 (3,403 units sold).
2. Monthly Revenue Trend (2023)
Bullet High Revenue Stability: Monthly cafe revenue remained remarkably consistent throughout the year, fluctuating within a tight band between $6,600 and $7,350.
Bullet Peak Months: June (~$7,350) and October (~$7,300) recorded the highest monthly revenues.
Bullet Lowest Month: February (~$6,630) saw the lowest total revenue, largely attributable to having fewer calendar days (28 days).
3. Customer Payment & Order Location Behavior (Excluding UNKNOWN)
Bullet Payment Methods: Customer payment preferences are evenly balanced across all three channels:
Bullet Digital Wallet: 33.69%
Bullet Credit Card: 33.25%
Bullet Cash: 33.06%
Bullet Order Location: Demand is split almost equally between off-premise and on-premise dining:
Bullet Takeaway: 50.17%
Bullet In-store: 49.83%
🚀 Next Steps
Bullet Import data/processed/cafe_sales_cleaned.csv into Power BI to build an interactive executive dashboard featuring dynamic date slicers, product performance KPIs, and payment/location breakdowns.