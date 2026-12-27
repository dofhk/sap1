[All modules](../../README.md)  /  [M2](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M2 T1 · Explore a graph and filter suppliers

**Curriculum 6** · Graph Processing

Show the objects and their relationships, then display only supplier vertices.

## How the question may be asked

- Visualize the demo graph and show all suppliers.
- Inspect a vertex, an edge and the country distribution. Then filter by TYPE.

## Steps

1. Open **Fiori → Curriculum 6 → Graph Viewer**. Choose **GBI_GRAPH.GBI_GRAPH_DEMO**. The demo traces parts and materials of a bicycle.
2. In **Graph Taxonomy**, click COUNTRY. Hover over a pie slice and read its value. Close it with ×. This is the statistics warm-up.
3. Click **Visualize Graph**. Choose **Toggle Vertices Key** to show each identifier. A circle is a vertex. A connecting line is an edge.
4. Click a vertex to inspect its attributes. Click a line to inspect the relationship. Drag the canvas, zoom and click **Center Graph** to restore the view.
5. On the right, open **Filter → Add Filter Condition**. Choose **TYPE**, operator **=**, value **Supplier**. Click **OK**, then **Apply Filter**.
6. Select a remaining vertex. Show TYPE = Supplier. Remove the condition and apply again before starting another question.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

One supplier vertex with the TYPE property visible and the filtered graph behind it.

**If it goes wrong**

OK saves the condition. Apply Filter changes the graph. Clear an old COUNTRY restriction if you see only a subset. Reopen the workspace if necessary.

**How to explain it**

Filtering selects vertices by a property. It does not find a route.

## Follow the source pages

- [Graph basics · 4–8](../../References/C6/01_Introduction_to_Graph_Processing_Chapter_01_Introduction_to_Graphs_Exercise_en.pdf) — Exercise 2. Visualization pp. 4–6, filter pp. 7–8. Optional taxonomy warm-up pp. 1–3.

---

Next in syllabus order → [M2 T2 · Trace rubber to a finished tyre](../../M2/T2-shortest-path/)
