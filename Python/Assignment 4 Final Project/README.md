# Supply Chain Procurement Analysis (Python)

An end-to-end analysis of supply chain orders and supplier data using **Pandas** and **NumPy**: loading, cleaning, merging, answering 8 business questions and exporting a clean master dataset.

**Author:** Adham Ashraf Saeed

**Dataset:** [Google Drive](https://drive.google.com/drive/folders/1RQMGgnVmCz90-74MhEZZvzHPUlIgnnk8?usp=sharing)

## Dataset

| File | Rows × Columns | Description |
|---|---|---|
| `supply_chain_orders.csv` | 1000 × 23 | Order transactions: dates, supplier, product, quantity, cost, status |
| `supplier_master.csv` | 12 × 7 | Supplier name, country, tier, payment terms, ISO status |

## Workflow

1. **Ingestion and inspection:** load the CSV files, export to JSON and Excel, check shapes, types and missing values.
2. **Text and date engineering:** clean column names, IDs, categories and notes, then build date features and actual lead time.
3. **Data quality:** remove 15 duplicate rows, fill missing shipping cost with the median by category and region, and downcast numeric types.
4. **Merging:** inner and left joins, `.join()`, `pd.concat()` and row-level classification with `.apply()`.
5. **Business analysis:** answer the 8 questions below.
6. **Reporting and export:** print a management summary and save the final dataset.

## Key Results

| KPI | Value |
|---|---|
| Orders after cleaning | 985 |
| Total procurement spend | ≈ $10.02M |
| Delivered / Cancelled / In Transit | 917 / 61 / 7 |
| On-Time Delivery (OTD) rate | 88.66% |
| Cancellation rate | 6.19% |
| Memory saved by type casting | 5.30% |

## Business Questions

| # | Question | Finding |
|---|---|---|
| Q1 | Where is spend concentrated? | 5 categories (92.7% of spend) and 7 suppliers (83.4%) are needed to pass the 80% mark. Industrial Parts leads with 26.2%. |
| Q2 | How reliable is delivery? | OTD is 88.66%. Orient Electronics has the highest average delay (1.71 days); Shenzhen Fast Parts has the lowest OTD (72.57%). |
| Q3 | How efficient is freight? | 15 orders have freight above 25% of product value. Air has the highest average freight share (8.97%). Large orders average 5.73%. |
| Q4 | What is lost in fulfillment? | 61 cancelled orders worth about $562K. Shenzhen Fast Parts has the most cancellations (25). |
| Q5 | When do delays peak? | Highest average delays: Sep 2026 (1.37 days), Aug 2026 (1.35) and Jun 2026 (1.18). |
| Q6 | Are contract discounts applied? | Cannot be verified: the data has no discount rates or net order totals. |
| Q7 | What if shipping costs rise? | International +15% and domestic (Egypt) +6% adds $33,211.15, for a total landed cost of about $10.05M. |
| Q8 | Who are the best suppliers? | Best: Delta Textiles (91.96). Lowest: Shenzhen Fast Parts (62.28). |

**Supplier score** = 40% OTD + 30% cost competitiveness (based on freight share) + 30% fulfillment rate.

## Data Notes

- 8 orders belong to a supplier ID (`SUP-13`) that is missing from the supplier master file.
- Order size tiers are based on quantity: Small (up to 100), Medium (101–500), Large (over 500).

## How to Run

1. Install the requirements:

   ```bash
   pip install pandas numpy openpyxl jupyter
   ```

2. Put both CSV files in the same folder as the notebook.
3. Open the notebook and run all cells:

   ```bash
   jupyter notebook Assignment4_Final_Project.ipynb
   ```

## Output Files

| File | Content |
|---|---|
| `cleaned_supply_chain_master.csv` | Cleaned orders merged with supplier data |
| `orders.json` | Raw orders in JSON format |
| `suppliers.xlsx` | Supplier data in Excel format |

## Tools

Python · Pandas · NumPy · Jupyter Notebook
