# MS Office - Week 14: PivotTables

Welcome to Week 14. This week, we learn the most powerful data analysis feature in Excel: the **PivotTable**.

---

### **Part 1: What is a PivotTable?**

Imagine you have a spreadsheet with 10,000 rows of sales data. Each row shows a single transaction: the date, the product sold, the region, and the sale amount. Now, your boss asks you, "What were the total sales for each product in the North region?"

You could try to do this with sorting, filtering, and `SUMIF` functions, but it would be incredibly slow and complicated.

A **PivotTable** is an interactive tool that lets you **summarize** large amounts of data with just a few drag-and-drops. It takes your huge, flat list of data and transforms it into a dynamic report where you can "pivot" the data around to view it from different perspectives without writing a single formula.

**Before you begin:** Your data must be clean!
*   It must be in a simple tabular format (rows and columns).
*   You must have a unique header for every column.
*   There should be no blank rows or columns in the middle of your data.

---

### **Part 2: Creating Your First PivotTable**

1.  Click **any single cell** inside your data range.
2.  Go to the **`Insert`** tab.
3.  On the far left, click **`PivotTable`**.
4.  A dialog box will appear. Excel will have automatically guessed your data range. It will also default to placing the PivotTable in a **`New Worksheet`**. This is best practice, so leave it as is.
5.  Click `OK`.
6.  Excel will create a new worksheet with a blank PivotTable placeholder on the left and the **`PivotTable Fields`** pane on the right.

---

### **Part 3: The PivotTable Fields Pane - The Control Center**

This pane on the right side of your screen is where you build your report. It has two main sections:
*   **Field List (Top):** A list of all the column headers from your source data.
*   **Areas (Bottom):** Four empty boxes that represent the different parts of your report. Your job is to drag the fields from the top list into these boxes.

Here's what each area does:

*   **∑ VALUES (The Numbers):** This is for the field you want to calculate. It's almost always a number field. When you drag a field here (e.g., `Sale Amount`), Excel will automatically perform a calculation on it (by default, `Sum of Sale Amount`).

*   **ROWS (The "By"):** This is what you want to group your data by, listed down the left side of your report. Drag a categorical field here.
    *   *Example:* To see sales **by Region**, drag the `Region` field into the `ROWS` area.

*   **COLUMNS (The "Across"):** This is an optional area for a second level of grouping, listed across the top of your report. Drag another categorical field here.
    *   *Example:* To see sales by Region, broken down **across different Product Categories**, drag the `Product Category` field into the `COLUMNS` area.

*   **FILTERS (The "For"):** This allows you to filter your entire report by a specific category.
    *   *Example:* To see the report **for only a specific year**, drag the `Year` field into the `FILTERS` area. A dropdown filter will appear above your PivotTable.

**Example Scenario:**
To answer our boss's question ("What were the total sales for each product in the North region?"), we would:
1.  Drag `Sale Amount` to **∑ VALUES**.
2.  Drag `Product Name` to **ROWS**.
3.  Drag `Region` to **FILTERS**.
4.  Then, use the `Region` filter at the top of the report to select "North".

---

### **Part 4: Managing Your PivotTable**

*   **Formatting Numbers:** The numbers in a PivotTable often appear as general numbers. To format them as currency, **right-click** any number in the values area, choose **`Value Field Settings`**, click the **`Number Format`** button, and choose `Currency`. (Don't format the column directly, as the formatting can get lost when the table pivots).
*   **Sorting:** You can sort your report by right-clicking on a label or a value and choosing `Sort`.
*   **Refreshing Data:** **This is critical.** A PivotTable does **NOT** automatically update if you change the source data. If you add new rows or change values in your original data table, you must click inside your PivotTable, go to the **`PivotTable Analyze`** contextual tab, and click the **`Refresh`** button.

---

### **Week 14 Challenge**

1.  Create a new workbook. In `Sheet1`, create a dataset of at least 15 rows with the headers: `Date`, `Region` (use `North`, `South`, `East`), `Category` (use `Fruit`, `Vegetable`), `Product` (e.g., `Apples`, `Carrots`), and `Sales`. Fill with imaginary data.
2.  **Rename** `Sheet1` to `Data`.
3.  From this data, insert a **PivotTable** into a new worksheet.
4.  **Your Goal:** Create a report that answers the question: **"What were the total sales for each product category, broken down by region?"**
    *   Drag `Region` into the `COLUMNS` area.
    *   Drag `Category` into the `ROWS` area.
    *   Drag `Sales` into the `∑ VALUES` area.
5.  **Format** the sales numbers in the PivotTable as `Currency`.
6.  Go back to your `Data` sheet and change one of the sales numbers.
7.  Return to your PivotTable worksheet and **Refresh** the table to see the number update.
8.  Save your workbook as `Week 14 Challenge`.

Congratulations on completing Week 14! You've just learned one of the most sought-after skills in Excel. Next week, we'll learn about powerful **Advanced Lookup Functions** like `VLOOKUP` and `XLOOKUP`.
