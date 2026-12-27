[All modules](../../README.md)  /  [M4](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M4 T3 · Forecast sales revenue for the next 12 months

**[Task 15 in the college Word handout](../../References/College/25NHOP715-SAP-forecasting.docx)** · [PDF pages 1–3](../../References/College/25NHOP715-SAP-forecasting.pdf)

Use Catalog → SQL Console for every step. You only need to read the shared forecast view.

Supply monthly revenue and seven settings to PAL. Look for the final 12 periods in the result.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Forecast next year’s sales using triple exponential smoothing.
- Inspect the PAL procedure, prepare the input and parameter tables and display the forecast.

> **Before copying SQL from the handout**
>
> On page 2, write to SALES_REVENUE_TS_PAL in your own schema. Keep the shared gbi-demo view in the FROM clause. On page 3, pass TS_PARAM as the second argument because that is the table you created. Files 05 and 16 already make these corrections.

## First choose the correct run

Go to **Fiori → Curriculum 1 → SAP HANA Catalog → blue SQL icon**. Open one text file at a time, paste its statement into the console, select it through the semicolon and press the green **Run** triangle. Check the result grid and the newest log line after each statement.

- **First run** with no input tables. Follow files **01–16** in order.
- **Already populated**. Run **01, 06, 15**. If the inputs are correct, run **16**. Repeating the INSERT files can duplicate data.
- **Partially created**. Skip CREATE for existing tables. Fill only verified empty inputs or missing settings. Inspect unexpected rows before doing anything else.

## Step 1. Inspect the procedure

Run 01 and check your own schema. Run 02 and 03 for the signature and field types. In **_SYS_AFL**, GBI_211_PAS3_1_TRIPLESMOOTH receives two input tables and returns a result table. PAL means Predictive Analysis Library.

## Step 2. Build P1

Use 04 to create SALES_REVENUE_TS_PAL. File 05 takes the demo revenue forecast view, groups revenue by year and month, and numbers the monthly totals in chronological order. Use two underscores on each side of ID. Run 06 and verify one row per period. The course sample has IDs 1–60.

## Step 3. Build P2

Use 07 to create TS_PARAM. Insert each row once with 08–14. Run 15 and verify exactly one row per setting.

| Files | Name | Value | Column |
|---|---|---:|---|
| 08–10 | ALPHA, BETA, GAMMA | 0.1 each | doubleArgs |
| 11–12 | CYCLE, FORECAST_NUM | 12 each | intArgs |
| 13–14 | SEASONAL, INITIAL_METHOD | 1 each | intArgs |

ALPHA, BETA and GAMMA tune the level, trend and seasonal component. CYCLE sets a yearly season in monthly data. FORECAST_NUM requests twelve new months. Remember **3 decimals, 2 twelves, 2 ones**.

## Step 4. Return P3

Run 16. Keep the **?** as the output placeholder. In the tested sample the result had 72 rows with TIME and Forecasted_Revenue. Periods 61–72 are the forecasts following the 60 input months. Do not call all 72 rows future predictions.

## Check the forecast dates

If period 1 is January 2007, period 60 is December 2011. Periods 61 and 72 should correspond to January and December 2012. Use this check only for the 2007–2011 sample.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-schema.txt](code/01-schema.txt) | SQL Console |
| [02-inspect-signature.txt](code/02-inspect-signature.txt) | SQL Console |
| [03-inspect-columns.txt](code/03-inspect-columns.txt) | SQL Console |
| [04-create-history.txt](code/04-create-history.txt) | SQL Console |
| [05-insert-months.txt](code/05-insert-months.txt) | SQL Console |
| [06-check-months.txt](code/06-check-months.txt) | SQL Console |
| [07-create-settings.txt](code/07-create-settings.txt) | SQL Console |
| [08-alpha.txt](code/08-alpha.txt) | SQL Console |
| [09-beta.txt](code/09-beta.txt) | SQL Console |
| [10-gamma.txt](code/10-gamma.txt) | SQL Console |
| [11-cycle.txt](code/11-cycle.txt) | SQL Console |
| [12-forecast-num.txt](code/12-forecast-num.txt) | SQL Console |
| [13-seasonal.txt](code/13-seasonal.txt) | SQL Console |
| [14-initial-method.txt](code/14-initial-method.txt) | SQL Console |
| [15-check-settings.txt](code/15-check-settings.txt) | SQL Console |
| [16-run-forecast.txt](code/16-run-forecast.txt) | SQL Console |

## Check your result

**Show the examiner**

Show the 60 monthly inputs, seven settings and the last twelve forecast values for the reference sample.

**If it goes wrong**

If a table exists, inspect rather than recreate it. For a parameter mismatch compare column order and SQL types against 03. A missing procedure or missing EXECUTE permission needs lab support.

**How to explain it**

Triple exponential smoothing accounts for level, trend and seasonality.

## Follow the source pages

- [Forecasting, Task 15 · 1–3](../../References/College/25NHOP715-SAP-forecasting.pdf) — Teacher Task 15. Signature pp. 1–2, history p. 2, parameters pp. 2–3 and CALL p. 3.

Use [the Word handout](../../References/College/25NHOP715-SAP-forecasting.docx) for M4 forecasting (Task 15). The PDF has the same three pages. T1 and T2 are separate practice examples based on the college task list. The Word handout covers only T3.

---

Next in syllabus order → [M5 T1 · Connect a remote source and three virtual tables](../../M5/T1-remote-tables/)
