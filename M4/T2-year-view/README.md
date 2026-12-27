[All modules](../../README.md)  /  [M4](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M4 T2 · Display customer segments for a chosen year

**Curriculum 3** · Data Mining

Pass a table function’s results to a graphical calculation view and verify one year.

> **Practice example.** The college lists this task under M4. The assigned forecasting material does not specify a segmentation rule or a function signature. The worked example below counts distinct orders. Replace it with the rule and fields in your question. It has not been tested on the lab server.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Build a calculation view using a table function for customer segmentation.
- Display the annual segments for a given year or prompt the user for a year.

## Steps

1. Complete **M4 T1** or locate the assigned function. Run file 01 for the practice function. Choose a year that returned rows. Keep this result open for comparison.
2. In **Editor → Content → gbi-student-XXX** choose **New → Calculation View**. For the practice example use **CV_SEG_PRACTICE_XXX** and data category **Dimension**.
3. Select the existing **Projection → +**. Find **TF_SEG_PRACTICE_XXX** under GBI_XXX. Select the table function as source if supported by the installed editor.
4. Open **Mapping**. Move SALES_YEAR, CUSTOMER_NUMBER, ORDERS and SEGMENT to the output. The sample function returns all years.
5. For a **fixed year**, paste file 02 into **Projection → Filter Expression**. Use the same year as in step 1.
6. For a **year prompt**, use an input parameter instead of the fixed expression. In Semantics → Parameters/Variables create an integer input IP_YEAR. In the projection expression editor insert SALES_YEAR, an equals sign and the parameter from its list. If the supplied function itself takes a year argument, use the editor’s input mapping to bind the parameter to that argument.
7. Open **Semantics → Columns**. Keep the four example fields as attributes, identifying the row by year and customer. Save, activate and run. Supply the year if prompted.
8. Compare the returned customers and segments with step 1. Every visible year should match the request. Try a second year with data if the prompt is enabled.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-compare-year.txt](code/01-compare-year.txt) | SQL Console |
| [02-fixed-year.txt](code/02-fixed-year.txt) | Projection → Filter Expression |

## Check your result

**Show the examiner**

The function in the source panel, the year restriction and the resulting customer list.

**If it goes wrong**

If no function appears, check the schema, activation, grants and whether this Workbench supports table-function sources. A successful SQL test verifies the function only. If the list is empty, check that the selected year exists.

**How to explain it**

The function calculates a segment per customer-year. The example view chooses which year to show.

**Related walkthroughs**

- [M4 T1 · Create a customer segmentation table function](../../M4/T1-table-function/)

## Follow the source pages

- [College task list · 1](../../References/College/MODULE%20CURRICULUM%20MAPPING.pdf) — Module 4 Task 2 lists the objective only.
- [Segmentation practice · 2](../../References/College/SAP_M4_Segmentation_Practice.pdf) — Practice graphical view and single-year check.

The course mapping lists Curriculum 3, 06_Data_Mining_Chapter_01_Forecasting_Case_Study_en.pdf. Its pages could not be verified. The included three-page forecasting PDF is a rendering of 25NHOP715-SAP-forecasting.docx. The two-page segmentation PDF is a practice example, with no official thresholds supplied.

---

Next in syllabus order → [M4 T3 · Forecast sales revenue for the next 12 months](../../M4/T3-forecast/)
