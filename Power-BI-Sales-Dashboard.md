
# 📊 Power BI Sales Dashboard – README

## 📁 Project Overview

This Power BI report analyzes a transactional sales dataset (sourced from SQL format) containing order-level details such as customers, products, pricing, discounts, and regions. The dashboard provides key business insights including sales performance, customer distribution, and regional comparisons.

---

## 🧾 Dataset Description

<img width="455" height="378" alt="{00609C42-4471-473B-AB29-1D92699C7C17}" src="https://github.com/user-attachments/assets/c41e3630-1539-40bf-9608-d863e33f42b0" />


The dataset includes the following columns:

| Column Name | Description                                |
| ----------- | ------------------------------------------ |
| OrderID     | Unique identifier for each order           |
| CustomerID  | Unique customer identifier                 |
| Product     | Product name                               |
| Category    | Product category (Electronics, Furniture)  |
| Quantity    | Number of units purchased                  |
| UnitPrice   | Price per unit                             |
| Discount    | Discount applied (nullable)                |
| OrderDate   | Date of purchase                           |
| Region      | Sales region (Europe, Asia, North America) |

---

## 📐 Data Model Notes

* The dataset is a **single fact table** (`Sales`)
* Measures are created using **DAX (Data Analysis Expressions)**
* Null values exist in the `Discount` column and are handled via measures


---

## Screen shot of the project

<img width="657" height="364" alt="{217EF32B-0F68-42E2-B321-AC370F55E3C7}" src="https://github.com/user-attachments/assets/df72a2a5-7040-4bbd-b36f-a655c99f1957" />


---

## 📊 Measures Explained (DAX)

### 1. Total Quantity

```DAX
Total Quantity = SUM(Sales[Quantity])
```

* Calculates total units sold across all transactions
* Used for volume analysis

---

### 2. Total Sales Amount

```DAX
Total Sales Amount = 
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitPrice] * (1 - Sales[Discount])
)
```

* Computes revenue after applying discount
* Uses `SUMX` to iterate row-by-row
* Handles row-level calculations dynamically

---

### 3. Average Unit Price

```DAX
Average Unit Price = AVERAGE(Sales[UnitPrice])
```

* Shows pricing trends across products

---

### 4. Order Count

```DAX
Order Count = COUNTROWS(Sales)
```

* Counts total number of transactions

---

### 5. Distinct Customers

```DAX
Distinct Customers = DISTINCTCOUNT(Sales[CustomerID])
```

* Measures unique customers
* Useful for customer reach analysis

---

### 6. Blank Discounts

```DAX
Blank Discounts = COUNTBLANK(Sales[Discount])
```

* Identifies missing discount values
* Helps assess data quality issues

---

### 7. Max Unit Price

```DAX
Max Unit Price = MAX(Sales[UnitPrice])
```

* Highest product price in dataset

---

### 8. Min Quantity

```DAX
Min Quantity = MIN(Sales[Quantity])
```

* Smallest order size

---

### 9. Average Sales per Region

```DAX
Average Sales per Region =
AVERAGEX(
    VALUES(Sales[Region]),
    [Total Sales Amount]
)
```

* Calculates average revenue across regions
* Iterates through each region

---

### 10. Sales Europe Only

```DAX
Sales Europe Only =
CALCULATE(
    [Total Sales Amount],
    Sales[Region] = "Europe"
)
```

* Filters revenue specifically for Europe
* Demonstrates context filtering

---

## 📈 Visuals Breakdown

### 🔹 KPI Cards

Displayed at the top for quick insights:

* Total Sales Quantity
* Total Sales Amount
* Average Unit Price
* Order Count
* Distinct Customers
* Blank Discounts
* Max Unit Price
* Min Quantity
* Average Sales per Region
* Sales Europe

👉 Purpose:

* Provide a **high-level summary**
* Enable quick decision-making

---

### 🔹 Bar Chart – *Sum of Quantity by Region*

<img width="622" height="355" alt="{92A2AD3A-0578-4A63-BD5A-2ED62337615B}" src="https://github.com/user-attachments/assets/5f8b0d1e-e437-4669-b42e-0d9f963e7016" />

* X-axis: Region
* Y-axis: Total Quantity

👉 Insight:

* Compares product demand across regions
* Europe shows highest volume

---

### 🔹 Stacked Column Chart – *Quantity by Category and Region*

* Axis: Category
* Legend: Region
* Value: Quantity

👉 Insight:

* Shows how categories perform in each region
* Helps identify regional preferences

---

### 🔹 Bar Chart – *Average Sales per Region*

* X-axis: Average Sales
* Y-axis: Region

👉 Insight:

* Highlights revenue efficiency per region
* Useful for performance benchmarking

---

### 🔹 Bar Chart – *Max Unit Price by Category*

* Axis: Category
* Value: Max Unit Price

👉 Insight:

* Identifies highest priced category items
* Electronics typically lead pricing

---

### 🔹 Pie Chart – *Distinct Customers by Region*

* Legend: Region
* Values: Distinct Customers

👉 Insight:

* Visualizes customer distribution
* Helps understand market penetration

---

### 🔹 Slicers (Filters)

* Region
* Category

👉 Purpose:

* Enable interactive filtering
* Allows users to drill down into specific segments

---

### 🔹 Measures Table (Reference Panel)

* Displays:

  * Measure Name
  * DAX Formula

👉 Purpose:

* Documentation within report
* Improves transparency and learning

---

## ⚙️ Key Insights from Dashboard

* Europe contributes the highest sales volume and revenue
* Electronics dominate both quantity and pricing
* Some transactions have missing discounts (data quality concern)
* Customer distribution is uneven across regions

---

## 🚀 How to Use

1. Load dataset into Power BI
2. Create measures using DAX provided above
3. Build visuals using fields and measures
4. Use slicers to explore insights interactively

---

## 📌 Future Enhancements

* Add time-based analysis (monthly trends)
* Introduce profit calculation
* Create customer segmentation (RFM analysis)
* Handle null discounts using default values

---

## 🧠 Conclusion

This dashboard demonstrates how to transform raw transactional data into meaningful business insights using Power BI. It highlights key analytical techniques such as DAX measures, filtering, aggregation, and interactive visualizations.

---
