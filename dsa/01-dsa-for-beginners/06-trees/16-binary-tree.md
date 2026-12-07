# 16. Binary Tree

> **Course:** DSA for Beginners > **Section:** Trees | **Prev:** [15. Search Range](../05-binary-search/15-search-range.md) | **Next:** [17. Binary Search Tree](./17-binary-search-tree.md)

## Video Resource

- **Video:** [Binary Tree Data Structure — MyCodeSchool](https://www.youtube.com/results?search_query=mycodeschool+binary+tree+data+structure) (Clear, foundational explanation of tree terminology, pointers, and types of binary trees)
- **Interactive Visualizer:** [VisuAlgo — Binary Search Tree & Binary Trees](https://visualgo.net/en/bst)

## Detailed Explanation

### Intuition & Mental Model

Up until now, every data structure we have studied—arrays, linked lists, stacks, and queues—has been **linear**: each element has at most one "next" element.

A **Binary Tree** breaks out of a straight line into a **hierarchy**. Think of a linked list node, except instead of a single `next` pointer, every node has **two** child pointers: `left` and `right`.

Just like a family tree drawn upside down:
- The single starting node at the very top is the **root**.
- Every connection goes **downward** from a **parent** to its **children**.
- Nodes with no children at the bottom are called **leaves**.
- Crucially, a tree has **no cycles** and **every node (except the root) has exactly one parent**. That means there is always **one unique path** from the root to any other node.

### Key Terminology

| Term | Meaning |
| :--- | :--- |
| **Root** | The topmost node with no parent. |
| **Parent / Child** | If node `A` points to `B`, `A` is the parent and `B` is the child. |
| **Siblings** | Nodes that share the same parent. |
| **Leaf Node** | A node whose `left` and `right` pointers are both `null`. |
| **Subtree** | Any node together with all of its descendants. Trees are **recursive** by nature: every child is the root of its own smaller binary tree! |
| **Depth** of a node | Number of edges (or nodes, depending on convention—always clarify!) from the **root down to that node**. Root has depth `0` (edge-based). |
| **Height** of a node | Number of edges on the longest path from **that node down to a leaf**. A leaf has height `0` (edge-based), and `null` has height `-1`. (In many LeetCode problems like *Maximum Depth of Binary Tree*, height/depth is counted by **nodes**, where a leaf has height `1` and `null` has `0`.) |
| **Balanced Tree** | For every node, the heights of its left and right subtrees differ by at most `1`. |
| **Complete Binary Tree** | Every level is completely filled except possibly the last, which is filled from **left to right** (this is the shape of a Heap!). |
| **Full / Perfect Binary Tree** | **Full**: every node has `0` or `2` children. **Perfect**: all internal nodes have `2` children and all leaves are at the same level ($2^{h+1} - 1$ nodes). |

### Visualization

```
                    [ 1 ]            <-- Root (Depth 0, Height 2)
                   /     \
              [ 2 ]       [ 3 ]      <-- Siblings (Depth 1)
             /     \           \
          [ 4 ]   [ 5 ]       [ 6 ]  <-- Leaves: 4, 5, 6 (Depth 2, Height 0)
```

In memory, each `TreeNode` is an object on the heap holding a value and two object references:

```
   TreeNode (root)
  +------+-----+-------+
  | left | val | right |
  +------+-----+-------+
     |      1      |
     v             v
  +------+-----+-------+     +------+-----+-------+
  | null |  2  | null  |     | null |  3  | null  |
  +------+-----+-------+     +------+-----+-------+
```

```mermaid
graph TD
    A["1 (Root)"] --> B["2"]
    A --> C["3"]
    B --> D["4 (Leaf)"]
    B --> E["5 (Leaf)"]
    C --> F["null"]
    C --> G["6 (Leaf)"]
    style F fill:#eee,stroke:#999,stroke-dasharray: 5 5
```

### Java Implementation

Java's standard library does not expose a generic raw `BinaryTree` node class (it uses internal red-black tree nodes inside `TreeMap`/`TreeSet`). In interviews and DSA practice, you define `TreeNode` yourself:

```java
public class TreeNode {
    public int val;
    public TreeNode left;
    public TreeNode right;

    public TreeNode(int val) {
        this.val = val;
        this.left = null;
        this.right = null;
    }

    public TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

#### Building & Measuring a Binary Tree (Recursive Thinking)

Because a binary tree is defined recursively, most tree operations follow a 3-step recursive template:
1. **Base case:** What if `root == null`?
2. **Recurse:** Solve the problem on `root.left` and `root.right`.
3. **Combine:** Combine the left and right results with `root`.

```java
public class BinaryTreeBasics {

    // Count total nodes in the tree
    public static int countNodes(TreeNode root) {
        if (root == null) {
            return 0;
        }
        return 1 + countNodes(root.left) + countNodes(root.right);
    }

    // Maximum depth (node-based: empty tree = 0, single node = 1)
    public static int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int leftDepth = maxDepth(root.left);
        int rightDepth = maxDepth(root.right);
        return 1 + Math.max(leftDepth, rightDepth);
    }

    // Invert (mirror) a binary tree in place
    public static TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        TreeNode temp = root.left;
        root.left = invertTree(root.right);
        root.right = invertTree(temp);
        return root;
    }

    public static void main(String[] args) {
        // Build:     1
        //          /   \
        //         2     3
        //        / \
        //       4   5
        TreeNode root = new TreeNode(
            1,
            new TreeNode(2, new TreeNode(4), new TreeNode(5)),
            new TreeNode(3)
        );

        System.out.println("Nodes: " + countNodes(root));   // 5
        System.out.println("Depth: " + maxDepth(root));     // 3
    }
}
```

> **Java Gotcha:** Always guard against `NullPointerException` by checking `if (root == null)` at the top of recursive functions. Never dereference `root.left` or `root.val` before confirming `root != null`.

### Time & Space Complexity

Let $n$ be the number of nodes and $h$ be the height of the tree.

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| Access root | $O(1)$ | $O(1)$ | Direct reference |
| Search (general binary tree) | $O(n)$ | $O(h)$ | No ordering guarantee; must check all nodes |
| Count nodes / Max depth | $O(n)$ | $O(h)$ | Visits every node once; call stack depth is $h$ |
| Invert tree | $O(n)$ | $O(h)$ | Swaps pointers at every node |

- For a **balanced** binary tree, $h = O(\log n)$.
- For a **skewed** (degenerate) binary tree (looks like a linked list), $h = O(n)$.

### Closing Notes

- **Every tree problem is a recursion problem in disguise:** Think in terms of "If I already knew the answer for `root.left` and `root.right`, how would I compute the answer for `root`?"
- **Clarify height/depth conventions:** In textbooks, a single root node often has height `0` (counting edges). On LeetCode, a single root node has depth `1` (counting nodes). Check the problem examples before coding.
- **No ordering yet:** A plain Binary Tree has *no rule* about which values go left or right—that's why searching takes $O(n)$. Next, we'll add an ordering rule to unlock $O(\log n)$ search!
- **Watch the call stack:** Space complexity for recursive tree functions is $O(h)$, NOT $O(1)$, because of recursion stack frames.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Invert Binary Tree | Easy | [NeetCode](https://neetcode.io/problems/invert-a-binary-tree) | [LeetCode 226](https://leetcode.com/problems/invert-binary-tree/) |
| [ ] | Maximum Depth of Binary Tree | Easy | [NeetCode](https://neetcode.io/problems/depth-of-binary-tree) | [LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) |
| [ ] | Same Binary Tree | Easy | [NeetCode](https://neetcode.io/problems/same-binary-tree) | [LeetCode 100](https://leetcode.com/problems/same-tree/) |
| [ ] | Subtree of Another Tree | Easy | [NeetCode](https://neetcode.io/problems/subtree-of-a-binary-tree) | [LeetCode 572](https://leetcode.com/problems/subtree-of-another-tree/) |
| [ ] | Tree: Height of a Binary Tree | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/tree-height-of-a-binary-tree/problem) |

### Hints

<details>
<summary>Hint: Invert Binary Tree</summary>

Swap `root.left` and `root.right`, then recursively invert both subtrees. Base case: if `root == null`, return `null`.
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Maximum Depth of Binary Tree</summary>

The depth of an empty tree is `0`. Otherwise, it is `1 + max(maxDepth(root.left), maxDepth(root.right))`.
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Same Binary Tree</summary>

Two trees `p` and `q` are identical if: both are `null` (`true`), only one is `null` (`false`), or `p.val == q.val` AND their left subtrees are identical AND their right subtrees are identical.
- **Target Complexity:** Time $O(\min(n, m))$, Space $O(\min(h_1, h_2))$.

</details>

<details>
<summary>Hint: Subtree of Another Tree</summary>

Reuse your `isSameTree(p, q)` helper! At every node in `root`, check if `isSameTree(root, subRoot)` is true; if not, recursively check `isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot)`.
- **Target Complexity:** Time $O(n \cdot m)$, Space $O(h_n + h_m)$.

</details>

<details>
<summary>Hint: Tree: Height of a Binary Tree (HackerRank)</summary>

Pay close attention to HackerRank's convention: it counts **edges**, so a single node has height `0` and `null` returns `-1`!
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>
