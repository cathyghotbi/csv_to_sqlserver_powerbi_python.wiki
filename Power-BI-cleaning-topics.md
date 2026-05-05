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

2. Identify inconsistent values:

   * Are all Regions consistent? (e.g., "Europe", "Asia", "North America")
   * Standardize text (no extra spaces)

3. Detect duplicates:

   * Check if `OrderID` is unique
   * If not → remove duplicates

👉 Bonus:

* Create a column: `IsDiscountMissing` (TRUE/FALSE)

---

## 2. 🔁 Replace values (data cleaning)

*(User-friendly replacements)*

**Tasks:**

1. Replace Category names:

   * "Electronics" → "Tech"
   * "Furniture" → "Home"

2. Standardize Region:

   * "North America" → "NA"

3. Replace Discount:

   * Convert `0` → `0.00`
   * Ensure all values are decimal format




---

## 3. 📊 Profile your data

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

---

### B. Split / merge columns

**Tasks:**

1. Split `OrderDate` into:

   * Year
   * Month
   * Day

2. Create new column:

   * `CustomerRegion = CustomerID + "-" + Region`

---

### C. Group data

**Tasks:**
Group by:

* Product → total sales (FinalPrice)
* Region → total orders

---

### D. Pivot / Unpivot

**Tasks:**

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


# How to for some of the steps:
---
# How to create `IsDiscountMissing` in a couple of ways depending on whether you're working in **Power Query** or using **DAX**.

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

https://learn.microsoft.com/en-us/training/modules/clean-data-power-bi/

[1]: https://learn.microsoft.com/en-in/training/modules/clean-data-power-bi/?utm_source=chatgpt.com "Clean, Transform, and Load Data in Power BI - Training | Microsoft Learn"
[2]: https://www.reddit.com/r/PowerBI/comments/1rnss4a/need_help_cleaning_a_messy_superstore_dataset_in/?utm_source=chatgpt.com "“Need Help Cleaning a Messy Superstore Dataset in Power BI”"


---
