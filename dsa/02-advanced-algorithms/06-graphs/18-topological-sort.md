# 18. Topological Sort

> **Course:** Advanced Algorithms > **Section:** Graphs | **Prev:** [17. Kruskal's Algorithm](./17-kruskals.md) | **Next:** [19. 0/1 Knapsack](../07-dynamic-programming/19-0-1-knapsack.md)

---

## Video Resource

- **Video:** [William Fiset — Topological Sort Algorithm (Graph Theory)](https://www.youtube.com/results?search_query=William+Fiset+Topological+Sort+Algorithm) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Graph Traversal (Topological Sort)](https://visualgo.net/en/dfsbfs)

---

## Detailed Explanation

### Intuition & Mental Model

Imagine you are scheduling college courses, build targets in a compiler, or tasks in a project pipeline. An edge `A -> B` means **"A must happen before B"** (A is a prerequisite of B).

A **Topological Sort** (or topological ordering) of a directed graph is a linear ordering of all its vertices such that for **every directed edge `u -> v`**, vertex `u` appears **before** vertex `v` in the ordering.

Two fundamental facts:
1. A topological ordering exists **if and only if** the graph is a **DAG (Directed Acyclic Graph)** — i.e., it has **no directed cycles**. (If Course A requires B and Course B requires A, neither can be taken first!)
2. A DAG can have **multiple valid topological orderings** (for instance, independent tasks can be done in any order).

There are two standard $O(V + E)$ algorithms — you should know **both**:

---

### Approach 1: Kahn's Algorithm (BFS + In-Degrees)

**Mental model:** *"Which tasks have zero remaining prerequisites right now?"*

1. Compute `inDegree[v]` = number of incoming edges to `v` for all vertices.
2. Enqueue all vertices with `inDegree[v] == 0` into a queue (`ArrayDeque`).
3. While the queue is not empty:
   - Poll `u` and append it to `order`.
   - For each neighbor `v` of `u`, decrement `inDegree[v]--` (we just completed prerequisite `u`).
   - If `inDegree[v] == 0`, enqueue `v`.
4. **Cycle Detection:** If `order.size() == V`, you found a valid topological sort! If `order.size() < V`, the remaining nodes are stuck in a **cycle** (their in-degrees never drop to 0).

---

### Approach 2: 3-Color DFS (Post-Order Reversal + Cycle Detection)

**Mental model:** *"Finish all tasks that depend on `u` first, then put `u` before them."*

We track each node's state with 3 colors:
- `0` (**UNVISITED / White**): not yet explored.
- `1` (**VISITING / Gray**): currently on the active recursion stack.
- `2` (**VISITED / Black**): completely explored (all descendants finished).

During DFS from `u`:
- Mark `state[u] = 1` (visiting).
- For each neighbor `v`:
  - If `state[v] == 1`: **Back-edge detected -> CYCLE!** Return `false`.
  - If `state[v] == 0`: recurse on `v`.
- Mark `state[u] = 2` (visited) and append `u` to `postOrder`.
- After exploring all nodes, **reverse** `postOrder` to get the topological ordering!

---

### Visualization: DAG & Kahn's Trace

```mermaid
graph LR
    0((0)) --> 2((2))
    1((1)) --> 2((2))
    1((1)) --> 3((3))
    2((2)) --> 4((4))
    3((3)) --> 4((4))
```

```
Initial in-degrees:
  node:      0  1  2  3  4
  inDegree: [0, 0, 2, 1, 2]

Queue (inDegree == 0): [0, 1]

1. Poll 0 -> order = [0]
   Decrement inDegree[2]: 2 -> 1       Queue: [1]

2. Poll 1 -> order = [0, 1]
   Decrement inDegree[2]: 1 -> 0 -> enqueue 2
   Decrement inDegree[3]: 1 -> 0 -> enqueue 3
                                       Queue: [2, 3]

3. Poll 2 -> order = [0, 1, 2]
   Decrement inDegree[4]: 2 -> 1       Queue: [3]

4. Poll 3 -> order = [0, 1, 2, 3]
   Decrement inDegree[4]: 1 -> 0 -> enqueue 4
                                       Queue: [4]

5. Poll 4 -> order = [0, 1, 2, 3, 4]   Queue: []

order.size() == 5 == V -> Valid Topological Sort: [0, 1, 2, 3, 4]
```

---

### Java Pattern Templates

#### Template 1: Kahn's Algorithm (BFS — Iterative & Cleanest for Most Interviews)

```java
import java.util.*;

public class KahnTopologicalSort {

    /**
     * edges[i] = {u, v} meaning u must come BEFORE v (u -> v).
     * Returns a valid topological order, or an empty array if a cycle exists.
     */
    public int[] topoSortBFS(int n, int[][] edges) {
        List<List<Integer>> adj = new ArrayList<>();
        int[] inDegree = new int[n];
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            inDegree[e[1]]++;
        }

        Queue<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int[] order = new int[n];
        int idx = 0;

        while (!queue.isEmpty()) {
            int u = queue.poll();
            order[idx++] = u;

            for (int v : adj.get(u)) {
                if (--inDegree[v] == 0) {
                    queue.offer(v);
                }
            }
        }

        // If idx < n, a cycle prevented remaining nodes from reaching inDegree 0
        return idx == n ? order : new int[0];
    }
}
```

#### Template 2: 3-Color DFS (Post-Order Reversal)

```java
import java.util.*;

public class DfsTopologicalSort {

    public int[] topoSortDFS(int n, int[][] edges) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
        }

        int[] state = new int[n]; // 0 = unvisited, 1 = visiting, 2 = visited
        List<Integer> postOrder = new ArrayList<>(n);

        for (int i = 0; i < n; i++) {
            if (state[i] == 0) {
                if (!dfs(i, adj, state, postOrder)) {
                    return new int[0]; // Cycle detected!
                }
            }
        }

        Collections.reverse(postOrder);
        int[] order = new int[n];
        for (int i = 0; i < n; i++) {
            order[i] = postOrder.get(i);
        }
        return order;
    }

    private boolean dfs(int u, List<List<Integer>> adj, int[] state, List<Integer> postOrder) {
        state[u] = 1; // Visiting (on current DFS path)
        for (int v : adj.get(u)) {
            if (state[v] == 1) return false; // Cycle!
            if (state[v] == 0 && !dfs(v, adj, state, postOrder)) {
                return false;
            }
        }
        state[u] = 2; // Completely explored
        postOrder.add(u);
        return true;
    }
}
```

---

### Time & Space Complexity

| Approach | Time Complexity | Space Complexity | Notes |
|---|---|---|---|
| **Kahn's (BFS)** | $O(V + E)$ | $O(V + E)$ | Iterative (no stack overflow on deep DAGs); easy to get lexicographically smallest order by replacing `ArrayDeque` with `PriorityQueue`. |
| **3-Color DFS** | $O(V + E)$ | $O(V + E)$ | Recursion depth up to $O(V)$; naturally extends to DAG DP. |

---

### Closing Notes

- **Watch the edge direction in Course Schedule!** On LeetCode 207/210, `prerequisites[i] = [a, b]` means you must take **`b` before `a`**, so the directed edge is **`b -> a`** (and `inDegree[a]++`), NOT `a -> b`!
- **Lexicographically smallest topological sort:** Replace `Queue<Integer> queue = new ArrayDeque<>()` in Kahn's algorithm with a Min-Heap (`PriorityQueue<Integer>`) so you always pick the smallest available vertex next ($O((V + E) \log V)$).
- **2 states are NOT enough for directed cycle detection:** In an *undirected* graph, a boolean `visited[]` detects cycles. In a *directed* graph, `A -> B`, `A -> C`, `C -> B` is a valid DAG (diamond) where `B` is visited twice without forming a cycle — that's why DFS **must** distinguish `VISITING (1)` from `VISITED (2)`.
- **Level-by-level parallelism:** Kahn's BFS naturally computes the minimum number of semesters / parallel rounds needed to finish all tasks (just track BFS levels!).

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Course Schedule | Medium | [NeetCode](https://neetcode.io/problems/course-schedule) | [LeetCode 207](https://leetcode.com/problems/course-schedule/) |
| [ ] | Course Schedule II | Medium | [NeetCode](https://neetcode.io/problems/course-schedule-ii) | [LeetCode 210](https://leetcode.com/problems/course-schedule-ii/) |
| [ ] | Find Eventual Safe States | Medium | — | [LeetCode 802](https://leetcode.com/problems/find-eventual-safe-states/) |
| [ ] | Longest Increasing Path in a Matrix | Hard | [NeetCode](https://neetcode.io/problems/longest-increasing-path-in-matrix) | [LeetCode 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) |
| [ ] | Course Schedule (CSES) | Medium | — | [CSES 1679](https://cses.fi/problemset/task/1679) |

### Hints

<details>
<summary>Hint: Course Schedule</summary>

Build directed edges `b -> a` for each `[a, b]` pair. Run Kahn's BFS and return `count == numCourses` (or 3-color DFS checking for any cycle).
- **Target Complexity:** Time $O(V + E)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Course Schedule II</summary>

Exact same setup as Course Schedule, except store the polled nodes in `int[] order`. Return `order` if `idx == numCourses`, else `new int[0]`.
- **Target Complexity:** Time $O(V + E)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Find Eventual Safe States</summary>

A node is "safe" if it cannot reach a cycle. Two clean options: (1) Reverse all edges and run Kahn's BFS starting from terminal nodes (`outDegree == 0`), or (2) Run 3-color DFS — any node that finishes as state `2` (never hits a cycle) is safe!
- **Target Complexity:** Time $O(V + E)$, Space $O(V + E)$.
</details>

<details>
<summary>Hint: Longest Increasing Path in a Matrix</summary>

Draw a directed edge from every cell to any 4-directional neighbor with a strictly **larger** value. Because values strictly increase, the graph is guaranteed to be a DAG! Run Kahn's BFS level-by-level (the number of BFS layers is the longest path) or DFS + memoization.
- **Target Complexity:** Time $O(mn)$, Space $O(mn)$.
</details>

<details>
<summary>Hint: Course Schedule (CSES 1679)</summary>

1-indexed directed edges `a -> b` (take `a` before `b`). Run Kahn's algorithm; if `order.size() < n`, print `"IMPOSSIBLE"`.
- **Target Complexity:** Time $O(V + E)$, Space $O(V + E)$.
</details>
