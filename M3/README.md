[Course home](../README.md) / [PDF filenames and pages](REFER_PDF.txt) / [All steps as text](ALL_TASKS.txt)

# M3 · OData, SAPUI5 and modeling

Publish a service, build a button, create dimensions and connect them to a sales cube.

Tasks 1 and 4 share a service shell. Task 2 has its own application. For Task 3, check that M1 tables are populated and put both dimensions ahead of the sales cube.

| Open a task | Curriculum | Read alongside |
|---|---|---|
| [M3 T1 · Publish the product table as an OData service](../M3/T1-products-odata/) | 2 | [OData case study, pp. 2–8](../References/C2/06_Native_Development_Chapter_02_OData_in_SAP_HANA_Case_Study_en.pdf) |
| [M3 T2 · Build an MVC Hello World app](../M3/T2-mvc/) | 2 | [MVC exercise, pp. 1–9](../References/C2/10_Native_Development_Chapter_03_SAPUI5_Exercise_%232_en.pdf) |
| [M3 T3 · Build customer and product dimensions and a sales cube](../M3/T3-calculation-views/) | 1 | [Case study, pp. 9–16](../References/C1/06_Introduction_to_SAP_HANA_Chapter_5_Case_Study_en.pdf)<br>[Case study solution, pp. 14–29](../References/C1/07_Introduction_to_SAP_HANA_Chapter_5_Case_Study_Solution_en.pdf) |
| [M3 T4 · Expose a calculation view through OData](../M3/T4-cube-odata/) | 2 | [OData case study, pp. 9–12](../References/C2/06_Native_Development_Chapter_02_OData_in_SAP_HANA_Case_Study_en.pdf) |

## Practise without the steps

### M3 T1

Create and consume an OData service for GBI_DEMO_PRODUCT.

**Check**
Show the Products endpoint and actual returned records. The collection name alone only demonstrates the service root.

### M3 T2

Create an SAPUI5 MVC Hello World application.

**Check**
Show the button before and after the click. Point out the view, its controllerName and the matching JavaScript method.

### M3 T3

Create calculation views for PRODUCT, CUSTOMER and SALES.

**Check**
Show the two lookup joins, the product key, two star-join lines, ten private fields, four measures and a populated cube. Reconcile the totals before relying on them.

### M3 T4

Create an OData service using a calculation view.

**Check**
Show Sales rows from the endpoint, then demonstrate one URL query. The service root alone does not verify aggregation.

[First task](../M3/T1-products-odata/) · [All modules](../README.md)
