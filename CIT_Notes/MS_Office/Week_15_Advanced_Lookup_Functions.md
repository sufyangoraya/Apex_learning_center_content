# MS Office - Week 15: Advanced Lookup Functions

Welcome to Week 15. This week, we tackle a very common problem: you have data in two separate tables, and you need to combine them. For example, one table has a list of `ProductID` and `ProductName`, and another table has `ProductID` and `Sales`. How do you bring the `ProductName` into your sales table? You use a **Lookup Function**.

---

### **Part 1: The Classic - VLOOKUP**

`VLOOKUP` stands for **Vertical Lookup**. It is one of the most well-known and widely used functions in Excel. It scans down the first column of a table to find a specific value, and then returns a corresponding value from a different column in the same row.

**Syntax:** `=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`

Let's break that down with an example. Imagine you have two tables:

**Table 1 (Your main table):**
| | A | B |
|---|---|---|
| 1 | ProductID | Sales |
| 2 | 102 | 500 |
| 3 | 104 | 800 |
| 4 | 101 | 300 |

**Table 2 (Your lookup table, on another sheet called "Products"):**
| | A | B |
|---|---|---|
| 1 | ID | ProductName|
| 2 | 101 | Apples |
| 3 | 102 | Bread |
| 4 | 103 | Milk |
| 5 | 104 | Cheese |

Your goal is to add a "Product Name" column to Table 1. In cell `C2`, you would write:
`=VLOOKUP(A2, Products!A2:B5, 2, FALSE)`

Let's look at the four arguments:
1.  **`lookup_value`:** What are you looking for? In this case, it's the `ProductID` from our main table, which is in cell `A2`.
2.  **`table_array`:** Where are you looking for it? This is your lookup table. We select the entire range of data, `A2:B5` on the `Products` sheet. **Crucially, the column containing the value you're looking for *must* be the first column in this array.**
3.  **`col_index_num`:** Which column's value do you want to get back? We want the `ProductName`, which is the **2nd** column in our `table_array`. So, we enter `2`.
4.  **`[range_lookup]`:** Do you want an exact match or an approximate match? **99% of the time, you will want an exact match.** To specify an exact match, you must enter **`FALSE`**. If you leave this blank, Excel defaults to an approximate match, which can give you very wrong answers. Always use `FALSE` unless you have a very specific reason not to.

When you press enter, Excel will find `102` in the first column of Table 2 and return the value from the 2nd column of that same row: "Bread".

---

### **Part 2: The Modern Successor - XLOOKUP**

`VLOOKUP` works, but it has limitations (e.g., the lookup column must be the first one, it can be slow). The modern function that solves all these problems is **`XLOOKUP`**. If you have a recent version of Excel, you should use `XLOOKUP` instead of `VLOOKUP`.

**Syntax:** `=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found])`

Let's use our same example. In cell `C2` of our main table, we would write:
`=XLOOKUP(A2, Products!A2:A5, Products!B2:B5, "Not Found")`

1.  **`lookup_value`:** Same as before. We're looking for the value in `A2`.
2.  **`lookup_array`:** Where are you looking for it? With `XLOOKUP`, you *only* select the lookup column. So, we select `Products!A2:A5`.
3.  **`return_array`:** What value do you want back? You *only* select the return column. So, we select `Products!B2:B5`.
4.  **`[if_not_found]`:** This is an optional but very useful argument. What should the formula show if it can't find the lookup value? Here, we've told it to return the text "Not Found" instead of the ugly `#N/A` error.

`XLOOKUP` is simpler to write, more flexible (the columns can be in any order), and has built-in error handling.

---

### **Part 3: Handling Errors with IFERROR**

If you are using `VLOOKUP` and it can't find a value, it returns an `#N/A` error. This looks unprofessional. You can clean this up by wrapping your `VLOOKUP` in an `IFERROR` function.

**Syntax:** `=IFERROR(value, value_if_error)`

*   **`value`:** The formula you want to try (your `VLOOKUP`).
*   **`value_if_error`:** What to show if the formula results in any error.

The clean version of our `VLOOKUP` would be:
`=IFERROR(VLOOKUP(A2, Products!A2:B5, 2, FALSE), "Not Found")`

This formula tells Excel: "Try to do the VLOOKUP. If it works, show the result. If it produces any kind of error, just show the text 'Not Found' instead."

---

### **Week 15 Challenge**

1.  Create a new workbook. On `Sheet1`, create a "Sales" table with headers: `OrderID` and `EmployeeID`. Add at least 5 rows of data.
2.  On `Sheet2`, create an "Employees" table with headers: `ID` and `EmployeeName`. Add a few employees, making sure some of the IDs match the ones in your Sales table.
3.  **Rename** `Sheet1` to `Sales` and `Sheet2` to `Employees`.
4.  On the `Sales` sheet, add a new column with the header `Employee Name`.
5.  In the first cell of this new column, write a **`VLOOKUP`** or **`XLOOKUP`** formula that looks up the `EmployeeID` in the `Employees` table and returns the correct `EmployeeName`.
6.  Wrap your formula in an **`IFERROR`** function (or use the built-in argument if using `XLOOKUP`) to show "Invalid ID" if an ID can't be found.
7.  Use the fill handle to copy your formula down for all orders.
8.  Save your workbook as `Week 15 Challenge`.

Congratulations on completing Week 15! Lookups are a true power-user skill. Next week is our final week on Excel, where we'll cover some **Advanced Topics** and have our module review.
