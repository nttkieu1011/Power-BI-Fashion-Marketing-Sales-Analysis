# Power BI - Fashion Marketing & Sales Analysis

## I. Overview

### 1. Objective
* **Business Context:** In May 2024, the marketing and sales data of the fashion business were stored across disconnected Excel files with mismatched SKU granularities (Parent SKU vs. Child SKU). Tracking ad performance required slow, manual weekly/monthly consolidation, leading to delayed and intuition-based budget decisions.
* **Who are the dashboard for?** 
  - **Primary Users (CEO / Marketing Director):** Review weekly/monthly performance to reallocate budgets across campaigns and product lines.
  - **Secondary Users (Account Managers - AM):** Monitor daily ad spend, KPI deviations, and optimize active campaigns.
* **Business Questions:**
  * *Overall Efficiency:* Is advertising spending generating sufficient revenue and positive return on ad spend (ROAS) for the business?
  * *Campaign Performance:* Which campaigns are utilizing the marketing budget effectively, and where is budget utilization or efficiency falling short?
  * *Product Granularity:* Does a high-performing campaign necessarily mean that all products within that campaign are performing effectively?
* **Project Outcome:** An automated, interactive 4-page Power BI Dashboard that unifies ad spend and sales revenue, enabling data-driven budget reallocation and SKU-level optimization.

### 2. Dataset
* **Data Source:** Internal Fashion Marketing & Sales records for **May 2024**.
* **Data Structure:** The data model consists of **4 tables** structured in a Star schema:
  - `orders` *(Fact Table)*: Granularity at 1 Child SKU per order line item (contains customer info, product info, quantity, revenue, and order status).
  - `mkt_camp_cost` *(Fact Table)*: Granularity at 1 Campaign per day (contains daily ad spend, budget, CPM, CPC, impressions, and clicks).
  - `mkt_camp_by_sku` *(Fact Table)*: Granularity at 1 Campaign × 1 Parent SKU × 1 day (maps campaign spend down to the Parent SKU level).
  - `danh_sach_san_pham` *(Dimension Table)*: Master product catalog containing Parent/Child SKU mappings, categories, brands, and pricing.

* **Data Modeling:**
<img width="916" height="530" alt="image" src="https://github.com/user-attachments/assets/0743467f-0393-493f-bd18-689cd28a6af8" />



| Fact / Child Table (`*`) | Dimension / Parent Table (`1`) | Join Key | Cardinality & Direction |
| :--- | :--- | :--- | :--- |
| **`fact_order`** | **`dim_dssp`** | `Parent SKU` | `*:1` (Single: `dim_dssp` → `fact_order`) |
| **`fact_order`** | **`DimDate`** | `Date` | `*:1` (Single: `DimDate` → `fact_order`) |
| **`fact_mkt_camp_by_sku_cost`** | **`dim_dssp`** | `Parent SKU` | `*:1` (Single: `dim_dssp` → `fact_mkt_camp_by_sku_cost`) |
| **`fact_mkt_camp_by_sku_cost`** | **`dim_mkt_camp_cost`** | `Campaign ID` | `*:1` (Single: `dim_mkt_camp_cost` → `fact_mkt_camp_by_sku_cost`) |
| **`fact_mkt_camp_by_sku_cost`** | **`DimDate`** | `Date` | `*:1` (Single: `DimDate` → `fact_mkt_camp_by_sku_cost`) |
| **`dim_mkt_camp_cost`** | **`DimDate`** | `Date` | `*:1` (Single: `DimDate` → `dim_mkt_camp_cost`) |

---

## II. Analytical Process (Design Thinking)

To ensure the dashboard directly addresses stakeholder pain points rather than just displaying raw metrics, the project followed a 4-stage Design Thinking framework:

* **Stage 1 - Empathize:** Conducted 5W1H analysis and stakeholder empathy mapping to identify key frustrations—specifically the inability to trace ad spend directly to SKU revenue and the fear of wasting budget on underperforming campaigns.
  
<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/c9a27d4b-b9aa-41fd-bd45-06ca877a33a9" />



* **Stage 2 - Define Point of View (POV):** Established **ROAS (Return on Ad Spend)** as the North Star Metric, supported by **% Budget Spent**. Defined three core analytical perspectives: *Executive Overview*, *Campaign Efficiency*, and *Product Performance*.

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/3f493e74-8ee9-42ce-95cc-08dad0139cc7" />



* **Stage 3 - Ideate:** Mapped out KPI cards (Layer 0) and single/multi-dimensional breakdowns (Layer 1) for each stakeholder perspective to answer specific business questions.

<img width="1376" height="768" alt="Thêm nội dung văn bản" src="https://github.com/user-attachments/assets/fd39b58b-3457-442f-a36c-eecedf44e495" />


* **Stage 4 - Prototype & Review:** Iteratively built and refined 3 versions of the Power BI report, focusing on visual hierarchy, color consistency, and actionable classification logic.


---

## III. Visualization & Key Insights

### 1️⃣ Executive Overview
<img width="985" height="551" alt="image" src="https://github.com/user-attachments/assets/d6b70aee-a329-41a9-975c-b720655463cc" />

🔍 **Key Insight**
* **Strong Overall Return:** In May 2024, the business spent **394M VND** on ads to generate **3.02B VND** in Ads Sales across **3K orders**, achieving a solid overall **ROAS of 7.67**.
* **Upward Efficiency Trend:** Marketing efficiency improved consistently toward the end of the month, with weekly ROAS rising from **5.72 (Week 1)** to **9.05 (Week 5)**.
* **High Ads Dependency & Category Skew:** Ads Sales accounted for over **50%** of total business revenue and drove the majority of sales in **5 out of 8** product categories (led by *Váy Chiết Eo Xòe* and *Áo Tách Set*).
* **Campaign Type Disparity:** Performance varied significantly by campaign objective—**OP campaigns** delivered higher efficiency (**ROAS 8.60**), whereas **RE campaigns** yielded lower returns (**ROAS 6.51**) despite generating higher direct sales.

---

### 2️⃣ Campaign Analysis
<img width="992" height="549" alt="image" src="https://github.com/user-attachments/assets/03411419-9a7a-4101-b14b-f7197e3c2cc9" />

🔍 **Key Insight**
* **Underutilized Budget:** Out of **476M VND** allocated, only **394M VND (82.75%)** was spent. The budget utilization histogram is left-skewed, showing that a large number of campaigns spent less than **80%** of their assigned budget.
* **High-ROAS Bottleneck:** The *Spend Distribution by ROAS Bucket* chart reveals that the **≥ 5x ROAS** group absorbed the highest total spend (>200M VND), yet many top-performing campaigns (e.g., *KINO DRESS ib Re 1000k* with **101.63 ROAS**, *AUDREY SHIRTE LAL* with **95.26 ROAS**) only utilized **25%–47%** of their budgets—indicating massive untapped scaling potential.

---

### 3️⃣ Product Analysis
<img width="989" height="553" alt="image" src="https://github.com/user-attachments/assets/93ab958c-ecb2-4339-9cb9-25971e14a6ad" />

🔍 **Key Insight**
* **Hidden Product Inefficiencies:** High campaign performance does not guarantee uniform product success. While flagship items like *Váy Chiết Eo Xòe* drove **996.25M VND** in Ads Revenue (**ROAS 7.86**), certain promoted SKUs such as *Lucia Dress 6* underperformed with a **ROAS of 6.23** (below the 7.67 benchmark) despite spending **90.81%** of its budget.
* **Scaling Opportunities at SKU Level:** Products like *Nevin Dress* (**ROAS 11.65**, **98.13% budget spent**) and *Nadia Dress* (**ROAS 9.97**, **72.19% budget spent**) demonstrated high profitability and warrant immediate budget expansion.

---

### 4️⃣ Recommendation
<img width="991" height="548" alt="image" src="https://github.com/user-attachments/assets/e249d322-e25e-406b-9c78-57e640434ba5" />


🔍 * **Automated Decision Matrix:** Built a dynamic classification model combining **ROAS (vs. Average ROAS 7.67)** and **% Budget Spent** to automatically assign every campaign and SKU into 5 clear action statuses (*Scale, Growth, Watch, Optimize, Review*), eliminating guesswork for Account Managers.

---

## IV. Final Conclusion & Recommendations

### 💡 Summary of Findings (Answering Business Questions)
- **Yes, advertising is profitable:** Generating 3.02B VND from 394M VND spend (ROAS 7.67) with steady weekly improvement confirms strong overall ad viability.
- **Budget allocation is suboptimal:** Nearly 17.25% of the total budget went unspent, and high-ROAS campaigns were under-funded while lower-ROAS campaigns consumed significant spend.
- **Campaign success masks SKU-level gaps:** Evaluating performance solely at the campaign level hides underperforming products; SKU-level tracking is essential to prevent budget leakage.

### 🚀 Actionable Strategy Matrix

Based on the classification matrix in Page 4, the marketing team should execute the following actions:

| Action Group | Performance Criteria & Insight | Strategic Recommendation |
| :--- | :--- | :--- |
| **🟢 Scale** | **ROAS ≥ Avg (7.67) & ≥ 100% Budget Spent**<br>Highly profitable campaigns/SKUs that have exhausted their budget cap (e.g., *LISA DRESS ib Op 1000k*, *Katy Dress 4*). | **Increase Budget:** Immediately raise daily/total budget caps by 20–30% to capture unmet demand while maintaining ROAS. |
| **🔵 Growth** | **ROAS ≥ Avg (7.67) & < 100% Budget Spent**<br>Strong efficiency, but budget is not fully utilized due to restrictive bidding or narrow targeting (e.g., *Lisa IG ib Op 1000k*, *Avian Dress*). | **Expand Delivery:** Broaden audience targeting, increase bid caps, or adjust ad scheduling to accelerate budget spend. |
| **🟡 Watch** | **ROAS < Avg (7.67) & 85%–100% Budget Spent**<br>High budget utilization, but efficiency is slightly below target (e.g., *Gina set ib Op 1000k*). | **Monitor & Optimize:** Keep budget steady; A/B test ad creatives, copy, and landing pages to lift conversion rates. |
| **🔴 Optimize** | **ROAS < Avg (7.67) & ≥ 100% Budget Spent**<br>Heavy budget consumption with poor revenue return, actively dragging down overall ROAS (e.g., *Serina Shirt & Mandy Trouser ib Op 1000k*). | **Cut / Reallocate Spend:** Reduce budget immediately and reallocate funds toward *Scale* and *Growth* groups. |
| **🟠 Review** | **ROAS < Avg (7.67) & < 85% Budget Spent**<br>Both budget delivery and conversion efficiency are weak (e.g., *cococ chanel reels ib Op 1000k*). | **Audit & Pause:** Inspect ad setup, audience relevance, or product-market fit; pause if metrics do not improve within 3–5 days. |
