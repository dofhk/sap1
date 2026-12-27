[Back to all 18 tasks](README.md) · [Try M1 T2](M1/T2-table-inspection/)

# First time using SAP HANA?

This guide uses the **SAP HANA 1.0 SPS12 Global Bike lab** with the classic Web-based Development Workbench. The screens differ from SAP HANA Cloud. You need an assigned lab URL and account, a student package, a personal schema and the course demo objects. GitHub provides instructions and examples. It cannot run the SAP server for you.

## Your first five minutes

1. Open the **Fiori Launchpad** using the link supplied by your lab. Sign in with your own account. Look for the curriculum groups. A curriculum number selects a SAP teaching pack. A module number selects a college exercise.
2. Open **Curriculum 1 → SAP HANA Catalog**. Expand **Catalog** on the left. Click the blue **SQL** icon, type **SELECT CURRENT_SCHEMA FROM DUMMY;** and press the green Run triangle. Read the single value below. If no input field appears, check that the SQL Console tab is active.
3. Find your own schema. The examples use **GBI_XXX**. If your assigned suffix were 0123, you would use GBI_0123. Keep leading zeros. Change **XXX** in every personal name before executing a file.
4. Return to Launchpad. Open **SAP HANA Editor → Content**. Find your package, for example gbi-student-0123. Keep both Catalog and Editor open. Only edit your own package.
5. Try **M1 T2** first to see a working table without writing anything. Then use the links in the course index.

## Know the screens

| If the question says | Open | What to look for |
|---|---|---|
| Inspect a table | Catalog → schema → Tables | Definition gives fields, Content gives records |
| Create a .hdbtable or app | Editor → Content → student package | New → File or New → Package |
| Build a dimension, join or cube | Editor → New → Calculation View | Projection, Mapping and Semantics |
| Query, forecast or create a SQL function | Catalog → SQL Console | Result grid and the newest message |
| Run a graph algorithm | Curriculum 6 → Graph Viewer | Graph workspace, Execute and Result |
| Connect remote files | Catalog → Provisioning | Remote Sources |
| Build an ETL graph | Editor → New → Flow Graph | Source, sink, mappings and task monitor |

## Where can I make changes?

Create, edit and activate your own files in Editor → Content → gbi-student-XXX. Create SQL tables in GBI_XXX after checking CURRENT_SCHEMA.

Use gbi-demo → WebIDE to inspect a shared model. The forecast reads a shared view through _SYS_BIC. Neither exercise requires a change to the demo. Leave sap, sapucc and other students’ packages untouched.

If a question asks for a variation on a demo, create your version in your own package. Check the path at the top of the editor before saving or deleting anything.

## Naming rules that prevent blank results

- **GBI_DEMO** is the shared database schema. **gbi-demo** is the shared package. Treat both as read-only.
- **GBI_XXX** is your schema. **gbi-student-XXX** is your package. A personal table may appear as **gbi-student-XXX::SALES_XXX** in Catalog.
- **_SYS_BIC** holds activated calculation views. Its SQL object names use a slash between the package and view. The service example uses a repository name with two colons.
- Search by the object name, then check the schema in the results. Uppercase and lowercase names inside double quotes can refer to different objects.
- An activated file is a valid definition. An executed flowgraph is an attempted load. A successful execution record and verified rows demonstrate that a load worked.
- A graph workspace contains vertices and edges for analysis. A flowgraph moves and transforms data. They belong to different tasks.

## How to copy an example

1. Open the task folder. Read the steps first. In its code table, open the linked .txt file and choose Copy raw file or Raw. Copy the contents only.
2. Paste SQL into Catalog’s SQL Console. Paste expressions into the indicated expression field. Append URL suffixes to the service root in the browser.
3. For Editor files use the destination listed in the task. For example **01-index.html.txt** becomes **index.html** in SAP. Omit the sequence prefix and .txt. Retain .hdbtable, .xsodata, .js, .xml or .html.
4. Save Editor files and read the latest activation line. For SQL select only the intended statement. For a function select the entire CREATE through END;.
5. Use an existing input table only after checking names, columns and row counts. A repeated INSERT can duplicate rows. Keep Truncate off.

## If something fails

| Symptom | First check |
|---|---|
| Empty table | Is this a local target or a virtual file? Was the data loaded? |
| Empty view | Check the projection’s exact input, preview that table, then inspect filters and joins. |
| Preview ends at 1,000 | Use a count query on the physical table for an exact total. |
| Unknown table | Check schema, package prefix, quotes and case. |
| Agent unavailable | Try a virtual table preview. Record the error. Local SQL and existing local data can still work. |
| Insufficient privilege | Confirm your own schema. Ask the lab administrator about assigned access. |

## What to practise in order

Start with the three read-only M1 tasks. Create the M1 T4 tables. If the CSV path works, complete M5 T1 and T2, then verify M1 T4. M3 T3 uses those tables. M5 T3 uses the virtual customer file. M2, M3 T1–2 and the demo-based M4 forecast can be practised independently when their own resources are available.
