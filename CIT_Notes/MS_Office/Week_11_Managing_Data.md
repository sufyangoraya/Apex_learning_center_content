# MS Office - Week 11: Managing Data

Welcome to Week 11. Now that we can input and calculate data, we need to learn how to manage it. When your spreadsheet grows from ten rows to a thousand rows, you need special tools to make sense of it all. This week, we'll focus on the essential tools for managing large datasets, all found on the **`Data`** tab.

---

### **Part 1: Sorting Data**

Sorting allows you to reorder your data based on the content of one or more columns. You can sort alphabetically, numerically, chronologically, and more.

**Simple Sort (A-Z or Z-A):**
This is the quickest way to sort your data by a single column.
1.  Click **any single cell** in the column you want to sort by. (You do not need to select the whole column).
2.  Go to the **`Data`** tab.
3.  In the `Sort & Filter` group, click the **`A-Z`** button to sort ascending (A to Z, smallest to largest) or the **`Z-A`** button to sort descending (Z to A, largest to smallest).
4.  Excel will intelligently keep all the data in each row together as it reorders the rows.

**Multi-Level Sort (Custom Sort):**
What if you want to sort by `Department`, and then by `Last Name` within each department? You need a multi-level sort.
1.  Click any single cell inside your data range.
2.  Go to the **`Data`** tab and click the large **`Sort`** button.
3.  A new window will appear.
    *   In the first `Sort by` dropdown, choose your primary sort column (e.g., `Department`).
    *   Click the **`Add Level`** button.
    *   In the second `Then by` dropdown, choose your secondary sort column (e.g., `Last Name`).
4.  **Important:** Make sure the **"My data has headers"** box is checked at the top. This ensures your header row isn't included in the sort.
5.  Click `OK`.

---

### **Part 2: Filtering Data**

Filtering is one of the most powerful features in Excel for analysis. It allows you to **temporarily hide** rows that don't meet certain criteria, so you can focus only on the data you need to see.

**To Turn on AutoFilter:**
1.  Click any single cell inside your data range.
2.  Go to the **`Data`** tab and click the large **`Filter`** button (it looks like a funnel).
3.  Small dropdown arrows will appear in each header cell of your table.

**How to Use the Filters:**
1.  Click the dropdown arrow in the header of the column you want to filter by (e.g., `Department`).
2.  A menu will appear. You can either:
    *   **Uncheck `(Select All)`** and then check the box next to the specific value you want to see (e.g., check only the `Sales` box to see only the people in the Sales department).
    *   Use the `Number Filters` or `Text Filters` for more complex criteria (e.g., `Number Filters` > `Greater Than...` > `50000`).
3.  Click `OK`. Excel will hide all the rows that don't match your criteria. The row numbers will turn blue, and the filter icon in the header will change to show that a filter is active on that column.

**To Clear a Filter:**
*   Click the filter icon in the column header and choose **`Clear Filter From "[Column Name]"`**.
*   To turn off filtering completely, just click the main **`Filter`** button on the `Data` tab again.

---

### **Part 3: View Management for Large Datasets**

**Freeze Panes (View Tab):**
When you have a hundred rows of data and you scroll down, your header row disappears, and you forget which column is which. **Freeze Panes** solves this.

1.  Click on the cell that is **directly below** the header row you want to freeze. (If you want to freeze row 1, click on cell `A2`).
2.  Go to the **`View`** tab.
3.  In the `Window` group, click **`Freeze Panes`**.
4.  Choose **`Freeze Panes`** from the dropdown.
5.  A thin line will appear below your header row. Now, when you scroll down, your header row will stay locked at the top of the screen.

*Pro Tip: You can also freeze columns. To freeze Column A and Row 1, click on cell `B2` before freezing panes.*

**Working with Multiple Worksheets:**
At the bottom of your workbook, you can have multiple sheets.
*   Click the `+` button to add a new sheet.
*   **Double-click** on a sheet's name (e.g., `Sheet1`) to rename it (e.g., `Sales Data`).
*   You can reference cells on other sheets in your formulas by using the format `SheetName!CellAddress`. For example: **`=SUM('Sales Data'!A1:A10)`**.

---

### **Week 11 Challenge**

1.  Create a new workbook. In the first sheet, create a simple employee list with at least 10 rows and the following headers: `Employee ID`, `First Name`, `Last Name`, `Department` (`Sales`, `IT`, `HR`), and `Salary`. Fill it with imaginary data.
2.  **Rename** `Sheet1` to `Employee List`.
3.  **Freeze** the top row so the headers are always visible.
4.  Perform a **multi-level sort**: first sort by `Department` in A-Z order, and then by `Salary` from largest to smallest.
5.  Apply a **filter** to the `Department` column to show only the employees in the `Sales` department.
6.  Apply another **filter** to the `Salary` column to show only the salespeople with a salary greater than `50000`.
7.  **Clear all filters**.
8.  Save your workbook as `Week 11 Challenge`.

Congratulations on completing Week 11! You're now equipped to handle large datasets like a pro. Next week, we'll dive back into formulas with some powerful **Intermediate Functions** like `IF`.
