# 17. Kruskal's Algorithm

> **Course:** Advanced Algorithms > **Section:** Graphs | **Prev:** [16. Prim's Algorithm](./16-prims.md) | **Next:** [18. Topological Sort](./18-topological-sort.md)

---

## Video Resource

- **Video:** [Abdul Bari — Kruskal's Algorithm for Minimum Spanning Tree](https://www.youtube.com/results?search_query=Abdul+Bari+Kruskal+Algorithm+Minimum+Spanning+Tree) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Minimum Spanning Tree (Kruskal's)](https://visualgo.net/en/mst)

---

## Detailed Explanation

### Intuition & Mental Model

While **Prim's Algorithm** grows a single tree vertex-by-vertex from one starting node, **Kruskal's Algorithm** thinks **edge-by-edge** across the entire graph at once:

1. **Sort all edges** in ascending order of weight (cheapest edge first).
2. Start with every vertex in its own separate component (a forest of $V$ single-node trees), managed by a **Union-Find (Disjoint Set Union / DSU)** data structure.
3. Iterate through the sorted edges `(u, v, w)`:
   - Ask Union-Find: *"Are `u` and `v` already in the same component?"*
   - If **yes**: skip this edge — adding it would create a **cycle**!
   - If **no**: **union** `u` and `v`, add `w` to `mstCost`, and increment `edgesUsed`.
4. Stop as soon as `edgesUsed == V - 1` (a spanning tree of $V$ vertices always has exactly $V - 1$ edges).

Why does Kruskal's feel so effortless? Because **Union-Find** with **Path Compression** and **Union by Rank/Size** answers cycle checks in effectively **$O(1)$** amortized time ($O(\alpha(V))$ where $\alpha$ is the inverse Ackermann function, $\le 4$ for any practical input).

---

### Visualization: Merging Components with Union-Find

Using the same 5-vertex undirected graph:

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
Sorted Edges:
  1. (0-1, w=2)
  2. (1-2, w=3)
  3. (1-4, w=5)
  4. (0-3, w=6)
  5. (2-4, w=7)
  6. (1-3, w=8)
  7. (3-4, w=9)

Initial components: {0}, {1}, {2}, {3}, {4}

Edge (0-1, 2): find(0) != find(1) -> TAKE! Components: {0,1}, {2}, {3}, {4}       cost = 2
Edge (1-2, 3): find(1) != find(2) -> TAKE! Components: {0,1,2}, {3}, {4}          cost = 5
Edge (1-4, 5): find(1) != find(4) -> TAKE! Components: {0,1,2,4}, {3}             cost = 10
Edge (0-3, 6): find(0) != find(3) -> TAKE! Components: {0,1,2,3,4}                cost = 16
edgesUsed == 4 == V - 1 -> STOP! (Edges of weight 7, 8, 9 are never even needed!)
```

Notice how Kruskal's naturally builds **multiple disconnected trees** that gradually merge into one single MST.

---

### Java Pattern Template

```java
import java.util.*;

public class KruskalsPattern {

    static class UnionFind {
        private final int[] parent;
        private final int[] rank;

        UnionFind(int n) {
            parent = new int[n];
            rank = new int[n];
            for (int i = 0; i < n; i++) {
                parent[i] = i;
            }
        }

        int find(int x) {
            if (parent[x] != x) {
                parent[x] = find(parent[x]); // Path compression
            }
            return parent[x];
        }

        boolean union(int a, int b) {
            int rootA = find(a);
            int rootB = find(b);
            if (rootA == rootB) {
                return false; // Already connected -> adding edge creates a cycle
            }
            // Union by rank
            if (rank[rootA] < rank[rootB]) {
                parent[rootA] = rootB;
            } else if (rank[rootA] > rank[rootB]) {
                parent[rootB] = rootA;
            } else {
                parent[rootB] = rootA;
                rank[rootA]++;
            }
            return true;
        }
    }

    /**
     * Computes the total weight of the Minimum Spanning Tree.
     * edges[i] = {u, v, weight} for vertices 0..n-1.
     * Returns -1 if the graph is disconnected.
     */
    public int kruskalMST(int n, int[][] edges) {
        if (n <= 1) return 0;

        // 1. Sort edges by ascending weight
        Arrays.sort(edges, (a, b) -> Integer.compare(a[2], b[2]));

        UnionFind uf = new UnionFind(n);
        int mstCost = 0;
        int edgesUsed = 0;

        // 2. Greedily pick cheapest edges that don't form a cycle
        for (int[] e : edges) {
            if (uf.union(e[0], e[1])) {
                mstCost += e[2];
                edgesUsed++;
                if (edgesUsed == n - 1) {
                    return mstCost; // MST complete!
                }
            }
        }

        return -1; // Fewer than n - 1 edges -> graph is disconnected
    }
}
```

---

### Prim's vs Kruskal's Comparison

| Dimension | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| **Strategy** | Grow 1 tree from a start vertex | Merge a forest of trees via sorted edges |
| **Core Data Structure** | Min-Heap (`PriorityQueue`) + `boolean[] visited` | Sorting + Union-Find (DSU) |
| **Time Complexity** | $O(E \log V)$ (or $O(V^2)$ without heap) | $O(E \log E)$ (equivalent to $O(E \log V)$) |
| **Space Complexity** | $O(V + E)$ | $O(V)$ (plus $O(E)$ if storing edges) |
| **Disconnected Graphs** | Only finds MST of start node's component | Automatically finds a **Minimum Spanning Forest**! |
| **Best Input Format** | Adjacency list / dense graph | Flat edge list `int[][] edges` |

---

### Time & Space Complexity

| Step | Complexity | Why |
|---|---|---|
| **Sort edges** | $O(E \log E)$ | Dominates total runtime (note: $E \le V^2 \implies \log E \le 2 \log V$, so $O(E \log E) = O(E \log V)$). |
| **Union-Find loop** | $O(E \cdot \alpha(V))$ | At most $E$ `union` calls, each nearly $O(1)$ amortized. |
| **Total Time** | $O(E \log E)$ | Sorting dominates. |
| **Auxiliary Space** | $O(V)$ | `parent[]` and `rank[]` arrays (plus $O(\log E)$ sort stack). |

---

### Closing Notes

- **Minimum Spanning Forest for free:** If a graph has $k$ disconnected components, Kruskal's automatically produces the Minimum Spanning Forest with $V - k$ edges without needing to restart from unvisited nodes.
- **Maximum Spanning Tree:** Want the *maximum* total weight spanning tree? Simply reverse the sort comparator to `Integer.compare(b[2], a[2])`!
- **Comparator overflow:** Always write `(a, b) -> Integer.compare(a[2], b[2])` instead of `a[2] - b[2]`.
- **Single-node edge case:** Remember `if (n <= 1) return 0;` — a graph with 1 vertex needs `0` edges, so a loop checking `edgesUsed == n - 1` inside the `for` loop would otherwise return `-1` when `edges` is empty!

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Min Cost to Connect All Points | Medium | [NeetCode](https://neetcode.io/problems/min-cost-to-connect-all-points) | [LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) |
| [ ] | Find Critical and Pseudo-Critical Edges in MST | Hard | — | [LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) |
| [ ] | Remove Max Number of Edges to Keep Graph Fully Traversable | Hard | — | [LeetCode 1579](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/) |
| [ ] | Kruskal (MST): Really Special Subtree | Medium | — | [HackerRank — Kruskal MST](https://www.hackerrank.com/challenges/kruskalmstrsub/problem) |

### Hints

<details>
<summary>Hint: Min Cost to Connect All Points</summary>

Generate all $\binom{n}{2}$ edges `{i, j, dist(i, j)}`, sort by distance, and run Kruskal's with Union-Find until `edgesUsed == n - 1`. (Great practice comparing Kruskal's runtime against $O(n^2)$ Prim's!)
- **Target Complexity:** Time $O(n^2 \log n)$, Space $O(n^2)$.
</details>

<details>
<summary>Hint: Find Critical and Pseudo-Critical Edges in MST</summary>

Store each edge's original index `{u, v, w, origIdx}` before sorting by weight. Write a helper `kruskal(n, sortedEdges, skipIdx, forceIdx)`:
1. Compute `base = kruskal(n, edges, -1, -1)`.
2. For each edge `i`, if `kruskal(n, edges, i, -1) > base`, it is **critical**.
3. Else if `kruskal(n, edges, -1, i) == base`, it is **pseudo-critical**.
- **Target Complexity:** Time $O(E^2 \cdot \alpha(V))$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Remove Max Number of Edges to Keep Graph Fully Traversable</summary>

This is Kruskal's in disguise with 2 Union-Find instances (`aliceUF` and `bobUF`)! Greedily process **Type 3 (shared)** edges first (giving them priority like lower weight), then Type 1 for Alice and Type 2 for Bob. Count every edge that successfully merges at least one UF; the answer is `totalEdges - usedEdges` (or `-1` if either UF doesn't have 1 component).
- **Target Complexity:** Time $O(E \cdot \alpha(V))$, Space $O(V)$.
</details>

<details>
<summary>Hint: Kruskal (MST): Really Special Subtree (HackerRank)</summary>

Standard Kruskal's on a 1-indexed graph with a tie-breaker: when two edges have the same weight `w`, prefer the one with the smaller `u + v + w` (though the total MST weight is identical regardless of tie-breaking!).
- **Target Complexity:** Time $O(E \log E)$, Space $O(V + E)$.
</details>
