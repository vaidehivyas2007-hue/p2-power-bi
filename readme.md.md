<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=gradient&customColorList=12,19,24&text=Myntra%20Analytics&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=Sales%20%26%20Product%20Dashboard%20%E2%80%A2%20Power%20BI%20Project&descSize=20&descAlignY=58&animation=fadeIn" alt="Myntra Sales and Product Analytics Dashboard banner" width="100%">

### 🩷 Orders · Revenue · Brands · Categories · Inventory · Top Products

**Data Modeling · DAX Measures · Slicers · Top N Filters · KPI Cards · Month-over-Month Trends**

<br>

Created with 💗 by **✨ Vyas Vaidehi ✨**

<br>

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pages](https://img.shields.io/badge/Report_Pages-2-FF3F6C?style=for-the-badge)
![Tables](https://img.shields.io/badge/Model_Tables-6-FF527B?style=for-the-badge)
![Visuals](https://img.shields.io/badge/Data_Visuals-16-D81B60?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)
![Made in](https://img.shields.io/badge/Made_in-India-F97316?style=flat-square)
![Author](https://img.shields.io/badge/Author-Vyas_Vaidehi-0F172A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-EAB308?style=flat-square)

<br>

[![View Project File](https://img.shields.io/badge/📂_View_Project_File-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1McyrfGXL3IV-8yHZdtoWGO_A-f05JmaX/view?usp=sharing)

<br>

> 💬 *Sales numbers only tell a story when orders, revenue, brands, and stock sit side by side on one screen.*

</div>

<br>

<div align="center">

### 🧭 Quick Navigation

[📌 Overview](#-overview) · [✨ Features](#-key-features) · [🧮 Data Model](#-data-model--measures) · [📊 Dashboard Pages](#-dashboard-pages) · [🎨 Theme](#-theme--layout) · [🚀 Advantages](#-advantages) · [👩‍💻 Author](#-author)

</div>

<br>

<div align="center">

| 📄 **2** | 🗂️ **6** | 🎚️ **3** | 🔢 **4** | 📈 **16** |
|:-:|:-:|:-:|:-:|:-:|
| Report pages | Model tables | Slicers | KPI cards | Data visuals |

</div>

<br>

### ⚡ At a Glance

<div align="center">

| 🗓️ Data As Of | 🖥️ Canvas Size | 🏆 Top N Filters | 📊 KPI Comparison | 🎨 Base Theme |
|:-:|:-:|:-:|:-:|:-:|
| **30-Apr-2025** | **1920 × 1080**<br>Fit to page | **Top 6** categories<br>**Top 10** products | **Orders & Revenue**<br>with MoM text | **Fluent 2**<br>custom pink layout |

</div>

> [!NOTE]
> The KPI cards on the Sales Overview page are filtered to the month **Apr-2025**, so they show that month's orders and revenue along with a month-over-month comparison. The *Data as of* label on both pages reads **30-Apr-2025**.

---

## 📚 Table of Contents

<table>
<tr>
<td valign="top">

1. [📌 Overview](#-overview)
2. [🎯 Problem Statement](#-problem-statement)
3. [✨ Key Features](#-key-features)
4. [🗂️ Project Structure](#-project-structure)
5. [🔄 Project Workflow](#-project-workflow)
6. [🧮 Data Model & Measures](#-data-model--measures)

</td>
<td valign="top">

7. [📊 Dashboard Pages](#-dashboard-pages)
8. [🎨 Theme & Layout](#-theme--layout)
9. [🛠️ Tech Stack](#-tech-stack)
10. [🚀 Advantages](#-advantages)
11. [📜 License](#-license)
12. [👩‍💻 Author](#-author)
13. [🙏 Acknowledgements](#-acknowledgements)

</td>
</tr>
</table>

---

## 📌 Overview

**Myntra – Sales & Product Analytics Dashboard** is a hands-on **Microsoft Power BI** report (`myntra_p2.pbix`) built around one idea: e-commerce data becomes useful when **orders, revenue, brands, categories, and inventory can be read together and filtered with one click**.

Across two report pages, the file turns a Myntra orders and catalog model into KPI cards, ranked charts, a size-wise inventory view, and a Top 10 products table.

> [!TIP]
> New here? Start with the **Sales Overview** page for the big picture (orders, revenue, brands, categories), then move to **Product Analysis** for inventory, brand revenue, city-tier revenue, and top products.

### 🎯 This project is designed to

| | Goal |
|:-:|------|
| 🧱 | Model Myntra data with an **orders master**, a **product catalog**, a **web catalog**, an **inventory table**, a **calendar**, and a **measure table** |
| 🔢 | Show **KPI cards** for Total Orders and Total Revenue (in ₹ Cr) with month-over-month text |
| 🛍️ | Break orders down by **category, brand, and city tier** |
| 🎚️ | Let users filter with **Brand, Category, and City Tier** slicers |
| 📦 | Show **size-wise inventory** so stock gaps are easy to spot |
| 💰 | Compare **revenue by brand group and by city tier** |
| 🏆 | List the **Top 10 products by revenue** with brand, category, orders, and revenue |
| 🔄 | Track **order status** (Delivered, Cancelled, Returned, Shipped) as a share of all orders |
| 🎨 | Apply a consistent pink theme with a left-hand icon rail and header banner on both pages |

---

## 🎯 Problem Statement

> **Objective:** Given Myntra order records, product catalog details, and size-wise inventory, use Power BI to model the data, measure sales performance, and present the findings on an interactive, two-page dashboard.

The raw data looks like everyday e-commerce records: who ordered what, from which brand and city tier, what happened to the order, and how much stock is left in each size. The task is to let Power BI turn those records into answers for business and category teams.

<div align="center">

| 🩷 Page | Type | What it holds |
|:--------|:----:|:--------------|
| `SALES OVERVIEW` | Dashboard | 2 KPI cards with MoM text, 3 slicers, 1 donut, 1 column chart, 1 bar chart |
| `PRODUCT ANALYSIS` | Dashboard | 3 charts (inventory, brand revenue, city-tier revenue), a Top 10 table, 2 donuts |

</div>

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 📑 **Two Themed Pages** | Sales Overview and Product Analysis, each with a title banner and a *Data as of* label |
| 🔢 **Live KPI Cards** | Total Orders and Total Revenue (₹ Cr) update with the slicers |
| 📉 **MoM Comparison** | `Orders MoM Text` and `Revenue MoM Text` sit under each KPI card |
| 🎚️ **Slicers** | Brand, Category, and City Tier slicers on the Sales Overview page |
| 🏅 **Top N Filters** | The category chart keeps the **top 6** categories; the product table keeps the **top 10** products |
| 🍩 **Donut Charts** | Orders by City Tier, Order Status split, and SKU share by catalog category |
| 📦 **Inventory View** | Size-wise inventory built from an unpivoted inventory table |
| 💰 **Revenue Views** | Revenue by brand group and by city tier |
| 🏆 **Product Ranking** | Table of Brand, Category, Product, Total Orders, and Total Revenue |
| 🖼️ **Custom Visual Style** | Fluent 2 base theme, icon rail, banner shapes, and light page background `#F4F5FA` |

---

## 🗂️ Project Structure

```
myntra-sales-product-dashboard/
│
├── 📊 myntra_p2.pbix                 Main Power BI report (2 pages)
│   ├── 🛒 SALES OVERVIEW             KPI cards, slicers, category, brand, city-tier donut
│   ├── 🏷️ PRODUCT ANALYSIS           Inventory, brand revenue, city-tier revenue, top products
│   └── 🧮 Data model                 6 tables (orders, catalogs, inventory, calendar, measures)
│
└── 📝 README.md                      Project documentation
```

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[📥 Myntra source data] --> B[🧹 Power Query: load and clean tables]
    B --> C[🧱 Data model: 6 tables]
    C --> D[🧮 DAX measures: measure_tables]
    D --> E[🛒 Sales Overview]
    D --> F[🏷️ Product Analysis]
    E --> G[💡 Insights & Recommendations]
    F --> G

    style A fill:#FFD1DC,stroke:#D81B60,color:#2B0B16
    style B fill:#FFD1DC,stroke:#D81B60,color:#2B0B16
    style C fill:#FF527B,stroke:#9C1040,color:#FFFFFF
    style D fill:#FF527B,stroke:#9C1040,color:#FFFFFF
    style E fill:#D81B60,stroke:#9C1040,color:#FFFFFF
    style F fill:#D81B60,stroke:#9C1040,color:#FFFFFF
    style G fill:#9C1040,stroke:#2B0B16,color:#FFFFFF
```

---

## 🧮 Data Model & Measures

The model brings order records, product details, stock, and dates together, with one table that holds the measures.

### 📋 Tables

| Type | Table | Used for |
|:----:|-------|----------|
| 🟣 Fact | `myntra_Orders_Master` | Orders with Brand Name, Brand Group, Category, Product Name, City Tier, and Order Status |
| 🟣 Fact | `Inventory_Unpivot` | Size-wise inventory (Size and stock values) |
| 🔷 Dimension | `myntra_product_catalog` | Product catalog details |
| 🔷 Dimension | `myntra_web_catalog` | Web catalog with Category and SKU |
| 🔷 Dimension | `Calendar` | Month and date fields for time filtering and MoM comparison |
| ⚙️ Helper | `measure_tables` | Home table for all DAX measures |

<details>
<summary><b>🧮 Click to expand — Measures used by the visuals</b></summary>

<br>

| Group | Measures |
|-------|----------|
| 🛒 **Orders** | `Total Orders`, `Orders MoM Text` |
| 💰 **Revenue** | `Total Revenue`, `Revenue Cr`, `Revenue MoM Text` |
| 📦 **Inventory** | `Total Inventory` |

> [!NOTE]
> The measure names above are the ones used directly by the report's visuals. Any extra helper measures in the model are not listed here.

</details>

---

## 📊 Dashboard Pages

> 👇 Each page below is collapsible — click a title to open it.

<details>
<summary><b>🛒 Page 1 — Sales Overview</b> &nbsp;·&nbsp; <i>how many orders, how much revenue, and from which brands, categories, and city tiers?</i></summary>

<br>

A **1920 × 1080** canvas titled **SALES OVERVIEW**, with a *Data as of 30-Apr-2025* label.

#### 🔢 KPI Cards

| KPI | Value measure | Comparison measure |
|-----|---------------|--------------------|
| TOTAL ORDERS | `Total Orders` | `Orders MoM Text` |
| TOTAL REVENUE | `Revenue Cr` | `Revenue MoM Text` |

#### 📈 Charts

| Chart | Fields | Type |
|-------|--------|:----:|
| Orders by City Tier | `City_Tier` × `Total Orders` | Donut (Tier 1, Tier 2, Tier 3) |
| Orders by Category | `Category` × `Total Orders` (Top 6) | Clustered column |
| Orders by Brand | `Brand Group` × `Total Orders` | Clustered bar |

#### 🎚️ Slicers

`Brand` · `Category` · `City Tier`

#### 🧱 Page Layout

```
┌────────┬──────────────────────────────────────────────────────────┐
│  NAV   │   Logo   │  SALES OVERVIEW banner   │  Data as of date    │
│  RAIL  ├──────────┼───────────────┬───────────────┬───────────────┤
│        │ Brand    │ TOTAL ORDERS  │ TOTAL REVENUE │ Orders by     │
│ icon   │ slicer   │ card + MoM    │ card + MoM    │ City Tier     │
│ rail   ├──────────┼───────────────┴───────────────┤ (donut)       │
│        │ Category │ Orders by Category │ Orders by Brand           │
│        │ slicer   │ (column, Top 6)    │ (bar)                     │
│        ├──────────┤                                                │
│        │ City Tier│                                                │
│        │ slicer   │                                                │
└────────┴──────────┴────────────────────────────────────────────────┘
```

</details>

<details>
<summary><b>🏷️ Page 2 — Product Analysis</b> &nbsp;·&nbsp; <i>what is in stock, which brands and tiers earn the most, and which products lead?</i></summary>

<br>

A **1920 × 1080** canvas titled **PRODUCT ANALYSIS**, with a *Data as of 30-Apr-2025* label.

#### 📈 Charts & Table

| Visual | Fields | Type |
|--------|--------|:----:|
| Catalog SKUs by Category | `myntra_web_catalog[Category]` × `SKU` | Donut |
| Size-wise Inventory | `Inventory_Unpivot[Size]` × `Total Inventory` | Clustered column |
| Brand Performance (Revenue) | `Brand Group` × `Revenue Cr` | Clustered bar |
| City Tier Analysis (Revenue) | `City_Tier` × `Revenue Cr` | Clustered column |
| Top 10 Products by Revenue | `Brand_Name`, `Category`, `Product_Name` × `Total Orders`, `Total Revenue` | Table (Top 10) |
| Order Status Split | `Order_Status` × `Total Orders` | Donut (Delivered, Cancelled, Returned, Shipped) |

#### 🧱 Page Layout

```
┌────────┬──────────────────────────────────────────────────────────┐
│  NAV   │          PRODUCT ANALYSIS banner  │  Data as of date      │
│  RAIL  ├──────────────┬───────────────┬───────────────┬───────────┤
│        │ Catalog SKUs │ Size-wise     │ Brand revenue │ City-tier │
│ icon   │ by category  │ inventory     │ (bar)         │ revenue   │
│ rail   │ (donut)      │ (column)      │               │ (column)  │
│        ├──────────────┴───────────────┼───────────────┴───────────┤
│        │ Top 10 products by revenue   │ Order status split        │
│        │ (table)                      │ (donut)                   │
└────────┴──────────────────────────────┴───────────────────────────┘
```

</details>

---

## 🎨 Theme & Layout

<div align="center">

![FF3F6C](https://img.shields.io/badge/-%23FF3F6C-FF3F6C?style=for-the-badge)
![FF527B](https://img.shields.io/badge/-%23FF527B-FF527B?style=for-the-badge)
![D81B60](https://img.shields.io/badge/-%23D81B60-D81B60?style=for-the-badge)
![FFD1DC](https://img.shields.io/badge/-%23FFD1DC-FFD1DC?style=for-the-badge)
![9C1040](https://img.shields.io/badge/-%239C1040-9C1040?style=for-the-badge)
![F4F5FA](https://img.shields.io/badge/-%23F4F5FA-F4F5FA?style=for-the-badge)

</div>

| Setting | Value |
|---------|-------|
| 🎨 Base theme | Fluent 2 (`Fluent2-CY26SU10`) |
| 🖌️ Page background | `#F4F5FA` |
| 📐 Page size | 1920 × 1080 on both pages, *Fit to page* |
| 🔠 Fonts | Segoe UI Semibold on KPI cards |
| 🧭 Left rail | A 150 px side panel with icon images on both pages |
| 🖼️ Assets | Logo, calendar, graph-bar, 3D cube, boxes, and filter icons |

> [!NOTE]
> The pink colour swatches above are the suggested palette for this README. The report's own colours come from the Fluent 2 base theme plus the formatting set on each visual.

---

## 🛠️ Tech Stack

<div align="center">

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-D81B60?style=flat-square)
![Data Model](https://img.shields.io/badge/Data_Model-6_Tables-FF527B?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-Fluent_2-FF3F6C?style=flat-square)

</div>

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Report and dashboard authoring |
| **Data Modeling** | Orders, catalogs, inventory, calendar, and a measure table |
| **DAX** | Measures for orders, revenue, inventory, and month-over-month text |
| **Visuals** | Card, Slicer, Clustered bar / column, Donut, Table, Text box, Shape, Image |
| **Themes** | Fluent 2 base theme with custom formatting |
| **Interactions** | Slicers, Top N filters, cross-filtering between visuals |

---

## 🚀 Advantages

<div align="center">

| 🔗 End-to-End | ⚡ Interactive | 🧮 Reusable Logic | 🧭 Clear Layout |
|:-:|:-:|:-:|:-:|
| Source tables to data model to two focused pages | Slicers and cross-filtering in a click | Measures live in one table, so every page shares one definition | A fixed icon rail and banner on every page |

| 🏆 Ranked Views | 📉 Trend Aware | 📦 Stock Aware | 🧱 Extensible |
|:-:|:-:|:-:|:-:|
| Top 6 categories and Top 10 products stand out | MoM text shows if a number is improving | Size-wise inventory sits next to sales | Easy to add return, discount, or customer pages |

</div>

---

## 📜 License

This project is licensed under the **MIT License**.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👩‍💻 Author

<div align="center">

### **Vyas Vaidehi**

*Power BI & Data Analytics Learner · India* 🇮🇳

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/)
[![Project File](https://img.shields.io/badge/Project_File-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1McyrfGXL3IV-8yHZdtoWGO_A-f05JmaX/view?usp=sharing)

**Skills:** Power BI · Data Modeling · DAX · Dashboards · Slicers · E-commerce Analytics

</div>

---

## 🙏 Acknowledgements

- [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference
- [DAX Guide](https://dax.guide/) — Function reference
- [SQLBI](https://www.sqlbi.com/) — Data modeling and DAX tutorials
- [Myntra](https://www.myntra.com/) — Brand inspiration for the pink theme
- [Stack Overflow](https://stackoverflow.com/) — Problem-solving support

<br>

<div align="center">

### ⭐ Thank you for visiting! ⭐

*Made with 💗 by **Vyas Vaidehi** — If this project helped you, consider giving it a star*

*Last updated: 30 November 2026*

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=gradient&customColorList=12,19,24&section=footer" alt="footer wave" width="100%">

</div>
