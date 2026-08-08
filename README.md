# Task-1
"""
CAPSTONE PROJECT — End-to-End Analysis Case Study
Week 4: Data Visualization & Capstone Project

This script:
1. Generates a sample business sales dataset (skip this block if you have
   your own dataset — just point DATA_FILE to it instead)
2. Cleans and explores the data in Python
3. Analyzes it using SQL (sqlite3) and Pandas
4. Visualizes results with matplotlib
5. Exports cleaned data + summaries to Excel (for Power BI/Tableau)
6. Writes a stakeholder-facing summary report
"""

import pandas as pd
import numpy as np
import sqlite3
import matplotlib.pyplot as plt

# ===========================================================
# STEP 0: GENERATE SAMPLE DATASET
# (Remove/skip this block if you already have a real dataset.csv)
# ===========================================================
np.random.seed(42)

regions = ["North", "South", "East", "West"]
products = ["Laptop", "Smartphone", "Tablet", "Headphones", "Smartwatch"]
unit_prices = {"Laptop": 750, "Smartphone": 500, "Tablet": 350,
               "Headphones": 80, "Smartwatch": 200}

dates = pd.date_range("2024-01-01", "2024-12-31", freq="D")
n = 600

rows = []
for _ in range(n):
    date = np.random.choice(dates)
    region = np.random.choice(regions, p=[0.3, 0.25, 0.25, 0.2])
    product = np.random.choice(products)
    units = np.random.randint(1, 20)
    sales = units * unit_prices[product] * np.random.uniform(0.9, 1.1)
    profit = sales * np.random.uniform(0.1, 0.3)
    rows.append([date, region, product, units, round(sales, 2), round(profit, 2)])

df = pd.DataFrame(rows, columns=["Date", "Region", "Product", "Units", "Sales", "Profit"])

# introduce some messiness so cleaning is meaningful
df.loc[df.sample(15, random_state=1).index, "Profit"] = np.nan
df.loc[df.sample(8, random_state=2).index, "Region"] = np.nan
df = pd.concat([df, df.sample(5, random_state=3)], ignore_index=True)  # duplicates

df.to_csv("dataset.csv", index=False)

# ===========================================================
# CONFIG — edit these if you swap in your own dataset
# ===========================================================
DATA_FILE = "dataset.csv"
DATE_COL = "Date"
CATEGORY_COL = "Region"
METRIC_COL = "Sales"

# ===========================================================
# STEP 1: LOAD & CLEAN
# ===========================================================
df = pd.read_csv(DATA_FILE)
print("Initial shape:", df.shape)

df = df.drop_duplicates()
df.columns = [c.strip() for c in df.columns]

for col in df.columns:
    if pd.api.types.is_numeric_dtype(df[col]):
        df[col] = df[col].fillna(df[col].median())
    else:
        df[col] = df[col].fillna("Unknown")

df[DATE_COL] = pd.to_datetime(df[DATE_COL], errors="coerce")

print("Cleaned shape:", df.shape)
print("\nMissing values after cleaning:")
print(df.isna().sum())

# ===========================================================
# STEP 2: EXPLORE
# ===========================================================
print("\nSummary statistics:")
print(df.describe(include="all"))

# ===========================================================
# STEP 3: ANALYZE WITH SQL
# ===========================================================
conn = sqlite3.connect(":memory:")
df.to_sql("business_data", conn, index=False, if_exists="replace")

sql_result = pd.read_sql_query(f"""
    SELECT {CATEGORY_COL},
           SUM({METRIC_COL}) AS total_sales,
           AVG({METRIC_COL}) AS avg_sales
    FROM business_data
    GROUP BY {CATEGORY_COL}
    ORDER BY total_sales DESC;
""", conn)
print("\nSales by Region:\n", sql_result)

product_sql = pd.read_sql_query("""
    SELECT Product,
           SUM(Sales) AS total_sales,
           SUM(Profit) AS total_profit
    FROM business_data
    GROUP BY Product
    ORDER BY total_sales DESC;
""", conn)
print("\nSales & Profit by Product:\n", product_sql)

conn.close()

# ===========================================================
# STEP 4: VISUALIZE
# ===========================================================
plt.figure(figsize=(7, 4.5))
plt.bar(sql_result[CATEGORY_COL], sql_result["total_sales"], color="#2b6cb0")
plt.title("Total Sales by Region")
plt.ylabel("Sales ($)")
plt.xlabel("Region")
plt.tight_layout()
plt.savefig("chart_sales_by_region.png", dpi=150)
plt.close()

plt.figure(figsize=(7, 4.5))
plt.bar(product_sql["Product"], product_sql["total_sales"], color="#38a169")
plt.title("Total Sales by Product")
plt.ylabel("Sales ($)")
plt.xlabel("Product")
plt.xticks(rotation=20)
plt.tight_layout()
plt.savefig("chart_sales_by_product.png", dpi=150)
plt.close()

trend = df.groupby(df[DATE_COL].dt.to_period("M"))[METRIC_COL].sum()
plt.figure(figsize=(7, 4.5))
trend.plot(kind="line", marker="o", color="#d69e2e")
plt.title("Monthly Sales Trend (2024)")
plt.ylabel("Sales ($)")
plt.xlabel("Month")
plt.tight_layout()
plt.savefig("chart_monthly_trend.png", dpi=150)
plt.close()

# ===========================================================
# STEP 5: EXPORT TO EXCEL (for Power BI / Tableau dashboard)
# ===========================================================
with pd.ExcelWriter("capstone_output.xlsx") as writer:
    df.to_excel(writer, sheet_name="Cleaned Data", index=False)
    sql_result.to_excel(writer, sheet_name="Sales by Region", index=False)
    product_sql.to_excel(writer, sheet_name="Sales by Product", index=False)

# ===========================================================
# STEP 6: SUMMARY REPORT
# ===========================================================
top_region = sql_result.iloc[0][CATEGORY_COL]
top_value = sql_result.iloc[0]["total_sales"]
top_product = product_sql.iloc[0]["Product"]

summary = f"""CAPSTONE PROJECT SUMMARY
=========================
Dataset: Business Sales Data (2024)
Rows analyzed: {len(df)}

Key Insights:
- '{top_region}' is the top-performing region by sales, totaling ${top_value:,.2f}.
- '{top_product}' is the best-selling product overall.
- Sales show monthly fluctuation across 2024, useful for identifying seasonal demand.

Recommendation:
- Prioritize inventory and marketing spend in the '{top_region}' region.
- Expand '{top_product}' promotions given its strong performance.
- Investigate lower-performing months to understand demand dips.
"""
print("\n" + summary)

with open("summary_report.txt", "w") as f:
    f.write(summary)

print("Charts saved: chart_sales_by_region.png, chart_sales_by_product.png, chart_monthly_trend.png")
print("Excel saved: capstone_output.xlsx")
