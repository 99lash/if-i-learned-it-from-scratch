# 22. Tree Maze

> **Course:** DSA for Beginners > **Section:** Backtracking | **Prev:** [21. BST Sets and Maps](../06-trees/21-bst-sets-and-maps.md) | **Next:** [23. Heap Properties](../08-heap-priority-queue/23-heap-properties.md)

## Video Resource

- **Video:** [Backtracking Intuition & Tree Maze — NeetCode](https://www.youtube.com/results?search_query=neetcode+backtracking+tree+maze+intuition) (How backtracking works as controlled DFS with Choose, Explore, Undo)
- **Interactive Visualizer:** [VisuAlgo — Recursion Tree & Backtracking](https://visualgo.net/en/recursion)

## Detailed Explanation

### Intuition & Mental Model

Imagine walking through a **maze**. At every fork in the road, you make a **choice** (turn left or turn right). If you walk into a dead end, you don't give up on the entire maze—you **backtrack** (step back to the last fork), **undo** your wrong turn, and try the other branch!

That is **Backtracking** in one sentence: **Brute-force DFS over a decision tree, where you build a candidate solution step-by-step and immediately abandon ("prune") any branch that violates a constraint.**

#### The Tree Maze Problem
Suppose you are given a binary tree where every node has an integer value. You want to find a **root-to-leaf path** that **does NOT contain any `0`s**.

Look at how naturally the **3-step Backtracking Template** fits:
1. **Constraint / Base Case (Prune):** If `root == null` or `root.val == 0`, this path is a dead end $\rightarrow$ return `false`.
2. **Choose:** Add `root.val` to our current `path`.
3. **Goal Check:** If `root` is a leaf (`root.left == null && root.right == null`), we found a valid path $\rightarrow$ return `true`!
4. **Explore:** Try going `left`; if that succeeds, return `true`. Otherwise try going `right`; if that succeeds, return `true`.
5. **Undo (Backtrack!):** Neither `left` nor `right` worked, so `root` is part of a dead end. **Remove `root.val` from `path`** before returning `false` so the caller has a clean `path` to try other branches!

### Visualization

Find a root-to-leaf path with **no `0`s** in the tree below:

```
                  [ 4 ]
                 /     \
             [ 0 ]     [ 1 ]
               \       /   \
               [7]   [2]   [0]
```

**Step-by-step Backtracking Trace:**
1. Start at `4`: `path = [4]`. Not a leaf.
2. Go left to `0`: `0 == 0` $\rightarrow$ **Dead end!** Prune immediately (never even visit `7`).
3. Back at `4`: go right to `1` $\rightarrow$ `path = [4, 1]`. Not a leaf.
4. Go left to `2` $\rightarrow$ `path = [4, 1, 2]`. `2` is a leaf! $\rightarrow$ **Goal reached! Return `true`!**

Now suppose `2` had a child `0` instead of being a leaf:

```mermaid
flowchart TD
    A["4: path=[4]"] -->|"Try Left"| B["0: PRUNE (val==0)"]
    A -->|"Try Right"| C["1: path=[4,1]"]
    C -->|"Try Left"| D["2: path=[4,1,2] (LEAF -> SUCCESS!)"]
    C -.->|"Skipped"| E["0"]
    style B fill:#fdd,stroke:#c00
    style D fill:#dfd,stroke:#090
```

If we want **all** valid paths (like *Path Sum II* or *Subsets*), we don't stop at the first `true`—we **always undo** (`path.remove(path.size() - 1)`) after exploring both children, and we save a **copy** (`new ArrayList<>(path)`) whenever we hit a valid leaf!

### Java Implementation

```java
import java.util.ArrayList;
import java.util.List;

public class TreeMaze {

    // 1. Check if ANY valid root-to-leaf path without zeros exists
    public static boolean canReachLeaf(TreeNode root) {
        if (root == null || root.val == 0) {
            return false;
        }
        if (root.left == null && root.right == null) {
            return true;
        }
        if (canReachLeaf(root.left)) {
            return true;
        }
        if (canReachLeaf(root.right)) {
            return true;
        }
        return false;
    }

    // 2. Build ONE valid root-to-leaf path without zeros (Choose -> Explore -> Undo)
    public static boolean leafPath(TreeNode root, List<Integer> path) {
        if (root == null || root.val == 0) {
            return false;
        }

        // CHOOSE
        path.add(root.val);

        // GOAL CHECK (leaf reached)
        if (root.left == null && root.right == null) {
            return true;
        }

        // EXPLORE
        if (leafPath(root.left, path)) {
            return true;
        }
        if (leafPath(root.right, path)) {
            return true;
        }

        // UNDO (Backtrack!)
        path.remove(path.size() - 1);
        return false;
    }

    // 3. Collect ALL valid root-to-leaf paths without zeros
    public static List<List<Integer>> allValidPaths(TreeNode root) {
        List<List<Integer>> allPaths = new ArrayList<>();
        dfsAllPaths(root, new ArrayList<>(), allPaths);
        return allPaths;
    }

    private static void dfsAllPaths(TreeNode root, List<Integer> path, List<List<Integer>> allPaths) {
        if (root == null || root.val == 0) {
            return;
        }

        // CHOOSE
        path.add(root.val);

        if (root.left == null && root.right == null) {
            // IMPORTANT: Add a SNAPSHOT COPY, not the mutable `path` reference!
            allPaths.add(new ArrayList<>(path));
        } else {
            // EXPLORE
            dfsAllPaths(root.left, path, allPaths);
            dfsAllPaths(root.right, path, allPaths);
        }

        // UNDO (Backtrack!)
        path.remove(path.size() - 1);
    }
}
```

> **Java Gotcha (The #1 Backtracking Bug!):**
> When collecting all valid solutions into `allPaths`, **NEVER** write `allPaths.add(path)`. Because `path` is a single mutable `ArrayList` shared across all recursive calls, undoing elements later will wipe out the list you stored—leaving you with `[[], [], []]`! Always write `allPaths.add(new ArrayList<>(path))` to save a shallow copy.

### Time & Space Complexity

Let $n$ be the number of nodes and $h$ be the height of the tree.

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| `canReachLeaf` / `leafPath` | $O(n)$ | $O(h)$ | Visits each node at most once; `path` holds at most $h$ nodes |
| `allValidPaths` | $O(n \cdot h)$ | $O(h)$ auxiliary | Copying a path of length $O(h)$ at each of up to $O(n)$ leaves |

*(Note: For general combinatorial backtracking like Subsets/Combinations where the decision tree itself has $2^n$ or $n!$ leaves, time becomes exponential—we will master those patterns in Course 2!)*

### Closing Notes

- **Backtracking = DFS + Undo:** You share one mutable state (`path`) across recursive calls instead of allocating a brand-new list at every node, which saves massive memory and time—*as long as you remember to undo your choice before returning*.
- **Pruning is the magic:** Checking `if (root.val == 0) return false;` before recursing skips entire subtrees of dead ends.
- **Always snapshot on success:** Whenever storing a mutable `path` into `result`, copy it with `new ArrayList<>(path)`.
- **Every backtracking problem is a tree in disguise:** Even when the input is an array (Subsets, Permutations, Combination Sum), you are still just walking a "Tree Maze" of decisions!

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Path Sum | Easy | — | [LeetCode 112](https://leetcode.com/problems/path-sum/) |
| [ ] | Path Sum II | Medium | — | [LeetCode 113](https://leetcode.com/problems/path-sum-ii/) |
| [ ] | Subsets | Medium | [NeetCode](https://neetcode.io/problems/subsets) | [LeetCode 78](https://leetcode.com/problems/subsets/) |
| [ ] | Combination Sum | Medium | [NeetCode](https://neetcode.io/problems/combination-target-sum) | [LeetCode 39](https://leetcode.com/problems/combination-sum/) |

### Hints

<details>
<summary>Hint: Path Sum</summary>

Subtract `root.val` from `targetSum` as you recurse down. When you reach a leaf (`root.left == null && root.right == null`), check if `remaining == root.val`.
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Path Sum II</summary>

Use the exact `dfsAllPaths` Choose-Explore-Undo template! Add `root.val` to `path`, snapshot `new ArrayList<>(path)` when at a leaf with `remaining == root.val`, and remove the last element on return.
- **Target Complexity:** Time $O(n \cdot h)$, Space $O(h)$ auxiliary.

</details>

<details>
<summary>Hint: Subsets</summary>

Model the decisions as a binary tree: for each index `i`, you have 2 branches—**include `nums[i]`** (Choose $\rightarrow$ Explore `i + 1` $\rightarrow$ Undo) or **skip `nums[i]`** (Explore `i + 1`). Snapshot at `i == nums.length`.
- **Target Complexity:** Time $O(n \cdot 2^n)$, Space $O(n)$ auxiliary.

</details>

<details>
<summary>Hint: Combination Sum</summary>

At index `i`, you have 2 choices: include `candidates[i]` and **stay at `i`** (since reuse is allowed), or skip `candidates[i]` and **advance to `i + 1`**. Prune immediately whenever `remaining < 0`.
- **Target Complexity:** Time $O(2^{T/M})$ (where $T$ = target, $M$ = min candidate), Space $O(T/M)$.

</details>
