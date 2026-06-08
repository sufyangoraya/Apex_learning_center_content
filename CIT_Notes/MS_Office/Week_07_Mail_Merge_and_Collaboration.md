# MS Office - Week 7: Mail Merge and Collaboration

Welcome to Week 7. This week is all about productivity and teamwork. We'll learn how to automate the creation of personalized documents with **Mail Merge** and how to effectively work on a document with other people using Word's **Collaboration** tools.

---

### **Part 1: Mail Merge - Create Bulk Mailings in Minutes**

Imagine you need to send a personalized letter to 100 different people. You could create 100 separate documents and type each name and address manually, but that would take hours. Mail Merge automates this process.

You need two things for a mail merge:
1.  **A Main Document:** Your Word document that contains the template for your letter.
2.  **A Data Source:** A list of the people you want to send the letter to. This is usually an Excel spreadsheet, but it can also be an Outlook contact list or a simple Word table.

**The Mail Merge Wizard (Mailings Tab):**
The easiest way to perform a mail merge is by using the step-by-step wizard.

1.  Go to the **`Mailings`** tab.
2.  Click **`Start Mail Merge`** and choose **`Step-by-Step Mail Merge Wizard...`**. A pane will open on the right to guide you.

**Step 1: Select Document Type**
*   Choose what you are creating (e.g., `Letters`, `E-mail messages`). Click `Next`.

**Step 2: Select Starting Document**
*   Choose `Use the current document`. Click `Next`.

**Step 3: Select Recipients**
*   This is where you connect your data source. Choose `Use an existing list` and then click `Browse...`.
*   Find and open your data file (e.g., your Excel spreadsheet). A dialog box will confirm the recipients. Click `OK`, then click `Next`.

**Step 4: Write Your Letter**
*   Now you will insert "merge fields" into your letter. These are placeholders for the data from your spreadsheet.
*   Click in your document where you want to insert a piece of information (e.g., a person's first name).
*   In the wizard pane, click **`More items...`**.
*   Select the field you want to insert (e.g., `FirstName`) and click `Insert`. It will appear in your document as `<<FirstName>>`.
*   Do this for all the fields you need (e.g., `<<LastName>>`, `<<Address>>`).
*   A common address block would look like this:
    > `<<FirstName>> <<LastName>>`
    > `<<Address>>`
    > `<<City>>, <<State>> <<ZipCode>>`
    >
    > Dear `<<FirstName>>`,
*   Once you've inserted all your fields, click `Next`.

**Step 5: Preview Your Letters**
*   Word will now show you a preview of the finished documents, with the merge fields replaced by the actual data from your spreadsheet. You can use the arrow buttons in the wizard to cycle through all your recipients and check for errors. Click `Next`.

**Step 6: Complete the Merge**
*   You're ready to create the final documents. Click **`Edit individual letters...`**.
*   Choose `All` and click `OK`.
*   Word will create a **brand new document** containing all the personalized letters (e.g., 100 pages if you had 100 recipients). You can now save this document or print it.

---

### **Part 2: Collaboration Tools (Review Tab)**

When you need to get feedback on a document from a colleague or professor, these tools are essential. You'll find them on the **`Review`** tab.

**Track Changes**
This is the single most important collaboration tool.
*   **What it does:** When you turn on Track Changes, any modifications made to the document will be visibly marked up. Deletions will be shown in colored strikethrough, and additions will be shown as colored, underlined text.
*   **How to use it:** Before you send your document to someone for review, go to the `Review` tab and click the large **`Track Changes`** button. Now, all their edits will be recorded as suggestions, not permanent changes.

**Accepting and Rejecting Changes**
When you get the document back, you are in control.
*   In the `Changes` group on the `Review` tab, you can use the **`Next`** and **`Previous`** buttons to jump from one suggested change to the next.
*   For each change, you can click either **`Accept`** (to make the change permanent) or **`Reject`** (to discard the suggestion and keep the original text).

**Comments**
Comments allow reviewers to ask questions or give feedback without changing the text itself.
*   **To add a comment:** Select the text you want to comment on, go to the `Review` tab, and click **`New Comment`**. A comment bubble will appear on the side of the page for you to type in.
*   **To manage comments:** You can reply to comments, `Resolve` them (which grays them out to show the issue has been handled), or `Delete` them.

---

### **Week 7 Challenge**

1.  Create a new, blank Word document. Write a short, one-paragraph generic thank you letter.
2.  Create a very simple Excel spreadsheet with three columns: `FirstName`, `LastName`, and `Gift`. Add 2-3 rows of imaginary data. Save it as `DataSource.xlsx`.
3.  In your Word document, use the **Mail Merge Wizard** to connect to your `DataSource.xlsx` file.
4.  Insert the `<<FirstName>>`, `<<LastName>>`, and `<<Gift>>` merge fields into your letter to personalize it.
5.  Complete the merge by choosing `Edit individual letters`.
6.  Turn on **Track Changes**. In one of the generated letters, delete a sentence. The sentence should appear with a strikethrough.
7.  Select a word and add a **Comment**.
8.  Save the final merged document as `Week 7 Challenge`.

Congratulations on completing Week 7! You can now automate personalized documents and work effectively with others. Next week is our final week on Word, where we'll cover **Advanced Features** like templates and document protection.
