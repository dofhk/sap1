[All modules](../../README.md)  /  [M1](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M1 T2 · Inspect a table and display its rows

**Curriculum 1** · Introduction to SAP HANA

Read column definitions first, then show the stored customer records.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Display the structure and contents of the demo customer table.
- What are the data type and size of COUNTRY? Is the table a row store or column store?

## Steps

1. Go to **Fiori → Curriculum 1 → SAP HANA Catalog**. In the left navigator expand **Catalog → GBI_DEMO → Tables**.
2. Locate **GBI_DEMO_CUSTOMER**. Use the full name, since the schema also contains similarly named objects.
3. Right-click → **Open Definition**. Read the Type field above the grid. In **Columns**, locate COUNTRY and read SQL Data Type and Dim. The exercise uses **NVARCHAR(2)** and **COLUMN** storage.
4. Right-click the same table → **Open Content**. Point to the customer number, name and city in a single record. Read the row count above the grid.
5. If asked for an exact count, open the blue **SQL** icon in Catalog, paste file 01 and click the green triangle. The count value appears inside the single result row.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-count-demo-customers.txt](code/01-count-demo-customers.txt) | SQL Console |

## Check your result

**Show the examiner**

Show both views. The reference dataset contained 42 customer records. A query returning one count row can still report 42 records.

**If it goes wrong**

Seeing field names and data types means Definition is open. For customer names choose Open Content. Clear any active grid filter.

**How to explain it**

A definition describes the allowed columns and types. Content is the data currently stored.

## Follow the source pages

- [Data modeling exercise · 1–2](../../References/C1/03_Introduction_to_SAP_HANA_Chapter_3_Data_Modeling_Exercise_en.pdf) — p. 1 login, p. 2 Task 2, Open Definition and Open Content.

---

Next in syllabus order → [M1 T3 · Trace the product view to its source](../../M1/T3-trace-projection/)
