# 19. Depth-First Search

> **Course:** DSA for Beginners > **Section:** Trees | **Prev:** [18. BST Insert and Remove](./18-bst-insert-and-remove.md) | **Next:** [20. Breadth-First Search](./20-breadth-first-search.md)

## Video Resource

- **Video:** [Binary Tree Traversal: Preorder, Inorder, Postorder — MyCodeSchool](https://www.youtube.com/results?search_query=mycodeschool+preorder+inorder+postorder+traversal) (Visual, step-by-step trace of recursion stack frames)
- **Interactive Visualizer:** [VisuAlgo — Tree Traversals](https://visualgo.net/en/bst)

## Detailed Explanation

### Intuition & Mental Model

How do you visit every single node in a tree? Unlike an array where you just loop `i = 0` to `n - 1`, a tree branches in two directions.

**Depth-First Search (DFS)** picks one branch (usually `left`) and dives **all the way down to a leaf** before backtracking and exploring the `right` branch.

There are **three** classic DFS traversal orders. The *only* difference between them is **when you process (visit/print) the current node** relative to its `left` and `right` subtrees:

| Order | Sequence | Mnemonic ("When do we visit Root?") | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Inorder** | Left $\rightarrow$ **Root** $\rightarrow$ Right | **In** the middle | **Prints a BST in sorted ascending order!** |
| **Preorder** | **Root** $\rightarrow$ Left $\rightarrow$ Right | **Pre** (before children) | Copying/serializing a tree; top-down path problems |
| **Postorder** | Left $\rightarrow$ Right $\rightarrow$ **Root** | **Post** (after children) | Deleting/freeing a tree; bottom-up calculations (height, subtree sum) |

> **The BST Superpower:** An **Inorder traversal** of any Binary Search Tree visits every node in **strictly sorted ascending order** in $O(n)$ time! (And a **Reverse Inorder**—Right $\rightarrow$ Root $\rightarrow$ Left—visits them in descending order.)

### Visualization

Consider this BST:

```
             [ 4 ]
            /     \
        [ 3 ]     [ 6 ]
       /         /     \
     [2]       [5]     [7]
```

Tracing the three DFS orders:
- **Inorder (L - Root - R):** `2 -> 3 -> 4 -> 5 -> 6 -> 7` *(Sorted!)*
- **Preorder (Root - L - R):** `4 -> 3 -> 2 -> 6 -> 5 -> 7` *(Root `4` is first)*
- **Postorder (L - R - Root):** `2 -> 3 -> 5 -> 7 -> 6 -> 4` *(Root `4` is last)*

```mermaid
flowchart LR
    subgraph Inorder["Inorder: L → Root → R"]
        I1["2"] --> I2["3"] --> I3["4"] --> I4["5"] --> I5["6"] --> I6["7"]
    end
    subgraph Preorder["Preorder: Root → L → R"]
        P1["4"] --> P2["3"] --> P3["2"] --> P4["6"] --> P5["5"] --> P6["7"]
    end
    subgraph Postorder["Postorder: L → R → Root"]
        O1["2"] --> O2["3"] --> O3["5"] --> O4["7"] --> O5["6"] --> O6["4"]
    end
```

### Java Implementation

#### 1. Recursive DFS (Clean & Standard)

```java
import java.util.ArrayList;
import java.util.List;

public class TreeDFS {

    // Inorder: Left -> Root -> Right
    public static void inorder(TreeNode root, List<Integer> result) {
        if (root == null) {
            return;
        }
        inorder(root.left, result);
        result.add(root.val);
        inorder(root.right, result);
    }

    // Preorder: Root -> Left -> Right
    public static void preorder(TreeNode root, List<Integer> result) {
        if (root == null) {
            return;
        }
        result.add(root.val);
        preorder(root.left, result);
        preorder(root.right, result);
    }

    // Postorder: Left -> Right -> Root
    public static void postorder(TreeNode root, List<Integer> result) {
        if (root == null) {
            return;
        }
        postorder(root.left, result);
        postorder(root.right, result);
        result.add(root.val);
    }
}
```

#### 2. Iterative Inorder DFS (Using `ArrayDeque`)
Interviewers love asking for iterative inorder traversal (for example, to stop early at the $k$-th smallest element in a BST!).

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

public class IterativeInorder {

    public static List<Integer> inorderIterative(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode curr = root;

        while (curr != null || !stack.isEmpty()) {
            // Go as far left as possible
            while (curr != null) {
                stack.push(curr);
                curr = curr.left;
            }
            // Process the node on top of the stack
            curr = stack.pop();
            result.add(curr.val);
            // Now explore its right subtree
            curr = curr.right;
        }
        return result;
    }
}
```

> **Java Gotcha:** Always use `Deque<TreeNode> stack = new ArrayDeque<>()` instead of the legacy `java.util.Stack` class (which is synchronized and slower). Note that `ArrayDeque` does **not** allow `null` elements—our `while (curr != null)` check guarantees we never push `null`.

### Time & Space Complexity

Let $n$ be the number of nodes and $h$ be the height of the tree.

| Traversal | Time Complexity | Auxiliary Space (Call Stack / Explicit Stack) |
| :--- | :---: | :---: |
| Inorder (Recursive / Iterative) | $O(n)$ | $O(h)$ ($O(\log n)$ balanced, $O(n)$ skewed) |
| Preorder (Recursive / Iterative) | $O(n)$ | $O(h)$ |
| Postorder (Recursive / Iterative) | $O(n)$ | $O(h)$ |

Every node is visited **once** (each edge is traversed twice: down and back up), so time is always strictly $O(n)$.

### Closing Notes

- **Three lines, three traversals:** Recursive Inorder, Preorder, and Postorder are literally the exact same 3 lines of code—just move `result.add(root.val)` to the top, middle, or bottom.
- **Inorder + BST = Sorted Array:** Whenever a problem mentions "BST" and "k-th smallest", "sorted order", or "next greater element", immediately think **Inorder DFS**.
- **Reconstructing a unique tree:** One traversal alone isn't enough to uniquely rebuild a binary tree, *unless* you include `null` markers. However, **Preorder + Inorder** (with unique values) uniquely determines the entire tree!
- **When to use iterative DFS:** When the tree could be deeply skewed ($n = 10^5$ can cause a `StackOverflowError` in Java) or when you need to pause/resume traversal mid-way (e.g., BST Iterator).

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Binary Tree Inorder Traversal | Easy | — | [LeetCode 94](https://leetcode.com/problems/binary-tree-inorder-traversal/) |
| [ ] | Kth Smallest Element in a BST | Medium | [NeetCode](https://neetcode.io/problems/kth-smallest-integer-in-bst) | [LeetCode 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) |
| [ ] | Construct Binary Tree from Preorder and Inorder Traversal | Medium | [NeetCode](https://neetcode.io/problems/binary-tree-from-preorder-and-inorder-traversal) | [LeetCode 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) |
| [ ] | Binary Tree Postorder Traversal | Easy | — | [LeetCode 145](https://leetcode.com/problems/binary-tree-postorder-traversal/) |

### Hints

<details>
<summary>Hint: Binary Tree Inorder Traversal</summary>

Solve it recursively first (`left`, `add`, `right`), then challenge yourself to rewrite it iteratively using `ArrayDeque` without looking at the notes.
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Kth Smallest Element in a BST</summary>

Run an **iterative Inorder DFS**. Decrement `k` every time you pop a node from the stack; when `k == 0`, return `curr.val` immediately without traversing the rest of the tree!
- **Target Complexity:** Time $O(h + k)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Construct Binary Tree from Preorder and Inorder Traversal</summary>

The **first** element of `preorder` is always the `root`. Find that root's index in `inorder` (use a `HashMap<Integer, Integer>` for $O(1)$ lookup!): everything to its left in `inorder` belongs to the left subtree, and everything to its right belongs to the right subtree. Recurse using index bounds instead of copying arrays!
- **Target Complexity:** Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Binary Tree Postorder Traversal</summary>

Recursively visit `left`, then `right`, then add `root.val`. (Bonus iterative trick: do a modified preorder `Root -> Right -> Left` and reverse the output list!)
- **Target Complexity:** Time $O(n)$, Space $O(h)$.

</details>
