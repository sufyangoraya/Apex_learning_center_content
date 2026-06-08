# MS Office - Week 13: Data Visualization (Charts)

Welcome to Week 13. A spreadsheet full of numbers can be accurate, but it's often not very insightful. A well-designed chart can tell a story, reveal a trend, or highlight a problem in seconds. This week, we'll learn how to create professional charts in Excel.

---

### **Part 1: Choosing the Right Chart for Your Data**

Before you create a chart, you must ask: **What story am I trying to tell?** The type of chart you choose depends on the answer.

*   **Column Chart:** The workhorse of charts. Use this to **compare** values across a few distinct categories.
    *   *Example:* Sales figures for three different products.

*   **Line Chart:** The best chart for showing a **trend over time**. Use this to track changes and see patterns.
    *   *Example:* Website traffic every month for a year.

*   **Pie Chart:** Use this to show the **proportion** of parts to a whole. The values should always add up to 100%. **Important:** Pie charts are only effective with a few categories (ideally 5 or less). If you have many small slices, the chart becomes unreadable.
    *   *Example:* Market share breakdown between four main competitors.

*   **Bar Chart:** Essentially a horizontal column chart. It's very useful when you have long category labels that would be hard to read vertically.
    *   *Example:* Comparing survey responses from different countries.

---

### **Part 2: Creating and Formatting Your First Chart**

Creating a chart is incredibly easy. Formatting it well is the key.

**To Create a Chart:**
1.  **Select your data.** This is the most important step. Include your headers and all the data you want to plot.
2.  Go to the **`Insert`** tab.
3.  In the `Charts` group, click on **`Recommended Charts`**. Excel will analyze your data and suggest the most appropriate chart types.
4.  Choose a chart from the recommended list, or click the `All Charts` tab to select a specific type (like `Column`, `Line`, or `Pie`).
5.  Click `OK`. The chart will be inserted into your worksheet.

**The Contextual Tabs: `Chart Design` and `Format`**
Just like with tables and pictures, when you select a chart, new contextual tabs appear on the Ribbon.

**Key Formatting Tools (`Chart Design` Tab):**
*   **Add Chart Element:** This is your most important formatting tool. It's a dropdown menu that lets you add, remove, or position key parts of your chart:
    *   **Chart Title:** Give your chart a descriptive title.
    *   **Axis Titles:** Label your horizontal (X) and vertical (Y) axes so people know what they're looking at (e.g., "Month" and "Sales in USD").
    *   **Legend:** The key that explains what the different colors or patterns in your chart represent.
    *   **Data Labels:** Display the exact value on top of each column or pie slice.
*   **Change Colors:** Quickly apply a new, coordinated color scheme.
*   **Chart Styles:** A gallery of pre-designed visual styles (like adding shadows or outlines).
*   **Switch Row/Column:** Sometimes Excel guesses wrong about what should be on the X-axis vs. what should be in the legend. This button swaps them instantly.

---

### **Part 3: Advanced Charting Techniques**

**Combination ("Combo") Charts**
What if you want to show sales (large numbers) and profit margin (small percentages) on the same chart? If you plot them on the same axis, the percentages will be too small to see. A Combo chart solves this by using **two different chart types** and a **secondary axis**.

1.  Select your data (including the series for sales and profit margin).
2.  Go to `Insert` > `Recommended Charts` > `All Charts`.
3.  Choose **`Combo`** from the list at the bottom.
4.  For your sales series, choose `Clustered Column`.
5.  For your profit margin series, choose `Line` and **check the `Secondary Axis` box**.
6.  Click `OK`.

**Sparklines**
Sparklines are tiny, minimalist charts that live inside a single cell. They are perfect for showing a quick visual trend next to the raw data, without needing a large, complex chart.

1.  Select the empty cell where you want the sparkline to appear.
2.  Go to the **`Insert`** tab.
3.  In the `Sparklines` group, choose `Line` or `Column`.
4.  In the `Data Range` box, select the row of data you want to visualize.
5.  Click `OK`. A tiny chart will appear. You can then use the fill handle to drag it down for other rows.

---

### **Week 13 Challenge**

1.  Create a new workbook. In `Sheet1`, create a small table of data with the following:
    *   Headers: `Month`, `Revenue`, `Profit`, `Ad Spend`
    *   Rows: `Jan` through `Jun`
    *   Fill with imaginary data.
2.  **Select** the `Month` and `Revenue` columns. Create a **Column Chart** to show revenue over time.
3.  Add a **Chart Title** and **Axis Titles** to your column chart.
4.  **Select** the `Month` and `Profit` columns. Create a **Line Chart** to show the profit trend.
5.  On a new worksheet, create a simple table showing market share for 4 companies (`Company A`, `B`, `C`, `D`). Create a **Pie Chart** to visualize this data. Add **Data Labels** showing the percentages.
6.  Go back to your first sheet. In the cell next to your `Ad Spend` data, insert a **Line Sparkline** that visualizes the trend of ad spend over the six months.
7.  Save your workbook as `Week 13 Challenge`.

Congratulations on completing Week 13! You can now turn boring numbers into insightful visuals. Next week, we'll learn about one of the most powerful analysis tools in all of Excel: **PivotTables**.
