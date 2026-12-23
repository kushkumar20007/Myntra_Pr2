# 🛍️ Myntra Sales Analytics Dashboard
 
An interactive **Power BI** report that analyses Myntra e-commerce orders across brands, categories, cities and products. It helps business users answer where orders and revenue come from, which brands and products perform best, and how order status is distributed.
 
---
 
## 📑 Table of Contents
 
- [🎯 Project Objective](#-project-objective)
- [🖥️ Dashboard Pages](#️-dashboard-pages)
- [📊 Key Metrics (KPIs)](#-key-metrics-kpis)
- [🗂️ Dataset](#️-dataset)
- [🧹 Data Cleaning](#-data-cleaning)
- [🧱 Data Model](#-data-model)
- [🛠️ Tools & Skills](#️-tools--skills)
- [🚀 How to Use](#-how-to-use)
- [📁 Project Structure](#-project-structure)
- [🔮 Future Improvements](#-future-improvements)
- [👤 Author](#-author)
 
---
 ## 🎥 Video Demonstration

[![Watch Video](https://img.shields.io/badge/🎥-Watch_Video-red?style=for-the-badge)](https://drive.google.com/file/d/1mOm6Vx6TrLm22_OJ_RwVBJcdb_nF13U5/view?usp=sharing)
## 🎯 Project Objective
 
To turn raw order data into a clear, filterable dashboard that supports business questions such as:
 
- 📦 How many orders and how much revenue were generated?
- 🏷️ Which **brands** and **categories** drive the most orders and revenue?
- 🏙️ How do **City Tiers** compare in orders and revenue?
- 📈 How do orders and revenue trend over time?
- 🧾 What is the split of **order status** (delivered, returned, cancelled and so on)?
- 👕 Which **products** and **sizes** sell the most?
 
---
 
## 🖥️ Dashboard Pages
 
The report has **3 pages**, linked with navigation buttons.
 
### 🏠 1. HOME
Landing page with the Myntra branding and navigation to the analysis pages.
 
### 📈 2. SALES OVERVIEW (Page 1)
High-level view of sales performance.
 
| Visual | What it shows |
|---|---|
| 🔢 Card | **Total Orders** |
| 💰 Card | **Total Revenue** |
| 📊 Column chart | Total Orders by **Category** |
| 📊 Bar chart | Total Orders by **Brand** |
| 🍩 Donut chart | Total Orders by **City Tier** |
| 📉 Area chart | **Orders and Revenue trend** over time (by month and date) |
| 🎛️ Slicers | Filter by **Brand**, **Category** and **City Tier** |
 
### 🧴 3. PRODUCT ANALYSIS (Page 2)
Detailed view of products, brands and order status.
 
| Visual | What it shows |
|---|---|
| 🔢 Card | **Total Orders** |
| 📦 Card | **Total Products** |
| 🍩 Donut chart | **Order Status** split |
| 🍩 Donut chart | Category, product and quantity breakdown |
| 📊 Column chart | **Total Revenue** by City Tier |
| 📊 Bar chart | **Total Revenue** by Brand |
| 📏 Column chart | **Size** vs **Units** |
| 📋 Table | Brand, Category, Product with **Total Orders** and **Total Revenue** |
 
> 🔗 Every page has navigation buttons (for example *Back to Home Page*, *Page 1*, *Page 2*) so the report works like an app.
 
---
 
## 📊 Key Metrics (KPIs)
 
| 📌 Measure | 📝 Description |
|---|---|
| **TOTAL ORDERS** | Number of orders in the current filter selection |
| **TOTAL REVENUE** | Revenue of the orders in the current filter selection |
| **TOTAL PRODUCTS** | Number of products in the current filter selection |
 
All measures are written in **DAX** and respond to the slicers on each page.
 
---
 
## 🗂️ Dataset
 
**Source:** Myntra orders data (CSV files).
 
| 📄 File | 📝 Purpose |
|---|---|
| `myntra_orders_master.csv` | Main fact table with all **180,000** orders |
| `myntra_summer_orders.csv`, `myntra_winter_orders.csv`, `myntra_festive_orders.csv` | Seasonal subsets of the master file |
| `myntra_product_catalog.csv` | Product details (price, stock, season) |
| `myntra_web_catalog.csv` | Web rating and review count per product |
 
**Main columns of the orders table (18):**
`Order_ID`, `SKU`, `Brand_Name`, `Product_Name`, `Category`, `Gender`, `Order_Date`, `Delivered_Date`, `City`, `City_Tier`, `Order_Status`, `Return_Flag`, `Quantity`, `Selling_Price`, `Gross_Merchandise_Value`, `Discount`, `Net_Revenue`, `Payment_Mode`
 
**Coverage:** 10 brands · 13 categories · 8 cities · 3 city tiers · orders from **Jan 2023 to May 2025**
 
> ⚠️ The seasonal files are subsets of the master file. Use the master file alone for totals, otherwise orders are counted twice.
 
---
 
## 🧹 Data Cleaning
 
Data quality checks were done before building the report (Python, pandas).
 
| ✅ Check | 🔍 Finding | 🔧 Action |
|---|---|---|
| Brand names | Mixed casing and extra spaces (`NIKE`, ` HRX `) | Trimmed and matched to the catalog spelling |
| Order dates | 3 different formats (`YYYY-MM-DD`, `DD-MM-YYYY`, `MM/DD/YYYY`) | Converted to `YYYY-MM-DD` |
| Missing values and duplicates | None found | No change |
| Revenue logic | `Quantity × Price = GMV` and `GMV − Discount = Net Revenue` | Verified on every row |
| Delivery dates | Delivered date is 0–10 days after order date | Verified on every row |
| SKU mapping | Every SKU exists in the product catalog | Verified |
 
---
 
## 🧱 Data Model
 
```text
myntra_orders_master   (fact table)
        │
        ├── LocalDateTable      → date hierarchy (Year, Month) for trend charts
        └── Size_Units          → helper table for the Size vs Units chart
```
 
- ⭐ Orders are analysed from the master fact table.
- 📅 The date hierarchy is used for the Orders and Revenue trend.
- 🧮 Business logic is built with DAX measures (`TOTAL ORDERS`, `TOTAL REVENUE`, `TOTAL PRODUCTS`).
 
---
 
## 🛠️ Tools & Skills
 
| 🧰 Tool | 🎯 Used for |
|---|---|
| **Power BI Desktop** | Data model, visuals, navigation, slicers |
| **DAX** | KPI measures |
| **Power Query** | Loading and shaping the data |
| **Python (pandas)** | Data profiling and cleaning |
| **CSV** | Source data |
 
**Skills shown:** data cleaning · data modelling · DAX · dashboard design · storytelling with data · UI and navigation design
 
---
 
## 🚀 How to Use
 
1. ⬇️ Download `MYNTRA_PROJECT_2_compressed.pbix`.
2. 💻 Open it in **Power BI Desktop** (free from the Microsoft Store).
3. 🏠 Start on the **HOME** page and use the buttons to move between pages.
4. 🎛️ Use the slicers (**Brand**, **Category**, **City Tier**) to filter every visual on the page.
5. 🖱️ Hover on a chart for values, and click a bar or slice to cross-filter the other visuals.
 
> 💡 The `.pbix` file is optimised for size (images compressed). The data and visuals are unchanged.
 
---
 
## 📁 Project Structure
 
```text
📦 Myntra-Sales-Dashboard
 ┣ 📂 data
 ┃ ┣ 📄 myntra_orders_master.csv
 ┃ ┣ 📄 myntra_product_catalog.csv
 ┃ ┗ 📄 myntra_web_catalog.csv
 ┣ 📊 MYNTRA_PROJECT_2_compressed.pbix
 ┣ 🖼️ screenshots
 ┗ 📝 README.md
```
 
---
 
## 🔮 Future Improvements
 
- 🔄 Add **Return Rate** and **Cancellation Rate** measures
- 💸 Add **Discount %** and **Average Order Value (AOV)**
- 🗓️ Add **YoY** and **MoM** growth comparison
- 🏙️ Add a **City-wise** map view
- 💳 Add a **Payment Mode** analysis page
- ⭐ Link web ratings with sales to see how ratings affect orders
 
---
 
## 👤 Author
 
**Your Name**
KUSH KUMAR_
 
---
 
⭐ If you found this project useful, give it a star.
 
