[All modules](../../README.md)  /  [M2](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M2 T3 · Find the components of a Touring Seat Kit

**Curriculum 6** · Graph Processing

Start from one finished product and follow the links back to all inputs.

## How the question may be asked

- Find every component used to build a Touring Seat Kit.
- Run an incoming neighborhood search on TRSK1000 and explain distance.

## Steps

1. Open **Fiori → Curriculum 6 → Graph Viewer**. Choose **GBI_GRAPH.GBI_GRAPH_DEMO**. Click **Visualize Graph** with no active filter.
2. Open **Graph Interaction → Neighborhood Search**. Enter **TRSK1000** as Start Vertex.
3. Select **Incoming** because components feed into the kit. Keep the default depth, 1000 in the exercise. A depth of one would restrict the search to direct inputs.
4. Click **Execute → Result**. Inspect the colored vertices and their distances. Select a component in the list to find it on the canvas.
5. Explain one result. An input one edge away has distance 1. A part feeding an intermediate component can be farther away.

**Tools**
This is a point-and-click task. No code is required.

## Check your result

**Show the examiner**

Show the kit ID, Incoming direction and a component with its distance in Result.

**If it goes wrong**

If only downstream products appear, change Outgoing to Incoming. If you see old highlights, Clear Color and run again.

**How to explain it**

The question gives one starting point and asks what feeds it, so no target vertex is needed.

## Follow the source pages

- [Graph algorithms · 4–6](../../References/C6/03_Introduction_to_Graph_Processing_Chapter_02_Graph_Processing_on_SAP_HANA_Exercise_en.pdf) — Exercise 4. Settings pp. 5–6 and result p. 6.

---

Next in syllabus order → [M2 T4 · Identify supplies affected by a disruption in China](../../M2/T4-pattern/)
