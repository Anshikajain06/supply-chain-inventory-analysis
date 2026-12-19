# Supply Chain & Inventory Analysis (Excel)

An end-to-end data analyst project built in Microsoft Excel: cleaning a 15,000-record supply chain dataset, analysing stock levels, supplier performance, delivery delays and product profitability, and presenting the results in an Excel dashboard.

![Dashboard](Dashboard.png)
[pivot1](pivot.png)
[pivot2](pivot1.png)


## Objective

Understand how companies manage supply chain and inventory by analysing stock, suppliers, delivery delays and profitability, and use the findings to answer:

1. Which products are frequently out of stock?
2. Which suppliers have the highest delivery delays?
3. Which products generate the highest profit?
4. How can inventory be optimised?
5. What is the impact of delivery delays on sales?

## Dataset

15,000 records (Jan 2023 to Dec 2024), 10 products, 5 suppliers, 5 warehouse locations.

Columns: Product_ID, Product_Name, Category, Supplier_Name, Order_Date, Delivery_Date, Stock_Quantity, Reorder_Level, Units_Sold, Purchase_Cost, Selling_Price, Warehouse_Location, Shipping_Time_Days.

## Tools & Skills

- Microsoft Excel: formulas (`IF`, `SUM`, `AVERAGE`), Pivot Tables, Charts, Dashboard design
- Data cleaning and validation
- Inventory and supplier performance analysis
- Business insight generation

## Workflow

### 1. Data Cleaning
- Checked for duplicate records: none found
- Checked for missing values: none found
- Checked for negative or incorrect stock values: none found
- Date and numeric columns formatted correctly
- Added calculated columns to the Cleaned Dataset:

| Column | Logic |
|---|---|
| Revenue | Units Sold x Selling Price |
| Profit | Selling Price - Purchase Cost |
| Inventory Status | Out of Stock (stock = 0), Understock (stock < reorder level), Overstock (stock > 2 x reorder level), otherwise Optimal |
| Product Movement | Fast-Moving (units sold >= 150), otherwise Slow-Moving |
| Delivery Status | Delayed if shipping time > 5 days, otherwise On Time |
| Delay Days | Shipping time beyond 5 days (0 if on time) |

### 2. Key Metrics

| Metric | Value |
|---|---|
| Total Units Sold | 22,22,508 |
| Total Revenue | ₹307.63 Cr |
| Total Profit | ₹41,36,961 |
| Average Shipping Time | 5.50 days |
| Total Stock Available | 37,63,769 units |
| Stock Available vs Units Sold | 15,41,261 units more stock than sold |

### 3. Business Analysis
Pivot Tables for: Inventory Status, Product Movement, Supplier Performance (orders and average shipping time), delivery delays and product-wise profit.

### 4. Dashboard
Excel dashboard with KPI cards (Total Revenue, Total Profit) and charts for Inventory Status, Top Selling Products, Supplier Performance and Delivery Delays.

## Key Insights

| Question | Answer |
|---|---|
| Frequently out-of-stock products | **Phone** (6 times), **TV** (5), **Laptop** (4) and **Watch** (4) hit zero stock most often. Tablet (328) and Camera (326) have the most combined understock and stockout incidents. |
| Highest delivery delays | **Supplier D** has the highest delay rate (51.36%, 1,512 of 2,944 orders), followed by Supplier E (50.48%, 1,519 of 3,009 orders), which has the most delayed shipments. **Supplier C** is best, with the lowest delay rate (48.55%). |
| Highest profit products | **Camera** (₹4,35,216), then Laptop (₹4,23,010) and Tablet (₹4,19,686). |
| Inventory optimisation | See below. |
| Impact of delays on sales | Delayed orders brought ₹153.10 Cr vs ₹154.53 Cr for on-time orders, a gap of only ₹1.43 Cr (about 0.9%), with almost equal order counts (7,506 delayed vs 7,494 on-time). Delays show **no strong direct effect on sales** in this dataset, though they may still slow restocking. |

**How inventory can be optimised**
1. **Cut excess stock:** 60.03% of records (9,004) are overstocked, and 4,644 of them (30.96% of all records) are also slow-moving. Order less of these and run them down first.
2. **Raise reorder levels** on fast-moving products that are understocked or out of stock (1,460 records, 9.73% of all records) to avoid lost sales.
3. **Shift priority orders to Supplier C**, which has the lowest delay rate (48.55%) and the shortest average shipping time (5.39 days).

## Repository Structure

```
supply-chain-inventory-analysis/
├── README.md
├── data/
│   └── Project-03_Supply_Chain_Inventory_Analysis.xlsx   # raw data, cleaned data, pivots, dashboard
├── docs/
│   └── Project_Brief.docx                                # project problem statement
└── images/
    └── dashboard.png                                     # dashboard screenshot
```

## How to Use

1. Download the `.xlsx` file from the `data/` folder and open it in Microsoft Excel.
2. Sheets inside the workbook:
   - `supply_chain_inventory_dataset_`: raw data
   - `Cleaned Dataset`: cleaned data with calculated columns
   - `Analysis`: key metrics
   - `Pivot Table`: pivot tables used for the analysis
   - `Dashboard`: final dashboard
   - `Questions`: answers to the business questions

## Notes

- Profit is calculated as Selling Price - Purchase Cost, as defined in the project brief (per record, not multiplied by units sold).
- A delivery is marked "Delayed" when shipping time is more than 5 days.
- Product_Name and Category are inconsistent in the source data (for example, Tablet appears under Fashion), so Category is not used in the analysis.

## Author

**Anshika Jain**
B.Tech CSE (Artificial Intelligence), Teerthanker Mahaveer University
[LinkedIn](https://www.linkedin.com/in/anshika-jain-0b1781326) | anshikajain203@gmail.com
