[All modules](../../README.md)  /  [M1](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M1 T3 · Trace the product view to its source

**Curriculum 1** · Introduction to SAP HANA

Inspect an existing calculation view. This is a read-only exercise.

## How the question may be asked

- Display a calculation view and identify its input table.
- Trace the product column mappings. Which price field is left out?

## Steps

1. Go to **Curriculum 1 → SAP HANA Editor → Content → gbi-demo → WebIDE**.
2. Open **GBI_DEMO_PROD_DIM_CV.calculationview**. If the canvas is hidden, restore the graphical editor and expand the left diagram.
3. Click **Projection**, the box directly below Semantics. Choose **Mapping**. Expand the source on the left and identify schema GBI_DEMO and table GBI_DEMO_PRODUCT.
4. Follow the line from PRODUCT on the left to PRODUCT on the right. Repeat for PRODUCT_NAME, PRODUCT_CATEGORY, DIVISION, COLOR, PRODUCT_GROUP and INTERNAL_PRICE.
5. Find PRICE on the source side. The seven selected fields keep their original names. The selling price is omitted.
6. Click **Semantics → Columns** to inspect the output and return to Projection for the demonstration. Leave the shared model unchanged.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

Identify the input table, trace one line and name the seven outputs. Show that INTERNAL_PRICE is retained.

**If it goes wrong**

If the screen shows ordinary rows, go to Editor and open the .calculationview file itself. If Mapping is absent, select the projection node.

**How to explain it**

A projection selects fields and can filter rows. Semantics defines how the final fields are presented.

## Follow the source pages

- [Data modeling exercise · 3](../../References/C1/03_Introduction_to_SAP_HANA_Chapter_3_Data_Modeling_Exercise_en.pdf) — Task 3 opens the product view and asks for its source.

---

Next in syllabus order → [M1 T4 · Create and populate customer, product and sales tables](../../M1/T4-create-and-load/)
