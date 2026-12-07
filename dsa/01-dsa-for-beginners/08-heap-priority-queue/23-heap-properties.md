# 23. Heap Properties

> **Course:** DSA for Beginners > **Section:** Heap / Priority Queue | **Prev:** [22. Tree Maze](../07-backtracking/22-tree-maze.md) | **Next:** [24. Push and Pop](./24-push-and-pop.md)

## Video Resource

- **Video:** [Heap — Heap Sort — Heapify — Priority Queues — Abdul Bari](https://www.youtube.com/results?search_query=abdul+bari+heap+heapify+priority+queue) (Legendary, crystal-clear breakdown of complete binary trees and array index math)
- **Interactive Visualizer:** [VisuAlgo — Binary Heap](https://visualgo.net/en/heap)

## Detailed Explanation

### Intuition & Mental Model

A normal Queue is **FIFO** (First-In, First-Out): whoever arrived first gets served first.
A **Priority Queue** serves whoever has the **highest priority** (either the **minimum** or **maximum** value) first—no matter when they arrived! Think of a hospital emergency room: a critical patient jumps straight to the front of the line.

The concrete data structure that powers almost every Priority Queue is a **Binary Heap**.

A Binary Heap is a binary tree that obeys **two strict rules**:

#### 1. Structure Property (Shape)
A heap must always be a **Complete Binary Tree**:
- Every level is completely filled from top to bottom, **except possibly the very last level**.
- The last level is filled strictly from **left to right** with **no gaps**.

#### 2. Order Property (Heap Invariant)
- **Min-Heap:** Every parent is **less than or equal to** ($\le$) both of its children. Therefore, the **root is always the global minimum**!
- **Max-Heap:** Every parent is **greater than or equal to** ($\ge$) both of its children. Therefore, the **root is always the global maximum**!

> **Heap vs. BST (Crucial Distinction!):**
> A Heap is **NOT** a Binary Search Tree! There is **no ordering relationship between left and right siblings**. In a Min-Heap, the left child can be larger than the right child (or vice versa)—the *only* guarantee is `parent <= child`. That means searching for an arbitrary value in a heap takes $O(n)$, NOT $O(\log n)$.

### The Array Representation Trick (No `TreeNode` Pointers!)

Because a Complete Binary Tree has **no gaps**, we don't need `TreeNode` objects with `left`/`right` pointers at all! We can pack the entire tree level-by-level into a **flat array (or `ArrayList`)**!

This saves huge amounts of memory and is blazingly fast due to CPU cache locality.

#### Index Math Formulas

There are two common indexing conventions—know both!

| Relationship | **1-Indexed** (dummy `0` at index 0) | **0-Indexed** (standard in Java / LeetCode) |
| :--- | :---: | :---: |
| **Root** | `1` | `0` |
| **Left Child of `i`** | `2 * i` | `2 * i + 1` |
| **Right Child of `i`** | `2 * i + 1` | `2 * i + 2` |
| **Parent of `i`** | `i / 2` | `(i - 1) / 2` |

*(NeetCode often teaches 1-indexed with a dummy `0` at index 0 because `2*i`, `2*i+1`, `i/2` are super clean; Java's `PriorityQueue` uses 0-indexed internally.)*

### Visualization (Min-Heap: Tree View vs. Array View)

```
Tree View (Min-Heap):               1-Indexed Array View:
           [ 14 ]  (idx 1)          Index:   0    1    2    3    4    5    6    7
          /      \                  Value: [ X | 14 | 19 | 16 | 21 | 26 | 19 | 68 ]
      [ 19 ]    [ 16 ]  (idx 2, 3)               ^
     /     \    /    \                          root
  [21]   [26] [19]  [68] (idx 4..7)
```

Verify the 1-indexed math on node `16` (at index `i = 3`):
- **Parent:** `3 / 2 = 1` $\rightarrow$ `arr[1] = 14` (`14 <= 16` ✓)
- **Left child:** `2 * 3 = 6` $\rightarrow$ `arr[6] = 19` (`16 <= 19` ✓)
- **Right child:** `2 * 3 + 1 = 7` $\rightarrow$ `arr[7] = 68` (`16 <= 68` ✓)

```mermaid
graph TD
    N1["14 (i=1)"] --> N2["19 (i=2)"]
    N1 --> N3["16 (i=3)"]
    N2 --> N4["21 (i=4)"]
    N2 --> N5["26 (i=5)"]
    N3 --> N6["19 (i=6)"]
    N3 --> N7["68 (i=7)"]
```

### Java Implementation: Heap Helpers & Validation

```java
public class HeapPropertiesDemo {

    // 0-indexed helper methods (most common in Java)
    public static int parent(int i)     { return (i - 1) / 2; }
    public static int leftChild(int i)  { return 2 * i + 1; }
    public static int rightChild(int i) { return 2 * i + 2; }

    // Check if an array represents a valid 0-indexed Min-Heap
    public static boolean isMinHeap(int[] arr) {
        int n = arr.length;
        // Only internal nodes (0 to n/2 - 1) have children!
        for (int i = 0; i <= (n - 2) / 2; i++) {
            int left = leftChild(i);
            int right = rightChild(i);

            if (left < n && arr[i] > arr[left]) {
                return false;
            }
            if (right < n && arr[i] > arr[right]) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        int[] validHeap = {14, 19, 16, 21, 26, 19, 68};
        int[] invalidHeap = {14, 25, 16, 21, 26, 19, 68}; // 25 > 21!

        System.out.println("validHeap: " + isMinHeap(validHeap));     // true
        System.out.println("invalidHeap: " + isMinHeap(invalidHeap)); // false
        System.out.println("Min element: " + validHeap[0]);           // 14 in O(1)!
    }
}
```

> **Java Gotcha:** Be careful with 0-indexed `parent(0)`: in Java, `(0 - 1) / 2` evaluates to `0` (integer division truncates toward zero, NOT `-1`!). Always guard your `while` loops with `while (i > 0)` when walking up a 0-indexed heap so you don't loop forever at index `0`.

### Time & Space Complexity

Because a Complete Binary Tree is **always perfectly balanced**, its height is strictly $\lfloor \log_2 n \rfloor$.

| Operation | Time Complexity | Notes |
| :--- | :---: | :--- |
| Peek Min / Max (`arr[0]`) | $O(1)$ | Always at the root |
| Push (Insert) | $O(\log n)$ | Covered in Lesson 24 |
| Pop (Extract Min / Max) | $O(\log n)$ | Covered in Lesson 24 |
| Build Heap (Heapify) | $O(n)$ | Covered in Lesson 25 |
| Search arbitrary value | $O(n)$ | No left/right ordering guarantee |
| Space Complexity | $O(n)$ | Flat array with zero pointer overhead |

### Closing Notes

- **Two invariants define a heap:** **Complete Binary Tree** (shape) + **Parent $\le$ Children** (Min-Heap) or **Parent $\ge$ Children** (Max-Heap).
- **Duplicates are totally fine:** Unlike a standard BST, heaps allow duplicate values effortlessly (`19` appears twice in our diagram above).
- **Always $O(\log n)$ height:** A heap can *never* become skewed like an unbalanced BST, because the Complete Binary Tree rule forces every level to fill up before starting a new one.
- **Leaf nodes are half the array:** In a 0-indexed array of size $n$, indices `n / 2` through `n - 1` are **all leaves** (they have no children). This fact will be the key to $O(n)$ Heapify in Lesson 25!

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Check Completeness of a Binary Tree | Medium | — | [LeetCode 958](https://leetcode.com/problems/check-completeness-of-a-binary-tree/) |
| [ ] | Last Stone Weight | Easy | [NeetCode](https://neetcode.io/problems/last-stone-weight) | [LeetCode 1046](https://leetcode.com/problems/last-stone-weight/) |
| [ ] | Kth Largest Element in a Stream | Easy | [NeetCode](https://neetcode.io/problems/kth-largest-integer-in-a-stream) | [LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) |
| [ ] | Does Array Represent Heap | Easy | — | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1) |

### Hints

<details>
<summary>Hint: Check Completeness of a Binary Tree</summary>

Run level-order BFS (using a `LinkedList` queue since `ArrayDeque` doesn't allow `null`). Once you encounter the **first `null`** node, every remaining node in the queue must also be `null`—if you see a non-null node after a `null`, there is a gap, so it's not complete!
- **Target Complexity:** Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Last Stone Weight</summary>

Use a Max-Heap (`new PriorityQueue<>((a, b) -> Integer.compare(b, a))`). Repeatedly poll the two heaviest stones `y` and `x`; if `y != x`, offer `y - x` back into the heap.
- **Target Complexity:** Time $O(n \log n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Kth Largest Element in a Stream</summary>

Maintain a **Min-Heap of size at most `k`**. Whenever the heap grows to size `k + 1`, pop the smallest element. The root (`minHeap.peek()`) is always the $k$-th largest element!
- **Target Complexity:** Time $O(\log k)$ per `add`, Space $O(k)$.

</details>

<details>
<summary>Hint: Does Array Represent Heap (GeeksforGeeks)</summary>

Loop `i` from `0` to `(n - 2) / 2` and verify `arr[i] >= arr[2*i + 1]` and (if `2*i + 2 < n`) `arr[i] >= arr[2*i + 2]` for a Max-Heap.
- **Target Complexity:** Time $O(n)$, Space $O(1)$.

</details>
