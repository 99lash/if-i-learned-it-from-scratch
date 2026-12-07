# 30. Matrix BFS

> **Course:** DSA for Beginners > **Section:** Graphs | **Prev:** [29. Matrix DFS](./29-matrix-dfs.md) | **Next:** [31. Adjacency List](./31-adjacency-list.md)

## Video Resource

- **Video:** [Shortest Path in Binary Matrix — Matrix BFS (NeetCode)](https://www.youtube.com/results?search_query=neetcode+shortest+path+in+binary+matrix+bfs) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Graph Traversal (BFS)](https://visualgo.net/en/dfsbfs)

## Detailed Explanation

### Intuition & Mental Model

Imagine dropping a pebble into a still pond. Ripples expand outward in **concentric rings**:
- Ring 0: starting cell (distance `0`)
- Ring 1: all cells 1 step away (distance `1`)
- Ring 2: all cells 2 steps away (distance `2`)
- ...

That expanding ripple is **Breadth-First Search (BFS)**. Because BFS explores **all** cells at distance $d$ before exploring **any** cell at distance $d + 1$, **the very first time BFS reaches the target cell in an unweighted grid, it is guaranteed to have found the shortest path!**

How do we implement ripples in Java? With a **FIFO Queue** (`Queue<int[]> queue = new ArrayDeque<>()`). At each step, we snapshot `int levelSize = queue.size()`, process exactly `levelSize` cells (one full ring), and then increment `distance++`.

### Visualization

```
Grid (0 = open, 1 = wall), Start = (0,0), Target = (3,3):

   c=0  c=1  c=2  c=3         BFS Distance Ripples:
r=0  S    0    0    0            0    1    2    3
r=1  1    1    0    0            #    #    3    4
r=2  0    0    0    1            6    5    4    #
r=3  0    1    0    T            7    #    5   [6]  <-- Shortest path = 6 steps!

Queue progression (level by level):
  Level 0 (dist=0): [(0,0)]
  Level 1 (dist=1): [(0,1)]
  Level 2 (dist=2): [(0,2)]
  Level 3 (dist=3): [(0,3), (1,2)]
  Level 4 (dist=4): [(1,3), (2,2)]
  Level 5 (dist=5): [(2,1), (3,2)]
  Level 6 (dist=6): [(2,0), (3,3)] -> Target reached! Return 6.
```

### The Golden Rule of BFS: Mark Visited When *Enqueuing*

A very common bug is marking a cell as `visited` when you **poll** it from the queue instead of when you **offer** (push) it into the queue.

Why does that matter? Two cells in the current level can share the same neighbor. If you don't mark that neighbor as `visited` immediately when adding it to the queue, **both** cells will add it again—causing exponential duplicate entries in the queue and Time Limit Exceeded (TLE)!

### Java Implementation

```java
import java.util.*;

public class MatrixBFS {

    private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    // Shortest path from (0, 0) to (rows - 1, cols - 1) in a 0/1 grid (0 = open, 1 = wall)
    // Returns number of steps, or -1 if unreachable.
    // Time: O(R * C), Space: O(R * C)
    public static int shortestPath(int[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;

        if (grid[0][0] == 1 || grid[rows - 1][cols - 1] == 1) {
            return -1;
        }

        Queue<int[]> queue = new ArrayDeque<>();
        boolean[][] visited = new boolean[rows][cols];

        queue.offer(new int[]{0, 0});
        visited[0][0] = true; // Mark visited WHEN ENQUEUING!
        int steps = 0;

        while (!queue.isEmpty()) {
            int levelSize = queue.size();

            for (int i = 0; i < levelSize; i++) {
                int[] curr = queue.poll();
                int r = curr[0], c = curr[1];

                if (r == rows - 1 && c == cols - 1) {
                    return steps;
                }

                for (int[] d : DIRS) {
                    int nr = r + d[0];
                    int nc = c + d[1];

                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                            && grid[nr][nc] == 0 && !visited[nr][nc]) {
                        visited[nr][nc] = true; // Mark visited immediately!
                        queue.offer(new int[]{nr, nc});
                    }
                }
            }
            steps++;
        }

        return -1; // Target unreachable
    }
}
```

### Multi-Source BFS (A Huge Interview Superpower!)

What if you have **multiple** starting points spreading simultaneously (e.g., *Rotting Oranges*, *Walls and Gates*, *01 Matrix*)?
Instead of running a separate BFS from every source ($O(R^2 \cdot C^2)$), simply **enqueue ALL sources into the queue at Level 0** before starting the `while (!queue.isEmpty())` loop! All ripples expand together in a single $O(R \cdot C)$ pass.

### Time & Space Complexity

| Metric | Complexity | Why? |
| :--- | :---: | :--- |
| **Time Complexity** | $O(R \cdot C)$ | Each cell is enqueued and dequeued at most once; each checks 4 neighbors |
| **Space Complexity** | $O(R \cdot C)$ | `visited` matrix is $R \cdot C$; queue holds at most $O(\min(R, C))$ to $O(R \cdot C)$ cells |

### Closing Notes

- Use **BFS** whenever a problem asks for the **shortest path**, **minimum steps**, or **minimum time** in an unweighted grid.
- Always use `ArrayDeque` (not `LinkedList`) for `Queue` in Java—it is backed by a resizable array with far better cache locality and lower memory overhead.
- Always mark `visited[nr][nc] = true` **right before** `queue.offer(...)`, never after `queue.poll()`.
- Watch carefully whether a problem counts **edges (steps)** (start = `0`) or **cells (vertices)** (start = `1`, like LeetCode 1091 *Shortest Path in Binary Matrix*) and whether movement is **4-directional** or **8-directional**.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Shortest Path in Binary Matrix | Medium | — | [LeetCode 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) |
| [ ] | Rotting Oranges | Medium | [NeetCode](https://neetcode.io/problems/rotting-oranges) | [LeetCode 994](https://leetcode.com/problems/rotting-oranges/) |
| [ ] | 01 Matrix | Medium | — | [LeetCode 542](https://leetcode.com/problems/01-matrix/) |
| [ ] | Shortest Bridge | Medium | — | [LeetCode 934](https://leetcode.com/problems/shortest-bridge/) |
| [ ] | Labyrinth | Medium | — | [CSES 1193](https://cses.fi/problemset/task/1193) |

### Hints

<details>
<summary>Hint: Shortest Path in Binary Matrix</summary>

Two small twists on the standard template: (1) movement is **8-directional** (including diagonals), and (2) path length counts **cells** (so starting at `(0, 0)` has length `1`, not `0`).
- **Target Complexity:** $O(n^2)$ time, $O(n^2)$ space.
</details>

<details>
<summary>Hint: Rotting Oranges</summary>

Use **Multi-Source BFS**! Initially scan the grid: count `fresh` oranges and enqueue all initially rotten (`2`) oranges. Each BFS level represents 1 minute. When a fresh orange rots, decrement `fresh`. At the end, return `minutes` if `fresh == 0`, else `-1`.
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>

<details>
<summary>Hint: 01 Matrix</summary>

Instead of running BFS from every `1` to find the nearest `0`, flip your perspective: run **Multi-Source BFS** starting from **all `0` cells simultaneously**! The first time a `1` cell is reached, its distance is guaranteed to be minimal.
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>

<details>
<summary>Hint: Shortest Bridge</summary>

Combine DFS + Multi-Source BFS! First, find one island with DFS, mark all its cells visited, and push **all** of them into a BFS queue. Then expand level-by-level with BFS until you touch any cell of the second island.
- **Target Complexity:** $O(n^2)$ time, $O(n^2)$ space.
</details>

<details>
<summary>Hint: Labyrinth (CSES)</summary>

Run standard Matrix BFS from `'A'` to `'B'`. To reconstruct the actual path string (`U`, `D`, `L`, `R`), store a `char[][] parentDir` (or `int[][] parent`) matrix recording which direction brought you into each cell, then backtrack from `'B'` to `'A'` and reverse!
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>
