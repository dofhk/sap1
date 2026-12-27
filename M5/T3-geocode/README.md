[All modules](../../README.md)  /  [M5](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M5 T3 · Geocode customer addresses during ETL

**Curriculum 1** · Introduction to SAP HANA

Connect a virtual customer file to Filter, Geocode and a physical GPS sink. The assigned exercise starts the replication task by running this graph.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create and run an ETL replication task for customer latitude and longitude.
- Filter expired customers, preserve the customer ID through geocoding and verify the GPS table.

## Prepare the target

1. Open **Catalog → GBI_XXX → Tables**. Look for CUSTOMER_GPS_XXX. If present, open Definition and note the exact spellings and types. Keep the existing table.
2. Only for a missing destination use 01 in the SQL Console. It includes CustomerNumber, visible in the exercise screenshot on p. 2. The point stores both coordinates. An existing target may also have two separate DOUBLE columns.
3. In **Editor → Content → gbi-student-XXX → New → Flow Graph** enter **customer_geocoding_XXX**. Open Properties and choose your own target schema GBI_XXX.

## Build the filter

1. Drag **General → Data Source** and select the verified virtual customer CSV. Check it has the address fields and the customer number.
2. Drag **Filter**, connect the source to it and double-click Filter. Open **Filter Node → Load Elements & Functions**.
3. From **Function → Date Functions** insert DAYS_BETWEEN. Replace date1 with CURRENT_UTCDATE. Replace date2 by dragging ValidTo from **Elements → Filter1_Input**. Add **> 0**. Use 02 as a pattern and keep the field reference inserted by the editor.
4. Check the output still carries address fields and the customer ID. Click Back. This exercise keeps future expiry dates. M3 uses a specific open-ended validity date.

## Enrich and load

1. Expand **Data Provisioning → Geocode**. Drag the node to the right of Filter. Connect Filter to Geocode. Check the wizard’s city and country mapping, then click Finish.
2. Double-click Geocode. Drag **CustomerNumber** from the input onto the **Geocode1** output root. Confirm it appears in the output and click Back.
3. Add **General → Data Sink**, select CUSTOMER_GPS_XXX and connect Geocode to the sink. Open the sink and map ADDR_LATITUDE_LONGITUDE to the point column and CustomerNumber to the ID. For additional latitude and longitude fields, map the matching numeric outputs separately.
4. Open **Node Details → General**. Verify the schema, **Insert** writer and Truncate off. Use an empty authorized target. Choose **Back → Save**, check activation and click **Run**.
5. Check the console, open **Data Provisioning → Design Time Object Monitor**, select the task and refresh **Task Monitor** until it finishes. Check the latest status and row count.
6. In Catalog → Tables → CUSTOMER_GPS_XXX → **Open Content**, inspect an ID and its location. For the exact point layout from 01, use 03 to display X as longitude and Y as latitude. File 04 counts missing identifiers or points.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-create-gps-if-missing.txt](code/01-create-gps-if-missing.txt) | SQL Console |
| [02-validity-filter.txt](code/02-validity-filter.txt) | Filter node → expression |
| [03-read-coordinates.txt](code/03-read-coordinates.txt) | SQL Console |
| [04-missing-location-count.txt](code/04-missing-location-count.txt) | SQL Console |

## Check your result

**Show the examiner**

The four connected nodes, a completed monitor entry and at least one customer with usable coordinates.

**If it goes wrong**

If the ID is missing, revisit Geocode1. If all points are empty, check address fields and geocoding resources. If the agent is disconnected, the CSV input itself is blocked. Record the error and avoid claiming a successful load.

**How to explain it**

ETL extracts the CSV, transforms the address and loads coordinates keyed to a customer.

**Related walkthroughs**

- [M5 T1 · Connect a remote source and three virtual tables](../../M5/T1-remote-tables/)

## Follow the source pages

- [Geocoding exercise · 1–12](../../References/C1/08_Introduction_to_SAP_HANA_Chapter_5_Geocoding_Exercise_%28optional%29_en.pdf) — GPS table pp. 1–2, schema and source pp. 3–4, filter pp. 5–7, Geocode pp. 8–9, sink and Run pp. 9–10, monitoring and results pp. 11–12.

---

[Back to the course](../../README.md)
