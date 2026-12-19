# Adidas Sales Analysis | Excel Dashboard

> **Main file:** [Adidas US Sales Datasets.xlsx](Adidas%20US%20Sales%20Datasets.xlsx) contains the dataset, pivot tables and the Excel dashboard. This README gives a summary of the project.

## Dashboard Preview

<img src="1.Adidas%20Sales%20Dashboard.jpg" alt="Adidas Sales Dashboard" width="900">

## 1. Purpose of the Analysis

This project analyzes Adidas sales data in the United States from **January 2020 to December 2021**. The goal is to understand the company's overall sales performance, financial performance, and how retailers and regions perform. The analysis was done in **Excel** using Pivot Tables, charts, slicers and an interactive dashboard.

The analysis answers these questions:

- How many orders did Adidas complete, and were there more orders in 2021 than in 2020?
- How much revenue did Adidas generate from sales?
- Is the brand making a profit or a loss?
- Is the return enough to cover the operating cost?
- Is Adidas efficient in all the regions where it operates?
- Which retailers are profitable for the company?

---

## 2. Dataset Description

The dataset contains purchase records from retailers across different regions, product types and sales methods.

| Column | Description |
| --- | --- |
| Retailer | Six retailers |
| Retailer ID | Unique ID assigned to each retailer |
| Invoice Date | January 1, 2020 to December 31, 2021 |
| Region | 5 regions |
| State | 49 states |
| City | 52 cities |
| Product | Six product types (men's and women's street footwear, athletic footwear and apparel) |
| Price Per Unit | Price of one unit of a product |
| Units Sold | Number of units sold |
| Total Sales | Amount generated from selling units |
| Operating Profit | Amount left after paying operating expenses |
| Operating Margin | Return on sales |
| Sales Method | In-store, Online or Outlet |

**Calculated field:** Operating cost was calculated manually as `Total Sales - Operating Profit`, so that sales could be compared against operating cost.

---

## 3. Dashboard and Key Results

### 3.1 What the dashboard shows

| Dashboard Section | What it shows |
| --- | --- |
| KPI cards | Total Orders (9,648), Revenue Generated ($899.90M), Total Operating Cost ($567.77M), Total Profit ($332.13M), Profit Margin (36.91%) |
| Top Selling Items | Units sold by product (bar chart) |
| Sales vs Operating Cost | Monthly sales compared with operating cost (combo chart) |
| Regional Performance | Total revenue and operating profit by region (stacked column chart) |
| Profitability of Retailers | Operating profit by retailer (pie chart) |
| Avg Operating Margin by Mode of Sales | In-store, Online and Outlet margins (doughnut chart) |
| Slicers | Filter the whole dashboard by year and quarter |

### 3.2 Slicers

Slicers allow the dashboard to be filtered by year (2020, 2021) and quarter (Qtr1 to Qtr4).

<img src="2.Slicers%20of%20Adidas%20Dashboard.jpg" alt="Slicers of Adidas Dashboard" width="400">

### 3.3 Pivot Tables

The pivot tables are the base of every chart and KPI card in the dashboard.

<img src="3.Pivot%20Table.jpg" alt="Pivot Table" width="900">

**Total orders by year**

| Year | Orders |
| --- | --- |
| 2020 | 1,302 |
| 2021 | 8,346 |
| Total | 9,648 |

**Top selling items (units sold)**

| Product | Units Sold |
| --- | --- |
| Men's Street Footwear | 593,320 |
| Men's Athletic Footwear | 435,526 |
| Women's Apparel | 433,827 |
| Women's Street Footwear | 392,269 |
| Women's Athletic Footwear | 317,236 |
| Men's Apparel | 306,683 |
| Total | 2,478,861 |

**Regional performance**

| Region | Total Revenue | Operating Profit |
| --- | --- | --- |
| Midwest | $135.80M | $52.81M |
| Northeast | $186.32M | $68.02M |
| South | $144.66M | $61.14M |
| Southeast | $163.17M | $60.56M |
| West | $269.94M | $89.61M |

**Profitability of retailers (operating profit)**

| Retailer | Operating Profit |
| --- | --- |
| West Gear | $85.67M |
| Foot Locker | $80.72M |
| Sports Direct | $74.33M |
| Kohl's | $36.81M |
| Amazon | $28.82M |
| Walmart | $25.78M |

**Average operating margin by sales method**

| Sales Method | Average Operating Margin |
| --- | --- |
| In-store | 36% |
| Online | 46% |
| Outlet | 39% |

**Key performance indicators**

| Metric | 2020 | 2021 | Total (2020-2021) |
| --- | --- | --- | --- |
| Number of orders | 1,302 | 8,346 | 9,648 |
| Revenue | $182.08M | $717.82M | $899.90M |
| Operating profit | $63.38M | $268.76M | $332.13M |
| Operating cost | - | - | $567.77M |
| Profit margin | - | - | 36.91% |

---

## 4. Key Findings

**Sales and profit**

- Adidas completed 9,648 orders and generated $899.90M in sales from 2,478,861 units.
- Orders grew from 1,302 in 2020 to 8,346 in 2021, and profit grew from $63.38M to $268.76M.
- Total profit was $332.13M, a profit margin of 36.91%. For every dollar of sales, Adidas keeps about $0.37 in profit.
- Sales covered the operating cost consistently. Sales peaked in July and December.

**Products**

- Men's street footwear was the top-selling item in every quarter of both years.
- Footwear sells better than apparel. Women's apparel performs better than men's apparel.

**Regions**

- Adidas began in the Northeast and West regions in early 2020, and by the end of 2021 it covered five regions and 52 cities.
- The West region earned the highest revenue ($269.94M) and the highest profit ($89.61M).
- Every region earned a positive profit after operating costs.

**Retailers**

- West Gear earned the most profit ($85.67M), followed by Foot Locker ($80.72M). Walmart earned the least ($25.78M).
- Specialty sports retailers (Foot Locker, Sports Direct, West Gear) are more profitable than superstore retailers (Amazon, Walmart, Kohl's).

**Sales channels**

- Online sales have the highest average operating margin (46%), followed by outlet (39%) and in-store (36%).

---

## 5. Recommendations

- Make agreements with more specialty sports retailers to promote products.
- Grow the online sales channel, since it is the most profitable.
- Keep monitoring operating costs closely to improve profit further.

---

## 6. Tools and Techniques

**Excel**

- Pivot Tables and Pivot Charts
- Slicers for interactive filtering
- Calculated fields (operating cost)
- Combo, stacked column, pie and doughnut charts
- KPI cards and dashboard design

---

## 7. Files in This Repository

| File | Description |
| --- | --- |
| `Adidas US Sales Datasets.xlsx` | **Main file.** Dataset, pivot tables and Excel dashboard |
| `1.Adidas Sales Dashboard.jpg` | Dashboard screenshot |
| `2.Slicers of Adidas Dashboard.jpg` | Slicers screenshot |
| `3.Pivot Table.jpg` | Pivot table screenshot |
