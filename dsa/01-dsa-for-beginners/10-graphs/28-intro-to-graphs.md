# 28. Intro to Graphs

> **Course:** DSA for Beginners > **Section:** Graphs | **Prev:** [27. Hash Implementation](../09-hashing/27-hash-implementation.md) | **Next:** [29. Matrix DFS](./29-matrix-dfs.md)

## Video Resource

- **Video:** [Graph Theory Introduction — William Fiset / NeetCode](https://www.youtube.com/results?search_query=william+fiset+graph+theory+introduction+representations) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Graph Data Structures](https://visualgo.net/en/graphds)

## Detailed Explanation

### Intuition & Mental Model

Earlier we learned **Linked Lists** (each node has 1 next pointer) and **Trees** (each node has children, with no cycles). A **Graph** removes all those restrictions:
- Any node (**vertex**) can connect to any other node via an **edge**.
- There can be **cycles** (loops where you can walk back to where you started).
- The graph can even be **disconnected** (multiple separate islands of nodes).

In fact, every linked list and every tree is just a special, restricted kind of graph! Real-world networks—social networks (users & friendships), road maps (cities & highways), web pages (URLs & hyperlinks), and course prerequisites—are all modeled as graphs.

### Core Graph Terminology

- **Vertices ($V$)** and **Edges ($E$)**: Nodes and the connections between them.
- **Directed vs. Undirected**:
  - *Directed* (digraph): Edges have a one-way arrow $A \to B$ (e.g., Twitter follows, prerequisites).
  - *Undirected*: Edges are two-way $A - B$ (e.g., Facebook friends, two-way streets).
- **Weighted vs. Unweighted**: Edges can carry a cost/distance (e.g., 5 km) or all have equal weight (1).
- **Cycle**: A path that starts and ends at the same vertex. A directed graph with no cycles is called a **DAG** (Directed Acyclic Graph).
- **Degree**: Number of edges connected to a vertex. In directed graphs, split into **in-degree** (incoming arrows) and **out-degree** (outgoing arrows).

### Visualization

```mermaid
graph LR
    0((0)) --> 1((1))
    0((0)) --> 2((2))
    1((1)) --> 2((2))
    2((2)) --> 0((0))
    2((2)) --> 3((3))
```

In this directed graph:
- $V = \{0, 1, 2, 3\}$ ($|V| = 4$)
- $E = \{(0,1), (0,2), (1,2), (2,0), (2,3)\}$ ($|E| = 5$)
- There is a **cycle**: $0 \to 1 \to 2 \to 0$ (and also $0 \to 2 \to 0$).
- Vertex `2` has **in-degree 2** and **out-degree 2**.

### The Three Ways to Represent a Graph in Code

#### 1. Matrix (2D Grid)
Common in grid problems (islands, mazes). Each cell `(r, c)` is a vertex, and its 4 (or 8) neighbors are implicit edges.
```java
int[][] grid = {
    {0, 0, 0, 0},
    {1, 1, 0, 0},
    {0, 0, 0, 1},
    {0, 1, 0, 0}
};
```

#### 2. Adjacency Matrix
A $V \times V$ 2D array where `adjMatrix[u][v] = 1` (or edge weight) if there is an edge from `u` to `v`, else `0`.
```
      0  1  2  3
  0 [ 0, 1, 1, 0 ]
  1 [ 0, 0, 1, 0 ]
  2 [ 1, 0, 0, 1 ]
  3 [ 0, 0, 0, 0 ]
```
- **Pros:** $O(1)$ check for *"Does edge `(u, v)` exist?"*
- **Cons:** $O(V^2)$ space even if the graph has very few edges (sparse). Iterating all neighbors of `u` takes $O(V)$.

#### 3. Adjacency List (Most Common!)
Each vertex stores a list of only its outgoing neighbors.
```
  0 -> [1, 2]
  1 -> [2]
  2 -> [0, 3]
  3 -> []
```
- **Pros:** $O(V + E)$ space (great for sparse graphs). Iterating neighbors of `u` takes only $O(\text{out-degree}(u))$.
- **Cons:** Checking if edge `(u, v)` exists takes $O(\text{out-degree}(u))$ (unless you use a `HashSet` per vertex).

### Java Implementation (Comparing Representations)

```java
import java.util.*;

public class GraphRepresentations {

    public static void main(String[] args) {
        int n = 4; // vertices 0..3
        int[][] edges = {{0, 1}, {0, 2}, {1, 2}, {2, 0}, {2, 3}};

        // 1. Adjacency Matrix
        int[][] adjMatrix = new int[n][n];
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1];
            adjMatrix[u][v] = 1;
            // For an UNDIRECTED graph, also add: adjMatrix[v][u] = 1;
        }

        // 2. Adjacency List (using List of Lists when vertices are 0..n-1)
        List<List<Integer>> adjList = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adjList.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1];
            adjList.get(u).add(v);
            // For an UNDIRECTED graph, also add: adjList.get(v).add(u);
        }

        // 3. Adjacency List with HashMap (when vertices are Strings or arbitrary IDs)
        Map<String, List<String>> mapGraph = new HashMap<>();
        mapGraph.computeIfAbsent("A", k -> new ArrayList<>()).add("B");
        mapGraph.computeIfAbsent("B", k -> new ArrayList<>());
    }
}
```

### Time & Space Complexity Comparison

| Operation | Adjacency Matrix | Adjacency List |
| :--- | :---: | :---: |
| **Space** | $O(V^2)$ | $O(V + E)$ |
| **Add edge `(u, v)`** | $O(1)$ | $O(1)$ |
| **Check if edge `(u, v)` exists** | $O(1)$ | $O(\text{deg}(u))$ |
| **Iterate all neighbors of `u`** | $O(V)$ | $O(\text{deg}(u))$ |
| **Best for** | Dense graphs ($E \approx V^2$) | Sparse graphs ($E \ll V^2$, 95% of interviews) |

### Closing Notes

- **Always ask two questions** when reading a graph problem: *Is it directed or undirected?* and *Can it have cycles or disconnected components?*
- Because graphs can have cycles, **you almost always need a `visited` set/boolean array** during traversal (unlike trees, where you only move downward).
- If vertices are labeled `0` to `n - 1`, prefer `List<List<Integer>>` (or `ArrayList[]`) over `HashMap<Integer, List<Integer>>`—it's faster and cleaner.
- Don't forget isolated vertices! When building an adjacency list from an edge list, initialize entries for all `n` vertices first so nodes with 0 edges still exist in the structure.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Find the Town Judge | Easy | — | [LeetCode 997](https://leetcode.com/problems/find-the-town-judge/) |
| [ ] | Find Center of Star Graph | Easy | — | [LeetCode 1791](https://leetcode.com/problems/find-center-of-star-graph/) |
| [ ] | Find if Path Exists in Graph | Easy | — | [LeetCode 1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) |
| [ ] | Clone Graph | Medium | [NeetCode](https://neetcode.io/problems/clone-graph) | [LeetCode 133](https://leetcode.com/problems/clone-graph/) |

### Hints

<details>
<summary>Hint: Find the Town Judge</summary>

Model trust relationships as directed edges `a -> b`. The town judge has **in-degree = `n - 1`** and **out-degree = `0`**. You don't even need a full adjacency list—a single `int[] score = new int[n + 1]` where you do `score[a]--` and `score[b]++` suffices! Look for the person with `score[i] == n - 1`.
- **Target Complexity:** $O(V + E)$ time, $O(V)$ space.
</details>

<details>
<summary>Hint: Find Center of Star Graph</summary>

In a star graph, the center node appears in **every** edge. Therefore, you only need to compare the first two edges `edges[0]` and `edges[1]` and return whichever vertex appears in both!
- **Target Complexity:** $O(1)$ time, $O(1)$ space.
</details>

<details>
<summary>Hint: Find if Path Exists in Graph</summary>

Build an undirected adjacency list `List<List<Integer>>` from `edges` (adding both `u -> v` and `v -> u`), then run a simple DFS or BFS starting from `source` with a `boolean[] visited` array to see if you reach `destination`.
- **Target Complexity:** $O(V + E)$ time, $O(V + E)$ space.
</details>

<details>
<summary>Hint: Clone Graph</summary>

Use a `HashMap<Node, Node>` mapping each `originalNode -> clonedNode`. This map serves two roles: it prevents infinite loops on cycles (acting as `visited`) and lets you look up already-created clones when wiring neighbor lists.
- **Target Complexity:** $O(V + E)$ time, $O(V)$ space.
</details>
