[All modules](../../README.md)  /  [M3](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M3 T1 · Publish the product table as an OData service

**Curriculum 2** · Native Development

Create a URL that returns product records. An endpoint is a named collection in that service.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create and consume an OData service for GBI_DEMO_PRODUCT.
- Retrieve a particular product, request five records after skipping ten, and show JSON.

## Create the service

1. Go to **Fiori → Curriculum 2 → SAP HANA Editor → Content**. Right-click your own **gbi-student-XXX → New → Package**. Name it **UI5App**. Use an existing assigned app if one is already present.
2. Right-click the new app package → **Create Application → Empty application (with XSAccess and XSApp) → Create**. Keep the generated .xsapp and .xsaccess files. Use the lab’s existing authentication settings.
3. Right-click UI5App → **New → Package**. Enter **models**. Right-click models → **New → File** and type **GBI.xsodata**.
4. Open file 01 below and paste its contents into the new file. Save and wait for successful activation. If the file already exposes other data, preserve its endpoints and include Products only once inside the existing service block.

## Consume the service

1. Right-click **GBI.xsodata → Open OData Explorer**. Select **Products** and inspect a product ID and name. Explorer is a viewer for services. It lets you read results without building a UI.
2. Select GBI.xsodata → **Run**. The URL ending in GBI.xsodata lists collections. To see rows, append the suffix from 03. To inspect names, types and keys use 02 instead.
3. Return to the service root for each test. Use 04 for BOTL1000, 05 for five entries after the first ten, and 06 for JSON. Use only GET requests on the lab data.
4. Read the URL from your own server. It should end in **/gbi-student-XXX/UI5App/models/GBI.xsodata/Products** for the collection. Match capitalization, including MODELS if that is your folder name.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-GBI.xsodata.txt](code/01-GBI.xsodata.txt) | Editor → GBI.xsodata |
| [02-metadata.txt](code/02-metadata.txt) | Browser → append to the service URL |
| [03-products.txt](code/03-products.txt) | Browser → append to the service URL |
| [04-one-product.txt](code/04-one-product.txt) | Browser → append to the service URL |
| [05-skip-and-top.txt](code/05-skip-and-top.txt) | Browser → append to the service URL |
| [06-json.txt](code/06-json.txt) | Browser → append to the service URL |

## Check your result

**Show the examiner**

Show the Products endpoint and actual returned records. The collection name alone only demonstrates the service root.

**If it goes wrong**

For a 404, start from Run again and check the full path. For an activation error check straight quotes, braces, the semicolon and permissions. Keep .xsaccess intact.

**How to explain it**

The source is a database table. Products is the name a client uses to request that data.

**Related walkthroughs**

- [M3 T4 · Expose a calculation view through OData](../../M3/T4-cube-odata/)

## Follow the source pages

- [OData case study · 2–8](../../References/C2/06_Native_Development_Chapter_02_OData_in_SAP_HANA_Case_Study_en.pdf) — App and models pp. 2–3, service pp. 4–6, Explorer and metadata pp. 6–7, queries p. 8.

---

Next in syllabus order → [M3 T2 · Build an MVC Hello World app](../../M3/T2-mvc/)
