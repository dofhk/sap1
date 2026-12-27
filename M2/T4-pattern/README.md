[All modules](../../README.md)  /  [M2](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M2 T4 · Identify supplies affected by a disruption in China

**Curriculum 6** · Graph Processing

Return connected pairs satisfying two conditions.

## How the question may be asked

- A volcano in China disrupts supplies. Find affected components using pattern matching.
- Match a supplier and a connected vertex whose country is China.

## Steps

1. Open **Fiori → Curriculum 6 → Graph Viewer**. Choose **GBI_GRAPH.GBI_GRAPH_DEMO**. Clear old filters. Click **Pattern Editor** in the upper right. Keep the default connected pair V1 and V2.
2. Select the first circle **V1**. In the right panel choose **TYPE (VARCHAR)**, **=**, **Supplier**. Click **Add (+)**.
3. Now click **V2**. Select **COUNTRY (VARCHAR)**, **=**, **China**. Click **Add (+)** again. Use China exactly as the graph exercise specifies.
4. Check **Operations** for two rows assigned to different vertices. Click **Execute**.
5. Open **Result**. Select a match to inspect the pair and its edge. Report the displayed component identifiers. In one reference run the pairs were IRON1000 → SS1000, BX2000 → RF1000 and VULK1000 → BTW1000.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

Show both Operations rows and one highlighted result pair. Use the live results if the dataset differs.

**If it goes wrong**

If no pairs match, make sure the second condition was saved on V2. A single filter on V1 cannot express this two-vertex pattern.

**How to explain it**

Pattern matching asks for connected objects with specified properties.

## Follow the source pages

- [Graph algorithms · 7–9](../../References/C6/03_Introduction_to_Graph_Processing_Chapter_02_Graph_Processing_on_SAP_HANA_Exercise_en.pdf) — Exercise 5. V1 and V2 on p. 8, operations and results on p. 9.

---

Next in syllabus order → [M3 T1 · Publish the product table as an OData service](../../M3/T1-products-odata/)
