# Cleaning Log

## Part 1 – Data Cleaning & Business Rule Application

### Introduction

The raw sales dataset contained several data quality issues that could affect the accuracy of analysis and business reporting. Before performing any calculations or creating summary reports, the dataset was cleaned and standardized in a separate workbook (`cleaned_orders.xlsx`). The objective was to create an analysis-ready dataset while keeping the original data unchanged.

---

# 1. Issues Identified in the Raw Dataset

During the initial inspection of the dataset, the following issues were identified:

* Extra spaces before and after text values.
* Inconsistent use of uppercase and lowercase letters.
* Different spellings and formatting for similar categories.
* Missing values in important fields such as **Region**, **Ship Mode**, and **Discount**.
* Invalid discount values, including negative discounts and discounts greater than the acceptable business range.
* Cancelled orders mixed with completed orders.
* Failed payment records included with successful transactions.
* Refunded orders stored together with completed sales.
* Ship dates occurring before order dates.
* Inconsistent date formatting.
* Missing values that could affect sales and profit calculations.

These issues needed to be resolved to ensure that the dataset could be used confidently for further analysis.

---

# 2. Cleaning Actions Performed

The following cleaning steps were completed before any business analysis was performed.

### Text Standardisation

To improve consistency, the following text columns were cleaned:

* Customer Name
* Segment
* Region
* State
* City
* Category
* Sub-Category
* Ship Mode
* Payment Status
* Order Status

The following Excel functions and tools were used where appropriate:

* TRIM()
* PROPER()
* SUBSTITUTE()
* Find & Replace
* Flash Fill

Extra spaces were removed, capitalization was standardized, and inconsistent text entries were corrected wherever necessary.

---

### Date Validation

The **Order Date** and **Ship Date** columns were checked to ensure they were stored as valid Excel dates.

Records where the Ship Date occurred before the Order Date were not deleted. Instead, they were flagged as invalid so they could be reviewed separately.

---

### Missing Value Handling

Missing values were handled according to the business rules provided in the assignment.

* Missing **Region** values were replaced with **"Unknown"**.
* Missing **Ship Mode** values were replaced with **"Unknown"**.
* Missing **Discount** values were replaced with **0** only when all remaining sales fields were complete and valid.

Any remaining missing values that could not be confidently corrected were flagged for review.

---

### Data Validation

The dataset was checked for:

* Negative discounts
* Discounts outside the allowed business range
* Missing critical information
* Invalid shipping dates
* Incorrect payment status
* Order status inconsistencies

Rather than deleting these records, they were marked using the **Data Quality Flag** column so that business users could review them later.

---

# 3. Business Rules Applied

The following business rules were implemented during the cleaning process.

| Business Rule                | Action Taken                                                      |
| ---------------------------- | ----------------------------------------------------------------- |
| Missing Region               | Replaced with **"Unknown"** and recorded as a warning.            |
| Missing Ship Mode            | Replaced with **"Unknown"** and recorded as a warning.            |
| Missing Discount             | Filled with **0** only when other sales information was complete. |
| Negative Discount            | Flagged as **Invalid**.                                           |
| Discount Above Allowed Range | Flagged as **Invalid**.                                           |
| Cancelled Orders             | Excluded from completed sales summaries.                          |
| Failed Payments              | Excluded from completed sales summaries.                          |
| Refunded Orders              | Included in a separate refund summary instead of completed sales. |
| Ship Date Before Order Date  | Flagged as an invalid shipping record for review.                 |

These rules helped ensure that business reports accurately reflected completed and valid transactions.

---

# 4. Calculated Columns Created

Several additional columns were created to improve data quality and support future analysis.

### cleaned_discount

A standardized version of the discount field after applying all business rules.

---

### calculated_sales

Sales were recalculated using:

**Quantity × Unit Price × (1 − Cleaned Discount)**

This ensured that sales values remained consistent throughout the dataset.

---

### calculated_profit

Profit was calculated using:

**Calculated Sales − Cost**

This provided a consistent profit value based on the cleaned sales data.

---

### profit_margin

Profit Margin was calculated using:

**Calculated Profit ÷ Calculated Sales**

This metric makes it easier to compare profitability across different orders.

---

### shipping_delay_days

Calculated as:

**Ship Date − Order Date**

This measures how many days were required to deliver each order.

---

### order_month

Extracted from the Order Date to support monthly reporting and trend analysis.

---

### order_year

Extracted from the Order Date to support yearly comparisons.

---

### data_quality_flag

Each record was assigned one of the following values:

* **Clean** – Record meets all business rules.
* **Warning** – Minor issue corrected during cleaning.
* **Invalid** – Record violates one or more business rules and requires review.

---

# 5. Assumptions Made

While cleaning the dataset, a few assumptions were necessary.

* Missing Region values were assumed to be unavailable rather than incorrect, so they were labelled **Unknown**.
* Missing Ship Mode values were also labelled **Unknown**.
* Missing discounts were treated as zero only when enough information was available to calculate sales correctly.
* Invalid records were flagged instead of deleted to preserve the original transaction history.
* Cancelled and failed payment records were retained in the dataset but excluded from business performance summaries.

These assumptions were made to preserve as much original information as possible while still producing reliable analysis.

---

# 6. Records Removed

No transaction records were permanently deleted from the cleaned dataset.

Keeping all records improves transparency and allows future audits if required.

Instead of removing problematic records, invalid transactions were identified using the **Data Quality Flag** column.

---

# 7. Records Flagged

Records were flagged whenever they violated business rules.

Examples include:

* Missing Region
* Missing Ship Mode
* Missing Discount
* Negative Discount
* Discount above the allowed range
* Ship Date earlier than Order Date
* Cancelled Orders
* Failed Payments
* Refunded Orders

Flagging records allows the business to investigate data quality issues without losing valuable historical information.

---

# 8. Limitations of the Cleaning Process

Although the dataset has been cleaned and prepared for analysis, some limitations still remain.

* Unknown values may reduce the accuracy of regional or shipping analysis.
* Business rules were applied only using the information available in the dataset.
* External validation, such as checking customer information or shipping records against operational systems, was not possible.
* Some flagged records may require manual review before making important business decisions.

---

# Conclusion

The cleaning process successfully transformed the raw dataset into a structured, analysis-ready dataset while following all required business rules. Text fields were standardized, missing values were handled consistently, calculated columns were created, and invalid records were clearly flagged instead of removed. As a result, the cleaned dataset provides a reliable foundation for pivot tables, dashboards, and business analysis while maintaining transparency throughout the data preparation process.
