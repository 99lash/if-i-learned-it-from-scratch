# 16. Prim's Algorithm

> **Course:** Advanced Algorithms > **Section:** Graphs | **Prev:** [15. Dijkstra's Algorithm](./15-dijkstras.md) | **Next:** [17. Kruskal's Algorithm](./17-kruskals.md)

---

## Video Resource

- **Video:** [William Fiset — Prim's Minimum Spanning Tree Algorithm](https://www.youtube.com/results?search_query=William+Fiset+Prim+Minimum+Spanning+Tree+Algorithm) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Minimum Spanning Tree (Prim & Kruskal)](https://visualgo.net/en/mst)

---

## Detailed Explanation

### Intuition & Mental Model

Given a **connected, undirected, weighted graph** with $V$ vertices, a **Spanning Tree** is a subgraph that:
1. Connects **all $V$ vertices**.
2. Has **no cycles** (which means it has **exact $V - 1$ edges**).

A **Minimum Spanning Tree (MST)** is a spanning tree whose total sum of edge weights is as **small as possible**. Think of connecting `V` cities with fiber-optic cables at minimum total construction cost.

**Prim's Algorithm** builds the MST greedily by **growing a single connected tree** outward from an arbitrary starting vertex (say, vertex `0`):
1. Maintain a `visited[]` set representing the vertices already inside our MST.
2. Maintain a **Min-Heap (`PriorityQueue`)** of all candidate edges `(weight, toNode)` that cross the boundary from the visited MST to unvisited vertices.
3. Start by pushing `(0, 0)` (cost `0` to include node `0`).
4. Repeatedly pop the **cheapest edge `(w, u)`**:
   - If `visited[u]` is already `true`, skip it (adding it would form a cycle).
   - Otherwise, mark `visited[u] = true`, add `w` to `mstCost`, and push all outgoing edges `(weight, v)` where `!visited[v]` into the min-heap.
5. Stop once `visitedCount == V` (or the heap is empty).

> **Why is this greedy choice always optimal?** By the **Cut Property** of graphs: for any partition of vertices into two sets (`visited` and `unvisited`), the minimum-weight edge crossing the cut is **guaranteed** to belong to an MST.

---

### Prim's vs Dijkstra's — Spot the 1-Line Difference!

Prim's and Dijkstra's look almost identical, so beginners often confuse them. Here is the exact difference:

| Feature | Dijkstra's Algorithm | Prim's Algorithm |
|---|---|---|
| **Goal** | Shortest path from `src` to every node | Minimum total edge weight connecting all nodes |
| **Heap Key** | **Cumulative distance** `dist[u] + w` | **Single edge weight** `w` |
| **Graph Type** | Directed or Undirected ($w \ge 0$) | Undirected (works with negative weights too!) |

---

### Visualization: Growing the MST

Consider an undirected weighted graph with 5 vertices:

```mermaid
graph LR
    0((0)) ---|2| 1((1))
    0((0)) ---|6| 3((3))
    1((1)) ---|3| 2((2))
    1((1)) ---|8| 3((3))
    1((1)) ---|5| 4((4))
    2((2)) ---|7| 4((4))
    3((3)) ---|9| 4((4))
```

```
Step 0: Start at node 0. PQ = [(0, 0)], visited = {}
Step 1: Pop (0, 0) -> visit 0 (cost += 0). Push neighbors: (2, 1), (6, 3)
        visited = {0},       PQ = [(2, 1), (6, 3)]

Step 2: Pop (2, 1) -> visit 1 (cost += 2). Push neighbors: (3, 2), (5, 4), (8, 3)
        visited = {0, 1},    PQ = [(3, 2), (5, 4), (6, 3), (8, 3)]

Step 3: Pop (3, 2) -> visit 2 (cost += 3). Push neighbor: (7, 4)
        visited = {0, 1, 2}, PQ = [(5, 4), (6, 3), (7, 4), (8, 3)]

Step 4: Pop (5, 4) -> visit 4 (cost += 5). Push neighbor: (9, 3)
        visited = {0,1,2,4}, PQ = [(6, 3), (7, 4), (8, 3), (9, 3)]

Step 5: Pop (6, 3) -> visit 3 (cost += 6). All 5 nodes visited -> STOP!

MST Edges: (0-1: 2), (1-2: 3), (1-4: 5), (0-3: 6)
Total MST Cost = 2 + 3 + 5 + 6 = 16
```

---

### Java Pattern Template

```java
import java.util.*;

public class PrimsPattern {

    /**
     * Computes the total weight of the Minimum Spanning Tree.
     * edges[i] = {u, v, weight} for an undirected graph with vertices 0..n-1.
     * Returns -1 if the graph is disconnected (no spanning tree exists).
     */
    public int primMST(int n, int[][] edges) {
        // 1. Build undirected adjacency list: adj.get(u) holds {v, weight}
        List<List<int[]>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(new int[]{e[1], e[2]});
            adj.get(e[1]).add(new int[]{e[0], e[2]});
        }

        boolean[] visited = new boolean[n];
        // Min-heap ordered by edge weight: {weight, node}
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        pq.offer(new int[]{0, 0}); // Start from vertex 0 with cost 0

        int mstCost = 0;
        int visitedCount = 0;

        while (!pq.isEmpty() && visitedCount < n) {
            int[] curr = pq.poll();
            int weight = curr[0];
            int u = curr[1];

            if (visited[u]) {
                continue; // Already in MST -> adding this edge would form a cycle
            }

            visited[u] = true;
            mstCost += weight;
            visitedCount++;

            for (int[] edge : adj.get(u)) {
                int v = edge[0];
                int w = edge[1];
                if (!visited[v]) {
                    pq.offer(new int[]{w, v});
                }
            }
        }

        return visitedCount == n ? mstCost : -1;
    }
}
```

#### Dense Graph Optimization ($O(V^2)$ Prim's — No Heap!)

For **complete / dense graphs** where $E = O(V^2)$ (such as LeetCode 1584: *Min Cost to Connect All Points*, where every pair of points has an edge), building an explicit adjacency list takes $O(V^2)$ memory and heap operations take $O(V^2 \log V)$ time.

Instead, you can maintain `minDist[v]` = minimum edge weight from the current MST to unvisited node `v`, pick the unvisited node with smallest `minDist` in an $O(V)$ linear scan, and update its neighbors in $O(V)$. That runs in **$O(V^2)$ time and $O(V)$ space**!

---

### Time & Space Complexity

| Implementation | Time Complexity | Space Complexity | Best For |
|---|---|---|---|
| **Binary Heap (`PriorityQueue`)** | $O(E \log V)$ | $O(V + E)$ | Sparse graphs ($E \ll V^2$) |
| **Array Scan (No Heap)** | $O(V^2)$ | $O(V)$ | Dense / complete graphs ($E \approx V^2$) |

---

### Closing Notes

- **Check connectivity:** Always verify `visitedCount == n` at the end. If the graph has multiple disconnected components, Prim's only spans the component containing vertex `0`.
- **Negative weights are fine:** Unlike Dijkstra's, Prim's works correctly with negative edge weights because it only compares single edges crossing the cut, not cumulative path lengths.
- **Early termination:** Stopping the `while` loop as soon as `visitedCount == n` avoids draining leftover stale edges from the heap.
- **When to pick Prim's over Kruskal's:** Prefer Prim's when the graph is **dense** (can use $O(V^2)$ no-heap version) or already given as an adjacency list. Prefer Kruskal's when given a flat edge list or when Union-Find is already needed.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Min Cost to Connect All Points | Medium | [NeetCode](https://neetcode.io/problems/min-cost-to-connect-all-points) | [LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) |
| [ ] | Minimum Spanning Tree (Standard) | Medium | — | [GeeksforGeeks — MST](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) |
| [ ] | Road Reparation | Medium | — | [CSES 1675](https://cses.fi/problemset/task/1675) |
| [ ] | Find Critical and Pseudo-Critical Edges in MST | Hard | — | [LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) |

### Hints

<details>
<summary>Hint: Min Cost to Connect All Points</summary>

Every pair of points `(i, j)` has Manhattan distance `|x_i - x_j| + |y_i - y_j|`. This is a complete graph ($E \approx n^2/2$). Either run Heap Prim's computing distances on the fly, or even better, use the $O(n^2)$ array-based Prim's with `minDist[i]` so you use only $O(n)$ space!
- **Target Complexity:** Time $O(n^2)$, Space $O(n)$ (array Prim's) or Time $O(n^2 \log n)$, Space $O(n^2)$ (heap Prim's).
</details>

<details>
<summary>Hint: Minimum Spanning Tree (GeeksforGeeks)</summary>

The graph is already provided as an adjacency list. Run the exact `PriorityQueue` Prim's template starting at vertex `0` and accumulate `mstCost`.
- **Target Complexity:** Time $O(E \log V)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Road Reparation (CSES 1675)</summary>

Run Prim's starting from city `1` (1-indexed). Use `long` for `mstCost` since edge weights go up to $10^9$. If `visitedCount < n` after the loop, print `"IMPOSSIBLE"`.
- **Target Complexity:** Time $O(E \log V)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Find Critical and Pseudo-Critical Edges in MST</summary>

First compute the base MST cost `baseCost`. An edge `e` is **critical** if removing `e` increases the MST cost (or disconnects the graph). An edge `e` is **pseudo-critical** if it's not critical, yet forcing `e` into the MST first still achieves `baseCost`. (Note: Kruskal's with Union-Find makes forcing/skipping an edge especially clean—try both!)
- **Target Complexity:** Time $O(E^2 \cdot \alpha(V))$, Space $O(V + E)$.
</details>
