# 15. Dijkstra's Algorithm

> **Course:** Advanced Algorithms > **Section:** Graphs | **Prev:** [14. Permutations](../05-backtracking/14-permutations.md) | **Next:** [16. Prim's Algorithm](./16-prims.md)

---

## Video Resource

- **Video:** [William Fiset — Dijkstra's Shortest Path Algorithm (Graph Theory)](https://www.youtube.com/results?search_query=William+Fiset+Dijkstra+Shortest+Path+Algorithm) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Single-Source Shortest Paths (SSSP)](https://visualgo.net/en/sssp)

---

## Detailed Explanation

### Intuition & Mental Model

In an **unweighted** graph, Breadth-First Search (BFS) finds the shortest path because every edge costs `1`, so exploring nodes layer-by-layer in a FIFO queue guarantees the first time you reach a node is via its shortest path.

In a **weighted** graph with **non-negative edge weights** ($w \ge 0$), a path with *more* hops can be *cheaper* than a direct 1-hop edge (e.g., `A -> B -> C` costing `1 + 1 = 2` beats `A -> C` costing `10`).

**Dijkstra's Algorithm** is simply **BFS upgraded with a Min-Heap (`PriorityQueue`)**:
1. Maintain `dist[v]`, the best known shortest distance from `source` to `v` (initialized to $\infty$, with `dist[source] = 0`).
2. Always pop the **unsettled node `u` with the smallest known `dist[u]`** from the min-heap.
3. Because all edge weights are **non-negative**, no future path through another unsettled node can ever produce a smaller distance to `u`. Therefore, `dist[u]` is now **finalized**!
4. **Relax** every outgoing edge `(u -> v, weight w)`: if `dist[u] + w < dist[v]`, update `dist[v] = dist[u] + w` and push `(dist[v], v)` into the min-heap.

> **Why Lazy Deletion?** Java's `PriorityQueue` does **not** support an $O(\log V)$ `decreaseKey` operation (`pq.remove()` is $O(V)$!). Instead, we push a new `(newDist, v)` pair whenever we find a shorter path, leaving older, larger entries in the heap. When an entry `(d, u)` is popped, we simply check `if (d > dist[u]) continue;` to skip stale entries in $O(1)$.

---

### Visualization: Step-by-Step Shortest Path

Consider the directed weighted graph starting from node `0`:

```mermaid
graph LR
    0((0)) -->|4| 1((1))
    0((0)) -->|1| 2((2))
    2((2)) -->|2| 1((1))
    1((1)) -->|1| 3((3))
    2((2)) -->|5| 3((3))
```

Notice how `0 -> 1` directly costs `4`, while `0 -> 2 -> 1` costs `1 + 2 = 3`.

```
Initial: dist = [0, ∞, ∞, ∞]    PQ = [(0, node 0)]

1. Pop (0, node 0):
   - Relax 0->1 (w=4): dist[1] = 4, push (4, 1)
   - Relax 0->2 (w=1): dist[2] = 1, push (1, 2)
   dist = [0, 4, 1, ∞]          PQ = [(1, 2), (4, 1)]

2. Pop (1, node 2):             [node 2 finalized at dist 1]
   - Relax 2->1 (w=2): 1+2 = 3 < 4 -> dist[1] = 3, push (3, 1)
   - Relax 2->3 (w=5): 1+5 = 6 < ∞ -> dist[3] = 6, push (6, 3)
   dist = [0, 3, 1, 6]          PQ = [(3, 1), (4, 1), (6, 3)]

3. Pop (3, node 1):             [node 1 finalized at dist 3]
   - Relax 1->3 (w=1): 3+1 = 4 < 6 -> dist[3] = 4, push (4, 3)
   dist = [0, 3, 1, 4]          PQ = [(4, 1), (4, 3), (6, 3)]

4. Pop (4, node 1):             4 > dist[1] (3) -> STALE! Skip (Lazy Deletion)

5. Pop (4, node 3):             [node 3 finalized at dist 4]
   - No outgoing edges.

6. Pop (6, node 3):             6 > dist[3] (4) -> STALE! Skip

Final Shortest Distances from 0: [0, 3, 1, 4]
```

---

### Why Dijkstra Fails with Negative Edge Weights

```
    0 --(2)--> 1
    |          ^
   (5)       (-10)
    v          |
    2 ---------+
```
Dijkstra pops `1` first at distance `2` and **finalizes** it. Later it visits `2` (dist `5`) and discovers `0 -> 2 -> 1` has distance `5 + (-10) = -5`, breaking the greedy invariant! For negative weights, use **Bellman-Ford** ($O(VE)$).

---

### Java Pattern Template

```java
import java.util.*;

public class DijkstraPattern {

    /**
     * Computes shortest distances from `src` to all vertices 0..n-1.
     * edges[i] = {u, v, weight} (directed graph; add both directions for undirected).
     */
    public int[] dijkstra(int n, int[][] edges, int src) {
        // 1. Build adjacency list: adj.get(u) holds {v, weight}
        List<List<int[]>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(new int[]{e[1], e[2]});
        }

        // 2. Initialize distances
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;

        // 3. Min-heap ordered by distance: {distance, node}
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        pq.offer(new int[]{0, src});

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int d = curr[0];
            int u = curr[1];

            // Lazy deletion: skip outdated heap entries
            if (d > dist[u]) {
                continue;
            }

            // Relax all outgoing edges
            for (int[] edge : adj.get(u)) {
                int v = edge[0];
                int w = edge[1];
                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    pq.offer(new int[]{dist[v], v});
                }
            }
        }

        return dist;
    }
}
```

> **Overflow Note:** If path distances can exceed `2 * 10^9` (common on CSES / competitive programming), use `long[] dist` with `Long.MAX_VALUE` and `PriorityQueue<long[]>` with `Long.compare(a[0], b[0])`.

---

### Time & Space Complexity

| Metric | Complexity | Why |
|---|---|---|
| **Time** | $O((V + E) \log V)$ (often written $O(E \log V)$ for connected graphs) | Each edge triggers at most one heap push ($O(\log E) = O(\log V^2) = O(\log V)$); each entry is popped once. |
| **Space** | $O(V + E)$ | Adjacency list stores $V + E$; `dist[]` takes $O(V)$; heap holds at most $O(E)$ entries. |

---

### Closing Notes

- **Never forget lazy deletion (`if (d > dist[u]) continue;`):** Without it, stale entries still re-scan adjacency lists and can degrade time complexity to exponential on crafted graphs.
- **Early exit for single target:** If you only need the shortest path from `src` to a specific `target`, you can `return d;` immediately the first time `u == target` is popped from the min-heap.
- **Comparator safety:** Always use `Integer.compare(a[0], b[0])` (or `Long.compare`), never `a[0] - b[0]`, to avoid integer overflow.
- **State-space Dijkstra:** When a problem adds a constraint (like "at most `k` stops" or "minimize maximum edge effort"), you can still run Dijkstra by putting extra state into the heap/distance table (e.g., `dist[node][stops]` or changing `d + w` to `Math.max(d, w)`).

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Network Delay Time | Medium | [NeetCode](https://neetcode.io/problems/network-delay-time) | [LeetCode 743](https://leetcode.com/problems/network-delay-time/) |
| [ ] | Path with Maximum Probability | Medium | — | [LeetCode 1514](https://leetcode.com/problems/path-with-maximum-probability/) |
| [ ] | Swim in Rising Water | Hard | [NeetCode](https://neetcode.io/problems/swim-in-rising-water) | [LeetCode 778](https://leetcode.com/problems/swim-in-rising-water/) |
| [ ] | Path With Minimum Effort | Medium | — | [LeetCode 1631](https://leetcode.com/problems/path-with-minimum-effort/) |
| [ ] | Shortest Routes I | Medium | — | [CSES 1671](https://cses.fi/problemset/task/1671) |

### Hints

<details>
<summary>Hint: Network Delay Time</summary>

Direct application of Dijkstra from node `k` (1-indexed!). After computing `dist[1..n]`, the answer is `max(dist[1..n])`, or `-1` if any node still has `Integer.MAX_VALUE`.
- **Target Complexity:** Time $O(E \log V)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Path with Maximum Probability</summary>

Because probabilities are in `[0, 1]`, multiplying probabilities can only decrease or stay the same—so the greedy property still holds in reverse! Use a **Max-Heap** (`Double.compare(b[0], a[0])`), initialize `prob[start] = 1.0`, and relax with `currProb * edgeProb > prob[v]`.
- **Target Complexity:** Time $O(E \log V)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Swim in Rising Water</summary>

Model the grid as a graph where the "distance" to reach cell `(r, c)` is the **maximum elevation** encountered along the path so far (`Math.max(currMax, grid[nr][nc])`). Run Dijkstra from `(0, 0)` and return immediately when `(n - 1, n - 1)` is popped.
- **Target Complexity:** Time $O(n^2 \log n)$, Space $O(n^2)$.
</details>

<details>
<summary>Hint: Path With Minimum Effort</summary>

Same minimax-Dijkstra pattern as Swim in Rising Water: edge weight between adjacent cells is `Math.abs(heights[r][c] - heights[nr][nc])`, and path cost is `Math.max(currEffort, edgeWeight)`.
- **Target Complexity:** Time $O(mn \log(mn))$, Space $O(mn)$.
</details>

<details>
<summary>Hint: Shortest Routes I (CSES 1671)</summary>

Classic large-scale Dijkstra (`n <= 10^5, m <= 2 * 10^5`, weights up to `10^9`). You **must** use `long[] dist` (distances can reach `10^14`), lazy deletion (`if (d > dist[u]) continue;`), and fast I/O (`BufferedReader` + `StringTokenizer`).
- **Target Complexity:** Time $O((V + E) \log V)$, Space $O(V + E)$.
</details>
