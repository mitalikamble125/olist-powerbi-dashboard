# Olist E-Commerce Dashboard (Power BI)

An interactive 5-page Power BI dashboard analysing **99K orders** from Olist, a Brazilian online marketplace (Jan 2017 – Aug 2018). It looks at sales, delivery performance, customer satisfaction and payments, and ends with business recommendations.

![Overview](01_overview.png)

---

## The questions

1. Which product categories drive sales, and how did sales grow over time?
2. How reliable is delivery, and does late delivery hurt customer ratings?
3. Where are customers and sellers located, and how does that affect delivery times?
4. Do customers come back, and how do they pay?

---

## Key findings

| # | Finding | Number | Recommendation |
|---|---|---|---|
| 1 | **Late delivery hurts ratings** | Late orders average **2.3 stars** vs **4.3** when on time | Set more realistic delivery dates, especially for northern states |
| 2 | **Customers don't come back** | Only **3.1%** of customers place a second order | Retention is the biggest growth lever (e.g. post-purchase offers, follow-up emails) |
| 3 | **Sales are concentrated in São Paulo** | SP has **42.0%** of customers and **59.7%** of sellers. Northern states wait up to **29.5 days** vs a **12.1-day** average | Regional warehouses or sellers would cut delivery times |
| 4 | **Busy months strain delivery** | On-time delivery fell from ~93% to **87%** at the Black Friday 2017 peak, and to **81%** in early 2018 | Plan carrier capacity before big sales events; investigate the early-2018 drop |

Other numbers: **R$ 13.5M** revenue · **R$ 137** average order value · **4.1** average rating · **93.2%** on-time · **14.6%** bad reviews (1–2 stars) · credit cards make up **78%** of payment value · shipping adds **23.7%** to furniture prices but only **8.4%** to watches.

---

## Dashboard pages

| Page | What it shows |
|---|---|
| **Overview** | Headline KPIs, monthly revenue trend, top 10 categories |
| **Delivery** | Ratings by delivery status, delivery days by state, delivery speed vs rating by state, orders vs on-time % by month, shipping cost by category |
| **Customers & Payments** | Repeat rate, São Paulo share, payment types, installment groups, top states |
| **Key Findings & Recommendations** | The 4 findings above, plus limits of the analysis |
| **Category Drill** | Drill-through page: right-click any category to see its own KPIs, trend and rating spread |

<p float="left">
  <img src="02_delivery.png" width="49%" /> 
  <img src="03_customers_payments.png" width="49%" />
</p>

![Key Findings](04_key_findings.png)

---

## How I built it

**1. Data checks (Excel)**
- Checked order counts by status and month, and total revenue, to get "correct answers" to verify against later.
- Found that late 2016 and Sept–Oct 2018 have very few orders, so the analysis uses **Jan 2017 – Aug 2018** only.

**2. Cleaning (Power Query)**
- Loaded 8 of the 9 CSV files (geolocation was not needed).
- Merged the Portuguese → English category translation and cleaned the names (e.g. `health_beauty` → Health Beauty).
- Added columns for delivery days, on-time flag (delivered by the promised date), and delivery status (On time / Late / Not delivered).
- Grouped payment installments into buckets (1, 2–3, 4–6, 7–10, 11+).

**3. Data model (star schema)**

```
Customers ──< Orders ──< Order Items >── Products
                 │            └────────< Sellers
                 ├──< Payments
                 ├──< Reviews
Calendar ────────┘
```

All relationships are one-to-many, single direction, with a separate Calendar table marked as a date table.

**4. DAX measures (15+)**
Revenue, Orders, AOV, Customers, Repeat Customers, Repeat Rate, On-Time %, Avg Delivery Days, Late Orders, Avg Review Score, Bad Review %, Freight %, Payment Value, SP Customer Share, SP Seller Share, Revenue YoY %, and a dynamic drill-through title.

**5. Report design**
- Every chart title states the finding, not just the topic.
- Synced Year and State slicers on all pages, page navigation buttons, and a drill-through page.
- Red is used only for problem areas (late orders, bad ratings).

---

## Things I had to get right

- **Counting customers:** `customer_id` is new for every order, so it makes every customer look like a one-time buyer. I used `customer_unique_id` to count real people (96K customers vs 99K orders).
- **Revenue vs payments:** revenue (R$ 13.5M) is product price only. Payment value (~R$ 15.9M) also includes shipping and installment interest.
- **Year-over-year growth:** comparing all dates gave a misleading +328%, because the data starts in late 2016. The YoY card only shows growth when a single year is selected, so it compares the same months.
- **Averages:** the true average delivery time is **12.1 days per order**. Averaging the 27 states equally gives ~18 days, because small, far-away states pull it up, so the chart uses the per-order average.

---

## Limits of this analysis

- Data covers 2017–2018 only, and one marketplace.
- Review scores are *linked* to late delivery, but this data can't prove late delivery *causes* bad reviews.
- The early-2018 on-time drop isn't explained by order volume. It needs more data (carriers, sellers, regions) to explain.

---

## Files in this repo

| File | Description |
|---|---|
| `Olist_Dashboard.pbix` | Power BI report, too large for GitHub: [download from Google Drive](https://drive.google.com/file/d/1rfJ7aSPR9VPBXxvMzjEvpbC3UIlOhiXx/view?usp=sharing) — click the ⬇ download icon, then open in Power BI Desktop |
| `Olist_Dashboard.pdf` | Static PDF of the main 4 pages (the drill-through page only works in the .pbix) |
| `01–04_*.png` | Page screenshots |

## Data source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). The raw CSV files are not included in this repo. Download them from Kaggle to refresh the report.

## Tools

Power BI Desktop · Power Query (M) · DAX · Excel

---

**Mitali Kamble** · BBA in Data Science and Analytics, Jain University

[LinkedIn](https://www.linkedin.com/in/mitali-kamble125)
