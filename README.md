# 🧩 Power Query Transformation Project 

A complete documentation of Power BI **Power Query Transformation Workflow** using the provided project screenshots.

This README summarizes all transformation steps with visuals and organized sections.

---

## 📌 Project Title
**Data Leverager – Power Query Transformation Project**

---

## 🎯 Objective
To simulate a real-world **data engineering workflow** using Power BI's Power Query Editor. The goal is to:
- Extract data from multiple sources
- Clean & reshape data
- Standardize column formats
- Merge, append, pivot, and unpivot data
- Create calculated fields
- Profile data quality
- Configure refreshes & parameters



---

## ✅ 1. Data Extraction



### Tasks
- Load **HTML table** from the web (e.g., Wikipedia tables)
- Load **Sales_Jan, Sales_Feb, Sales_Mar** files using *Folder Source*
- Load **Employee dataset** with EmployeeID, Name, Department, Region, Join Date

---

## 🔄 2. Basic Transformations



### Includes:
- Remove blank rows & columns
- Promote header row
- Rename to meaningful column names
- Convert data types (use *Change Type with Locale*)
- Remove duplicates & handle null values

---

## 🔤 3. Text Tools
- Apply `UPPER()`, `LOWER()`, `TRIM()`, `CLEAN()`, `REPLACE()` functions
- Split columns using **Delimiter**

---

## 🔢 4. Numeric Tools
- Round revenue columns to **2 decimal places**
- Create new column for **Profit = Revenue – Cost**

---

## 🗓 5. Date & Time Tools
- Extract **Day, Month, Year, Quarter** from Order Date
- Create **Fiscal Month** using Date → Month
- Add calculated **Age** from Birthdate



---

## 🧮 6. Conditional Columns & Indexing



### Tasks:
- Create *Sales Category* column:
  - High (≥ 10,000)
  - Medium (5,000–9,999)
  - Low (< 5,000)
- Add Index Columns (0-based & 1-based)

---

## 🔄 7. Pivoting & Unpivoting
- Pivot monthly sales into one column
- Unpivot back to normalized structure

---

## 🔗 8. Merging & Appending
- Merge **Sales Data** with **Employee Data** via Region or EmployeeID
- Append Jan–Mar files using *Append Queries as New*

---

## 📊 9. Grouping & Aggregation



### Compute:
- Total Sales
- Average Order Value
- Transaction Count

---

## 🧭 10. Data Profiling & Quality
Use Column Profile, Column Distribution & Column Quality to:
- Detect missing values
- Check data errors
- Review unique/distinct values

---

## ⚙️ 11. Source Settings & Parameters
- Configure dynamic file paths using **Parameters**
- Change data source permissions through **Data Source Settings**

---

## 🔁 12. Refresh Simulation
- Simulate monthly new file addition (e.g., Sales_Apr.xlsx)
- Ensure transformations remain applied
- Refresh and validate outputs

---

## 🔗 Data Sources
Here are the original data sources used in this project:

- **Sales Data (Jan–Mar)** – [Click to Navigate](https://github.com/Deepvejpara/PowerBi_Data_Leverager/tree/main/Sales)
- **Employee Dataset** – [Click to Navigate](https://github.com/Deepvejpara/PowerBi_Data_Leverager/blob/main/employee_dataset.xlsx)
- **HTML Web Table Source** – [Wikipedia Country-wise GDP](https://en.wikipedia.org/wiki/List_of_countries_by_GDP_%28nominal%29)



---

## ⭐ End of Documentation
This README summarizes the entire Power Query workflow visually and step‑by‑step. If you'd like, I can add:
- GIF demos
- Badges
- A Table of Contents
- Links to datasets

Just tell me! 🚀

