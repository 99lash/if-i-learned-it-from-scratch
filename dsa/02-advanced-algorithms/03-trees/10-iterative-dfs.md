# 10. Iterative DFS

> **Course:** Advanced Algorithms > **Section:** Trees | **Prev:** [09. Segment Tree](./09-segment-tree.md) | **Next:** [11. Two Heaps](../04-heaps/11-two-heaps.md)

## Video Resource

- **Video:** [NeetCode — Iterative Binary Tree Traversals (Inorder, Preorder, Postorder)](https://www.youtube.com/results?search_query=NeetCode+Binary+Tree+Inorder+Preorder+Postorder+Iterative) (Free on YouTube)
- **Visualizer:** [VisuAlgo — Binary Search Tree Traversals](https://visualgo.net/en/bst)

---

## Detailed Explanation

### The Intuition & Mental Model

Recursive DFS on a binary tree is 3 lines of code—so why bother learning **Iterative DFS**?

1. **Avoiding `StackOverflowError`:** Java's JVM call stack holds only a few thousand frames by default. A skewed binary tree with $10^5$ nodes will crash a recursive DFS, whereas an explicit heap-allocated `ArrayDeque` handles millions of nodes effortlessly.
2. **Pauseable / Lazy Traversals (Iterators):** Problems like **Binary Search Tree Iterator** (`next()` / `hasNext()`) require pausing an inorder traversal after every single node and resuming on demand—impossible with standard recursion, trivial with an explicit stack!
3. **True mastery of the call stack:** Simulating recursion manually reveals exactly what the CPU does under the hood.

#### How the Three Traversals Map to an Explicit `ArrayDeque` Stack

- **Preorder (`Root -> Left -> Right`):**
  Pop `cur`, visit `cur`, push **`cur.right` first**, then push **`cur.left`** (because a stack is LIFO, pushing right first ensures left is popped first!).
- **Inorder (`Left -> Root -> Right`):**
  Keep diving left (`cur = cur.left`), pushing every node onto the stack. When `cur == null`, pop the top node, visit it, and step to its right child (`cur = node.right`).
- **Postorder (`Left -> Right -> Root`):**
  Track a `boolean visited` flag alongside each stack frame (or track `prev` last-visited node). The first time a node is popped, push it back with `visited = true`, then push its right child, then its left child. When popped with `visited == true`, both subtrees are guaranteed done—visit it!

---

### Visualization Diagram

Tracing **Iterative Inorder** on:
```text
        4
       / \
      2   5
     / \
    1   3
```

```text
Step 1: Dive left from 4 -> push 4, 2, 1. cur = null.    Stack (top->bot): [1, 2, 4]
Step 2: Pop 1 -> VISIT 1. cur = 1.right (null).           Stack: [2, 4]        Out: [1]
Step 3: Pop 2 -> VISIT 2. cur = 2.right (3).              Stack: [4]           Out: [1, 2]
Step 4: Dive left from 3 -> push 3. cur = null.           Stack: [3, 4]
Step 5: Pop 3 -> VISIT 3. cur = 3.right (null).           Stack: [4]           Out: [1, 2, 3]
Step 6: Pop 4 -> VISIT 4. cur = 4.right (5).              Stack: []            Out: [1, 2, 3, 4]
Step 7: Dive left from 5 -> push 5. cur = null.           Stack: [5]
Step 8: Pop 5 -> VISIT 5. cur = 5.right (null).           Stack: []            Out: [1, 2, 3, 4, 5]
```

```mermaid
flowchart TD
    A["cur = root, stack = ArrayDeque"] --> B{"cur != null || !stack.isEmpty() ?"}
    B -- "No" --> C["Return result"]
    B -- "Yes" --> D{"cur != null ?"}
    D -- "Yes (go left)" --> E["stack.push(cur)<br/>cur = cur.left"]
    E --> B
    D -- "No (visit & go right)" --> F["cur = stack.pop()<br/>result.add(cur.val)<br/>cur = cur.right"]
    F --> B
```

---

### Java Pattern Templates

> **Java Best Practice:** Always use `Deque<TreeNode> stack = new ArrayDeque<>()` instead of the legacy synchronized `java.util.Stack`.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}

public class IterativeDFS {

    // 1. Iterative Preorder: Root -> Left -> Right
    public static List<Integer> preorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;

        Deque<TreeNode> stack = new ArrayDeque<>();
        stack.push(root);

        while (!stack.isEmpty()) {
            TreeNode cur = stack.pop();
            res.add(cur.val);
            // Push right first so left is processed first (LIFO)
            if (cur.right != null) stack.push(cur.right);
            if (cur.left != null) stack.push(cur.left);
        }
        return res;
    }

    // 2. Iterative Inorder: Left -> Root -> Right
    public static List<Integer> inorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode cur = root;

        while (cur != null || !stack.isEmpty()) {
            while (cur != null) {
                stack.push(cur);
                cur = cur.left;
            }
            cur = stack.pop();
            res.add(cur.val);
            cur = cur.right;
        }
        return res;
    }

    // 3. Iterative Postorder: Left -> Right -> Root (using visited parallel stack)
    public static List<Integer> postorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;

        Deque<TreeNode> nodes = new ArrayDeque<>();
        Deque<Boolean> visited = new ArrayDeque<>();
        nodes.push(root);
        visited.push(false);

        while (!nodes.isEmpty()) {
            TreeNode cur = nodes.pop();
            boolean isVisited = visited.pop();

            if (isVisited) {
                res.add(cur.val);
            } else {
                // Push in reverse order of execution: Root, Right, Left
                nodes.push(cur);
                visited.push(true);
                if (cur.right != null) {
                    nodes.push(cur.right);
                    visited.push(false);
                }
                if (cur.left != null) {
                    nodes.push(cur.left);
                    visited.push(false);
                }
            }
        }
        return res;
    }
}
```

---

### Time & Space Complexity

| Traversal | Time Complexity | Space Complexity | Explanation |
| :--- | :---: | :---: | :--- |
| **Preorder** | $O(n)$ | $O(h)$ | Every node pushed & popped once; stack holds at most $h$ (height) nodes ($O(\log n)$ balanced, $O(n)$ skewed). |
| **Inorder** | $O(n)$ | $O(h)$ | Each node pushed once while going left and popped once when visiting. |
| **Postorder** | $O(n)$ | $O(h)$ | Each node pushed/popped at most twice (once unvisited, once visited). |

---

### Closing Notes

1. **Remember LIFO reversal:** Whenever you push children onto a stack to process Left before Right, always push **`right` before `left`**.
2. **Never push `null` into `ArrayDeque`:** Unlike `LinkedList`, `ArrayDeque` throws a `NullPointerException` if you call `stack.push(null)`. Always check `if (child != null)` before pushing!
3. **Inorder template = BST superpower:** Iterative inorder lets you stop early on a BST (e.g., *Kth Smallest Element in a BST* stops after popping the $k$-th node in $O(h + k)$ time without traversing the whole tree!).
4. **Postorder's `visited` trick is universal:** Notice that swapping the order of the 3 pushes in the `visited` postorder template reproduces Preorder, Inorder, OR Postorder with one unified mental model.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Binary Tree Preorder Traversal | Easy | [NeetCode](https://neetcode.io/problems/binary-tree-preorder-traversal) | [LeetCode 144](https://leetcode.com/problems/binary-tree-preorder-traversal/) |
| [ ] | Binary Tree Inorder Traversal | Easy | [NeetCode](https://neetcode.io/problems/binary-tree-inorder-traversal) | [LeetCode 94](https://leetcode.com/problems/binary-tree-inorder-traversal/) |
| [ ] | Binary Tree Postorder Traversal | Easy | [NeetCode](https://neetcode.io/problems/binary-tree-postorder-traversal) | [LeetCode 145](https://leetcode.com/problems/binary-tree-postorder-traversal/) |
| [ ] | Binary Search Tree Iterator | Medium | — | [LeetCode 173](https://leetcode.com/problems/binary-search-tree-iterator/) |
| [ ] | Kth Smallest Element in a BST | Medium | [NeetCode](https://neetcode.io/problems/kth-smallest-integer-in-bst) | [LeetCode 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) |

### Hints

<details>
<summary>Hint: Binary Tree Preorder Traversal</summary>
Push `root` to an `ArrayDeque`. While non-empty, pop `cur`, record `cur.val`, then push `cur.right` (if non-null) followed by `cur.left` (if non-null).
<br><b>Target:</b> Time $O(n)$, Space $O(h)$.
</details>

<details>
<summary>Hint: Binary Tree Inorder Traversal</summary>
Use the `cur != null || !stack.isEmpty()` template: push all left children until `cur == null`, then pop, record `cur.val`, and move to `cur = cur.right`.
<br><b>Target:</b> Time $O(n)$, Space $O(h)$.
</details>

<details>
<summary>Hint: Binary Tree Postorder Traversal</summary>
Use the `nodes` + `visited` parallel stack template (push Root with `true`, then Right with `false`, then Left with `false`), OR compute `Root -> Right -> Left` preorder and reverse the output list at the end.
<br><b>Target:</b> Time $O(n)$, Space $O(h)$.
</details>

<details>
<summary>Hint: Binary Search Tree Iterator</summary>
Keep an `ArrayDeque<TreeNode> stack` as a class field. Write a helper `pushLeft(TreeNode node)` that pushes `node` and all its `.left` descendants. Call `pushLeft(root)` in the constructor. In `next()`, pop `cur`, call `pushLeft(cur.right)`, and return `cur.val`. `hasNext()` is simply `!stack.isEmpty()`.
<br><b>Target:</b> `next()` amortized $O(1)$, `hasNext()` $O(1)$, Space $O(h)$.
</details>

<details>
<summary>Hint: Kth Smallest Element in a BST</summary>
Run iterative inorder traversal. Decrement `k` each time you pop a node; the moment `k == 0`, return `cur.val` immediately without visiting the rest of the tree.
<br><b>Target:</b> Time $O(h + k)$, Space $O(h)$.
</details>
