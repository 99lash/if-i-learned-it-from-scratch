# 31. Adjacency List

> **Course:** DSA for Beginners > **Section:** Graphs | **Prev:** [30. Matrix BFS](./30-matrix-bfs.md) | **Next:** [32. 1-Dimension DP](../11-dynamic-programming/32-1d-dp.md)

## Video Resource

- **Video:** [Graph DFS & BFS on Adjacency List — William Fiset / NeetCode](https://www.youtube.com/results?search_query=neetcode+course+schedule+clone+graph+adjacency+list) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Graph Traversal](https://visualgo.net/en/dfsbfs)

## Detailed Explanation

### Intuition & Mental Model

Not every graph is a neat 2D grid. In most real-world and interview problems—like *Course Schedule*, *Clone Graph*, *Word Ladder*, or *Network Connections*—you are given a list of edges (e.g., `[[0, 1], [1, 2], [0, 3]]`) and must build an **Adjacency List** yourself.

Once you have an Adjacency List, **DFS and BFS work identically to Matrix DFS/BFS**—the only difference is that instead of looping over 4 fixed grid directions `DIRS`, you loop over `adjList.get(node)`!

### Visualization

```mermaid
graph LR
    A((A)) --> B((B))
    A((A)) --> C((C))
    B((B)) --> D((D))
    C((C)) --> B((B))
    C((C)) --> E((E))
    D((D)) --> E((E))
```

Adjacency List representation (`Map<String, List<String>>`):
```
  "A" -> ["B", "C"]
  "B" -> ["D"]
  "C" -> ["B", "E"]
  "D" -> ["E"]
  "E" -> []
```
- **BFS from `"A"` to `"E"`**:
  - Level 0: `A`
  - Level 1: `B, C`
  - Level 2: `D, E` $\implies$ Shortest path length = **2** (`A -> C -> E`).
- **DFS from `"A"` to `"E"`** (all paths):
  - `A -> B -> D -> E`
  - `A -> C -> B -> D -> E`
  - `A -> C -> E` $\implies$ Total unique paths = **3**.

### Building an Adjacency List in Java

You have two idiomatic choices in Java depending on the vertex type:
1. **Vertices are integers `0 .. n - 1`**: Use `List<List<Integer>>` (faster, no hashing overhead).
2. **Vertices are `String`s or arbitrary integers**: Use `Map<String, List<String>>` (flexible).

### Java Implementation (Build + DFS + BFS)

```java
import java.util.*;

public class AdjacencyListGraph {

    // Build a directed adjacency list from an edge list
    public static Map<String, List<String>> buildGraph(String[][] edges) {
        Map<String, List<String>> adj = new HashMap<>();
        for (String[] edge : edges) {
            String src = edge[0], dst = edge[1];
            adj.computeIfAbsent(src, k -> new ArrayList<>()).add(dst);
            adj.computeIfAbsent(dst, k -> new ArrayList<>()); // ensure dst exists as a key
        }
        return adj;
    }

    // ------------------------------------------------------------
    // 1. Standard DFS Traversal (Visit all reachable nodes once)
    // Time: O(V + E), Space: O(V)
    // ------------------------------------------------------------
    public static void dfsVisit(String node, Map<String, List<String>> adj, Set<String> visited) {
        if (!visited.add(node)) {
            return; // already visited
        }
        System.out.println("Visited: " + node);
        for (String neighbor : adj.getOrDefault(node, Collections.emptyList())) {
            dfsVisit(neighbor, adj, visited);
        }
    }

    // ------------------------------------------------------------
    // 2. Backtracking DFS: Count all simple paths from src to target
    // Time: O(V^V) worst case, Space: O(V)
    // ------------------------------------------------------------
    public static int countPathsDFS(
            String node, String target,
            Map<String, List<String>> adj, Set<String> visited) {
        if (visited.contains(node)) return 0;
        if (node.equals(target)) return 1;

        visited.add(node);
        int count = 0;
        for (String neighbor : adj.getOrDefault(node, Collections.emptyList())) {
            count += countPathsDFS(neighbor, target, adj, visited);
        }
        visited.remove(node); // backtrack for other paths
        return count;
    }

    // ------------------------------------------------------------
    // 3. BFS: Shortest path (minimum edges) from src to target
    // Time: O(V + E), Space: O(V)
    // ------------------------------------------------------------
    public static int shortestPathBFS(
            String src, String target, Map<String, List<String>> adj) {
        Queue<String> queue = new ArrayDeque<>();
        Set<String> visited = new HashSet<>();

        queue.offer(src);
        visited.add(src);
        int dist = 0;

        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            for (int i = 0; i < levelSize; i++) {
                String curr = queue.poll();
                if (curr.equals(target)) {
                    return dist;
                }
                for (String neighbor : adj.getOrDefault(curr, Collections.emptyList())) {
                    if (visited.add(neighbor)) { // mark visited on enqueue!
                        queue.offer(neighbor);
                    }
                }
            }
            dist++;
        }
        return -1; // unreachable
    }
}
```

### Cycle Detection in Directed Graphs (3-State Coloring)

For problems like **Course Schedule**, a single `visited` set is not enough to detect a cycle in a *directed* graph (because two paths merging into the same node, like $A \to C$ and $B \to C$, is **not** a cycle!). Instead, track 3 states:
- `0` = **Unvisited**
- `1` = **Visiting** (currently on the active DFS recursion stack)
- `2` = **Visited** (completely explored, known to have no cycles)

If DFS sees a neighbor with state `1` (currently on the recursion stack), you have found a **cycle**!

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Why? |
| :--- | :---: | :---: | :--- |
| **Build Adjacency List** | $O(V + E)$ | $O(V + E)$ | Store every vertex and every directed edge |
| **DFS Traversal** | $O(V + E)$ | $O(V)$ | Each vertex visited once; each edge inspected once |
| **BFS Shortest Path** | $O(V + E)$ | $O(V)$ | Each vertex enqueued once; each edge inspected once |
| **Count All Simple Paths** | $O(V!)$ / exponential | $O(V)$ | Exponentially many simple paths can exist in dense graphs |

### Closing Notes

- **Disconnected graphs**: A single DFS/BFS from node `0` only visits its connected component. Always wrap your traversal in a `for (int i = 0; i < n; i++)` loop if the graph might be disconnected!
- **Directed vs. Undirected**: For undirected graphs, remember to add **both** `adj.get(u).add(v)` and `adj.get(v).add(u)`.
- **Cycle detection difference**:
  - In an **undirected** graph, a cycle exists if you visit an already-visited neighbor that is **not** your immediate `parent`.
  - In a **directed** graph, a cycle exists only if you reach a node currently on the **active recursion stack** (3-state coloring).
- Always use `adj.getOrDefault(node, Collections.emptyList())` when using `HashMap` to avoid `NullPointerException` on sink nodes with no outgoing edges.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Clone Graph | Medium | [NeetCode](https://neetcode.io/problems/clone-graph) | [LeetCode 133](https://leetcode.com/problems/clone-graph/) |
| [ ] | Course Schedule | Medium | [NeetCode](https://neetcode.io/problems/course-schedule) | [LeetCode 207](https://leetcode.com/problems/course-schedule/) |
| [ ] | Course Schedule II | Medium | [NeetCode](https://neetcode.io/problems/course-schedule-ii) | [LeetCode 210](https://leetcode.com/problems/course-schedule-ii/) |
| [ ] | Number of Provinces | Medium | — | [LeetCode 547](https://leetcode.com/problems/number-of-provinces/) |
| [ ] | Building Roads | Easy | — | [CSES 1666](https://cses.fi/problemset/task/1666) |

### Hints

<details>
<summary>Hint: Clone Graph</summary>

Maintain a `Map<Node, Node> clones` mapping each original node to its copy. In DFS, if `clones.containsKey(node)` return `clones.get(node)`. Otherwise create the copy, put it in `clones` **before** recursing on neighbors (to handle cycles), and populate `copy.neighbors`.
- **Target Complexity:** $O(V + E)$ time, $O(V)$ space.
</details>

<details>
<summary>Hint: Course Schedule</summary>

Build a directed graph where `[a, b]` means `b -> a` (or `a -> b`). You can finish all courses if and only if the graph has **no cycles**. Use 3-state DFS (`0 = unvisited`, `1 = visiting`, `2 = visited`) across all `0 .. numCourses - 1`.
- **Target Complexity:** $O(V + E)$ time, $O(V + E)$ space.
</details>

<details>
<summary>Hint: Course Schedule II</summary>

Same cycle detection as Course Schedule, but also record each course in a result list in **post-order** (after visiting all its prerequisites) or use Kahn's BFS algorithm with an `inDegree[]` array to produce a valid topological order.
- **Target Complexity:** $O(V + E)$ time, $O(V + E)$ space.
</details>

<details>
<summary>Hint: Number of Provinces</summary>

The input is an adjacency matrix `isConnected[n][n]`. Loop over `i = 0 .. n - 1`; whenever `!visited[i]`, increment `provinces` and run DFS/BFS to mark every city reachable from `i`.
- **Target Complexity:** $O(n^2)$ time, $O(n)$ space.
</details>

<details>
<summary>Hint: Building Roads (CSES)</summary>

Find all connected components using DFS/BFS on an undirected adjacency list, recording one representative city from each component. If there are $k$ components with representatives $c_1, c_2, \dots, c_k$, you need $k - 1$ new roads: connect $(c_1, c_2), (c_2, c_3), \dots, (c_{k-1}, c_k)$.
- **Target Complexity:** $O(V + E)$ time, $O(V + E)$ space.
</details>
