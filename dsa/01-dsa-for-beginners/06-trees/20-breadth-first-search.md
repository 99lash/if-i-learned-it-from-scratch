# 20. Breadth-First Search

> **Course:** DSA for Beginners > **Section:** Trees | **Prev:** [19. Depth-First Search](./19-depth-first-search.md) | **Next:** [21. BST Sets and Maps](./21-bst-sets-and-maps.md)

## Video Resource

- **Video:** [Binary Tree Level Order Traversal (BFS) — NeetCode](https://www.youtube.com/results?search_query=neetcode+binary+tree+level+order+traversal) (Clear walkthrough of the queue + level-size loop pattern)
- **Interactive Visualizer:** [VisuAlgo — Tree Traversals](https://visualgo.net/en/bst)

## Detailed Explanation

### Intuition & Mental Model

While **DFS** dives as deep as possible down one branch before backing up, **Breadth-First Search (BFS)**—also called **Level-Order Traversal**—explores the tree **layer by layer** from top to bottom, left to right.

Think of ripples spreading outward from a stone dropped in water:
- **Level 0:** Visit the root.
- **Level 1:** Visit all children of the root.
- **Level 2:** Visit all grandchildren, and so on.

To visit nodes in the exact order they were discovered (First-In, First-Out), we use a **Queue** (`ArrayDeque` in Java):
1. Push the `root` into the queue.
2. While the queue is not empty:
   - Record `int levelSize = queue.size();` — **this is the magic trick!** It snapshots how many nodes belong to the *current* level before we start adding the *next* level's children.
   - Loop `levelSize` times:
     - `poll()` the front node and process it.
     - If `node.left != null`, `offer(node.left)`.
     - If `node.right != null`, `offer(node.right)`.

### Visualization

```
   Level 0:            [ 4 ]                Queue: [4]
                      /     \
   Level 1:       [ 3 ]     [ 6 ]           Queue: [3, 6]
                 /         /     \
   Level 2:    [2]       [5]     [7]        Queue: [2, 5, 7]
```

**Step-by-step Queue Trace:**
1. Start: `queue = [4]`, `levelSize = 1`
   - Pop `4`, enqueue `3`, `6`. End of Level 0 $\rightarrow$ `[4]`.
2. Next: `queue = [3, 6]`, `levelSize = 2`
   - Pop `3`, enqueue `2`.
   - Pop `6`, enqueue `5`, `7`. End of Level 1 $\rightarrow$ `[3, 6]`.
3. Next: `queue = [2, 5, 7]`, `levelSize = 3`
   - Pop `2`, `5`, `7` (no children). End of Level 2 $\rightarrow$ `[2, 5, 7]`.
4. Queue is empty $\rightarrow$ Done!

```mermaid
flowchart LR
    L0["Level 0: 4"] --> L1["Level 1: 3, 6"] --> L2["Level 2: 2, 5, 7"]
```

### Java Implementation

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

public class TreeBFS {

    // Level-order traversal returning a list of levels
    public static List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }

        Deque<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int levelSize = queue.size(); // Snapshot current level's width!
            List<Integer> currentLevel = new ArrayList<>(levelSize);

            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();
                currentLevel.add(node.val);

                if (node.left != null) {
                    queue.offer(node.left);
                }
                if (node.right != null) {
                    queue.offer(node.right);
                }
            }
            result.add(currentLevel);
        }

        return result;
    }
}
```

> **Java Gotcha:**
> 1. **Never put `queue.size()` inside the `for` loop condition** like `for (int i = 0; i < queue.size(); i++)`! Because we add children inside the loop, `queue.size()` grows dynamically and breaks the level boundary. Always save `int levelSize = queue.size();` before the loop.
> 2. Use `ArrayDeque` (not `LinkedList`) for queues in Java—it has much better cache locality and lower memory overhead. Just remember `ArrayDeque` throws `NullPointerException` if you try to `offer(null)`, so always check `if (node.left != null)` first.

### Time & Space Complexity

Let $n$ be the number of nodes and $w$ be the maximum width of the tree (maximum number of nodes on any single level).

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| Level-Order BFS | $O(n)$ | $O(w) \le O(n)$ | Each node is enqueued and dequeued exactly once |

- **DFS vs. BFS Space Trade-off:**
  - In a **balanced** binary tree, the bottom level holds up to $\approx n/2$ nodes, so BFS uses $O(n)$ space whereas DFS uses only $O(\log n)$ space.
  - In a **skewed** tree (linked list), BFS uses only $O(1)$ space whereas DFS uses $O(n)$ stack space!

### Closing Notes

- **Memorize the `levelSize` template:** This exact `while (!queue.isEmpty())` + `for (int i = 0; i < levelSize; i++)` loop solves dozens of tree problems (Right Side View, Zigzag Level Order, Minimum Depth, Average of Levels).
- **BFS finds the shortest path in unweighted trees/graphs:** Because BFS checks level 0, then level 1, then level 2, the *first* leaf it hits is guaranteed to be at the **minimum depth**.
- **Right Side View trick:** On every level, the **last** node popped (`i == levelSize - 1`) is the rightmost visible node!
- **Queue = BFS, Stack/Recursion = DFS:** Keep this pairing burned into muscle memory; it extends directly to Graph BFS/DFS later.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Binary Tree Level Order Traversal | Medium | [NeetCode](https://neetcode.io/problems/level-order-traversal-of-binary-tree) | [LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| [ ] | Binary Tree Right Side View | Medium | [NeetCode](https://neetcode.io/problems/binary-tree-right-side-view) | [LeetCode 199](https://leetcode.com/problems/binary-tree-right-side-view/) |
| [ ] | Binary Tree Zigzag Level Order Traversal | Medium | — | [LeetCode 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) |
| [ ] | Minimum Depth of Binary Tree | Easy | — | [LeetCode 111](https://leetcode.com/problems/minimum-depth-of-binary-tree/) |

### Hints

<details>
<summary>Hint: Binary Tree Level Order Traversal</summary>

Use the exact BFS template with `int levelSize = queue.size();` to group each level's values into its own `List<Integer>`.
- **Target Complexity:** Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Binary Tree Right Side View</summary>

Run standard level-order BFS. Inside the inner loop `for (int i = 0; i < levelSize; i++)`, when `i == levelSize - 1`, add `node.val` to the result list.
- **Target Complexity:** Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Binary Tree Zigzag Level Order Traversal</summary>

Run standard level-order BFS with a boolean `leftToRight` flag that flips after each level. If `!leftToRight`, either `Collections.reverse(currentLevel)` or add to the front of a `LinkedList`/`ArrayDeque`.
- **Target Complexity:** Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Minimum Depth of Binary Tree</summary>

Run BFS tracking `depth` (starting at `1`). The very first node you pop where `node.left == null && node.right == null` is the shallowest leaf—return `depth` immediately!
- **Target Complexity:** Time $O(n)$ worst case (often much faster), Space $O(n)$.

</details>
