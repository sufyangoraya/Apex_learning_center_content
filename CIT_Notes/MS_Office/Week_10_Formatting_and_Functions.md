# MS Office - Week 10: Formatting and Functions

Welcome to Week 10. Last week, we learned how to write basic formulas. This week, we'll learn how to make our data easier to read through **Formatting** and how to perform more powerful calculations using Excel's built-in **Functions**.

---

### **Part 1: Cell Formatting (Home Tab)**

Raw numbers can be hard to interpret. Is `44.5` a price, a percentage, or a date? Formatting gives your data context. Most formatting tools are on the **`Home`** tab.

**The Number Group: The Most Important Formatting**
This group on the `Home` tab controls how the *value* in a cell is displayed.

*   Click on a cell or range of cells.
*   In the dropdown menu that says `General`, you can choose a format:
    *   **General:** The default, no specific format.
    *   **Number:** Displays the number with a set number of decimal places.
    *   **Currency:** Adds a currency symbol (e.g., `$`) and formats the number with two decimal places.
    *   **Accounting:** Similar to Currency, but it aligns the currency symbols and decimal points in a column for readability.
    *   **Short Date:** Displays a date in a format like `6/15/2024`.
    *   **Percentage:** Multiplies the cell value by 100 and displays it with a percent sign (e.g., `0.08` becomes `8.00%`).

**The Font and Alignment Groups:**
These work just like they do in Microsoft Word. You can change the **font**, **size**, and **color** of the text in your cells. You can also add **fill color** to make cells stand out and apply **borders** to create clear tables.

---

### **Part 2: Basic Functions - Excel's Built-in Calculators**

While you can always write formulas manually (e.g., `=A1+A2+A3+A4`), it's slow and inefficient for long lists of numbers. A **Function** is a pre-programmed formula that performs a specific calculation.

The basic syntax of a function is: `=FUNCTIONNAME(range)`

For example, to add up the numbers in cells A1 through A10, you would use: `=SUM(A1:A10)`

Here are the 5 most essential functions:

*   **`=SUM(range)`:** Adds up all the numbers in the selected range.
*   **`=AVERAGE(range)`:** Calculates the average of the numbers in the range.
*   **`=COUNT(range)`:** Counts how many cells in the range contain numbers. (It ignores text).
*   **`=MAX(range)`:** Finds the highest value in the range.
*   **`=MIN(range)`:** Finds the lowest value in the range.

**AutoSum - The Fastest Way to Sum**
The `AutoSum` feature (found on the `Home` tab, it looks like a Greek Sigma symbol: **Σ**) is a brilliant shortcut.
1.  Click on the empty cell directly below a column of numbers (or to the right of a row of numbers).
2.  Click the **`AutoSum`** button.
3.  Excel will automatically guess the range you want to sum, write the `=SUM()` formula for you, and all you have to do is press `Enter`.

---

### **Part 3: Using the Fill Handle (AutoFill)**

The **Fill Handle** is the small, solid square in the bottom-right corner of a selected cell. It's a powerful tool for copying data and formulas quickly.

**1. Copying Formulas:**
*   We did this last week. If you have a formula in cell `C2` and you click and drag the fill handle down to `C10`, Excel will intelligently copy that formula into cells `C3` through `C10`, automatically adjusting the relative cell references.

**2. Extending Patterns:**
*   Excel is smart enough to recognize many common patterns.
*   If you type `Monday` in a cell and drag the fill handle, Excel will automatically fill the next cells with `Tuesday`, `Wednesday`, `Thursday`, etc.
*   This also works for months (`January`), dates (`1/1/2024`), and number patterns (`Qtr 1`, `5`, `10`...).

---

### **Week 10 Challenge**

1.  Create a new, blank workbook and save it as `Week 10 Challenge`.
2.  In column A, create headers: `Month`, `Sales`, `Expenses`.
3.  In the `Month` column (starting at `A2`), type `January`. Use the **fill handle** to extend this down to `June`.
4.  In the `Sales` and `Expenses` columns, enter some imaginary numbers for each month.
5.  **Format** the `Sales` and `Expenses` columns as **Currency**.
6.  Below your data (e.g., in cell A9), add labels for `Total`, `Average`, `Highest Sales`, and `Lowest Sales`.
7.  In the corresponding cells in column B, use the **`SUM`**, **`AVERAGE`**, **`MAX`**, and **`MIN`** functions to calculate these values for your sales data. Use `AutoSum` for the total.
8.  In column D, create a header called `Profit`.
9.  In cell `D2`, write a formula to calculate the profit for January (`Sales` - `Expenses`).
10. Use the **fill handle** to copy the profit formula down for all six months.
11. Give your table headers (row 1) a **fill color** and make the text **bold**.

Congratulations on completing Week 10! Your spreadsheets are now not only functional but also easy to read. Next week, we'll learn how to manage large lists of data with **Sorting and Filtering**.
