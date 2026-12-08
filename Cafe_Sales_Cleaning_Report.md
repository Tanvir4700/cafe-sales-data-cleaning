# **Cafe Sales Dataset — Data Cleaning Report**

**Project: Cafe Sales Dataset Cleaning**  
**Dataset: Cafe Sales — Dirty Data for Cleaning Training**  
**Dataset Creator: Ahmed Mohamed**  
**Original Source: [Kaggle — Cafe Sales Dataset](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)**  
**Dataset License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)**  
**Records Processed: 10,000**  
**Original Columns: 8**  
**Output: `cafe_sales_cleaned.csv`**

---

## **1\. Project Overview**

**The objective of this project was to investigate and improve the data quality of a cafe sales transaction dataset.**

**The dataset contained missing values, non-standard missing-value placeholders, and fields requiring consistency checks.**

**The cleaning process focused on recovering missing information where sufficient evidence was available, validating existing records, and preserving uncertain data rather than introducing unsupported values.**

**All 10,000 original transaction records and all 8 original columns were retained.**

## **2\. Initial Data Quality Findings**

**The initial investigation identified two non-standard placeholder values:**

* **`UNKNOWN`**  
* **`ERROR`**

**Both were interpreted as missing-value candidates during data import.**

**After accounting for these placeholders, the dataset contained 10,082 missing cells.**

**The initial missing-value distribution was:**

| Column | Initial Missing Values |
| :---- | :---- |
| **Transaction ID** | **0** |
| **Item** | **969** |
| **Quantity** | **479** |
| **Price Per Unit** | **533** |
| **Total Spent** | **502** |
| **Payment Method** | **3,178** |
| **Location** | **3,961** |
| **Transaction Date** | **460** |
| **Total** | **10,082** |

**The investigation also confirmed that there were no exact duplicate rows or duplicate Transaction IDs.**

## **3\. Cleaning Operations Performed**

### **3.1 Placeholder Handling**

**The values `UNKNOWN` and `ERROR` were interpreted as missing values during CSV import.**

**The original source file was not modified.**

### **3.2 Numeric Data Recovery**

**The numerical fields `Quantity`, `Price Per Unit`, and `Total Spent` were investigated together using the relationship:**

**Total Spent \= Quantity × Price Per Unit**

**Missing values were reconstructed whenever the other two required fields were available.**

| Field | Values Recovered |
| :---- | :---- |
| **Total Spent** | **462** |
| **Price Per Unit** | **495** |
| **Quantity** | **441** |
| **Total** | **1,398** |

**A further 58 records had two missing numerical fields each. These could not be reconstructed through the available arithmetic relationship, so their missing values were retained.**

**All recovered numerical values passed the subsequent validation checks.**

### **3.3 Item Recovery**

**The relationship between `Item` and `Price Per Unit` was investigated.**

**Four observed unit prices uniquely corresponded to four observed item categories:**

| Unit Price | Inferred Item |
| :---- | :---- |
| **1.0** | **Cookie** |
| **1.5** | **Tea** |
| **2.0** | **Coffee** |
| **5.0** | **Salad** |

**Prices of 3.0 and 4.0 were excluded from recovery because each corresponded to two different item categories.**

**Using this observed mapping, 489 missing Item values were recovered.**

**This inference assumes that the observed item-to-price relationship is stable within the dataset. It is not a guarantee of the cafe's actual pricing policy.**

**The remaining 480 missing Item values were retained because the available information was insufficient for reliable identification.**

## **4\. Unresolved Missing Values**

**Some missing values could not be reliably reconstructed from the available records.**

**The following values were therefore retained:**

| Column | Remaining Missing Values |
| :---- | :---- |
| **Item** | **480** |
| **Quantity** | **38** |
| **Price Per Unit** | **38** |
| **Total Spent** | **40** |
| **Payment Method** | **3,178** |
| **Location** | **3,961** |
| **Transaction Date** | **460** |
| **Total** | **8,195** |

**Payment methods could not be inferred reliably because the observed categories — Cash, Credit Card, and Digital Wallet — appeared across both locations.**

**Missing locations and transaction dates also lacked sufficient supporting information for reconstruction.**

**No arbitrary assignments or fabricated values were introduced.**

## **5\. Final Validation Results**

**The cleaned dataset underwent a final quality-control process.**

| Validation Check | Result |
| :---- | :---- |
| **Final records** | **10,000** |
| **Final columns** | **8** |
| **Exact duplicate rows** | **0** |
| **Duplicate Transaction IDs** | **0** |
| **Remaining literal placeholders** | **0** |
| **Non-positive Quantity values** | **0** |
| **Non-positive Price Per Unit values** | **0** |
| **Non-positive Total Spent values** | **0** |
| **Fractional Quantity values** | **0** |
| **Arithmetic mismatches** | **0** |
| **Invalid Transaction ID formats** | **0** |
| **Dates outside 2023** | **0** |

**All complete numerical records satisfied the relationship:**

**Total Spent \= Quantity × Price Per Unit**

**Transaction IDs followed the observed `TXN_` followed by digits format, and all valid transaction dates fell within 2023\.**

## **6\. Final Dataset Summary**

| Metric | Result |
| :---- | :---- |
| **Original records** | **10,000** |
| **Final records** | **10,000** |
| **Original columns** | **8** |
| **Final columns** | **8** |
| **Numeric values recovered** | **1,398** |
| **Item values recovered** | **489** |
| **Total values recovered** | **1,887** |
| **Remaining missing cells** | **8,195** |
| **Records deleted** | **0** |

**The temporary `Expected Total` helper column used during validation was excluded from the final output.**

**The cleaned CSV was independently reloaded and checked. Its dimensions and missing-value distribution matched the final working DataFrame.**

## **7\. Deliverable**

**File: `cafe_sales_cleaned.csv`**

**The deliverable preserves all original transaction records and columns while incorporating the documented recovery operations and validation checks.**

## **8\. Limitations and Recommendations**

**The following limitations should be considered when using the cleaned dataset:**

* **Some transaction details remain missing because they could not be reliably reconstructed.**  
* **Item recovery relies on the assumption that observed unit prices are stable within this dataset.**  
* **The original source data should be consulted if complete transaction details are required.**  
* **Remaining missing values should not be interpreted as confirmed zero values or known transaction details.**

**Any additional recovery should be based on authoritative source records or confirmation from the data owner.**

## **9\. Conclusion**

**The Cafe Sales dataset underwent a structured data-quality investigation, cleaning, and validation process.**

**A total of 1,887 missing values were recovered using observed mathematical and categorical relationships. All original transaction records were preserved, and no unsupported values were introduced.**

**The final dataset passed the documented structural, numerical, arithmetic, identifier, and date validation checks.**

**The cleaned CSV is provided as the final deliverable, with unresolved missing values transparently retained.**

---

**End of Report**

&nbsp;