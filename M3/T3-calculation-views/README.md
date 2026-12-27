[All modules](../../README.md)  /  [M3](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M3 T3 · Build customer and product dimensions and a sales cube

**Curriculum 1** · Introduction to SAP HANA

Create two descriptive views and join them to sales, then verify that the cube preserves the sales totals.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create calculation views for PRODUCT, CUSTOMER and SALES.
- Filter current customers, add text joins and calculate net revenue in a star schema.

## Before you start

Open **Catalog → SQL Console** and run 00. Verify the table names against your own Catalog. If your physical tables are empty, follow M1 T4 first. If your old package uses sales_attr_XXX or product_attr_XXX, pick the loaded versions. Search for a **table name** in Find Data Sources and check the schema in the results.

Open **Curriculum 1 → SAP HANA Editor → Content → gbi-student-XXX**. For each model right-click the package → **New → Calculation View**. Choose Graphical where offered. For a new node hover over toolbar icons to locate Create Projection or Create Join, then place it on the canvas. The green + beside a node adds a data source. To connect nodes, drag from the lower node’s top connector to the upper node’s bottom connector.

## A. Customer dimension

1. Name it **CUSTOMER_DIM_CV_XXX**, label Customer XXX, category **Dimension**. Leave the existing top Projection connected to Semantics.
2. Place a new **Projection_1** below it. Use + to add CUSTOMER_ATTR_XXX from GBI_XXX. In **Mapping**, expand the left source. Drag fields to the output or use Add to Output.
3. Map CUSTOMER_NUMBER, CUSTOMER_NAME, CITY, VALID_TO, SALES_ORGANIZATION and COUNTRY. Leave out VALID_FROM. Click **Filter Expression** and paste 01. Verify the filter is on Projection_1. Omitting a field alone does not filter historical rows.
4. Add **Join_1** above Projection_1. Connect Projection_1 to it. Use + on Join_1 to add **GBI_DEMO_COUNTRY** from GBI_DEMO. In **Join Definition**, drag COUNTRY to COUNTRY. Click the line, select **Text Join** and set the right table’s **LANGU** as Language Column.
5. In Join_1 → Mapping, pass all six left fields plus the right SHORT_TEXT. Select that output and edit its Name to **SHORT_TEXT_COUNTRY**. There are now seven outputs.
6. Place **Join_2** above Join_1. Connect Join_1 to Join_2. Add **GBI_DEMO_SALESORG**. Link SALES_ORGANIZATION to the matching code on the right. Check the S/Z spelling. Select **Text Join** and the right LANGU again.
7. In Join_2 → Mapping, pass the previous seven fields except VALID_TO. Add the right SHORT_TEXT and rename it **SHORT_TEXT_SALESORG**. Seven outputs remain.
8. Connect **Join_2** to the original Projection and map all seven there. The path is Projection_1 → Join_1 → Join_2 → Projection → Semantics. Bypassing Join_2 loses its text.
9. In **Semantics → Columns** tick Key for CUSTOMER_NUMBER. Set the Label Column for COUNTRY to SHORT_TEXT_COUNTRY and for SALES_ORGANIZATION to SHORT_TEXT_SALESORG. Mark the two text fields Hidden. Save and preview.
10. Run 03 in the SQL Console. No repeated current customer IDs should remain. If a code such as 6000 occurs twice, inspect its validity dates with 04 and verify 01. If texts are missing, check the lookup keys, language field and available translations.

## B. Product dimension

1. New Calculation View → **PRODUCT_DIM_CV_XXX** → label Products XXX → **Dimension**.
2. Use + on the existing Projection. Pick PRODUCT_ATTR_XXX in your schema. Map PRODUCT, PRODUCT_NAME, PRODUCT_CATEGORY, DIVISION, COLOR, PRODUCT_GROUP and INTERNAL_PRICE. Exclude PRICE.
3. In Semantics → Columns mark PRODUCT as Key. Keep the seven fields as attributes. Save, activate and preview. The reference sample had 105 products. Run 05 to check for duplicate product IDs.

## C. Sales cube

1. New Calculation View → **SALES_CUBE_CV_XXX**, label Sales XXX. Choose **CUBE** and tick **With Star Join**. Look for Star Join under Semantics.
2. Add a Projection below Star Join. Add the populated **SALES_XXX** in GBI_XXX to Projection_1. Map all 12 fields except DAY. The 11 outputs must still include CUSTOMER_NUMBER and PRODUCT.
3. Choose **Projection_1 → Calculated Columns → +**. Name it **NET_REVENUE**, type **DECIMAL**, length 17, scale 2. Paste file 02 in Value. For example 76.13 minus 2.28 should give 73.85.
4. Connect Projection_1 to Star Join. On Star Join use + to add both activated dimension views. In **Join Definition** drag both lines from the sales projection, one to each dimension. Choose **Referential** on each line as in the exercise.

| Sales input | Dimension input |
|---|---|
| CUSTOMER_NUMBER | CUSTOMER_DIM_CV_XXX → CUSTOMER_NUMBER |
| PRODUCT | PRODUCT_DIM_CV_XXX → PRODUCT |

Use the actual PRODUCT field even if the instructions say PRODUCT_NUMBER. In **Star Join → Mapping** pass the ten remaining private outputs. Remove only duplicate private outputs such as CUSTOMER_NUMBER_1 and PRODUCT_1. Keep the two join keys in the lower projection. The dimensions supply the shared fields.

5. Open **Semantics → Columns → Private**. Use the Type dropdown for each row.

| Role | Fields |
|---|---|
| Attributes | YEAR, MONTH, ORDER_NUMBER, ORDER_ITEM, UNIT_OF_MEASURE, CURRENCY |
| Measures with SUM | SALES_QUANTITY, REVENUE, DISCOUNT, NET_REVENUE |

6. Save. Wait for successful activation. Select the calculation view tab and choose **Run / Data Preview**. File 06 is an alternative SQL preview.
7. Compare 07 and 08 by currency. If any amounts differ, check unmatched keys and duplicate current dimension rows before reporting totals. A 1,000-row preview is only a display limit.

## Diagnose the common errors

- **No measure defined**. Recheck the four orange measures and SUM.
- **Blank preview**. In Projection_1 → Mapping, inspect both schema and object. If wrong, select the source → Replace Data Source → search by table name → select your populated table → review mappings → Finish. Check the projection filter. Save and reopen preview.
- **Join gives more rows than sales**. The same fact can match multiple dimension records. Revisit 03–05. Marking a key in Semantics does not remove duplicates.
- **Run disabled**. Save, check the latest activation message and return to the model file. Use 06 if the preview toolbar stays disabled.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [00-check-tables.txt](code/00-check-tables.txt) | SQL Console |
| [01-customer-filter.txt](code/01-customer-filter.txt) | Customer Projection_1 → Filter Expression |
| [02-net-revenue.txt](code/02-net-revenue.txt) | Sales Projection_1 → Calculated Columns → Value |
| [03-duplicate-customers.txt](code/03-duplicate-customers.txt) | SQL Console |
| [04-inspect-customer-6000.txt](code/04-inspect-customer-6000.txt) | SQL Console |
| [05-duplicate-products.txt](code/05-duplicate-products.txt) | SQL Console |
| [06-preview-cube.txt](code/06-preview-cube.txt) | SQL Console |
| [07-source-revenue.txt](code/07-source-revenue.txt) | SQL Console |
| [08-cube-revenue.txt](code/08-cube-revenue.txt) | SQL Console |

## Check your result

**Show the examiner**

Show the two lookup joins, the product key, two star-join lines, ten private fields, four measures and a populated cube. Reconcile the totals before relying on them.

**If it goes wrong**

Do not replace a populated local source with a remote CSV when the agent is offline. Check which object the latest error names.

**How to explain it**

Dimensions describe who and what. The sales projection supplies the numbers. YEAR and MONTH group records and should never be summed.

**Related walkthroughs**

- [M1 T4 · Create and populate customer, product and sales tables](../../M1/T4-create-and-load/)

## Follow the source pages

- [Case study · 9–16](../../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf) — Customer pp. 9–11, product pp. 12–13, sales pp. 14–16.
- [Case study solution · 14–29](../../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) — Customer pp. 14–22, product pp. 23–25, cube pp. 26–29. Optional legacy Lumira workaround pp. 29–30.

---

Next in syllabus order → [M3 T4 · Expose a calculation view through OData](../../M3/T4-cube-odata/)
