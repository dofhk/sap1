[Course home](../README.md) / [PDF filenames and pages](REFER_PDF.txt) / [All steps as text](ALL_TASKS.txt)

# M5 · Data provisioning and geocoding

Read remote files, copy rows into local tables and produce customer coordinates.

Start with the remote source. Task 2 needs empty physical tables from M1 T4. Task 3 uses the virtual customer file and a separate GPS table. A disconnected agent blocks remote reads.

| Open a task | Curriculum | Read alongside |
|---|---|---|
| [M5 T1 · Connect a remote source and three virtual tables](../M5/T1-remote-tables/) | 1 | [Case study, pp. 5–6](../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf)<br>[Case study solution, pp. 7–8](../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) |
| [M5 T2 · Load customers, products and sales with flowgraphs](../M5/T2-load-flowgraphs/) | 1 | [Case study, pp. 7–8](../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf)<br>[Case study solution, pp. 9–13](../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf)<br>[Geocoding exercise, pp. 2–5](../References/C1/08_Introduction_to_SAP_HANA_Chapter_5_Geocoding_Exercise_%28optional%29_en.pdf) |
| [M5 T3 · Geocode customer addresses during ETL](../M5/T3-geocode/) | 1 | [Geocoding exercise, pp. 1–12](../References/C1/08_Introduction_to_SAP_HANA_Chapter_5_Geocoding_Exercise_%28optional%29_en.pdf) |

## Practise without the steps

### M5 T1

Configure Smart Data Access for customer, product and sales CSVs.

**Check**
Show the source configuration without credentials and a readable preview from each virtual table.

### M5 T2

Create and execute flowgraphs to populate three local tables.

**Check**
Three graphs with complete field mappings, successful execution records and matching physical table contents.

### M5 T3

Create and run an ETL replication task for customer latitude and longitude.

**Check**
The four connected nodes, a completed monitor entry and at least one customer with usable coordinates.

[First task](../M5/T1-remote-tables/) · [All modules](../README.md)
