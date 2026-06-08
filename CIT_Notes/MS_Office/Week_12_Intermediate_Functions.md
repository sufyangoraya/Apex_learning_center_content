# MS Office - Week 12: Intermediate Functions

Welcome to Week 12. So far, our formulas have been direct calculations. This week, we'll learn how to make our formulas "smart" by giving them the ability to make decisions. This is done with **Logical Functions**, and the most important one is the `IF` function.

---

### **Part 1: The IF Function - Making Decisions**

The `IF` function checks to see if a certain condition is true, and then returns one value if the condition is TRUE, and a different value if the condition is FALSE.

**Syntax:** `=IF(logical_test, value_if_true, value_if_false)`

*   **`logical_test`:** A question that can be answered with TRUE or FALSE. It usually involves a comparison operator:
    *   `=` (equals)
    *   `>` (greater than)
    *   `<` (less than)
    *   `>=` (greater than or equal to)
    *   `<=` (less than or equal to)
    *   `<>` (does not equal)
*   **`value_if_true`:** What the cell should display if the answer to the logical test is TRUE.
*   **`value_if_false`:** What the cell should display if the answer to the logical test is FALSE.

**Example:**
Imagine a list of student scores in column B. We want to put "Pass" in column C if the score is 60 or greater, and "Fail" otherwise.

| | A | B | C |
|---|---|---|---|
| 1 | Student | Score | Result |
| 2 | Anna | 85 | |
| 3 | Ben | 52 | |
| 4 | Chloe | 91 | |

In cell `C2`, we would write the following formula:
`=IF(B2>=60, "Pass", "Fail")`

*   **`B2>=60`** is the logical test. Is the value in B2 greater than or equal to 60?
*   **`"Pass"`** is the value if true. (Note: Text values in formulas must be enclosed in double quotes).
*   **`"Fail"`** is the value if false.

When we copy this formula down, it will correctly label Anna and Chloe as "Pass" and Ben as "Fail".

**Nested IFs:** You can put an `IF` function inside another `IF` function to test for multiple conditions. For example, to assign letter grades (A for >90, B for >80, C for >70, etc.). These can get complicated quickly, but the principle is the same.

---

### **Part 2: Conditional Sums and Counts**

What if you have a huge list of sales and you only want to add up the sales from the "North" region? `SUM` adds up everything. You need a "smart" sum.

*   **`=SUMIF(range, criteria, [sum_range])`:** Adds up cells that meet a certain condition.
    *   **`range`:** The range of cells you want to test the criteria against (e.g., the column of regions).
    *   **`criteria`:** The condition you're looking for (e.g., `"North"`).
    *   **`[sum_range]`:** The range of cells you actually want to add up (e.g., the column of sales figures). This is optional; if omitted, Excel sums the `range`.

*   **`=COUNTIF(range, criteria)`:** Counts the number of cells that meet a certain condition.
    *   **`range`:** The range of cells you want to count.
    *   **`criteria`:** The condition you're looking for (e.g., `">50"` or `"Pass"`).

**Example:**
| | A | B |
|---|---|---|
| 1 | Region | Sales |
| 2 | North | 1000 |
| 3 | South | 1500 |
| 4 | North | 1200 |

*   To find the total sales for the North region: `=SUMIF(A2:A4, "North", B2:B4)` would return `2200`.
*   To find out how many sales were made in the North region: `=COUNTIF(A2:A4, "North")` would return `2`.

---

### **Part 3: Basic Text Functions**

Sometimes your data isn't clean. You might need to join or split text.

*   **`=CONCATENATE(text1, text2, ...)` or the `&` Operator:** Joins two or more pieces of text together. The `&` operator is the modern, easier way to do this.
    *   **Example:** If `A2` contains "John" and `B2` contains "Smith", the formula `=A2 & " " & B2` would return "John Smith". (The `" "` is used to add a space between the names).

*   **`=LEFT(text, num_chars)`:** Extracts a specific number of characters from the *start* of a text string.
    *   **Example:** If `A2` contains "SN-105-B", the formula `=LEFT(A2, 2)` would return "SN".

*   **`=RIGHT(text, num_chars)`:** Extracts a specific number of characters from the *end* of a text string.
    *   **Example:** If `A2` contains "SN-105-B", the formula `=RIGHT(A2, 1)` would return "B".

*   **`=MID(text, start_num, num_chars)`:** Extracts characters from the *middle* of a text string.
    *   **Example:** If `A2` contains "SN-105-B", the formula `=MID(A2, 4, 3)` would return "105".

---

### **Week 12 Challenge**

1.  Create a new workbook and save it as `Week 12 Challenge`.
2.  Create a table with headers: `FirstName`, `LastName`, `Email`, `Score`.
3.  Add at least 5 rows of imaginary data. Have a mix of scores above and below 75.
4.  In column E, create a `Status` column. Use an **`IF`** function to show "Pass" if the `Score` is 75 or greater, and "Review" otherwise.
5.  In column F, create a `FullName` column. Use the **`&`** operator to combine the `FirstName` and `LastName`, separated by a space.
6.  In a separate area of your sheet, use **`COUNTIF`** to count how many students have a "Pass" status.
7.  In another cell, use **`SUMIF`** to find the total score of only the students who have a "Pass" status.
8.  Format your table to be readable.

Congratulations on completing Week 12! The `IF` function is a huge leap forward in your Excel journey. Next week, we'll learn how to visualize our data by creating **Charts**.
