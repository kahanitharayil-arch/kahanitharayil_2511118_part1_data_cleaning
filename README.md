# Part 1: Data Cleaning and Preparation using Microsoft Excel

## Business Problem Summary

The retail company received order-level sales data collected from multiple internal systems. Since the data came from different sources, it contained several quality issues such as inconsistent text formatting, missing values, incorrect discount values, invalid shipping dates, and inconsistent order and payment statuses.

The objective of this project was to clean the raw dataset and prepare an analysis-ready version that could be used for business reporting, dashboards, and future data analysis. Throughout the project, the original dataset was preserved, while all cleaning and validation work was completed in a separate workbook.

---

# Dataset Description

The dataset contains transactional sales records for a retail business. Each row represents an individual customer order and includes information related to customers, products, sales, profit, discounts, shipping, payment status, and order status.

Some of the important fields included in the dataset are:

* Order ID
* Order Date
* Ship Date
* Customer Name
* Customer Segment
* Region
* State
* City
* Category
* Sub-Category
* Quantity
* Unit Price
* Discount
* Sales
* Cost
* Profit
* Ship Mode
* Payment Status
* Order Status

The dataset required cleaning before it could be used for reliable business analysis.

---

# Tools Used

The entire project was completed using **Microsoft Excel**.

The following Excel features and functions were used during the cleaning process:

* TRIM()
* PROPER()
* SUBSTITUTE()
* IF()
* IFERROR()
* MONTH()
* YEAR()
* Date calculations
* Conditional Formatting
* Find & Replace
* Flash Fill
* Pivot Tables
* Sorting and Filtering

---

# Cleaning Steps Performed

The raw dataset was cleaned systematically to improve consistency and accuracy.

The following tasks were completed:

* Removed extra spaces from text fields.
* Standardized capitalization across all categorical columns.
* Corrected inconsistent category and sub-category names.
* Checked date columns for invalid values.
* Replaced missing Region values with **Unknown**.
* Replaced missing Ship Mode values with **Unknown**.
* Filled missing Discount values with **0** only when permitted by the business rules.
* Identified invalid discount values.
* Verified shipping dates against order dates.
* Created additional calculated columns for sales, profit, shipping delay, and profit margin.
* Added a Data Quality Flag to classify each record as Clean, Warning, or Invalid.
* Created pivot tables to summarize the cleaned dataset.

---

# Business Rules Applied

The dataset was cleaned according to the business rules provided in the assignment.

The following rules were implemented:

* Missing Region values were replaced with **Unknown** and recorded as warnings.
* Missing Ship Mode values were replaced with **Unknown**.
* Missing Discount values were treated as **0** only when the remaining sales information was complete.
* Negative Discount values were flagged as invalid.
* Discounts above the acceptable business range were flagged for review.
* Cancelled Orders were excluded from completed sales summaries.
* Failed Payments were excluded from completed sales summaries.
* Refunded Orders were summarized separately from completed sales.
* Ship Dates occurring before Order Dates were flagged as invalid shipping records.

Rather than deleting invalid records, they were retained and clearly identified using the Data Quality Flag column.

---

# Summary of Data Quality Issues Found

Several common data quality issues were identified during the project.

These included:

* Inconsistent text formatting
* Extra spaces
* Mixed capitalization
* Missing Region values
* Missing Ship Mode values
* Missing Discount values
* Invalid discount percentages
* Incorrect shipping dates
* Cancelled orders
* Failed payment records
* Refunded transactions

Addressing these issues helped improve the overall quality and reliability of the dataset before analysis.

---

# Summary of Final Pivot Reports

After cleaning the data, several pivot tables were created to validate the dataset and provide quick business summaries.

The pivot reports include:

* Sales by Region
* Sales by Product Category
* Profit by Category and Sub-Category
* Orders by Customer Segment
* Order Status Summary
* Payment Status Summary

These reports confirmed that the cleaned dataset could be used for further reporting and dashboard creation.

---

# Key Business Insights

Although this project mainly focused on data cleaning, a few useful business observations became visible from the pivot summaries.

* Some regions generated considerably higher sales than others.
* Technology products contributed more profit than several other categories.
* Cancelled and failed payment orders represented transactions that should not be included in completed sales reporting.
* Refunded orders should always be monitored separately because they directly affect realized revenue.
* Standardizing the dataset greatly improved reporting consistency across different business dimensions.

These insights demonstrate why proper data cleaning is an essential first step before conducting any business analysis.

---

# Assumptions and Limitations

### Assumptions

While cleaning the dataset, the following assumptions were made:

* Missing Region values represented unavailable information and were labelled **Unknown**.
* Missing Ship Mode values were also labelled **Unknown**.
* Missing Discount values were replaced with **0** only when enough information was available to calculate sales correctly.
* Invalid records were flagged instead of deleted to preserve the original transaction history.

### Limitations

This project has a few limitations.

* Unknown values may slightly reduce the accuracy of some regional analyses.
* The dataset was cleaned using only the information available in the workbook.
* External validation with operational systems was not possible.
* Some flagged records may require manual review before being used for important business decisions.

---

# Screenshots Included

The repository contains screenshots showing different stages of the project.

* **raw_data_preview.png** – Preview of the original dataset before cleaning.
* **cleaned_data_preview.png** – Preview of the cleaned dataset after applying transformations.
* **pivot_summary_1.png** – First pivot table summarizing the cleaned data.
* **pivot_summary_2.png** – Second pivot table summarizing the cleaned data.

These screenshots provide evidence of the cleaning process and demonstrate the successful completion of the assignment.

---

# Project Conclusion

This project successfully transformed a raw retail sales dataset into a clean and analysis-ready dataset using Microsoft Excel. Data quality issues were identified, corrected, and documented while following the required business rules. Additional calculated columns were created to improve future analysis, and pivot tables were generated to validate the cleaned data.

Overall, the project demonstrates the importance of data cleaning in the business analytics process. Accurate reporting and reliable decision-making depend on having clean, consistent, and well-documented data before any analysis or visualization is performed.
