# Kruskal All-MST Visualiser

A single-page web app that finds **every** minimum spanning tree (MST) of a weighted undirected graph and lets you step through them on a drawn graph.

Kruskal's algorithm returns one MST. When edges share weights, several MSTs can have the same minimum total weight. This page finds all of them.

## Running it

Open `index.html` in a web browser. Double-click it, or drag it into a browser window.

No build step or server is needed. The graph library is included in `vendor/vis-network.min.js`. The page uses Arial, which is already on most computers, so no fonts are downloaded.

## Using it

1. **Set the number of nodes** (2 to 15). The matrix resizes and keeps the weights you already entered where they still fit.
2. **Enter the weights.** Each cell is the weight of the edge between two nodes.
   - Type `INF` for no edge.
   - Negative and decimal weights are allowed.
   - Diagonal cells are fixed at `0`.
   - The matrix is symmetric: typing in a cell also fills its mirror.
3. **Click Find MSTs** (or press Enter in a cell). The page shows:
   - How many MSTs were found.
   - The minimum total weight.
   - A list of every MST. Click one to show it on the graph.
   - The graph, with the selected MST's edges drawn in red.
4. **Step through the results** with the Prev and Next buttons, or the ← and → keys.

Use **Load sample** for a 6-node example, and **Clear** to reset all weights to `INF`.

## Notes

- Empty cells and non-numeric entries are highlighted in red. Find MSTs won't run until they are fixed.
- Editing the matrix clears the old results, so the list always matches the graph you see.
- If the graph is not connected, the page says so, because no spanning tree exists.
- The page lists at most 500 trees. If more exist, the count shows a `+`.
- The search is exponential in the worst case, but it groups edges by weight, which keeps dense graphs of moderate size manageable.

## Files

- `index.html`: the app (HTML, CSS, and JavaScript in one file).
- `vendor/vis-network.min.js`: the graph library, version 10.1.5, dual-licensed under Apache 2.0 or MIT.

## Related

- [`kruskal-all-mst`](https://github.com/Nickleirsch/kruskal-all-mst): a command-line version that finds all MSTs for a graph read from a file or the terminal.
