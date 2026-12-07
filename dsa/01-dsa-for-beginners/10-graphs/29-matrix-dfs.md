# 29. Matrix DFS

> **Course:** DSA for Beginners > **Section:** Graphs | **Prev:** [28. Intro to Graphs](./28-intro-to-graphs.md) | **Next:** [30. Matrix BFS](./30-matrix-bfs.md)

## Video Resource

- **Video:** [Number of Islands — Matrix DFS Explained (NeetCode)](https://www.youtube.com/results?search_query=neetcode+number+of+islands+matrix+dfs) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Graph Traversal (DFS / BFS)](https://visualgo.net/en/dfsbfs)

## Detailed Explanation

### Intuition & Mental Model

A 2D matrix (grid) of size $R \times C$ is really just an **implicit graph**:
- Each cell `(r, c)` is a vertex.
- Its **4-directional neighbors**—Up `(r - 1, c)`, Down `(r + 1, c)`, Left `(r, c - 1)`, Right `(r, c + 1)`—are its edges.

**Matrix DFS (Depth-First Search)** explores as far as possible along one direction before backtracking. It shows up in two major flavors:

1. **Flood Fill / Connected Components (e.g., *Number of Islands*, *Max Area of Island*)**:
   - Once you visit a cell, you mark it **permanently visited** (either in a `boolean[][] visited` array or by mutating `grid[r][c] = '0'`).
   - Every cell is visited at most once $\implies O(R \cdot C)$ time.
2. **Counting All Unique Paths (Backtracking DFS)**:
   - You want to count how many distinct simple paths go from `(0, 0)` to `(R - 1, C - 1)` without revisiting a cell on the *current* path.
   - Here, you mark `(r, c)` as visited when entering, explore all 4 neighbors, and **unmark** `(r, c)` when returning (backtracking) so other paths can use that cell!

### Visualization

```
Grid ('1' = Land, '0' = Water):       4-Directional Movement from (r, c):

   c=0  c=1  c=2  c=3                           (r-1, c)
r=0 [1]  [1]   0    0                               ^
r=1 [1]   0    0    0                               |
r=2  0    0   [1]   0                (r, c-1) <-- (r, c) --> (r, c+1)
r=3  0    0    0   [1]                              |
                                                    v
Island 1: {(0,0),(0,1),(1,0)}                   (r+1, c)
Island 2: {(2,2)}
Island 3: {(3,3)}   -> Total Islands = 3
```

### Java Implementation

```java
public class MatrixDFS {

    // Clean, reusable 4-directional offset array: Down, Up, Right, Left
    private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    // ------------------------------------------------------------
    // Pattern 1: Flood Fill / Connected Components (Number of Islands)
    // Time: O(R * C), Space: O(R * C) worst-case recursion stack
    // ------------------------------------------------------------
    public static int numIslands(char[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;
        int islands = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    islands++;
                    sinkIsland(grid, r, c);
                }
            }
        }
        return islands;
    }

    private static void sinkIsland(char[][] grid, int r, int c) {
        int rows = grid.length, cols = grid[0].length;

        // Base case: out of bounds or water / already visited
        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0') {
            return;
        }

        // Mark permanently visited (sink the land)
        grid[r][c] = '0';

        // Explore all 4 neighbors
        for (int[] d : DIRS) {
            sinkIsland(grid, r + d[0], c + d[1]);
        }
    }

    // ------------------------------------------------------------
    // Pattern 2: Count Unique Paths from (0,0) to (R-1,C-1)
    // 0 = open cell, 1 = blocked cell (cannot revisit cell on same path)
    // Time: O(4^(R * C)), Space: O(R * C)
    // ------------------------------------------------------------
    public static int countUniquePaths(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        boolean[][] visited = new boolean[rows][cols];
        return dfsPaths(grid, 0, 0, visited);
    }

    private static int dfsPaths(int[][] grid, int r, int c, boolean[][] visited) {
        int rows = grid.length, cols = grid[0].length;

        if (r < 0 || r >= rows || c < 0 || c >= cols
                || grid[r][c] == 1 || visited[r][c]) {
            return 0;
        }
        if (r == rows - 1 && c == cols - 1) {
            return 1;
        }

        visited[r][c] = true; // choose
        int count = 0;
        for (int[] d : DIRS) {
            count += dfsPaths(grid, r + d[0], c + d[1], visited);
        }
        visited[r][c] = false; // un-choose (backtrack!)

        return count;
    }
}
```

### Time & Space Complexity

| Pattern | Time Complexity | Space Complexity | Why? |
| :--- | :---: | :---: | :--- |
| **Flood Fill / Islands** | $O(R \cdot C)$ | $O(R \cdot C)$ | Each cell is visited at most once; recursion stack can be $R \cdot C$ in a snake-like grid |
| **Count All Simple Paths** | $O(4^{R \cdot C})$ | $O(R \cdot C)$ | Up to 4 branches per cell; max recursion depth is $R \cdot C$ |

### Closing Notes

- **Always check bounds first** (`r < 0 || r >= rows || c < 0 || c >= cols`) before indexing `grid[r][c]` or `visited[r][c]` to avoid `ArrayIndexOutOfBoundsException`.
- **In-place marking vs. `boolean[][] visited`**: Mutating the input grid (`grid[r][c] = '0'`) saves a `visited` matrix, but in interviews ask your interviewer if mutating the input is allowed.
- **Know when to backtrack**: If you only need to visit each cell once (islands, flood fill, max area), **do NOT unmark** `visited[r][c]`. Only unmark when exploring *all distinct paths* (backtracking).
- **DFS is NOT ideal for shortest path** in an unweighted grid—for shortest path, use **Matrix BFS** (next lesson!).

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Number of Islands | Medium | [NeetCode](https://neetcode.io/problems/count-number-of-islands) | [LeetCode 200](https://leetcode.com/problems/number-of-islands/) |
| [ ] | Max Area of Island | Medium | [NeetCode](https://neetcode.io/problems/max-area-of-island) | [LeetCode 695](https://leetcode.com/problems/max-area-of-island/) |
| [ ] | Flood Fill | Easy | — | [LeetCode 733](https://leetcode.com/problems/flood-fill/) |
| [ ] | Surrounded Regions | Medium | [NeetCode](https://neetcode.io/problems/surrounded-regions) | [LeetCode 130](https://leetcode.com/problems/surrounded-regions/) |
| [ ] | Counting Rooms | Easy | — | [CSES 1192](https://cses.fi/problemset/task/1192) |

### Hints

<details>
<summary>Hint: Number of Islands</summary>

Scan every cell `(r, c)`. Whenever you find an unvisited `'1'`, increment your island counter and run DFS to mark the entire connected component as `'0'`.
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>

<details>
<summary>Hint: Max Area of Island</summary>

Modify your DFS function so it **returns an `int`** representing the area of the island: `return 1 + dfs(up) + dfs(down) + dfs(left) + dfs(right);`. Track the maximum across all starting cells.
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>

<details>
<summary>Hint: Flood Fill</summary>

Save `originalColor = image[sr][sc]`. **Crucial edge case:** if `originalColor == color`, return `image` immediately—otherwise DFS will loop infinitely!
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>

<details>
<summary>Hint: Surrounded Regions</summary>

Think in reverse! Instead of checking if an `'O'` region is surrounded, start DFS from every `'O'` on the **four borders** of the board and mark all reachable `'O'`s as temporary `'T'` (safe). Afterwards, flip remaining `'O'`s to `'X'` and `'T'`s back to `'O'`.
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>

<details>
<summary>Hint: Counting Rooms (CSES)</summary>

Identical to Number of Islands (`'.'` is floor, `'#'` is wall). Note: because the grid can be up to $1000 \times 1000$, recursive DFS in Java may hit `StackOverflowError`—using an iterative stack (`ArrayDeque<int[]>`) or BFS avoids stack overflow!
- **Target Complexity:** $O(R \cdot C)$ time, $O(R \cdot C)$ space.
</details>
