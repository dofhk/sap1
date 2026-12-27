[All modules](../../README.md)  /  [M5](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M5 T2 · Load customers, products and sales with flowgraphs

**Curriculum 1** · Introduction to SAP HANA

Build three independent source-to-sink graphs. Use the tables from M1 T4 and the CSVs from M5 T1.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create and execute flowgraphs to populate three local tables.
- Map the customer CSV to a physical sink, repeat for product and sales, and prove the loads succeeded.

## Check the destinations

Confirm that each virtual table opens. Use 01 to check the physical targets. Choose only approved empty tables. Leave **Truncate Table unchecked** and never use a remote CSV as the destination. If demo data already exists, use separate approved targets and adapt file 01.

## Make CustomerFlow

1. Open **Editor → Content → gbi-student-XXX**. Right-click → **New → Flow Graph**. Enter **CustomerFlow** and click Create.
2. Click **Properties** at the upper left. Set Target Schema to **GBI_XXX** and confirm.
3. Expand **General** and drag **Data Source** onto the canvas. Choose VT_Customer_XXX.csv from your schema. Drag **Data Sink** to the right. Choose the local CUSTOMER_ATTR_XXX.
4. Drag from the source’s output connector to the sink’s input. Double-click the **sink**. Expand Mapping or drag up the bottom divider if only a header is visible.
5. Drag the small circle beside each input onto its matching destination. Skip file metadata such as PATH, NAME, ROWNUMBER, ERROR and PARTITION. Check every target mapping individually.

| Customer CSV | Target |
|---|---|
| CustomerNumber | CUSTOMER_NUMBER |
| CustomerName | CUSTOMER_NAME |
| City | CITY |
| ValidTo | VALID_TO |
| ValidFrom | VALID_FROM |
| SalesOrganisation | SALES_ORGANIZATION |
| Country | COUNTRY |

## Repeat for ProductFlow and SalesFlow

Use **New → Flow Graph** for each. Recheck the target schema each time. The CSV may use different spelling or casing. Match business meaning one field at a time.

| Graph | Virtual source | Physical sink | Fields |
|---|---|---|---:|
| CustomerFlow | VT_Customer_XXX.csv | CUSTOMER_ATTR_XXX | 7 |
| ProductFlow | VT_Product_XXX.csv | PRODUCT_ATTR_XXX | 8 |
| SalesFlow | VT_Salesdata_XXX.csv | SALES_XXX | 12 |

**ProductFlow**. Map the product code to PRODUCT, name to PRODUCT_NAME, category to PRODUCT_CATEGORY, division to DIVISION, internal price to INTERNAL_PRICE, sales price to PRICE, color to COLOR and group to PRODUCT_GROUP.

**SalesFlow**. Map Year, Month and Day to YEAR, MONTH and DAY. Connect customer number to CUSTOMER_NUMBER, order number to ORDER_NUMBER, line item to ORDER_ITEM, product code to PRODUCT, quantity to SALES_QUANTITY, unit to UNIT_OF_MEASURE, revenue to REVENUE, currency to CURRENCY and discount to DISCOUNT. Keep DAY here even though the M3 cube leaves it out.

## Save, execute and prove each load

1. In the sink verify **Insert**, physical target and Truncate off. Click **Back → Save**. Read the fresh activation log.
2. Select the graph → right-click **Execute / Run** or use the Run button. Open the monitoring console. Refresh until the execution finishes.
3. In Catalog refresh Tables. Open each physical destination and compare a row with the CSV. Run 01 again. If the target name differs, edit its identifier before executing.
4. If blocked, demonstrate the mappings and show the first failed step. Existing rows alone do not establish a new execution.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-check-physical-counts.txt](code/01-check-physical-counts.txt) | SQL Console |

## Check your result

**Show the examiner**

Three graphs with complete field mappings, successful execution records and matching physical table contents.

**If it goes wrong**

For “empty attribute mapping” reopen the sink and check all mapping cells. A line between nodes alone is insufficient. City must map to CITY. If an execution fails after some rows load, inspect the target before retrying.

**How to explain it**

The source reads the file. The sink writes the mapped values. Activation validates the graph and Run moves the data.

**Related walkthroughs**

- [M1 T4 · Create and populate customer, product and sales tables](../../M1/T4-create-and-load/)
- [M5 T1 · Connect a remote source and three virtual tables](../../M5/T1-remote-tables/)

## Follow the source pages

- [Case study · 7–8](../../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf) — Three standard loads in Step 2. Use after pp. 5–6.
- [Case study solution · 9–13](../../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) — Create p. 9, customer mapping p. 10, execution p. 11 and product and sales pp. 12–13.
- [Geocoding exercise · 2–5](../../References/C1/08_Introduction_to_SAP_HANA_Chapter_5_Geocoding_Exercise_%28optional%29_en.pdf) — The mapping sheet names this file for T2. These pages demonstrate the graph shell. Use the case study above for all three loads.

---

Next in syllabus order → [M5 T3 · Geocode customer addresses during ETL](../../M5/T3-geocode/)
