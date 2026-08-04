# Project 1: Data Cleaning & Preparation

![Raw_and_Cleaned_Data_Image](Image/Raw and Cleaned_Data Image*.png)

##  Overview
This project focuses on cleaning and preparing a raw 1,200-order e-commerce dataset for analysis. The goal was to identify data quality issues and resolve them before any downstream analysis could be trusted.

##  Goal
Prepare the raw dataset for reliable, accurate analysis.

##  Tools Used
- Microsoft Excel

## Cleaning Steps Performed
1. **Whitespace trimming** — checked all text columns for stray spaces
2. **Missing values** — 309 blank `CouponCode` entries filled with `NONE` 
   (representing orders with no coupon applied) instead of deleting rows
3. **Duplicate check** — verified `OrderID` uniqueness; 0 duplicates found
4. **Number precision** — standardized `UnitPrice` and `TotalPrice` to 2 
   decimal places (29 records reformatted)
5. **Date standardization** — converted `Date` column to ISO 8601 format 
   (YYYY-MM-DD)
6. **Data integrity check** — verified `TotalPrice = Quantity × UnitPrice` 
   across all records; 0 mismatches
7. **Documentation** — Documented every change made in a change log for traceability   


##  Why It Matters
Any analysis built on the raw, uncleaned data would have produced misleading results. For example, blank coupon values would have broken any comparison between discounted and full-price orders, and inconsistent text formatting (spelling, spacing, capitalization) in category columns like Order Status or Payment Method could have caused pivot tables to split one real category into several fake ones — silently corrupting totals.


## Verification Gate
| Check | Result |
|-------|--------|
| Duplicate OrderIDs | 0 |
| Invalid/inconsistent date formats | 0 |
| Missing values remaining | 0 |
| **Status** | **PASSED** |