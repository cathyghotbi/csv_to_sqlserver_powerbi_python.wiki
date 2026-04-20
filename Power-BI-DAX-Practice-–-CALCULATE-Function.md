
# 📊 Power BI DAX Practice – CALCULATE Function

## 📌 Project Overview

<img width="637" height="359" alt="{AF2A7E0F-08E3-4F7C-8EAA-BA7D8B509A3B}" src="https://github.com/user-attachments/assets/64a72918-f351-429c-ac4a-69a82a677500" />

This project is designed to practice and understand the **CALCULATE function in DAX** using a sample *Sales* dataset in Power BI.

The focus is on:

* Learning how **filter context works**
* Applying **CALCULATE with single and multiple filters**
* Building **business-relevant measures**
* Structuring a clean **measure table**

---

## 🗂️ Dataset Description

<img width="415" height="144" alt="{BF3F4F26-339A-4FDB-8AC3-D240A97A5684}" src="https://github.com/user-attachments/assets/92918cf5-e1a3-49e6-9324-787e2f60422e" />


The dataset `Sales` contains transactional sales data with the following fields:

| Column Name | Description                                |
| ----------- | ------------------------------------------ |
| OrderID     | Unique identifier for each order           |
| CustomerID  | Customer identifier                        |
| Product     | Product name                               |
| Category    | Product category (Electronics, Furniture)  |
| Quantity    | Number of items sold                       |
| UnitPrice   | Price per unit                             |
| Discount    | Discount applied (if any)                  |
| OrderDate   | Date of order                              |
| Region      | Sales region (Asia, Europe, North America) |

---

## 🧠 Key Concept: CALCULATE

`CALCULATE` is the most important DAX function.

It allows you to:

> Modify the filter context and then evaluate an expression.

Basic syntax:

```
CALCULATE(<expression>, <filter1>, <filter2>, ...)
```

---

## 📏 Base Measure

### 🔹 Total Sales

```
Total Sales All =
SUMX(
    Sales_calculate,
    Sales_calculate[Quantity] * Sales_calculate[UnitPrice]
)
```

This measure calculates total revenue across all data.

---

## 🌍 Measures by Region

### 🔹 Total Sales Europe

```
Total Sales EU =
CALCULATE(
    [Total Sales All],
    Sales_calculate[Region] = "Europe"
)
```

### 🔹 Total Sales Asia

```
Total Sales Asia =
CALCULATE(
    [Total Sales All],
    Sales_calculate[Region] = "Asia"
)
```

### 🔹 Total Sales North America

```
Total Sales NA =
CALCULATE(
    [Total Sales All],
    Sales_calculate[Region] = "North America"
)
```

---

## 🛍️ Measures by Category

### 🔹 Total Sales Electronics

```
Total Sales Electronics =
CALCULATE(
    [Total Sales All],
    Sales_calculate[Category] = "Electronics"
)
```

### 🔹 Total Sales Furniture

```
Total Sales Furniture =
CALCULATE(
    [Total Sales All],
    Sales_calculate[Category] = "Furniture"
)
```

---

## 🔗 Combined Filters

### 🔹 Sales Electronics in Europe

```
Sales El EU =
CALCULATE(
    [Total Sales All],
    Sales_calculate[Category] = "Electronics",
    Sales_calculate[Region] = "Europe"
)
```

This demonstrates how **multiple filters (AND logic)** work inside `CALCULATE`.

---

## ➕ Aggregated Measures

### 🔹 Total Sales Across Regions

```
Total Regions =
[Total Sales NA] + [Total Sales EU] + [Total Sales Asia]
```

### 🔹 Total Sales by Category Combined

```
Total El plus Total Fur =
[Total Sales Electronics] + [Total Sales Furniture]
```

---

## 📊 Dashboard Features

The report includes:

* KPI cards for total sales by region and category
* Bar charts comparing **category vs region**
* Filter panel (Region slicer)
* Clean measure organization using a **dedicated measure table**

---

## 🧩 Key Learnings

* `CALCULATE` **changes filter context**
* Filters inside `CALCULATE` override existing filters
* Multiple filters behave as **AND conditions**
* Measures can be reused to build more complex logic
* Separating measures into a **measure table improves model organization**

---

## 🚀 Future Improvements

* Add **percentage of total measures**
* Implement **time intelligence (YTD, MTD)**
* Use **REMOVEFILTERS / ALL**
* Create **dynamic measures using slicers**
* Introduce **customer-level analysis**

---

## 📎 Notes

This project is intended for **learning and practice purposes**, progressing from beginner to intermediate DAX concepts.

---
