[All modules](../../README.md)  /  [M5](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M5 T1 · Connect a remote source and three virtual tables

**Curriculum 1** · Introduction to SAP HANA

Make the three CSV files readable from Catalog. The files stay on their source system.

## How the question may be asked

- Configure Smart Data Access for customer, product and sales CSVs.
- Create a FileAdapter remote source and verify three virtual tables.

## 1. Locate the connection

1. Open **Curriculum 1 → SAP HANA Catalog**. In the left navigator find **Provisioning → Remote Sources**. This is separate from Catalog → your schema → Tables.
2. Look for your assigned source. If it is already configured, expand it and check its files. Avoid changing a shared connection. If the question requires a fresh source, right-click **Remote Sources → New Remote Source**.

## 2. Enter the assigned settings

| Field | Value |
|---|---|
| Source name | RemoteSource_XXX |
| Adapter Name | FileAdapter |
| Location | agent |
| Agent or group | The assigned connected agent. The handout example is dpagent. |
| Root directory | /GBI_dataset |
| Directory for file format definitions | /GBI_dataset |
| Credentials mode | Technical User |
| Access token | Use the authorized lab value, then press Enter. Keep credentials out of GitHub. |

Click **Save**, refresh Remote Sources and expand your source. You should see the CSV files. If the lab uses a different agent name, use the one the instructor assigned.

## 3. Create the virtual tables

Right-click each remote file → **New virtual table**. Enter its name and choose **GBI_XXX** as the destination schema. Confirm with OK each time.

| Remote file | Virtual table |
|---|---|
| Customer.csv | VT_Customer_XXX.csv |
| Product.csv | VT_Product_XXX.csv |
| Salesdata.csv or Sales.csv | VT_Salesdata_XXX.csv |

The course pages use two sales filenames. Choose the actual file listed by your connection. For each table go to **Catalog → GBI_XXX → Tables → Refresh → Open Content**. Verify the first rows and business columns. Record the exact virtual names for M5 T2 and T3.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

Show the source configuration without credentials and a readable preview from each virtual table.

**If it goes wrong**

If the agent is unavailable, capture the error and ask the lab administrator to check the assigned connection. Creating more virtual tables cannot restore a disconnected agent. You can still review existing definitions.

**How to explain it**

A remote source connects to a system. A virtual table points to one remote object. A physical table holds a local copy.

**Related walkthroughs**

- [M5 T2 · Load customers, products and sales with flowgraphs](../../M5/T2-load-flowgraphs/)
- [M5 T3 · Geocode customer addresses during ETL](../../M5/T3-geocode/)

## Follow the source pages

- [Case study · 5–6](../../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf) — Step 2, source settings and virtual tables. Adapted p. 6 omits the lab credential.
- [Case study solution · 7–8](../../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) — FileAdapter setup and virtual table creation. Adapted p. 7 omits the lab credential.

---

Next in syllabus order → [M5 T2 · Load customers, products and sales with flowgraphs](../../M5/T2-load-flowgraphs/)
