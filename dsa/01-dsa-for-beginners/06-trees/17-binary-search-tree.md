# 17. Binary Search Tree

> **Course:** DSA for Beginners > **Section:** Trees | **Prev:** [16. Binary Tree](./16-binary-tree.md) | **Next:** [18. BST Insert and Remove](./18-bst-insert-and-remove.md)

## Video Resource

- **Video:** [Binary Search Tree — MyCodeSchool](https://www.youtube.com/results?search_query=mycodeschool+binary+search+tree) (Crystal-clear explanation of the BST invariant and why searching eliminates half the tree)
- **Interactive Visualizer:** [VisuAlgo — Binary Search Tree](https://visualgo.net/en/bst)

## Detailed Explanation

### Intuition & Mental Model

In a plain Binary Tree, searching for a value takes $O(n)$ because the value could be hiding anywhere. On the other hand, a **sorted array** lets us run Binary Search in $O(\log n)$, *but* inserting or deleting in the middle costs $O(n)$ because we have to shift elements.

A **Binary Search Tree (BST)** combines the best of both worlds: it is a binary tree that enforces a strict **ordering invariant** so you can perform binary search directly on a pointer-based tree!

#### The BST Property (Invariant)
For **every** node `N` in the tree:
1. **All** values in `N`'s **left subtree** are strictly **less than** `N.val` (`< N.val`).
2. **All** values in `N`'s **right subtree** are strictly **greater than** `N.val` (`> N.val`).
3. Both the left and right subtrees must themselves be valid BSTs.

> **Common Trap:** Checking only `root.left.val < root.val < root.right.val` is **NOT enough**! Every single descendant on the left—even 10 levels deep—must be smaller than `root.val`.

### Visualization

#### Valid Balanced BST ($O(\log n)$ Search)
Searching for `target = 6`:
1. Start at `4`: `6 > 4` $\rightarrow$ discard entire left subtree, go **right** to `7`.
2. At `7`: `6 < 7` $\rightarrow$ discard right subtree, go **left** to `6`.
3. At `6`: `6 == 6` $\rightarrow$ **Found!** Only 3 comparisons instead of checking all 7 nodes.

```
             [ 4 ]
            /     \
        [ 2 ]     [ 7 ]
       /     \   /     \
     [1]    [3] [6]    [9]
```

#### Skewed / Degenerate BST ($O(n)$ Search)
If you insert sorted data (`1, 2, 3, 4`) into a naive BST, every new node goes to the right. The tree collapses into a **linked list**!

```
   [ 1 ]
        \
        [ 2 ]
             \
             [ 3 ]
                  \
                  [ 4 ]   <-- Height h = n - 1  =>  Search is O(n)!
```

#### Why Local Checks Fail (Invalid BST Example)

```mermaid
graph TD
    A["5"] --> B["1"]
    A --> C["7"]
    C --> D["3 (INVALID! 3 < 5)"]
    C --> E["9"]
    style D fill:#fdd,stroke:#c00
```

Even though `3 < 7` (locally valid), `3` is in the **right subtree** of `5`, violating the BST invariant!

### Java Implementation

#### Searching a BST (Recursive & Iterative)

```java
public class BSTSearch {

    // Recursive Search: O(h) time, O(h) call stack space
    public static TreeNode searchRecursive(TreeNode root, int target) {
        if (root == null || root.val == target) {
            return root;
        }
        if (target < root.val) {
            return searchRecursive(root.left, target);
        } else {
            return searchRecursive(root.right, target);
        }
    }

    // Iterative Search: O(h) time, O(1) space (preferred in production!)
    public static TreeNode searchIterative(TreeNode root, int target) {
        TreeNode curr = root;
        while (curr != null) {
            if (target < curr.val) {
                curr = curr.left;
            } else if (target > curr.val) {
                curr = curr.right;
            } else {
                return curr;
            }
        }
        return null;
    }

    // Validating a BST using min/max bounds (use long to handle Integer.MIN/MAX_VALUE!)
    public static boolean isValidBST(TreeNode root) {
        return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private static boolean validate(TreeNode node, long minVal, long maxVal) {
        if (node == null) {
            return true;
        }
        if (node.val <= minVal || node.val >= maxVal) {
            return false;
        }
        return validate(node.left, minVal, node.val)
            && validate(node.right, node.val, maxVal);
    }
}
```

> **Java Gotcha:** When validating a BST with bounds, LeetCode test cases frequently contain `Integer.MIN_VALUE` (`-2147483648`) or `Integer.MAX_VALUE` (`2147483647`). If you pass `int` bounds, `node.val <= Integer.MIN_VALUE` will falsely fail! Always use `long` (`Long.MIN_VALUE` / `Long.MAX_VALUE`) or boxed `Integer` with `null` representing unbounded.

### Time & Space Complexity

Let $n$ be the number of nodes and $h$ be the height of the BST.

| Operation | Balanced BST ($h = \log n$) | Skewed BST ($h = n$) | Space Complexity |
| :--- | :---: | :---: | :--- |
| Search (Iterative) | $O(\log n)$ | $O(n)$ | $O(1)$ |
| Search (Recursive) | $O(\log n)$ | $O(n)$ | $O(h)$ |
| Find Min / Max | $O(\log n)$ | $O(n)$ | $O(1)$ iterative |
| Validate BST | $O(n)$ | $O(n)$ | $O(h)$ (must inspect every node) |

### Closing Notes

- **Why BST over a Sorted Array?** Both search in $O(\log n)$, but a balanced BST also supports **insertion and deletion in $O(\log n)$** (whereas a sorted array takes $O(n)$ to shift elements).
- **Min and Max are trivial in a BST:** Keep walking `left` until `curr.left == null` for the minimum; keep walking `right` until `curr.right == null` for the maximum.
- **Balanced vs. Unbalanced:** Real-world libraries (like Java's `TreeMap` and `TreeSet`) use **self-balancing BSTs** (Red-Black Trees or AVL Trees) to guarantee $h = O(\log n)$ even if you insert sorted data.
- **Iterative search saves memory:** Because BST search only ever goes down *one* branch (tail recursion), converting it to a `while` loop drops space complexity from $O(h)$ to $O(1)$.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Search in a Binary Search Tree | Easy | — | [LeetCode 700](https://leetcode.com/problems/search-in-a-binary-search-tree/) |
| [ ] | Lowest Common Ancestor of a BST | Medium | [NeetCode](https://neetcode.io/problems/lowest-common-ancestor-in-binary-search-tree) | [LeetCode 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) |
| [ ] | Validate Binary Search Tree | Medium | [NeetCode](https://neetcode.io/problems/valid-binary-search-tree) | [LeetCode 98](https://leetcode.com/problems/validate-binary-search-tree/) |
| [ ] | Range Sum of BST | Easy | — | [LeetCode 938](https://leetcode.com/problems/range-sum-of-bst/) |

### Hints

<details>
<summary>Hint: Search in a Binary Search Tree</summary>

Use an iterative `while (root != null)` loop: go `root.left` if `val < root.val`, `root.right` if `val > root.val`, or return `root` when equal.
- **Target Complexity:** Time $O(h)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Lowest Common Ancestor of a BST</summary>

Start at the root. If both `p.val` and `q.val` are smaller than `curr.val`, the LCA must be in the left subtree. If both are larger, go right. The **first** node where they split (one goes left, one goes right, or `curr` equals `p`/`q`) is the LCA!
- **Target Complexity:** Time $O(h)$, Space $O(1)$ iterative.

</details>

<details>
<summary>Hint: Validate Binary Search Tree</summary>

Pass down valid `(minBound, maxBound)` range parameters as `long`. Going left tightens `maxBound = node.val`; going right tightens `minBound = node.val`.
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Range Sum of BST</summary>

Prune entire subtrees using the BST property! If `root.val < low`, don't even bother visiting `root.left`. If `root.val > high`, skip `root.right`.
- **Target Complexity:** Time $O(n)$ worst case (much faster with pruning), Space $O(h)$.

</details>
