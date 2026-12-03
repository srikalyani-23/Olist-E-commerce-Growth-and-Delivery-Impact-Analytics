# Olist E-Commerce: Growth & Delivery Impact Analytics

An end-to-end e-commerce analytics project using the **Brazilian E-Commerce Public Dataset by Olist**. The project explores business performance across sales, revenue, delivery operations, customer reviews, and customer behaviour, with an interactive five-page Power BI dashboard.

> **Project status: Completed**  
> **Analysis period:** September 2016 – August 2018 (as shown by the dashboard date slicer)  
> **Primary tool:** Microsoft Power BI

## Dashboard Preview

### 1. Executive Overview

A high-level view of order volume, revenue, delivery performance, customer satisfaction, and monthly business trends.

![Executive Overview dashboard](images/executive-overview.webp)

### 2. Sales & Revenue Analysis

Tracks revenue and order trends, average order value, products sold, and state-level revenue and late-delivery comparisons.

![Sales and Revenue Analysis dashboard](images/sales-revenue-analysis.webp)

### 3. Product & Seller Performance

A dedicated page in the Power BI report for product and seller performance. A screenshot of this page was not included in the supplied preview images.

### 4. Delivery & Review Analysis

Examines review-score distribution, the relationship between delivery status and review scores, late-delivery trends, and state-level delivery performance.

![Delivery and Review Analysis dashboard](images/delivery-review-analysis.webp)

### 5. Customer Analysis

Explores one-time and repeat customers, customer segments, and RFM (Recency, Frequency, Monetary) analysis.

![Customer Analysis dashboard](images/customer-analysis.webp)

## Dashboard KPIs

The values below are transcribed from the supplied screenshots of the **completed Power BI dashboard**. Card values use the rounding/formatting shown in Power BI.

| KPI | Dashboard value |
|---|---:|
| Total eligible orders | 96K |
| Total product revenue | R$13.22M |
| Late delivery rate | 6.77% |
| Average delivery time | 12.50 days |
| Average review score | 4.16 |
| Repeat customer rate | 3.00% |
| Average order value | R$137.04 |
| Total products sold | 110K |
| Total customers | 93.35K |
| Repeat customers | 2.801K |
| Average late delay | 10.62 (unit not specified on the dashboard card) |

### Additional figures visible in the dashboard

- Average review score for **non-late** orders: **4.29**.
- Average review score for **late** orders: **2.27**.
- Review-score distribution (displayed rounded): score 5 — **57K**; score 4 — **19K**; score 3 — **8K**; score 2 — **3K**; score 1 — **9K**.
- Top state by product revenue in the displayed chart: **SP — R$5.07M**.
- Next states by product revenue shown: **RJ — R$1.76M** and **MG — R$1.55M**.
- Highest late-delivery rate among the states visible in the Sales & Revenue chart: **AL — 21.41%**.

## Key Insights

1. **Revenue concentration:** São Paulo is the leading state in the displayed state-level product revenue chart, at R$5.07M.
2. **Delivery experience matters:** The dashboard shows a lower average review score for late orders (2.27) than for non-late orders (4.29). This indicates a strong association in the displayed data between late delivery and poorer customer reviews; it does not by itself establish causation.
3. **Retention opportunity:** Repeat customers account for 3.00% of the customer total shown in the dashboard, highlighting an opportunity to encourage repeat purchasing.
4. **Regional delivery variation:** The state-level late-delivery chart shows variation across states, with AL highest among the states displayed (21.41%).
5. **Monthly performance can fluctuate:** Revenue, order volume, and late-delivery trends vary across the September 2016–August 2018 period, so monitoring trends over time is useful alongside overall KPIs.

## Business Recommendations

- Investigate delivery delays in states with high late-delivery rates and review carrier, seller-dispatch, and logistics performance.
- Prioritize delivery reliability because late orders have a substantially lower average review score in the dashboard.
- Test retention initiatives such as targeted offers and loyalty campaigns, then measure repeat-purchase lift.
- Study the sales patterns of high-revenue states and assess whether successful practices can be applied in other regions.
- Monitor revenue, order volume, delivery, review, and repeat-customer KPIs regularly.

## Tools & Skills Demonstrated

- **Power BI:** interactive report pages, KPI cards, slicers, trend charts, and comparative visuals.
- **Business analysis:** KPI interpretation, sales and delivery performance analysis, customer behaviour analysis, and recommendations.
- **Dataset handling:** analysis of the Olist multi-table e-commerce dataset.

> Add Python, Pandas, NumPy, SQL, or other tools to this list only if they were actually used in the final project workflow. The dashboard screenshots alone do not verify those tools.

## Dataset

**Brazilian E-Commerce Public Dataset by Olist** — publicly available on Kaggle. The dashboard date slicer displays a selected period from September 2016 through August 2018.

## Repository Structure

```text
.
├── README.md
└── images/
    ├── executive-overview.webp
    ├── sales-revenue-analysis.webp
    ├── delivery-review-analysis.webp
    └── customer-analysis.webp
```

## Author

**Kalyani Srivastava**  
[GitHub](https://github.com/srikalyani-23) · [LinkedIn](https://www.linkedin.com/in/kalyani-srivastava/)

---

*Created as a data analytics and business intelligence portfolio project using the Olist public e-commerce dataset.*
