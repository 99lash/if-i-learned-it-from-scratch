# 18. BST Insert and Remove

> **Course:** DSA for Beginners > **Section:** Trees | **Prev:** [17. Binary Search Tree](./17-binary-search-tree.md) | **Next:** [19. Depth-First Search](./19-depth-first-search.md)

## Video Resource

- **Video:** [Delete a Node from Binary Search Tree — MyCodeSchool](https://www.youtube.com/results?search_query=mycodeschool+delete+node+from+binary+search+tree) (The clearest visual walkthrough of all 3 deletion cases)
- **Interactive Visualizer:** [USFCA — Binary Search Tree Insert & Delete](https://www.cs.usfca.edu/~galles/visualization/BST.html)

## Detailed Explanation

### Intuition & Mental Model

Modifying a BST means adding or removing a node **without breaking the BST property**.

#### 1. Insertion: Always at a Leaf
Insertion is surprisingly simple. You search for the value just like in BST Search. Eventually, you fall off the tree at a `null` child pointer—**that exact empty spot is where the new node belongs!** You never need to rearrange existing nodes during a standard BST insert.

```
Insert 5 into:         4                  4
                     /   \              /   \
                    2     7     ==>    2     7
                         /                  /
                        6                  6
                                          /
                                        [5]  <-- Inserted as a new leaf!
```

#### 2. Removal: The 3 Cases
Removing a node is trickier because it might have children dangling below it. There are **3 cases** depending on how many children the target node has:

- **Case 1 — 0 children (Leaf node):** Simply delete it by returning `null` to its parent.
- **Case 2 — 1 child:** Bypass the node! Return its single non-null child directly to its parent (just like deleting from a linked list).
- **Case 3 — 2 children (The tricky case):** You can't just link two subtrees to one parent pointer. Instead, **replace** the target node's value with its **Inorder Successor** (the **smallest node in its right subtree**), and then recursively delete that successor from the right subtree!
  - *Why does this always work?* The smallest node in the right subtree is guaranteed to be **greater than everything in the left subtree** and **smaller than everything else in the right subtree**, preserving the BST invariant!
  - *Bonus:* Because it's the *minimum* of the right subtree, the successor is guaranteed to have **no left child** (so deleting it falls into easy Case 1 or Case 2!).
  - *(Equivalently, you could use the Inorder Predecessor: the largest node in the left subtree.)*

### Visualization of Case 3 (Removing a Node with 2 Children)

Remove `4` from the tree below:
1. Find the minimum value in `4`'s right subtree (`6 -> 5`): the inorder successor is `5`.
2. Copy `5` into the root node (`4` becomes `5`).
3. Recursively delete `5` from the right subtree (Case 1: `5` is a leaf).

```
      Step 0: Delete 4             Step 1 & 2: Replace with 5        Step 3: Delete old 5
           [ 4 ]                            [ 5 ]                           [ 5 ]
          /     \                          /     \                         /     \
       [ 2 ]   [ 6 ]       ==>          [ 2 ]   [ 6 ]          ==>      [ 2 ]   [ 6 ]
              /     \                          /     \                               \
            [5]     [7]                      [5]     [7]                             [7]
             ^
     Inorder Successor
```

### Java Implementation

Notice how clean the **recursive "return the updated subtree root"** pattern is! Instead of juggling `parent` pointers, every recursive call returns the (possibly new) root of that subtree, and the caller assigns `root.left = ...` or `root.right = ...`.

```java
public class BSTOperations {

    // Insert a value into the BST and return the (possibly new) root
    public static TreeNode insert(TreeNode root, int val) {
        if (root == null) {
            return new TreeNode(val);
        }

        if (val > root.val) {
            root.right = insert(root.right, val);
        } else if (val < root.val) {
            root.left = insert(root.left, val);
        }
        // If val == root.val, duplicates are ignored in a standard BST
        return root;
    }

    // Helper: find the leftmost (minimum) node in a non-null subtree
    private static TreeNode minValueNode(TreeNode node) {
        TreeNode curr = node;
        while (curr != null && curr.left != null) {
            curr = curr.left;
        }
        return curr;
    }

    // Remove a value from the BST and return the (possibly new) root
    public static TreeNode remove(TreeNode root, int val) {
        if (root == null) {
            return null;
        }

        if (val > root.val) {
            root.right = remove(root.right, val);
        } else if (val < root.val) {
            root.left = remove(root.left, val);
        } else {
            // Found the node to delete!
            // Case 1 (0 children) & Case 2 (1 child) handled together:
            if (root.left == null) {
                return root.right;
            } else if (root.right == null) {
                return root.left;
            } else {
                // Case 3 (2 children): replace with inorder successor
                TreeNode minNode = minValueNode(root.right);
                root.val = minNode.val;
                root.right = remove(root.right, minNode.val);
            }
        }
        return root;
    }
}
```

> **Java Gotcha:** Beginners often forget to **reassign** `root.left = insert(root.left, val)` or `root.right = remove(root.right, val)`. Because Java passes object references *by value*, reassigning the local parameter `root = new TreeNode(val)` inside a void method will **not** link the new node to its parent! Always return the updated node and assign it back.

### Time & Space Complexity

Let $h$ be the height of the BST ($O(\log n)$ balanced, $O(n)$ skewed).

| Operation | Balanced BST | Skewed BST | Space Complexity | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `insert(root, val)` | $O(\log n)$ | $O(n)$ | $O(h)$ recursive / $O(1)$ iterative | Follows a single root-to-leaf path |
| `minValueNode(node)` | $O(\log n)$ | $O(n)$ | $O(1)$ | Walks straight down `.left` |
| `remove(root, val)` | $O(\log n)$ | $O(n)$ | $O(h)$ | At most two root-to-leaf traversals |

### Closing Notes

- **The "return-and-reassign" pattern** (`root.left = fn(root.left)`) is the cleanest way to write tree mutations in Java—it eliminates `parent` pointer edge cases and handles modifying the root itself automatically.
- **Cases 1 and 2 collapse into 4 lines:** When `root.left == null`, returning `root.right` works both when `root.right` is a child (Case 2) *and* when `root.right` is `null` (Case 1)!
- **Case 3 never recurses deeply twice:** Because the inorder successor has no left child, the second `remove(root.right, minNode.val)` call is guaranteed to terminate in Case 1 or Case 2.
- **BST shape depends on insertion order:** Repeated insertions and deletions can make a naive BST unbalanced over time; self-balancing trees (AVL / Red-Black) add rotations to fix this.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Insert into a Binary Search Tree | Medium | — | [LeetCode 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/) |
| [ ] | Delete Node in a BST | Medium | — | [LeetCode 450](https://leetcode.com/problems/delete-node-in-a-bst/) |
| [ ] | Convert Sorted Array to Binary Search Tree | Easy | — | [LeetCode 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) |
| [ ] | Binary Search Tree : Insertion | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/binary-search-tree-insertion/problem) |

### Hints

<details>
<summary>Hint: Insert into a Binary Search Tree</summary>

Recursively walk left (`val < root.val`) or right (`val > root.val`), assigning `root.left = insertIntoBST(...)` or `root.right = insertIntoBST(...)`. When you hit `null`, return `new TreeNode(val)`.
- **Target Complexity:** Time $O(h)$, Space $O(h)$ recursive or $O(1)$ iterative.

</details>

<details>
<summary>Hint: Delete Node in a BST</summary>

Locate `key` recursively. Once found: if `root.left == null` return `root.right`; if `root.right == null` return `root.left`; otherwise copy the leftmost node of `root.right` into `root.val` and recursively delete that value from `root.right`.
- **Target Complexity:** Time $O(h)$, Space $O(h)$.

</details>

<details>
<summary>Hint: Convert Sorted Array to Binary Search Tree</summary>

To keep the BST height-balanced, pick the **middle** element `mid = left + (right - left) / 2` as the root, then recursively build the left subtree from `[left, mid - 1]` and right subtree from `[mid + 1, right]`.
- **Target Complexity:** Time $O(n)$, Space $O(\log n)$ recursion stack (excluding output tree).

</details>

<details>
<summary>Hint: Binary Search Tree : Insertion (HackerRank)</summary>

Identical logic to LeetCode 701—watch the return type (`Node`) and field names (`data`, `left`, `right`) used by HackerRank's template.
- **Target Complexity:** Time $O(h)$, Space $O(h)$ or $O(1)$.

</details>
