[All modules](../../README.md)  /  [M1](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M1 T1 · Explore the Web-based Development Workbench

**Curriculum 2** · Native Development

Run a demo dashboard and return to the source files without editing them.

## How the question may be asked

- Open the sample UI5 application and demonstrate the Editor.
- How do you switch files, inspect a package and restore the navigation pane?

## Open the right app

1. Sign in at the lab’s Fiori Launchpad. In **Curriculum 2 → Native Development**, select **SAP HANA Editor**. If the Workbench welcome screen opens, choose **Editor**.
2. Expand **Content** in the left tree using the small arrow. Right-click **gbi-demo** to see the package menu. Dismiss it without changing anything.
3. Expand **gbi-demo → UI5App**. Open **index.html**. Look at the path above the editor, especially if several tabs have the same name.
4. With the HTML tab active, press the green **Run** triangle. Allow the new tab for the assigned server. Look for the GBI dashboard and profit and revenue by city.

## Demonstrate the Editor

1. Return to Editor. Open **.xsaccess** alongside index.html. Switch between the two tabs. HTML defines the page and .xsaccess controls application access.
2. Double-click a tab to hide the tree. Double-click again to restore it.
3. Save any personal edits first. Right-click index.html → **Close Others** if asked to leave only the HTML file open.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

The demo dashboard in one tab and gbi-demo → UI5App → index.html in the Editor.

**If it goes wrong**

If the screen shows a Hello World button, you ran the M3 app. Check the package. If Run is disabled, select index.html instead of .xsaccess.

**How to explain it**

Editor works with design files. Catalog lets you inspect the database objects those files create.

## Follow the source pages

- [Workbench exercise · 1–5](../../References/C2/03_Native_Development_Chapter_01_Web-based_Develeopment_Workbench_Exercise_en.pdf) — p. 1 opens Editor, p. 2 covers the package menu, p. 3 runs the app and pp. 4–5 cover tabs.

---

Next in syllabus order → [M1 T2 · Inspect a table and display its rows](../../M1/T2-table-inspection/)
