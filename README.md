# Monthly Sales & Bank Deposit Reconciliation Model (Excel Audit)

> **Live Workbook:** [Download the complete 2-tab Excel Model (.xlsx)](./Monthly_Sales_Bank_Reconciliation_Sample.xlsx)  
> *Note: Built using a 20-transaction synthetic sample dataset for a fictional business (`Meridian Supply Co.`, November 2026) to demonstrate automated sales-to-bank audit workflows.*

---

## Executive Summary
A dynamic, 100% formula-driven Microsoft Excel reconciliation workbook built to match monthly B2B invoices and card processor payouts (Stripe, Square, PayPal) against actual bank statement deposits. Using nested `IF`/`AND` logic, `SUMIFS`, `COUNTIF`, and color-coded conditional formatting, the model isolates exact matches, missing deposits, unrecorded fees, and refund mismatches down to a **$0.00 unexplained variance**.

### Key Highlights
| Metric | Result |
| :--- | :--- |
| **Total Transactions Audited** | 20 (B2B Invoices, Stripe, Square, PayPal) |
| **Total Book Sales / Payouts** | $45,256.50 |
| **Actual Bank Statement Deposits** | $41,400.70 |
| **Total Gross Variance (Bank − Book)** | -$3,855.80 |
| **Missing Deposits / In Transit (2 items)** | -$3,415.00 |
| **Refund / Short-Pay Mismatches (2 items)** | -$365.00 |
| **Unrecorded Processor & Wire Fees (3 items)** | -$75.80 |
| **Exact Match Rate** | 65.0% (13 of 20) |
| **Unexplained Reconciliation Variance** | **$0.00 (RECONCILED)** |

---

## Model Architecture (2 Dynamic Tabs)
1. **Reconciliation Dashboard** — 6 live KPI cards, a Monthly Sales-to-Bank Cash Bridge proving `$0.00` unexplained variance, dynamic `COUNTIF`/`SUMIFS` summaries by audit status and payment channel, and a variance root-cause bar chart.
2. **Sales vs. Bank Recon** — 20-row audit ledger separating editable blue inputs from formula-driven variance checks (`Gross Variance`, `Net Open Variance`, and `Auto-Flag Status`) with conditional formatting that highlights exact matches (green), missing deposits (red), unrecorded fees (blue), and refund mismatches (amber).

---

## Visual Walkthrough

### 01 | Reconciliation Dashboard & Cash Bridge
![Reconciliation Dashboard](./Reconciliation_Dashboard_Preview.png)

### 02 | Transaction Ledger & Automated Exception Flags
![Sales vs. Bank Reconciliation Ledger](./Sales_vs_Bank_Recon_Preview.png)

---

## Tools & Skills Demonstrated
`Microsoft Excel` • `Bank Reconciliation` • `Account Reconciliation` • `Variance Analysis` • `IF / SUMIFS / COUNTIF` • `Conditional Formatting` • `Audit Trails`
