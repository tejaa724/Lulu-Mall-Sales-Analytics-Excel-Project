================================================================================
         LULU MALL INDIA — RETAIL ANALYTICS PROJECT
         Student README — Read This First!
================================================================================

Welcome to your Excel Capstone Project!

This is not a classroom exercise. This is a real-world business analytics
assignment designed to simulate what data analysts do in the retail industry.
You will be working with actual sales-style data from Lulu Mall, one of
India's leading retail chains, and your job is to turn raw numbers into
meaningful business insights.

Read this file completely before opening the dataset.

================================================================================
PROJECT OVERVIEW
================================================================================

  Project Title   : Lulu Mall India — Retail Sales Analytics
  Domain          : Retail / Business Analytics
  Tool            : Microsoft Excel (2016 or later recommended)
  Difficulty      : Beginner to Intermediate
  Estimated Time  : 8–12 hours (spread across sessions)

  You have been hired as a Data Analytics Intern at Lulu Mall's headquarters.
  Your manager has handed you 12 months of sales transaction data across 8 cities
  and asked you to build a dashboard that the leadership team can use in their
  quarterly business review meeting.

  This is your chance to show what you've learned. Make it count.

================================================================================
FILES IN THIS PROJECT FOLDER
================================================================================

  Lulu_Mall_Sales_Dataset.xlsx   → Your main data file. Contains ~1200 rows
                                   of real-style sales transactions.

  Problem_Statement.txt          → Business context and what questions you
                                   need to answer. Read before starting.

  Hints.txt                      → Step-by-step task guide with formula hints.
                                   Use this if you get stuck.

  Solution_Guide.txt             → FOR INSTRUCTOR USE ONLY. Do not open unless
                                   your instructor has shared it.

  Dashboard_Requirements.txt     → Exact specifications for your dashboard.
                                   Refer to this while building.

  Project_ReadMe.txt             → This file. Project instructions & submission.

================================================================================
DATASET OVERVIEW
================================================================================

  File     : Lulu_Mall_Sales_Dataset.xlsx
  Rows     : ~1200 transactions
  Period   : January 2024 – December 2024 (full year)
  Columns  : 15

  Column Reference:
  ┌─────┬────────────────────┬──────────────────────────────────────────────┐
  │ Col │ Column Name        │ Description                                  │
  ├─────┼────────────────────┼──────────────────────────────────────────────┤
  │  A  │ Order_ID           │ Unique transaction identifier (e.g. ORD0001) │
  │  B  │ Order_Date         │ Date of purchase (DD-MM-YYYY format)         │
  │  C  │ Store_ID           │ Unique store code (e.g. STR001)              │
  │  D  │ Store_Name         │ Full name of the Lulu Mall store             │
  │  E  │ City               │ City where the store is located              │
  │  F  │ State              │ Indian state                                 │
  │  G  │ Region             │ Business region: North/South/East/West       │
  │  H  │ Customer_ID        │ Unique customer identifier (e.g. CUST0001)  │
  │  I  │ Customer_Gender    │ Male or Female                               │
  │  J  │ Product_Category   │ Electronics / Fashion / Grocery / etc.      │
  │  K  │ Product_Name       │ Specific product name                        │
  │  L  │ Quantity           │ Number of units purchased                    │
  │  M  │ Unit_Price         │ Price per unit in Indian Rupees (₹)         │
  │  N  │ Revenue            │ Total = Quantity × Unit_Price                │
  │  O  │ Payment_Mode       │ Cash / Card / UPI / Net Banking / EMI        │
  └─────┴────────────────────┴──────────────────────────────────────────────┘

  Stores Included:
    Lulu Mall Bangalore    → Bangalore, Karnataka, South
    Lulu Mall Hyderabad    → Hyderabad, Telangana, South
    Lulu Mall Chennai      → Chennai, Tamil Nadu, South
    Lulu Mall Kochi        → Kochi, Kerala, South
    Lulu Mall Mumbai       → Mumbai, Maharashtra, West
    Lulu Mall Delhi        → Delhi, Delhi, North
    Lulu Mall Lucknow      → Lucknow, Uttar Pradesh, North
    Lulu Mall Coimbatore   → Coimbatore, Tamil Nadu, South

  Product Categories:
    Electronics | Fashion | Grocery | Home Appliances | Beauty

  Payment Modes:
    Cash | Credit Card | Debit Card | UPI | Net Banking | EMI

================================================================================
WHAT YOU NEED TO BUILD
================================================================================

Your final submission must be a single Excel file with the following sheets:

  Sheet 1 — Raw_Data
    → Copy the original dataset here. DO NOT modify this sheet.
    → This is your reference backup.

  Sheet 2 — Working_Data
    → Copy the dataset here and add new formula columns:
        - Revenue_Band   (IF formula — High/Medium/Low)
        - Season         (IF + MONTH — Festive/Summer/Monsoon/Spring)
        - Month_Name     (TEXT function)
        - Year           (YEAR function)
        - Calc_Revenue   (Quantity × Unit_Price — for verification)

  Sheet 3 — Formula_Analysis
    → Answer the following business questions using formulas:
        Q1.  Total Revenue
        Q2.  Average Order Value
        Q3.  Highest Revenue Transaction
        Q4.  Lowest Revenue Transaction
        Q5.  Total Number of Orders
        Q6.  Count of Male Customers
        Q7.  Count of Female Customers
        Q8.  Total Revenue from Electronics in South Region
        Q9.  Total Revenue from Fashion in North Region
        Q10. Count of High-Value transactions (Revenue > 10,000)

  Sheet 4 — Lookup_Analysis
    → Build a Store Reference Table and use VLOOKUP and INDEX+MATCH to:
        - Look up Store Name from Store ID
        - Look up City and State from Store ID
        - Look up Revenue for a given Store + Category combination

  Sheet 5 — Pivot_Analysis
    → Create at least 5 Pivot Tables:
        PT1. Revenue by State
        PT2. Revenue by Category
        PT3. Revenue by Store
        PT4. Revenue by Gender
        PT5. Monthly Revenue Trend
    → Create a chart for each Pivot Table.

  Sheet 6 — Dashboard
    → Build the final interactive dashboard with:
        - 5 KPI Cards
        - 3 Slicers (State, Category, Gender)
        - At least 4 charts
        - Professional design (no gridlines, clean colors, titles)
    → Refer to Dashboard_Requirements.txt for exact specifications.

================================================================================
SUBMISSION REQUIREMENTS
================================================================================

  File Name Format  : [YourFullName]_LuluMall_Analytics.xlsx
                      Example: RahulSharma_LuluMall_Analytics.xlsx

  What to submit    : A single .xlsx Excel file containing all 6 sheets above

  Deadline          : ________________________________________
                      (Fill in the date provided by your instructor)

  Submit via        : ________________________________________
                      (Fill in submission method provided by instructor)

  IMPORTANT:
  → Submit only .xlsx format (not .xls or .csv)
  → Do not password-protect your file
  → Make sure the file opens without errors before submitting
  → Add your name and date somewhere visible on the Dashboard

================================================================================
EVALUATION CRITERIA
================================================================================

  Area                              Marks
  ─────────────────────────────────────────
  Data Cleaning & Preparation         15
  Formula Usage (SUM, IF, etc.)       20
  Lookup Functions (VLOOKUP/INDEX)    15
  Pivot Tables & Charts               20
  Dashboard Design & KPIs             25
  Presentation & Neatness              5
  ─────────────────────────────────────────
  TOTAL                              100
  ─────────────────────────────────────────
  Bonus (Creativity & Extra Features)  +5

================================================================================
DIFFICULTY LEVEL
================================================================================

  This project is rated: ★★★☆☆ (Easy to Moderate)

  Suitable for students who have completed:
    ✓ Basic Excel Interface
    ✓ Sorting & Filtering
    ✓ Formulas: SUM, AVERAGE, MIN, MAX, COUNT, IF, AND, OR
    ✓ Text Functions: LEFT, RIGHT, MID, LEN, TRIM, CONCAT
    ✓ Date Functions: YEAR, MONTH, TEXT
    ✓ VLOOKUP
    ✓ INDEX + MATCH
    ✓ IFERROR
    ✓ COUNTIF, COUNTIFS, SUMIF, SUMIFS
    ✓ Pivot Tables & Pivot Charts
    ✓ Slicers
    ✓ Dashboard Creation

================================================================================
TIPS FOR SUCCESS
================================================================================

  1. Read the Problem_Statement.txt before touching the data.
     Understand what the business actually needs.

  2. Never edit the Raw_Data sheet. Always work on Working_Data.

  3. Use named ranges to make formulas readable. Instead of N2:N1201,
     name it "Revenue" and write =SUM(Revenue).

  4. Save your file frequently. Use CTRL+S every 10 minutes.

  5. Format numbers as Indian Rupee (₹) for a professional look.
     Format → Cells → Number → Custom → ₹#,##0

  6. Test your Slicers before submitting. Click each Slicer option and
     confirm that all charts AND KPI values change.

  7. Clean up after yourself. Delete any scratch work or test cells
     before final submission.

  8. Add 3 business insights as text boxes on your Dashboard.
     Example: "Electronics contributes 38% of total revenue — the
     highest among all categories."

================================================================================
DASHBOARD SCREENSHOT PLACEHOLDER
================================================================================

  [Attach a screenshot of your final Dashboard here before submitting]
  [Paste image directly into this file or attach as a separate .png]

  Your dashboard should look approximately like this:
  ┌──────────────────────────────────────────────────────────────────────┐
  │       LULU MALL — RETAIL ANALYTICS DASHBOARD  (2024)                 │
  ├──────────┬──────────┬──────────┬──────────┬──────────────────────────┤
  │ TOTAL    │ TOTAL    │ AVG      │ HIGHEST  │ TOTAL CUSTOMERS          │
  │ REVENUE  │ ORDERS   │ ORDER    │ SALE     │                          │
  │ ₹XX Lac  │ X,XXX    │ ₹X,XXX  │ ₹XX,XXX │ X,XXX                   │
  ├──────────┴──────────┴──────────┴──────────┴──────────────────────────┤
  │ [State Slicer]    [Category Slicer]    [Gender Slicer]               │
  ├────────────────────────────┬─────────────────────────────────────────┤
  │  Revenue by State (Bar)    │  Monthly Trend (Line Chart)             │
  ├────────────────────────────┼─────────────────────────────────────────┤
  │  Revenue by Category (Col) │  Revenue by Gender (Donut)              │
  └────────────────────────────┴─────────────────────────────────────────┘

================================================================================
  Good luck! You've got this. Build something you'd be proud to show
  in a real job interview.
                                          — Your Analytics Mentor
================================================================================
