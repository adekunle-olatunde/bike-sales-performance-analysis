\# Bike Sales Performance Analysis — Tableau \& Power BI



Sales Performance | Profitability | Product | Customer | Geographic Analysis



\## 📊 Project Overview



This project analyses bike sales transaction data from 2011–2016 to evaluate revenue performance, profitability, product performance, customer segments, and geographic markets.



The project was developed using \*\*Excel, Tableau, Power BI, and DAX\*\*, with a focus on turning raw sales data into interactive dashboards and actionable business insights.



\## 📊 Dashboard Preview

### Tableau — Executive Overview

![Tableau Executive Overview](tableau/01_bike_sales_overview.png.png)

### Tableau — Product & Customer Analysis

![Product & Customer Analysis](tableau/02_product_customer_analysis.png.png)

### Tableau — Geographic & Sales Performance

![Geographic & Sales Performance](tableau/03_geographic_sales_performance.png.png)

### Power BI — Executive Overview

![Power BI Executive Overview](powerbi/01_executive_overview.png.png)

### Power BI — Product & Profitability Analysis

![Power BI Product & Profitability Analysis](powerbi/02_product_profitability_analysis.png.png)



\## 🎯 Business Objective



The objective of this analysis is to identify:



\- Revenue and profit trends over time

\- The product categories and sub-categories driving sales

\- Products with strong revenue and profitability

\- Geographic markets with high revenue and strong margins

\- Key customer age groups and gender distribution

\- Opportunities to improve profitability and product mix



\## ❓ Business Questions



1\. How are revenue and profit performing over time?

2\. Which product categories generate the most revenue?

3\. Which products and sub-categories are most profitable?

4\. Which countries generate the highest revenue?

5\. Which markets have the strongest profit margins?

6\. Which age groups contribute most to revenue?

7\. How is revenue distributed by gender?

8\. Where are the main opportunities for margin improvement?



\## 🗂️ Dataset



The dataset contains \*\*113K+ sales transaction records\*\* covering \*\*2011–2016\*\*.



Key fields include:



\- Revenue

\- Profit

\- Cost

\- Order Quantity

\- Product

\- Product Category

\- Sub-Category

\- Country

\- State

\- Year

\- Month

\- Age Group

\- Customer Gender



> Note: The dataset contains transaction-level sales records and does not provide a unique customer ID or unique order ID. Customer-related analysis therefore uses the available demographic fields rather than counting unique customers.



\## 🛠️ Tools \& Technologies



\- \*\*Excel\*\* — Data inspection and validation

\- \*\*Tableau\*\* — Exploratory analysis and visual storytelling

\- \*\*Power BI\*\* — Executive reporting and interactive analysis

\- \*\*DAX\*\* — KPI and profitability measures

\- \*\*Power Query\*\* — Data preparation and transformation



\## 📐 Key Metrics



The analysis uses the following core KPIs:



\- \*\*Total Revenue\*\*

\- \*\*Total Profit\*\*

\- \*\*Total Cost\*\*

\- \*\*Total Units\*\*

\- \*\*Profit Margin %\*\*



Profit Margin is calculated as:



`Profit Margin % = Total Profit / Total Revenue`



\## 📈 Tableau Analysis



Three interactive Tableau dashboards were developed.



\### 1. Bike Sales Performance Overview



Focus areas:



\- Revenue

\- Profit

\- Profit Margin

\- Units Sold

\- Monthly Revenue Trend

\- Revenue by Product Category

\- Revenue and Margin by Country



\### 2. Product \& Customer Analysis



Focus areas:



\- Product Revenue vs Profitability

\- Top 10 Products by Revenue

\- Revenue by Age Group

\- Revenue by Gender

\- Product Category performance



\### 3. Geographic \& Sales Performance



Focus areas:



\- Country Revenue and Margin

\- State Revenue and Margin

\- Country Revenue Ranking

\- Geographic performance comparison



\## 📊 Power BI Analysis



Two interactive Power BI pages were developed.



\### 1. Executive Overview



Includes:



\- KPI cards

\- Monthly Revenue Trend

\- Revenue by Product Category

\- Revenue by Country

\- Interactive Year, Country and Product Category slicers



\### 2. Product \& Profitability Analysis



Includes:



\- Product Revenue vs Profitability scatter analysis

\- Top 10 Products by Revenue

\- Revenue by Age Group

\- Revenue by Gender

\- Revenue and Profit by Sub-Category

\- Interactive Year, Product Category and Country slicers



\## 🔍 Key Findings



\### Product Category Performance



\- \*\*Bikes generated approximately 72.5% of total revenue\*\*, making them the primary revenue driver.

\- \*\*Accessories generated approximately 58.6% profit margin\*\*, making them the strongest margin category.

\- Clothing contributed a smaller share of revenue and contained several relatively low-margin products.



\### Product \& Sub-Category Performance



\- \*\*Road Bikes\*\* generated the highest revenue among bike sub-categories.

\- \*\*Mountain Bikes\*\* achieved a stronger profit margin than Road Bikes despite generating lower revenue.

\- Helmets were among the strongest-margin product groups.



\### Geographic Performance



\- The \*\*United States\*\* generated the highest revenue.

\- \*\*Canada\*\* generated the highest overall profit margin among the countries analysed.

\- Geographic performance therefore differs depending on whether the focus is revenue scale or profitability.



\### Customer Demographics



\- Adults aged \*\*35–64\*\* contributed approximately 49.9% of total revenue.

\- Revenue was relatively balanced between male and female customers.

\- Demographic analysis is based on sales records containing the available age-group and gender fields; it does not represent unique customer counts.



\### Revenue Trend



Revenue increased substantially across the period analysed.



Because \*\*2016 only contains data through July\*\*, full-year 2016 should not be directly compared with full-year 2015.



For a like-for-like January–July comparison, 2016 revenue was approximately \*\*25.2% higher than January–July 2014\*\*, while profit was approximately \*\*20.0% higher\*\*.



\## 💡 Business Recommendations



Based on the analysis:



1\. \*\*Use Bikes as the primary volume driver\*\* while monitoring their profitability by sub-category and product.

2\. \*\*Increase accessory cross-selling and bundling opportunities\*\* because Accessories provide substantially higher margins.

3\. \*\*Investigate lower-margin clothing products\*\* to identify pricing, cost, or product-mix opportunities.

4\. \*\*Review Road Bike profitability\*\* to understand why its revenue leadership does not translate into the strongest margin.

5\. \*\*Analyse high-margin markets such as Canada\*\* to identify pricing, product-mix, or customer factors that could provide useful lessons for other markets.

6\. \*\*Monitor revenue and margin together\*\*, rather than evaluating growth based on revenue alone.



\## 📁 Project Structure



```text

bike-sales-performance-analysis/

│

├── README.md

│

├── tableau/

│   ├── 01\_bike\_sales\_overview.png

│   ├── 02\_product\_customer\_analysis.png

│   └── 03\_geographic\_sales\_performance.png

│

├── powerbi/

│   ├── 01\_executive\_overview.png

│   └── 02\_product\_profitability\_analysis.png

│

├── documentation/

│   └── project\_insights.pdf

│

└── images/

&#x20;   └──



\## 📌 Project Outcome



This project demonstrates practical experience in:



\- Data cleaning and validation

\- KPI development

\- Sales and profitability analysis

\- Product performance analysis

\- Customer segmentation

\- Geographic analysis

\- Interactive dashboard development

\- Tableau visual storytelling

\- Power BI reporting

\- DAX calculations

\- Business-focused insight generation



\## 📚 Project Note



This project originated from a data analytics training course and was adapted and expanded for my portfolio through additional analysis, dashboard design, KPIs, visualisation, and business insights.



The dashboards and analysis are presented as a portfolio project to demonstrate practical data analytics and business intelligence skills.



\---



\*\*Tools:\*\* Excel · Tableau · Power BI · DAX · Power Query



\*\*Focus:\*\* Sales Analytics · Business Intelligence · Data Visualisation · Profitability Analysis

