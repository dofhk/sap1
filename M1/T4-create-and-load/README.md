[All modules](../../README.md)  /  [M1](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M1 T4 · Create and populate customer, product and sales tables

**Curriculum 1** · Introduction to SAP HANA

Create three database tables in your own schema, then use the loading method specified by the question.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create column-store tables for customer and product master data and sales transactions. Load the sample data.
- Define the primary keys, load the three CSV files and verify the physical targets.

## A. Create one design file per table

1. In **Curriculum 1 → Catalog → SQL Console** run file 00. Check that the returned schema is your own. Replace XXX in all names and files with your assigned suffix.
2. Open **Editor → Content → gbi-student-XXX**. Right-click → **New → File**. Use the actual SAP name in the code list, without the leading sequence number or final .txt.
3. Create **CUSTOMER_ATTR_XXX.hdbtable** from 01. Save and verify activation in the bottom log. Repeat with 02 for **PRODUCT_ATTR_XXX.hdbtable** and 03 for **SALES_XXX.hdbtable**.
4. In Catalog refresh **GBI_XXX → Tables**. Each table name starts with gbi-student-XXX::. Open Definition and verify these keys.

| Table | Columns | Key | Reason |
|---|---:|---|---|
| CUSTOMER_ATTR_XXX | 7 | CUSTOMER_NUMBER + VALID_TO | Keeps different validity periods |
| PRODUCT_ATTR_XXX | 8 | PRODUCT | One row per product |
| SALES_XXX | 12 | ORDER_NUMBER + ORDER_ITEM | One order can contain multiple items |

## B. Load the tables

1. Run file 04 before any load. If a destination contains records, inspect it before proceeding. Never truncate a shared or graded table.
2. For the assigned CSV method, follow **M5 T1**, then **M5 T2**. Create the virtual sources, map the fields and run three graphs into empty physical targets.
3. Return here, run 04 again and open each physical table with **Open Content**. Verify that the dates and customer codes are sensible and the order lines have prices and quantities.

## C. Optional demo fallback, only with permission

If the agent is down and the instructor allows a demo copy, use files 05–07 individually for empty targets. Check the table name and the target schema first. Each INSERT skips a nonempty destination, including a partial one. The demo source spells SALES_ORGANISATION with S. The new target uses Z. These copies support modeling practice but cannot prove a CSV graph ran.

## Reusing an older package

The existing objects may end in product_attr_XXX and sales_attr_XXX. Quoted identifiers are case-sensitive. If those are the populated tables, substitute the exact names throughout the queries and the M3 data-source dialogs. Do not create or load a second set just to match a filename.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [00-current-schema.txt](code/00-current-schema.txt) | SQL Console |
| [01-CUSTOMER_ATTR_XXX.hdbtable.txt](code/01-CUSTOMER_ATTR_XXX.hdbtable.txt) | Editor → CUSTOMER_ATTR_XXX.hdbtable |
| [02-PRODUCT_ATTR_XXX.hdbtable.txt](code/02-PRODUCT_ATTR_XXX.hdbtable.txt) | Editor → PRODUCT_ATTR_XXX.hdbtable |
| [03-SALES_XXX.hdbtable.txt](code/03-SALES_XXX.hdbtable.txt) | Editor → SALES_XXX.hdbtable |
| [04-check-target-counts.txt](code/04-check-target-counts.txt) | SQL Console |
| [05-optional-copy-customers.txt](code/05-optional-copy-customers.txt) | SQL Console |
| [06-optional-copy-products.txt](code/06-optional-copy-products.txt) | SQL Console |
| [07-optional-copy-sales.txt](code/07-optional-copy-sales.txt) | SQL Console |

## Check your result

**Show the examiner**

Show the activated definitions, the target contents and evidence of the chosen load. One demo snapshot contained 42 customer versions, 105 products and 48,384 sales lines.

**If it goes wrong**

An activated table with zero rows still needs a load. If the CSV preview reports an unavailable agent, resolve access first. If the count query reports an invalid table, copy the full case-sensitive name from Catalog.

**How to explain it**

Master data describes customers and products. A transaction row records one sale line.

**Related walkthroughs**

- [M5 T1 · Connect a remote source and three virtual tables](../../M5/T1-remote-tables/)
- [M5 T2 · Load customers, products and sales with flowgraphs](../../M5/T2-load-flowgraphs/)

## Follow the source pages

- [Case study · 2–8](../../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf) — Step 1 pp. 2–4, Step 2 pp. 5–8.
- [Case study solution · 1–13](../../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) — Customer pp. 1–2, product pp. 3–4, sales pp. 5–6, remote source pp. 7–8 and graph loads pp. 9–13.

---

Next in syllabus order → [M2 T1 · Explore a graph and filter suppliers](../../M2/T1-filter/)
