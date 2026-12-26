# Week-2-Excel-Retail-Sales-Analysis
# Retail Sales Analysis Using Microsoft Excel

## Project Overview

This project was completed as part of the **WeIntern Data Analytics Internship – Week 2**.

The objective was to analyse retail sales data using Microsoft Excel, perform data cleaning and validation, calculate important business metrics, and identify meaningful insights from the dataset.

The project focuses on understanding sales performance, profitability, transaction patterns, and data quality.

## Tools Used

- Microsoft Excel
- Excel Formulas
- Statistical Analysis
- Conditional Formatting

## Dataset Information

- **Dataset:** Superstore Retail Sales Dataset
- **Total Records:** 700
- **Original Columns:** 21
- **Source:** Superstore retail sales dataset provided for the project.

The original dataset and cleaned dataset are maintained separately.

## Project Workflow

1. **Data Understanding**
   - Examined the dataset structure, columns, and records.
   - Identified the data types and important business fields.

2. **Data Cleaning and Validation**
   - Checked missing values and duplicate records.
   - Validated sales, quantity, and date values.
   - Checked negative profit records.
   - Preserved leading zeros in postal codes.
   - Added calculated columns.

3. **Mathematical Calculations**
   - Total Cost = Sales − Profit
   - Profit Margin (%) = (Profit / Sales) × 100

4. **Statistical Analysis**
   - Total Sales
   - Total Profit
   - Average Transaction Sales
   - Median Transaction Sales
   - Mode Quantity
   - Standard Deviation of Sales
   - Maximum Transaction Sales
   - Minimum Transaction Sales
   - Total Quantity Sold
   - Total Transactions

5. **Conditional Formatting**
   - Highlighted negative profit values.
   - Highlighted above-average sales.
   - Applied data bars to sales values.

## Key Results

| Metric | Result |
|---|---:|
| Total Sales | 180,910.21 |
| Total Profit | 15,189.81 |
| Average Transaction Sales | 279.61 |
| Median Transaction Sales | 63.77 |
| Total Quantity Sold | 2,559 |
| Total Transactions | 647 |

## Data Validation Results

| Validation Check | Result |
|---|---:|
| Missing Values | 0 |
| Duplicate Records | 0 |
| Negative Sales | 0 |
| Zero Sales | 0 |
| Negative Quantity | 0 |
| Zero Quantity | 0 |
| Negative Profit Records | 135 |
| Invalid Dates | 0 |

Negative profit records were retained because they represent valid business losses rather than incorrect data.

## Key Findings

1. Average transaction sales (279.61) were higher than median transaction sales (63.77), indicating that some high-value transactions increased the average.
2. The standard deviation of 689.86 indicates considerable variation in transaction sales.
3. Total sales of 180,910.21 generated an overall positive profit of 15,189.81.

## Repository Structure

```text
Week-2-Excel-Retail-Sales-Analysis/
│
├── Dataset/
│   ├── Raw Dataset/
│   └── Cleaned Dataset/
│
├── Excel Analysis/
│   └── Excel Analysis Workbook
│
└── README.md
```

## Conclusion

This project provided practical experience in data cleaning, validation, mathematical calculations, and statistical analysis using Microsoft Excel.

The analysis helped transform raw retail data into structured information and meaningful business findings that can support better decision-making.

---

**Internship:** WeIntern Pvt. Ltd.  
**Project:** Week 2 – Excel Retail Sales Analysis  
**Completed by:** Sakshi Bhandari
