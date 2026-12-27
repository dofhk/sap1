# SAP HANA practicals

**5 modules · 18 lab tasks · 36 practice questions**

Learn the Global Bike exercises in the classic SAP HANA Web-based Development Workbench. Each task gives you the starting screen, numbered steps, a result to show and a fix for common errors.

**[Start here if you’re new to SAP](START_HERE.md)** · [PDFs by task](References/) · [File checklist](FILE_CHECKLIST.txt) · [Page numbers as text](REFER_PDF.txt) · [Practise without the answers](PRACTICE_QUESTIONS.txt)

## Pick a module

| Module | What you will do | Curriculum | Quick links |
|---|---|---|---|
| [M1 · Workbench and tables](M1/) | Find the right screen, inspect demo objects, then create and load three tables. | 2 and 1 | [Text](M1/ALL_TASKS.txt) · [Pages](M1/REFER_PDF.txt) |
| [M2 · Graph processing](M2/) | Choose an algorithm from the question. All four tasks use Graph Viewer. | 6 | [Text](M2/ALL_TASKS.txt) · [Pages](M2/REFER_PDF.txt) |
| [M3 · OData, SAPUI5 and modeling](M3/) | Publish a service, build a button, create dimensions and connect them to a sales cube. | 2 and 1 | [Text](M3/ALL_TASKS.txt) · [Pages](M3/REFER_PDF.txt) |
| [M4 · Segmentation and forecasting](M4/) | Forecast 12 months in SQL. Segmentation is extra practice. | [Task 15 handout](References/College/25NHOP715-SAP-forecasting.docx) | [Text](M4/ALL_TASKS.txt) · [Pages](M4/REFER_PDF.txt) |
| [M5 · Data provisioning and geocoding](M5/) | Read remote files, copy rows into local tables and produce customer coordinates. | 1 | [Text](M5/ALL_TASKS.txt) · [Pages](M5/REFER_PDF.txt) |

## First lab session

1. Sign in to the assigned SAP Fiori Launchpad. Open **Catalog** for tables and SQL, **Editor** for models and apps, or **Graph Viewer** for M2.
2. Start with [inspecting a customer table](M1/T2-table-inspection/). It takes only a few clicks and changes no data.
3. Replace **XXX** in personal object names with your assigned ID. Copy the contents of the numbered .txt files into the destination shown in each task.
4. If you are building the database from zero, [create the tables](M1/T4-create-and-load/), [connect the CSVs](M5/T1-remote-tables/), [load them](M5/T2-load-flowgraphs/) and then [build the sales cube](M3/T3-calculation-views/).

> **Working offline?** Use the green Code menu → Download ZIP to keep the guides, text files and PDF references. Running the exercises still requires the lab. If the DP Agent is disconnected, review the [loading alternatives](M1/T4-create-and-load/) and report which method you used.

## Find a task from the wording

These prompts are variations for practice. Open any walkthrough for a second version, the exact clicks and the expected result.

| Question clue | Open the walkthrough | Files |
|---|---|---|
| Open the sample UI5 application and demonstrate the Editor. | [M1 T1 · Explore the Web-based Development Workbench](M1/T1-workbench/) | Menu steps · [Text](M1/T1-workbench/STEPS.txt) |
| Display the structure and contents of the demo customer table. | [M1 T2 · Inspect a table and display its rows](M1/T2-table-inspection/) | [Code](M1/T2-table-inspection/code/) · [Text](M1/T2-table-inspection/STEPS.txt) |
| Display a calculation view and identify its input table. | [M1 T3 · Trace the product view to its source](M1/T3-trace-projection/) | Menu steps · [Text](M1/T3-trace-projection/STEPS.txt) |
| Create column-store tables for customer and product master data and sales transactions. Load the sample data. | [M1 T4 · Create and populate customer, product and sales tables](M1/T4-create-and-load/) | [Code](M1/T4-create-and-load/code/) · [Text](M1/T4-create-and-load/STEPS.txt) |
| Visualize the demo graph and show all suppliers. | [M2 T1 · Explore a graph and filter suppliers](M2/T1-filter/) | Menu steps · [Text](M2/T1-filter/STEPS.txt) |
| Find the shortest production path from rubber to tyre. | [M2 T2 · Trace rubber to a finished tyre](M2/T2-shortest-path/) | Menu steps · [Text](M2/T2-shortest-path/STEPS.txt) |
| Find every component used to build a Touring Seat Kit. | [M2 T3 · Find the components of a Touring Seat Kit](M2/T3-neighborhood/) | Menu steps · [Text](M2/T3-neighborhood/STEPS.txt) |
| A volcano in China disrupts supplies. Find affected components using pattern matching. | [M2 T4 · Identify supplies affected by a disruption in China](M2/T4-pattern/) | Menu steps · [Text](M2/T4-pattern/STEPS.txt) |
| Create and consume an OData service for GBI_DEMO_PRODUCT. | [M3 T1 · Publish the product table as an OData service](M3/T1-products-odata/) | [Code](M3/T1-products-odata/code/) · [Text](M3/T1-products-odata/STEPS.txt) |
| Create an SAPUI5 MVC Hello World application. | [M3 T2 · Build an MVC Hello World app](M3/T2-mvc/) | [Code](M3/T2-mvc/code/) · [Text](M3/T2-mvc/STEPS.txt) |
| Create calculation views for PRODUCT, CUSTOMER and SALES. | [M3 T3 · Build customer and product dimensions and a sales cube](M3/T3-calculation-views/) | [Code](M3/T3-calculation-views/code/) · [Text](M3/T3-calculation-views/STEPS.txt) |
| Create an OData service using a calculation view. | [M3 T4 · Expose a calculation view through OData](M3/T4-cube-odata/) | [Code](M3/T4-cube-odata/code/) · [Text](M3/T4-cube-odata/STEPS.txt) |
| Create a table function that assigns customers to segments. | [M4 T1 · Create a customer segmentation table function](M4/T1-table-function/) | [Code](M4/T1-table-function/code/) · [Text](M4/T1-table-function/STEPS.txt) |
| Build a calculation view using a table function for customer segmentation. | [M4 T2 · Display customer segments for a chosen year](M4/T2-year-view/) | [Code](M4/T2-year-view/code/) · [Text](M4/T2-year-view/STEPS.txt) |
| Forecast next year’s sales using triple exponential smoothing. | [M4 T3 · Forecast sales revenue for the next 12 months](M4/T3-forecast/) | [Code](M4/T3-forecast/code/) · [Text](M4/T3-forecast/STEPS.txt) |
| Configure Smart Data Access for customer, product and sales CSVs. | [M5 T1 · Connect a remote source and three virtual tables](M5/T1-remote-tables/) | Menu steps · [Text](M5/T1-remote-tables/STEPS.txt) |
| Create and execute flowgraphs to populate three local tables. | [M5 T2 · Load customers, products and sales with flowgraphs](M5/T2-load-flowgraphs/) | [Code](M5/T2-load-flowgraphs/code/) · [Text](M5/T2-load-flowgraphs/STEPS.txt) |
| Create and run an ETL replication task for customer latitude and longitude. | [M5 T3 · Geocode customer addresses during ETL](M5/T3-geocode/) | [Code](M5/T3-geocode/code/) · [Text](M5/T3-geocode/STEPS.txt) |

## Read this before an exam

- **M3**. A successful preview does not guarantee correct totals. Check the current-customer filter and compare revenue by currency.
- **M4**. Start with [Task 15 forecasting](M4/T3-forecast/) and the [16 SQL files](M4/T3-forecast/code/). The Word handout covers this exercise. T1 and T2 are extra practice from the module list.
- **M5**. The remote CSV route needs a working agent. Demonstrate a real execution and inspect the destination. An existing table alone is insufficient.

Every task has **STEPS.txt** and **REFER_PDF.txt**. Each module also has a single **ALL_TASKS.txt** for printing or revision. The [reference inventory](References/) explains which handouts are original, adapted or supplementary.
