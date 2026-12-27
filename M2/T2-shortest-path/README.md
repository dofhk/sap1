[All modules](../../README.md)  /  [M2](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M2 T2 · Trace rubber to a finished tyre

**Curriculum 6** · Graph Processing

Find a route between two specified vertices.

## How the question may be asked

- Find the shortest production path from rubber to tyre.
- Use Single Source Shortest Path with RBR00 and TYRE1000.

## Steps

1. Open **Fiori → Curriculum 6 → Graph Viewer**. Choose **GBI_GRAPH.GBI_GRAPH_DEMO**. Clear supplier and country filters, then choose **Visualize Graph**.
2. Expand **Graph Interaction** on the right. Select **Single Source Shortest Path**.
3. Set **Start Vertex** to **RBR00** (two zeros). Set **Target Vertex** to **TYRE1000** (TYRE with a Y). To select on the graph, use the target icon next to the field and click the vertex.
4. Leave Weight Column unchanged for this exercise. Click **Execute**.
5. Open **Result**. Read the ordered keys from start to finish. Select a row to highlight the corresponding vertex. Count the edges if asked for an unweighted distance.
6. After showing the path, click **Clear Color**.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

Point to the rubber start, the highlighted edges, the finished tyre and the ordered Result list.

**If it goes wrong**

If the route is missing, reset filters, check direction and type the IDs again. Use the main instruction RBR00, even if a margin note looks shorter.

**How to explain it**

Without a weight column, the shortest path minimizes the number of edges.

## Follow the source pages

- [Graph algorithms · 1–3](../../References/C6/03_Introduction_to_Graph_Processing_Chapter_02_Graph_Processing_on_SAP_HANA_Exercise_en.pdf) — Exercise 3. The start and target fields are on p. 2. Result and Clear Color are on p. 3.

---

Next in syllabus order → [M2 T3 · Find the components of a Touring Seat Kit](../../M2/T3-neighborhood/)
