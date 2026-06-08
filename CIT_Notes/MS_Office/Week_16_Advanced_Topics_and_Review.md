# MS Office - Week 16: Advanced Topics & Review

Welcome to Week 16, the final week of our Microsoft Excel module. You have come a long way, from basic formulas to advanced lookups and PivotTables. This week, we'll learn two powerful features to add intelligence and integrity to your spreadsheets, and then you'll complete a final project.

---

### **Part 1: Conditional Formatting (Home Tab)**

Conditional Formatting automatically changes the appearance of a cell—its color, font, or style—based on the value inside it. It's a brilliant way to visually highlight important information, spot trends, or identify outliers.

You can find this tool on the **`Home`** tab, in the `Styles` group.

**How to Apply Conditional Formatting:**
1.  **Select the range of cells** you want to format.
2.  Click **`Conditional Formatting`**.
3.  Choose one of the rule types from the dropdown menu. The most common are:
    *   **Highlight Cells Rules:** This lets you apply a format to cells that are greater than, less than, between, or equal to a certain value.
        *   *Example:* Highlight all sales figures greater than 10,000 in green.
    *   **Top/Bottom Rules:** This highlights the top 10 items, top 10%, bottom 5 items, etc.
        *   *Example:* Highlight the top 5 best-selling products.
    *   **Data Bars:** This creates a small, horizontal bar inside each cell, where the length of the bar corresponds to the value of the cell. It's like a mini bar chart inside your table.
    *   **Color Scales:** This applies a color gradient to your selected cells. For example, the highest values could be green, mid-range values yellow, and the lowest values red.

---

### **Part 2: Data Validation (Data Tab)**

Data Validation is a tool for ensuring data integrity. It allows you to create rules that control what kind of data can be entered into a cell. This is crucial for preventing errors, especially if other people are using your spreadsheet.

You can find this tool on the **`Data`** tab, in the `Data Tools` group.

**How to Use Data Validation:**
1.  **Select the cell or range of cells** where you want to apply the rule.
2.  Click **`Data Validation`**.
3.  In the `Settings` tab of the window that appears, under `Allow:`, you can choose your rule:
    *   **Whole number:** Allows only whole numbers (you can set min/max values).
    *   **Decimal:** Allows any number.
    *   **Date:** Allows only valid dates.
    *   **Text length:** Allows text only up to a certain number of characters.
    *   **List:** This is the most powerful option. It creates a **dropdown list** for the user to choose from, completely eliminating spelling mistakes. For the `Source:` box, you can select a range of cells elsewhere in your workbook that contains the valid options.

You can also customize the `Input Message` (a small pop-up that tells the user what to do) and the `Error Alert` (the message that appears if they enter invalid data).

---

### **Part 3: Final Project for Module 2**

This project is designed to bring together everything you have learned about Microsoft Excel over the past eight weeks.

**Your Task:**
Create a simple "Sales Dashboard" workbook.

**Setup:**
1.  On a sheet named `Data`, create a table of at least 20 rows with the headers: `Date`, `Sales Rep` (use 3-4 different names), `Region` (use `North`, `South`, `East`), `Product`, and `Amount`. Fill with imaginary data.

**Requirements:**

1.  **Data Integrity (`Data` sheet):**
    *   Use **Data Validation** on the `Region` column to create a dropdown list that only allows the values "North", "South", or "East".
2.  **Calculations (`Data` sheet):**
    *   Add a `Commission` column. Use an **`IF`** function to calculate a 10% commission (`Amount * 0.1`) if the `Amount` is over $5,000, otherwise the commission is $0.
3.  **Formatting (`Data` sheet):**
    *   Format the `Amount` and `Commission` columns as `Currency`.
    *   Use **Conditional Formatting** on the `Amount` column to highlight any sale over $7,500 with a green fill.
4.  **Analysis (New `Dashboard` sheet):**
    *   On a new sheet named `Dashboard`, create a **PivotTable** that shows the total `Amount` for each `Sales Rep`, broken down by `Region`.
    *   Create a **Column Chart** based on your PivotTable data to visually compare sales rep performance. Give the chart a proper title.
5.  **Summary Stats (`Dashboard` sheet):**
    *   On the dashboard sheet, use functions (`SUM`, `AVERAGE`, `MAX`) to calculate the Total Sales, Average Sale Amount, and the single Largest Sale from your `Data` sheet.
6.  **Save** the workbook as `Excel Final Project`.

---

### **Excel Module Conclusion**

**Congratulations!** You have completed the Microsoft Excel module. You are now equipped with a powerful set of skills for organizing, calculating, analyzing, and visualizing data—skills that are highly valued in any professional or academic environment.

Next week, we will begin our third and final module: **Microsoft PowerPoint**.
