# DecoLab-internship-
# Project 1: Data Cleaning & Preparation
**Analyst:** Aleke James 

##  Objective
Established a reliable data foundation by transforming a raw e-commerce dataset into a clean, analysis-ready source of truth.  
 *"Before building predictive models or dashboards, mastering the art of scrubbing raw, messy datasets into reliable sources of truth is essential."* – DecodeLabs Project 1 Guidelines

## ✅ Mandatory Proof Requirements Met
As required by the project rubric, I have verified and confirmed:
-   **Zero Duplicate OrderIDs:** Verified using `data.duplicated(subset=['OrderID']).sum()` → Result: `0`
-   **Zero Incorrectly Formatted Dates:** All dates successfully converted to `datetime64[ns]` with no parsing errors (`NaT` count = 0).
-   **Missing Values Handled:** Blank `CouponCode` entries filled with `"No Coupon"` to preserve analytical validity.

##  Key Cleaning Actions Performed
 Missing CouponCodes found and Filled NaN with "No Coupon"  which Prevents skewed marketing analysis; distinguishes "no discount" from missing data. 
   Numeric Validation - Enforced int64/float64 types to Prevents calculation errors in revenue analysis. 
 Outlier Detection - Flagged high-value transactions via IQR and Retained legitimate bulk orders (e.g., 5 laptops) to maintain revenue accuracy. 

## ️ Tools & Technologies
-   **Python:** Pandas, NumPy
-   **File Formats:** Excel (.xlsx), CSV
-   **Version Control:** Git/GitHub

