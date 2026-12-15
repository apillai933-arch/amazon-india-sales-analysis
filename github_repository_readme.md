# Amazon India Sales & Operations Analytics (2024–2026)

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Business_Analytics-00599C?style=for-the-badge&logo=google-analytics&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Project Overview
An end-to-end Business Analyst portfolio project analyzing **10,000 e-commerce transactions** across India from **January 2024 to August 2026**. The objective of this project is to evaluate revenue drivers, profit margins, discount elasticity, regional demand, fulfillment efficiency, and revenue leakage from returns and cancellations.

All summaries, KPIs, and visualizations are built in Microsoft Excel using dynamic formulas (`SUM`, `COUNTIF`, `COUNTIFS`, `SUMIF`, `AVERAGEIF`) without hardcoded outputs, ensuring full auditability.

---

## Repository Structure

```text
amazon-india-sales-analysis/
├── data/
│   └── Amazon Sales Data India.xlsx                # Raw dataset (10,000 rows, 13 columns)
├── analysis/
│   └── Amazon_India_Sales_Internship_Analysis.xlsx # Formula-driven Excel workbook & dashboard
├── visuals/
│   ├── executive_dashboard.png                     # Screenshot of Executive Dashboard tab
│   ├── monthly_trends.png                          # Screenshot of 32-month sales & profit trend
│   └── state_ops_breakdown.png                     # Screenshot of regional & fulfillment metrics
├── .gitignore
└── README.md
```

---

## Key Metrics & Findings

### 1. Headline KPIs
| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Orders** | 10,000 | 100% unique `Order_ID` records |
| **Gross Order Value** | ₹15,57,89,894 (~₹15.58 Cr) | Total billed value across all order statuses |
| **Net Active Sales** | ₹14,01,41,152 (~₹14.01 Cr) | Excludes Returned and Cancelled orders |
| **Total Net Profit** | ₹3,31,67,008 (~₹3.32 Cr) | 21.29% overall profit margin |
| **Average Order Value (AOV)** | ₹15,579 | Across 24,926 total units sold |
| **Delivered Rate** | 81.47% | 8,147 Delivered; 868 Shipped (in-transit) |
| **Return & Cancel Rate** | 9.85% | 485 Returned + 500 Cancelled (₹1.56 Cr leakage) |

### 2. Business Insights
* **High Category Concentration:** **Electronics & Mobiles** generates **79.32%** of total revenue (₹12.36 Cr) and **79.33%** of net profit (₹2.63 Cr), followed by **Home & Kitchen** (11.54%) and **Apparel & Fashion** (6.31%).
* **Consistent Unit Economics:** Profit margins remain stable across all five product categories, ranging from **20.92%** (Beauty & Personal Care) to **21.59%** (Pantry & Groceries).
* **Revenue Leakage:** Nearly 1 in 10 orders (985 orders) resulted in a return or cancellation, locking up **₹1,56,48,742** in unmonetized gross order value.
* **Normalized Year-over-Year Growth:** Because 2026 covers January–August (8 months), monthly averages provide an apples-to-apples comparison:
  * **2024:** ₹47.51 Lakh / month
  * **2025:** ₹47.86 Lakh / month
  * **2026 (YTD):** ₹51.69 Lakh / month (+8.0% vs. 2025 monthly run rate)
* **Digital Payment Dominance:** **UPI** leads all payment modes with **49.72%** of total orders, followed by **Credit/Debit Cards** (20.74%) and **Cash on Delivery** (14.58%).
* **Fulfillment Mix:** **Amazon (FBA)** handles **70.54%** of order volume, while **Seller Flex** and **Merchant (FBM)** account for **19.66%** and **9.80%**, respectively.

---

## Workbook Architecture (`Amazon_India_Sales_Internship_Analysis.xlsx`)

1. **`Executive_Dashboard`**: KPI scorecards, category revenue vs. profit chart, and order status leakage breakdown.
2. **`Category_Product`**: Full ranking of all 25 SKUs by sales, margin %, and discount tier performance (`0%` to `25%`).
3. **`Monthly_Trends`**: Annual normalized comparison (2024–2026 YTD) and a 32-month sales/profit trajectory.
4. **`State_Ops_Analysis`**: State-level performance across top 10 Indian states alongside fulfillment and payment method splits.
5. **`Cleaned_Data`**: Standardized dates (`YYYY-MM-DD`) and engineered helper columns (`Year`, `Month`, `Year-Month`, `Gross Sales`, `Discount Amt`, `Net Active Sales`).

---

## Actionable Recommendations
1. **Mitigate Return & Cancellation Leakage:** Audit high-return SKUs in Electronics & Mobiles and evaluate whether Cash on Delivery (COD) orders show higher cancellation/return rates than prepaid UPI orders.
2. **Optimize Discounting Slabs:** Cap deep discounts (`20%–25%`) on high-demand Electronics items where order volume does not proportionally offset margin compression.
3. **Expand FBA Adoption in Top States:** Prioritize shifting high-velocity Merchant (FBM) SKUs to Amazon FBA in top-performing states (Maharashtra, Karnataka, Delhi, Tamil Nadu, Uttar Pradesh) to improve delivery speed and reduce cancellations.

---

## How to Use
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/amazon-india-sales-analysis.git
   ```
2. Open `analysis/Amazon_India_Sales_Internship_Analysis.xlsx` in Microsoft Excel (2016 or later) or LibreOffice Calc.
3. Navigate through the tabs starting with `Executive_Dashboard`.