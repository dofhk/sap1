[Course home](../README.md) / [PDF filenames and pages](REFER_PDF.txt) / [All steps as text](ALL_TASKS.txt)

# M1 · Workbench and tables

Find the right screen, inspect demo objects, then create and load three tables.

Tasks 1–3 use shared examples. Task 4 creates personal tables. For the official data load, pause after creating the tables and use M5 Tasks 1–2, then return to verify the rows.

| Open a task | Curriculum | Read alongside |
|---|---|---|
| [M1 T1 · Explore the Web-based Development Workbench](../M1/T1-workbench/) | 2 | [Workbench exercise, pp. 1–5](../References/C2/03_Native_Development_Chapter_01_Web-based_Develeopment_Workbench_Exercise_en.pdf) |
| [M1 T2 · Inspect a table and display its rows](../M1/T2-table-inspection/) | 1 | [Data modeling exercise, pp. 1–2](../References/C1/03_Introduction_to_SAP_HANA_Chapter_3_Data_Modeling_Exercise_en.pdf) |
| [M1 T3 · Trace the product view to its source](../M1/T3-trace-projection/) | 1 | [Data modeling exercise, p. 3](../References/C1/03_Introduction_to_SAP_HANA_Chapter_3_Data_Modeling_Exercise_en.pdf) |
| [M1 T4 · Create and populate customer, product and sales tables](../M1/T4-create-and-load/) | 1 | [Case study, pp. 2–8](../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf)<br>[Case study solution, pp. 1–13](../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) |

## Practise without the steps

### M1 T1

Open the sample UI5 application and demonstrate the Editor.

**Check**
The demo dashboard in one tab and gbi-demo → UI5App → index.html in the Editor.

### M1 T2

Display the structure and contents of the demo customer table.

**Check**
Show both views. The reference dataset contained 42 customer records. A query returning one count row can still report 42 records.

### M1 T3

Display a calculation view and identify its input table.

**Check**
Identify the input table, trace one line and name the seven outputs. Show that INTERNAL_PRICE is retained.

### M1 T4

Create column-store tables for customer and product master data and sales transactions. Load the sample data.

**Check**
Show the activated definitions, the target contents and evidence of the chosen load. One demo snapshot contained 42 customer versions, 105 products and 48,384 sales lines.

[First task](../M1/T1-workbench/) · [All modules](../README.md)
