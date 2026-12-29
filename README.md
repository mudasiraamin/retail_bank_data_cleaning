Retail Bank Transactions — Data Auditing & Cleaning Pipeline

An end-to-end data quality auditing, missing-value diagnosis, and cross-column validation pipeline built in Python (Pandas) on a 1,512-row retail banking dataset covering 450 customers across six branches, ATMs, mobile banking, internet banking, and POS terminals (January 1 – June 30, 2026).

Business Context

Before analyzing channel adoption, transaction failure rates, fee revenue, or fraud alerts, raw banking exports must be audited against strict domain rules. This project transforms a raw transaction export containing type mismatches, out-of-range values, ledger discrepancies, and missing entries into a validated, analysis-ready dataset.

10-Step Data Cleaning & Auditing Workflow


Task 1: Load & Initial Exploration

• Loaded bank_transactions.xlsx into a raw copy (df_raw) and inspected dataset dimensions (1,512 rows × 21 columns), column types (select_dtypes) and categorical distributions (value_counts(dropna=False)).

Task 2: Nullable Integer Type Enforcement (Int64)

• Discrete metrics (customer_age, tenure_months, num_products, credit_score, processing_time_sec, customer_satisfaction) were initially read as decimals (float64) due to NaN entries.
• Converted all discrete columns to Pandas' nullable integer type (Int64) to keep whole numbers strictly whole while supporting missing values.

Task 3: Business Rule Validation (Hidden Missing Values)

• Audited all numerical fields against bank domain rules and converted impossible entries (such as credit_score = 0, negative fees, fees charged on Failed/Reversed transactions and out-of-range ages or ratings) into proper NA values before computing summary metrics.

Task 4: Missing Value Quantification

• Built a consolidated missing value summary table tracking gap counts and percentages per column, identifying complete columns and proving that blanket row deletion (dropna()) would discard the majority of valid transaction records.

Task 5: Missingness Mechanism Diagnosis (MCAR vs. MAR vs. MNAR)

Used groupby diagnostics across customer_segment, tenure_months, channel, and transaction_status to classify every column with gaps:
• Structural Blanks (promo_code): Blanks represent transactions where no promotional campaign code was applied ("No Promo").
• Missing at Random (credit_score): Missing scores cluster among brand-new customers (1–6 months tenure) who lack sufficient credit history.
• Missing Not at Random (customer_satisfaction): Optional post-transaction surveys show higher non-response rates on Failed and Reversed transactions, reflecting survey self-selection bias.
• Missing Completely at Random (MCAR): Low, uniform missingness across remaining fields caused by random logging glitches.

Task 6: Context-Aware Imputation & Missingness Flags

• Added binary missingness indicators (customer_satisfaction_missing, credit_score_missing) to preserve behavioral signals for downstream modeling.
• Imputed gaps using domain-appropriate group medians (by channel, transaction_status, customer_segment and transaction_type), enforced 0 fees on Failed/Reversed transactions and preserved Int64 whole number formatting across all discrete columns.

Task 7: Advanced Cross-Column & Integrity Cleaning

• String Sanitization: Stripped hidden leading/trailing whitespace across categorical columns.
• Deduplication Audit: Verified primary-key uniqueness (transaction_id) and flagged potential same day "double-tap" repeat transactions (is_near_duplicate).
• Accounting Ledger & Overdraft Reconciliation: Verified balance_after against balance_before ± transaction_amount - transaction_fee, flagging ledger discrepancies (balance_discrepancy) and outflows exceeding starting balances (is_overdraft_anomaly).
• Customer Attribute Stability & Date Bounds: Audited customer-level consistency (customer_age, customer_segment, home_branch) across repeat visits and verified all dates fall within the 2026-01-01 to 2026-06-30 reporting window.
• Segment-Aware Outlier Flagging: Computed IQR bounds per customer_segment (is_segment_amount_outlier) to flag unusual amounts relative to each customer tier without deleting legitimate high-value corporate activity.

Task 8: Business Rule Alignment & Chronological Sequence Checks

• Account & Channel Feasibility: Flagged domain-impossible pairings between customer_segment and account_type (is_account_segment_mismatch) as well as channel and transaction_type (is_channel_txn_anomaly).
• Timeline Continuity: Sorted each customer's transactions chronologically to audit balance carryover continuity (balance_after → next balance_before) and verify monotonic tenure_months progression.

Task 9: Imputation Impact Evaluation

• Evaluated overall median vs. channel-specific median imputation on processing_time_sec across Mean, Median, and Variance—retaining channel-specific medians to preserve realistic operational speed differences between physical branch visits and digital channels.

Task 10: Export & Final Verification

• Exported the cleaned and audited dataset to bank_transactions_clean.xlsx (index=False) and re-loaded the file to verify all 1,512 rows, audit flag columns, and 0 remaining empty cells.

Repository Structure

Show Code
Download diagram SVG

Tools & Libraries

• Python 3
• Pandas & NumPy (Data manipulation, nullable types, vectorized accounting checks, group imputation)
• OpenPyXL (Excel file I/O)
• Google Colab / Jupyter Notebook
