Here is a professional README description you can use for your project submission. You can copy and paste this directly into a Word document or a text file named README.txt to include with your submission.

📊 Import/Export Trade Data Analysis (2017-2025)
Project Overview
This project analyzes import trade data for a company specializing in household and kitchen products (primarily steel-based items). The analysis spans from January 2017 to October 2025, providing insights into macro trade patterns, duty structures, and product categorization.

The goal was to transform raw shipment data into actionable business intelligence using advanced Excel functions, PivotTables, and dynamic visualizations.

📂 Workbook Structure
The Excel workbook is organized into the following sheets:

Raw_Data: The original, unmodified dataset imported from the source.

Cleaned_Data: The primary working sheet where data cleaning and feature engineering were performed.

New Computed Columns: Year, Grand Total (INR), Duty %, and HSN Description.

Data Cleaning: Categorized products and standardized date formats.

HSN_Lookup: A dedicated lookup table mapping raw HS Codes to official product descriptions (e.g., 73239990 -> Table, kitchen or other household articles of iron or steel).

Summaries: Contains PivotTables analyzing:

Year-wise Trends: Total Value, Duty Paid, and YoY Growth %.

HSN Analysis: Top product categories by value and percentage contribution.

Supplier Insights: Key suppliers identified by IEC code.

Charts: Visual dashboard featuring line charts for growth trends and pie charts for product category distribution.

Notes: Documentation of assumptions made during data parsing (e.g., logic used for sub-categorizing "Scrubbers" vs. "Baskets").

🛠️ Methodology & Formulas Used
Data Categorization: Used VLOOKUP to map HS Codes to descriptions for accurate product segmentation.

Financial Computation: Calculated Grand Total_INR (TOTAL VALUE_INR + DUTY PAID_INR) to determine the true landed cost.

Time Series Analysis: Extracted years using the YEAR() function to build temporal PivotTables.

YoY Growth: Implemented "Show Values As > % Difference From" in PivotTables to automatically calculate year-over-year performance.

Data Parsing: Used text functions (SEARCH, IF) to classify products into sub-categories based on the Goods Description.

Key Insights
Identification of the top performing HSN codes driving the majority of import value.

Analysis of duty impact on total landed costs across different years.

Trend analysis showing the fluctuation in trade volume from 2017 through 2025.

Next Step
Would you like me to help you create the Line Chart for the Year-wise summary now?
