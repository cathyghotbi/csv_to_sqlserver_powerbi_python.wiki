Hands-on practice exercises with the GPT on dataset below on Power BI cleaning topics 
---

# 🧠 Your Dataset (context)

<img width="417" height="144" alt="{5C1C21C9-C04F-43B5-97A4-22A4E07DFC33}" src="https://github.com/user-attachments/assets/c842f4cb-5127-469d-9572-9c7ef4399b59" />

You have:

* Orders table (OrderID, CustomerID, Product, Category, Quantity, UnitPrice, Discount, OrderDate, Region)
* Issues already visible:

  * `NULL` in Discount
  * Mixed discount formats (0 vs 0.05 etc.)
  * Repeated customers/products
  * No calculated fields (Revenue)

---

# 🔥 PRACTICE EXERCISES (by module topics)

## 1. 🧹 Resolve data quality issues

*(Nulls, inconsistencies, errors)*

**Tasks:**

1. Replace `NULL` in Discount:

   * Option A: Replace with `0`
   * Option B: Replace with **average discount per category**

<img width="743" height="207" alt="{CC5BBFBB-E96F-4447-A8B2-C5FF601E0E39}" src="https://github.com/user-attachments/assets/aac5393c-971e-482e-bcad-c968cc8d8843" />

<img width="759" height="277" alt="{E686EBBB-BD9A-4EAD-A8BB-49CA31DEDB7B}" src="https://github.com/user-attachments/assets/1747cf23-d269-4f9b-ae2b-deca3d13fdc2" />

<img width="761" height="233" alt="{341D167E-12B1-45F0-B613-2552B8D3A0B3}" src="https://github.com/user-attachments/assets/1a1d9902-0e46-4521-a5c1-34dbbaca466c" />


2. Identify inconsistent values:

   * Are all Regions consistent? (e.g., "Europe", "Asia", "North America")
   * Standardize text (no extra spaces)

3. Detect duplicates:

   * Check if `OrderID` is unique
   * If not → remove duplicates

<img width="224" height="202" alt="{6C7CB4B5-B1B2-4709-AEC1-52407B643527}" src="https://github.com/user-attachments/assets/ea9121bc-72bb-40c3-ac95-0dbe04e22ab6" />

👉 Bonus:

* Create a column: `IsDiscountMissing` (TRUE/FALSE)

<img width="754" height="315" alt="{A7C7D0F7-07BD-4136-9804-A3688192751F}" src="https://github.com/user-attachments/assets/8323d604-1697-469a-adc1-e85458788566" />

---

## 2. 🔁 Replace values (data cleaning)

*(User-friendly replacements)*

**Tasks:**

1. Replace Category names:

   * "Electronics" → "Tech"
   * "Furniture" → "Home"

<img width="761" height="238" alt="{982F28D1-82C6-4941-B715-6C7DAE132117}" src="https://github.com/user-attachments/assets/483305c5-5fcb-4dab-8fe8-fd86628e527a" />

2. Standardize Region:

   * "North America" → "NA"

3. Replace Discount:

   * Convert `0` → `0.00`
   * Ensure all values are decimal format




---

## 3. 📊 Profile your data

<img width="834" height="392" alt="{6D6780FC-AB27-4B29-A74C-668C9D0CC82A}" src="https://github.com/user-attachments/assets/e8eb5e7b-136d-4327-a524-65f4c6bee55f" />

*(Column quality, distribution, profiling)*

**Tasks in Power Query:**

1. Enable:

   * Column Quality
   * Column Distribution
   * Column Profile

2. Answer:

   * Which column has most unique values?
   * Which column has nulls?
   * Which product sells most frequently?

👉 Bonus:

* Identify outliers:

  * Highest UnitPrice?
  * Highest Quantity?

<img width="847" height="422" alt="{71D823A7-2BD0-4C65-B78C-DC45786588F3}" src="https://github.com/user-attachments/assets/6edc0a6c-6af1-46ae-b060-095270db4195" />



---

## 4. 🔢 Change data types

*(Critical step — often tested)*

**Tasks:**
Set correct data types:

* OrderID → Whole Number
* CustomerID → Text
* Product → Text
* Quantity → Whole Number
* UnitPrice → Decimal
* Discount → Decimal
* OrderDate → Date

👉 Error practice:

* Intentionally change `OrderDate` to Text → fix it back

---

## 5. 🧱 Shape the data (transform structure)

### A. Add calculated columns

**Tasks:**

1. Create:

   * `TotalPrice = Quantity * UnitPrice`
   * `DiscountAmount = TotalPrice * Discount`
   * `FinalPrice = TotalPrice - DiscountAmount`

<img width="841" height="361" alt="{3F09E1E8-4F44-4240-AD91-0E45C4A98E36}" src="https://github.com/user-attachments/assets/75b32036-f79b-4b37-8ded-bebbe7e389f9" />

---

### B. Split / merge columns

**Tasks:**

1. Split `OrderDate` into:

   * Year
   * Month
   * Day

<img width="847" height="422" alt="{A2B594DC-439B-46ED-B5C4-EDB049E6E16D}" src="https://github.com/user-attachments/assets/b2c1b0a9-868c-4db4-b4af-00c9c6b3aa74" />

2. Create new column:

   * `CustomerRegion = CustomerID + "-" + Region`

---

### C. Group data

**Tasks:**
Group by:

* Product → total sales (FinalPrice)
* Region → total orders

<img width="853" height="385" alt="{183F13DE-9542-49C3-A666-6A1B8B200B47}" src="https://github.com/user-attachments/assets/00920569-19d1-4ad1-a758-13a2109ffb7a" />

<img width="574" height="176" alt="{6288EE52-3084-4AF1-BFCF-69F7AEDEBB07}" src="https://github.com/user-attachments/assets/638ad553-d9e9-4f29-8fbf-5fe21f09ff36" />

---

### D. Pivot / Unpivot

**Tasks:**

<img width="840" height="421" alt="{EAEB1D84-6534-4E2A-982B-7DA97A07C341}" src="https://github.com/user-attachments/assets/dcb96f57-7902-4861-90ac-6837bef29feb" />

<img width="847" height="327" alt="{816A66D7-0ED7-401F-B710-2CFD4CF4E911}" src="https://github.com/user-attachments/assets/e81685b5-a73e-49dc-be62-b10a930fc431" />

<img width="847" height="331" alt="{BBF4977A-6D38-4D96-B595-51E74924C6F5}" src="https://github.com/user-attachments/assets/ba4be259-b650-4958-be9b-94f9d77e2c73" />


1. Pivot:

   * Show total Quantity per Category per Region

2. Unpivot:

   * Convert Quantity, UnitPrice into attribute-value format

---

## 6. 🔗 Combine queries (advanced)

Create **2 new tables manually**:

### Table A: Customers

| CustomerID | CustomerName |
| ---------- | ------------ |
| C001       | John         |
| C002       | Mary         |

### Table B: Regions info

| Region | CountryGroup |
| ------ | ------------ |
| Europe | EU           |
| Asia   | APAC         |

**Tasks:**

1. Merge Orders with Customers
2. Merge Orders with Region table
3. Expand columns

👉 Bonus:

* Try **Append Queries**:

  * Duplicate your dataset → append it → observe results

---

## 7. 🏷️ Rename & organize

*(Best practices)*

**Tasks:**

1. Rename columns:

   * UnitPrice → Unit Price ($)
   * OrderDate → Order Date

2. Rename query:

   * "Orders_Raw" → "FactSales"

3. Reorder columns logically

---

## 8. ⚙️ Advanced Editor (M code)

**Tasks:**

1. Open Advanced Editor

2. Find step:

   * `Changed Type`

3. Modify:

   * Force Discount default = 0 using M code

👉 Bonus challenge:

* Add custom column in M:

```m
= [Quantity] * [UnitPrice] * (1 - [Discount])
```

---

## 9. 🎯 Real-world mini project (combine everything)

**Goal: Clean + Model + Insight**

**Steps:**

1. Clean dataset fully
2. Create measures:

   * Total Revenue
   * Avg Discount
3. Build visuals:

   * Sales by Region
   * Sales by Product
   * Discount impact

---

# 💡 Pro tips (from real users)

From Power BI practitioners:

> “Fix types first… then trim text… check blanks vs nulls.” ([Reddit][2])

👉 This is exactly how you should approach your dataset.

---


## How to for some of the steps:

## How to create `IsDiscountMissing` in a couple of ways depending on whether you're working in **Power Query** or using **DAX**.

# 🧹 Option 1: Power Query (Recommended for cleaning stage)

### Steps:

1. Go to **Transform Data** (Power Query)
2. Select your table
3. Go to **Add Column** → **Custom Column**
4. Use this formula:

```m
if [Discount] = null then true else false
```

5. Name the column: `IsDiscountMissing`

### 🔁 Alternative (shorter):

```m
[Discount] = null
```

👉 This works because Power Query returns TRUE/FALSE directly.

---

# ⚠️ Important note (Power Query logic)

In Power Query:

* You must use `= null` (not `IS NULL`)
* This is different from SQL

---

# 📊 Option 2: DAX (if you prefer model-level)

Go to **Data view → New column**:

```DAX
IsDiscountMissing = ISBLANK([Discount])
```

---

# 🧠 When to use which?

* Use **Power Query** → if you're *cleaning data*
* Use **DAX** → if you're *analyzing or reporting*

👉 In your case (following the module), **Power Query is the correct choice**

---

# 🔥 Bonus improvement (more realistic logic)

Sometimes you want to flag both:

* NULL
* AND zero discount (if business considers it “missing”)

### Power Query:

```m
if [Discount] = null or [Discount] = 0 then true else false
```

### DAX:

```DAX
IsDiscountMissing = IF(ISBLANK([Discount]) || [Discount] = 0, TRUE(), FALSE())
```

---

# ✅ Expected result (from your dataset)

| Product | Discount | IsDiscountMissing      |
| ------- | -------- | ---------------------- |
| Chair   | NULL     | TRUE                   |
| Mouse   | 0        | (depends on your rule) |
| Laptop  | 0.1      | FALSE                  |

---


# Here’s exactly how to replace values in **Power BI (Power Query)**—step by step, with the *why* behind each action so it sticks.

# 🧹 1. Replace Category names

**Goal:**

* "Electronics" → "Tech"
* "Furniture" → "Home"

### Steps:

1. Go to **Home → Transform Data**
2. Select the **Category** column
3. Go to **Transform → Replace Values**
4. Do this twice:

**First replacement:**

* Value to find: `Electronics`
* Replace with: `Tech`

**Second replacement:**

* Value to find: `Furniture`
* Replace with: `Home`

---

### ⚡ Faster way (single step using M code):

Open **Advanced Editor** and add:

```m id="cat_replace"
= Table.ReplaceValue(#"Previous Step","Electronics","Tech",Replacer.ReplaceText,{"Category"})
```

Then repeat for Furniture.

---

# 🌍 2. Standardize Region

**Goal:**

* "North America" → "NA"

### Steps:

1. Select **Region** column
2. Go to **Transform → Replace Values**
3. Enter:

   * Find: `North America`
   * Replace: `NA`

---

### 💡 Optional (clean text first — best practice)

Before replacing:

* Transform → Format → **Trim**
* Transform → Format → **Clean**

This avoids hidden spaces breaking your replacement.

---

# 💰 3. Fix Discount column

## ✅ Step A: Ensure decimal format

1. Select **Discount**
2. Go to **Transform → Data Type → Decimal Number**

---

## ✅ Step B: Convert `0` → `0.00`

Good news:
👉 If the column is **Decimal**, Power BI already treats `0` as `0.00`

But if you want to explicitly replace:

1. Transform → Replace Values
2. Find: `0`
3. Replace with: `0.00`

---

## ⚠️ Important concept

* `0` and `0.00` are **the same value**
* Formatting (0.00) is controlled in **Report view**, not Power Query

---

## 🎯 Step C: Format in report (visual fix)

1. Go to **Data view**
2. Select **Discount**
3. In top ribbon:

   * Set **Format → Decimal Number**
   * Set **Decimal Places = 2**

---

# 🔥 Bonus (recommended clean version)

Instead of replacing 0 → 0.00, do this:

### Replace NULL → 0

In Power Query:

* Select Discount → Replace Values
* Find: `null`
* Replace: `0`

Then:

* Set Data Type → Decimal

👉 Now your column is:

* Clean
* Consistent
* Ready for calculations

---

# ✅ Final expected result

| Category | Region | Discount |
| -------- | ------ | -------- |
| Tech     | Europe | 0.10     |
| Tech     | Europe | 0.00     |
| Home     | NA     | 0.00     |

---

# 🚀 Pro tip (real-world)

Instead of many replace steps, pros often use:

* **Conditional Column** (for logic-based cleaning)
* **Reference tables** (for scalable mapping)

---

**data profiling** in Power BI is one of the fastest ways to *spot problems before they break your model*. Here’s exactly how to do it using your dataset.

---

# 📊 3. Profile Your Data (Power Query)

## ✅ Step 1: Open Power Query

* Go to **Home → Transform Data**

---

## ✅ Step 2: Turn on profiling features

In the top ribbon:

### Enable these 3 options:

* ✔️ **Column Quality**
* ✔️ **Column Distribution**
* ✔️ **Column Profile**

You’ll find them under:
👉 **View tab**

---

# 🔍 What each one does (and how to use it)

## 1. Column Quality (data health check)

Shows:

* ✅ Valid values
* ⚠️ Errors
* ❌ Empty (nulls)

### 👉 What to check in your dataset:

* **Discount column**

  * You should see 1 empty (NULL)
* Make sure no unexpected errors exist

---

## 2. Column Distribution (patterns & uniqueness)

Shows:

* Distinct values count
* Frequency of values

### 👉 Use it to answer:

* Which **Product appears most?**
* How many **unique customers**?
* Are there duplicate values?

---

## 3. Column Profile (deep analysis)

Click a column → see detailed stats below:

For example:

### Select **UnitPrice**

You’ll see:

* Min: 25
* Max: 1200
* Average
* Distribution chart

---

# 🧠 Practice Tasks (do these)

## 🔹 Task 1: Find missing data

* Which column has nulls?
  👉 Answer: `Discount`

---

## 🔹 Task 2: Detect outliers

Check:

* **UnitPrice**
* **Quantity**

👉 Questions:

* Highest price? (Laptop = 1200)
* Highest quantity? (Phone = 5)

---

## 🔹 Task 3: Cardinality check

* Which column has the most unique values?

Likely:

* OrderID (should be unique)

---

## 🔹 Task 4: Frequency analysis

* Which **Region appears most?**
* Which **Category dominates?**

---

# ⚙️ Important setting (very useful)

At bottom of Power Query:

👉 Change:

* **Column profiling based on top 1000 rows**
  ➡️ to
* **Based on entire dataset**

---

# 🚨 Common mistakes to watch for

* Thinking `0` = null ❌
* Ignoring column errors ❌
* Not checking text inconsistencies (e.g., "Europe " vs "Europe")

---

# 🔥 Pro-level insights

Use profiling to decide:

* Where to **clean**
* Where to **replace values**
* Where to **create reference tables**

---

# ✅ What you should conclude from your dataset

After profiling, you should know:

* Discount has missing values
* No major errors (assuming clean import)
* Product prices vary widely (possible outliers)
* Categories are limited (good for dimension table)

---



You’ve got two correct ways to create
`TotalPrice = Quantity * UnitPrice`—but since you’re following the **data cleaning module**, the **expected approach is Power Query**.

---

# 🧱 ✅ Method 1: Power Query (recommended)

### Steps:

1. Go to **Home → Transform Data**
2. In Power Query, select your table
3. Go to **Add Column → Custom Column**
4. Enter:

```m id="tp1"
[Quantity] * [UnitPrice]
```

5. Name it: `TotalPrice`
6. Click **OK**

---

### ✅ Important:

* Make sure:

  * `Quantity` = Whole Number
  * `UnitPrice` = Decimal Number

👉 Otherwise calculation may fail or return wrong values

---

# ⚡ Faster method (no formula typing)

1. Select **Quantity**
2. Hold **Ctrl** and select **UnitPrice**
3. Go to:

   * **Add Column → Standard → Multiply**

👉 Power BI will auto-create `TotalPrice`

---

# 📊 Method 2: DAX (less preferred for cleaning)

If you want it in the data model:

1. Go to **Data view**
2. Click **New Column**
3. Enter:

```DAX id="tp2"
TotalPrice = [Quantity] * [UnitPrice]
```

---

# 🧠 Which one should you use?

| Method      | When to use              |
| ----------- | ------------------------ |
| Power Query | Data preparation ✅       |
| DAX         | Reporting / dynamic calc |

👉 For your exercise → **use Power Query**

---

# 🔍 Expected result (from your dataset)

| Product | Quantity | UnitPrice | TotalPrice |
| ------- | -------- | --------- | ---------- |
| Laptop  | 1        | 1200      | 1200       |
| Phone   | 2        | 800       | 1600       |
| Chair   | 4        | 150       | 600        |

---

# 🚨 Common mistakes

* ❌ Column is text → multiplication fails
* ❌ Using DAX when cleaning → bad practice
* ❌ Forgetting to rename column

---

# 🔥 Next logical step

After this, you should create:

* `DiscountAmount`
* `FinalPrice`


---


   

You can split `OrderDate` into **Year, Month, and Day** in Power BI using **Power Query (recommended for your cleaning module)**.

---

# 📅 ✅ Method 1: Power Query (BEST WAY)

## 🔹 Step-by-step

### 1. Open Power Query

* Go to **Home → Transform Data**

---

### 2. Make sure data type is correct

* Select `OrderDate`
* Set type to **Date** (important)

👉 If it’s Text, convert first:

* Transform → Data Type → Date

---

## 🧱 3. Extract Year

* Select `OrderDate`
* Go to:
  **Add Column → Date → Year → Year**

✔ This creates a new column: `Year`

---

## 🧱 4. Extract Month

* Select `OrderDate`
* Go to:
  **Add Column → Date → Month → Month**

✔ Creates: `Month (number 1–12)`

👉 OR better option:

* **Month Name** → January, February, etc.

---

## 🧱 5. Extract Day

* Select `OrderDate`
* Go to:
  **Add Column → Date → Day → Day**

✔ Creates: `Day`

---

# ⚡ Final result

| OrderDate  | Year | Month | Day |
| ---------- | ---- | ----- | --- |
| 2024-01-15 | 2024 | 1     | 15  |

---

# 🔥 Bonus (more realistic model)

Instead of splitting manually, pros often use:

## 📊 “Date hierarchy”

Power BI automatically creates:

* Year
* Quarter
* Month
* Day

👉 In visuals, just use `OrderDate` → drill down

---

# 🧠 Advanced option (single custom column)

If you want all in one step:

### Add Column → Custom Column:

```m id="date_split"
Date.Year([OrderDate])
```

For month:

```m id="date_month"
Date.Month([OrderDate])
```

For day:

```m id="date_day"
Date.Day([OrderDate])
```

---

# ⚠️ Common mistakes

* ❌ Using Text type for date → breaks everything
* ❌ Using DAX for cleaning → not ideal
* ❌ Forgetting to ensure correct date format

---

# 🚀 tip
> “How do you handle date fields in Power BI?”

* Convert to Date type in Power Query
* Extract Year/Month/Day if needed
* Prefer using Date hierarchy for reporting
* Create separate Date table for advanced models


---

**Group By** is basically how you turn raw transaction data into summary tables.

# 📊 1. Product → Total Sales (FinalPrice)

## 🎯 Goal:

Get total revenue per product.

Example output:

| Product | Total Sales |
| ------- | ----------- |
| Laptop  | 5000        |
| Phone   | 3200        |

---

## 🧱 Steps (Power Query)

### 1. Open Power Query

* Home → Transform Data

---

### 2. Select table

Make sure you already have:

* `Product`
* `FinalPrice` (or TotalPrice after discount)

---

### 3. Group By

Go to:
👉 **Home → Group By**

---

### 4. Configure settings

Click **Advanced** (important)

Set:

* **Group by:** `Product`
* **New column name:** `Total Sales`
* **Operation:** `Sum`
* **Column:** `FinalPrice`

---

### 5. Click OK

✔ You now have total sales per product.

---

# 🌍 2. Region → Total Orders

## 🎯 Goal:

Count how many orders per region.

Example:

| Region | Total Orders |
| ------ | ------------ |
| NA     | 120          |
| Europe | 90           |

---

## 🧱 Steps

### 1. Select table again

---

### 2. Group By

Go to:
👉 Home → Group By

---

### 3. Configure

Set:

* **Group by:** `Region`
* **New column name:** `Total Orders`
* **Operation:** `Count Rows`

---

### 4. Click OK

✔ Now you get number of orders per region.

---

# 🔥 Important concept (interview gold)

## Difference between Sum and Count:

| Operation  | Meaning                      |
| ---------- | ---------------------------- |
| Sum        | Total value (sales, revenue) |
| Count Rows | Number of records (orders)   |

---

# ⚠️ Common mistakes

* ❌ Using Quantity instead of FinalPrice for revenue
* ❌ Forgetting to use Advanced Group By
* ❌ Grouping before cleaning data

---

# 🧠 Bonus (pro-level improvement)

Instead of overwriting your data:

👉 Right-click query → **Reference**

Then apply Group By

✔ Keeps original data intact
✔ Best practice in real projects

---

# 🚀 What you just built (important!)

You created two **aggregation tables**:

* 📦 Product Sales Summary (for performance analysis)
* 🌍 Region Order Summary (for geography insights)

---


  
Walk  through both **Pivot** and **Unpivot** using your dataset idea.

---

# 🔄 1. PIVOT

### 🎯 Goal:

**Show total Quantity per Category per Region**

You want a matrix like:

| Region | Tech | Home |
| ------ | ---- | ---- |
| NA     | 50   | 30   |
| EU     | 40   | 20   |

---

## 🧱 Steps (Power Query)

### 1. Open Power Query

* Home → Transform Data

---

### 2. Select required columns

Make sure you have:

* `Region`
* `Category`
* `Quantity`

---

### 3. Use Group By first (IMPORTANT)

Pivot works best after aggregation.

Go to:
👉 **Home → Group By**

Set:

* Group by: `Region`, `Category`
* New column: `Total Quantity`
* Operation: **Sum**
* Column: `Quantity`

Click OK

---

### 4. Now Pivot Category

1. Select **Category column**

2. Go to:
   👉 **Transform → Pivot Column**

3. Settings:

* Values column: `Total Quantity`
* Advanced options: **Sum**

Click OK

---

## ✅ Result:

You now have Category columns split per Region.

---

# 🔄 2. UNPIVOT

### 🎯 Goal:

Convert:

| Quantity | UnitPrice |

into:

| Attribute | Value |

---

## 🧱 Steps

### 1. Select columns

Select:

* `Quantity`
* `UnitPrice`

---

### 2. Unpivot

Go to:
👉 **Transform → Unpivot Columns**

---

### 3. Result

You will get:

| Product | Attribute | Value |
| ------- | --------- | ----- |
| Chair   | Quantity  | 2     |
| Chair   | UnitPrice | 150   |

---

# 🧠 What is happening?

## Pivot:

👉 Rows → Columns
Used for:

* dashboards
* summaries
* matrices

---

## Unpivot:

👉 Columns → Rows
Used for:

* normalization
* analytics models
* flexible reporting

---

# ⚠️ Common mistakes

* ❌ Pivoting without grouping → wrong totals
* ❌ Selecting wrong aggregation (Don’t use Count instead of Sum)
* ❌ Unpivoting ID columns accidentally

---

# 🔥 Tips

### ❓ What is Pivot?
> Pivot converts row values into columns to summarize data, often using aggregation like SUM.

---

### ❓ What is Unpivot?
> Unpivot transforms columns into attribute-value pairs to normalize data for analysis.

---

# 🚀 Pro insight (very important)

In real projects:

* Pivot → reporting layer (Power BI visuals)
* Unpivot → data modeling (star schema preparation)

---










https://learn.microsoft.com/en-us/training/modules/clean-data-power-bi/

[1]: https://learn.microsoft.com/en-in/training/modules/clean-data-power-bi/?utm_source=chatgpt.com "Clean, Transform, and Load Data in Power BI - Training | Microsoft Learn"
[2]: https://www.reddit.com/r/PowerBI/comments/1rnss4a/need_help_cleaning_a_messy_superstore_dataset_in/?utm_source=chatgpt.com "“Need Help Cleaning a Messy Superstore Dataset in Power BI”"


---
