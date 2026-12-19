# Adidas Sales Analysis | Excel Dashboard

> **Main deliverable:** [Adidas Sales Analysis Report (PDF)](252000706-Adidas%20Sales%20Analysis%20Report.pdf) contains the complete analysis, insights and conclusions. This README gives a summary of the project.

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

### 3.1 Adidas Sales Dashboard

The interactive dashboard shows key performance indicators, top-selling items, sales versus operating cost, regional performance, retailer profitability and operating margin by sales method.

<img src="1.Adidas%20Sales%20Dashboard.jpg" alt="Adidas Sales Dashboard" width="800">

### 3.2 Slicers

Slicers allow the dashboard to be filtered, for example by year and quarter.

<img src="2.Slicers%20of%20Adidas%20Dashboard.jpg" alt="Slicers of Adidas Dashboard" width="500">

### 3.3 Pivot Tables

The pivot tables are the base of the charts used in the dashboard.

<img src="3.Pivot%20Table.jpg" alt="Pivot Table" width="800">

### Key performance indicators

| Metric | 2020 | 2021 | Total (2020-2021) |
| --- | --- | --- | --- |
| Number of orders | 1,302 | 8,346 | 9,648 |
| Revenue | $182.08M | $717.82M | $899.90M |
| Operating profit | $63.38M | $268.76M | $332.13M |
| Units sold | - | - | 2,478,861 |
| Operating cost | - | - | $567.77M |
| Profit margin | - | - | 36.91% |

### Chart types used in the dashboard

| Chart | Purpose |
| --- | --- |
| Bar chart | Top-selling items by units sold |
| Combo chart (column and line) | Compare sales revenue with operating cost |
| Clustered column chart | Regional sales and profit |
| Pie chart | Profitability of the six retailers |
| Doughnut chart | Average operating margin by sales method |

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
- The West region earned the highest profit, $89.61M.
- Every region earned a positive profit after operating costs.

**Retailers**

- West Gear earned the most profit ($85.67M), followed by Footlocker ($80.72M). Walmart earned the least ($25.78M).
- Specialty sports retailers (Footlocker, Sports Direct, West Gear) are more profitable than superstore retailers (Amazon, Walmart, Kohl's).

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
- Combo, clustered column, pie and doughnut charts
- KPI cards and dashboard design

---

## 7. Files in This Repository

| File | Description |
| --- | --- |
| `252000706-Adidas Sales Analysis Report.pdf` | **Main deliverable.** Full analysis report |
| `Adidas US Sales Datasets.xlsx` | Dataset, pivot tables and Excel dashboard |
| `1.Adidas Sales Dashboard.jpg` | Dashboard screenshot |
| `2.Slicers of Adidas Dashboard.jpg` | Slicers screenshot |
| `3.Pivot Table.jpg` | Pivot table screenshot |
