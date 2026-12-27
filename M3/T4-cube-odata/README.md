[All modules](../../README.md)  /  [M3](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M3 T4 · Expose a calculation view through OData

**Curriculum 2** · Native Development

Read a sales cube through an endpoint. The demo cube can be used independently of a personal cube when the question permits.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create an OData service using a calculation view.
- Expose Sales, generate a key and return the top five customers by revenue.

## Steps

1. Open **Editor → your student package → UI5App → models → GBI.xsodata**. If you have no app yet, complete M3 T1 first. Save a copy of existing work.
2. Choose **one** service definition. File 01 is the basic handout version with Products, Customers and Sales. File 02 is the complete extended version with SalesOrders too. File 03 is for a question that specifically asks for your own activated cube. Never concatenate service blocks.
3. Paste the chosen definition into a fresh .xsodata file, or merge the required endpoints inside the existing braces. Keep access controls in place and use GET only.
4. Save and read the latest activation message. Right-click the service file → **Open OData Explorer → Sales**. Check the generated ID, a customer and revenue.
5. Click **Run**. On the service root append 04 for five sample rows, then return to the root and try 05 to sort the selected customer and revenue fields. File 06 uses the extra SalesOrders endpoint in version 02 and selects 2007.
6. The URL encodes spaces as %20. Check the metadata if a property is unknown. When comparing totals, use one currency or include currency in the grouping.

## Read the syntax

- A table service uses a schema and a table. A view service uses a repository reference such as **gbi-demo.WebIDE::GBI_DEMO_SALES_CUBE_CV**.
- **keys generate local "ID"** gives the returned rows a local identifier.
- **aggregates always** groups measures by the attributes requested. The SalesOrders extension restricts the columns and declares sums explicitly.
- In a SQL preview the activated cube appears under **_SYS_BIC** with a slash. Use the repository reference in the service definition.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-basic-GBI.xsodata.txt](code/01-basic-GBI.xsodata.txt) | Editor → GBI.xsodata, basic |
| [02-extended-GBI.xsodata.txt](code/02-extended-GBI.xsodata.txt) | Editor → GBI.xsodata, extended |
| [03-Own_cube_example.xsodata.txt](code/03-Own_cube_example.xsodata.txt) | Editor → Own_cube_example.xsodata |
| [04-sales.txt](code/04-sales.txt) | Browser → append to the service URL |
| [05-top-customers.txt](code/05-top-customers.txt) | Browser → append to the service URL |
| [06-filter-year.txt](code/06-filter-year.txt) | Browser → append to the service URL |

## Check your result

**Show the examiner**

Show Sales rows from the endpoint, then demonstrate one URL query. The service root alone does not verify aggregation.

**If it goes wrong**

If the aggregate version fails, check the deployed view name, key clause and semicolon. A GET that works without the requested aggregate clause proves connectivity only. The full aggregate variants need a lab check.

**How to explain it**

OData makes data from a model available through a URL. Explorer is a client for testing that URL.

**Related walkthroughs**

- [M3 T1 · Publish the product table as an OData service](../../M3/T1-products-odata/)
- [M3 T3 · Build customer and product dimensions and a sales cube](../../M3/T3-calculation-views/)

## Follow the source pages

- [OData case study · 9–12](../../References/C2/06_Native_Development_Chapter_02_OData_in_SAP_HANA_Case_Study_en.pdf) — Multiple endpoints p. 9, Sales and generated key p. 10, SalesOrders p. 11 and year filter p. 12.

---

Next in syllabus order → [M4 T1 · Create a customer segmentation table function](../../M4/T1-table-function/)
