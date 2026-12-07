# 25. Heapify

> **Course:** DSA for Beginners > **Section:** Heap / Priority Queue | **Prev:** [24. Push and Pop](./24-push-and-pop.md) | **Next:** [26. Hash Usage](../09-hashing/26-hash-usage.md)

## Video Resource

- **Video:** [Why Build Heap (Heapify) is O(n) — Abdul Bari / MIT 6.006](https://www.youtube.com/results?search_query=why+build+heap+heapify+is+O(n)+time+complexity) (Visual proof of Floyd's bottom-up build-heap algorithm)
- **Interactive Visualizer:** [VisuAlgo — Binary Heap (Click "Create (O(N))")](https://visualgo.net/en/heap)

## Detailed Explanation

### Intuition & Mental Model

Suppose someone hands you an **unsorted array** of $n$ integers and asks you to turn it into a valid Min-Heap.

**Naive Approach (Top-Down):** Start with an empty heap and call `push(x)` $n$ times.
- Since each `push` takes $O(\log n)$, doing it $n$ times takes **$O(n \log n)$** time.

Can we do better? **YES!** With **Floyd's Bottom-Up Heapify Algorithm**, we can turn *any* arbitrary array into a valid heap **in-place in $O(n)$ linear time!**

#### How Bottom-Up Heapify Works
1. Treat the unsorted array as a Complete Binary Tree right away (the **Structure Property** is already satisfied!).
2. Notice that **all leaf nodes** (the second half of the array: indices `n/2` to `n-1` in 0-indexed) are **already valid 1-node heaps**! We don't need to touch them at all!
3. Start at the **last non-leaf (parent) node** (`i = n / 2 - 1` in 0-indexed, or `i = n / 2` in 1-indexed) and walk **backward** up to the root (`i = 0`).
4. At each node `i`, run **Percolate Down (`siftDown`)** to merge its two already-valid child heaps into one bigger valid heap!

### Why Is Heapify $O(n)$ Instead of $O(n \log n)$?

This is one of the most famous and beautiful insights in Computer Science!

In a Complete Binary Tree, **most nodes are near the bottom**, and nodes near the bottom barely have to move during `siftDown`:

| Level (from bottom) | Number of Nodes | Max `siftDown` Swaps per Node | Total Work at This Level |
| :--- | :---: | :---: | :---: |
| Leaves (height 0) | $n / 2$ | $0$ | $0$ |
| Height 1 | $n / 4$ | $1$ | $1 \cdot \frac{n}{4}$ |
| Height 2 | $n / 8$ | $2$ | $2 \cdot \frac{n}{8}$ |
| Height 3 | $n / 16$ | $3$ | $3 \cdot \frac{n}{16}$ |
| $\dots$ | $\dots$ | $\dots$ | $\dots$ |
| Root (height $\log n$) | $1$ | $\log n$ | $\log n \cdot 1$ |

Summing all work:
$$\text{Total Work} \le n \left( \frac{1}{4} + \frac{2}{8} + \frac{3}{16} + \frac{4}{32} + \dots \right) = n \sum_{k=1}^{\infty} \frac{k}{2^{k+1}} = n \cdot 1 = O(n)!$$

- **Why is top-down `push` $O(n \log n)$?** Because the $n/2$ leaves at the bottom might have to **percolate UP** all $\log n$ levels to the root: $\frac{n}{2} \cdot \log n = O(n \log n)$.
- **Why is bottom-up `heapify` $O(n)$?** Because the $n/2$ leaves do **0 work**, and only the single root node can travel all $\log n$ levels down!

### Visualization: Heapifying `[60, 50, 80, 40, 30, 10, 70, 20, 90]` (Min-Heap)

```
Initial Unsorted Tree (0-indexed, n = 9):
Last parent index = 9/2 - 1 = 3 (value 40)

               [ 60 ] (0)
             /           \
         [ 50 ] (1)     [ 80 ] (2)
        /      \        /      \
     [40](3)  [30](4) [10](5) [70](6)
     /    \
  [20](7) [90](8)

1. i = 3 (40): swap with min child 20  --> [40] <-> [20]
2. i = 2 (80): swap with min child 10  --> [80] <-> [10]
3. i = 1 (50): swap with min child 20, then 40 --> 20 at idx 1, 40 at idx 3, 50 at idx 7
4. i = 0 (60): swap with min child 10, then 60 < 70 & 80 -> STOP!

Final Valid Min-Heap:
               [ 10 ] (0)
             /           \
         [ 20 ] (1)     [ 60 ] (2)
        /      \        /      \
     [40](3)  [30](4) [80](5) [70](6)
     /    \
  [50](7) [90](8)
```

### Java Implementation

#### 1. From-Scratch In-Place `heapify` (0-Indexed)

```java
import java.util.Arrays;

public class HeapifyDemo {

    // Floyd's O(n) bottom-up Min-Heapify in-place
    public static void heapify(int[] arr) {
        int n = arr.length;
        // Start from the last non-leaf node and sift down to the root
        for (int i = n / 2 - 1; i >= 0; i--) {
            siftDown(arr, n, i);
        }
    }

    private static void siftDown(int[] arr, int n, int i) {
        while (2 * i + 1 < n) {
            int left = 2 * i + 1;
            int right = 2 * i + 2;
            int smallest = left;

            if (right < n && arr[right] < arr[left]) {
                smallest = right;
            }
            if (arr[i] <= arr[smallest]) {
                break;
            }

            // Swap arr[i] and arr[smallest]
            int temp = arr[i];
            arr[i] = arr[smallest];
            arr[smallest] = temp;

            i = smallest;
        }
    }

    public static void main(String[] args) {
        int[] nums = {60, 50, 80, 40, 30, 10, 70, 20, 90};
        heapify(nums);
        System.out.println("Min-Heap: " + Arrays.toString(nums));
        // Output: [10, 20, 60, 40, 30, 80, 70, 50, 90]
    }
}
```

#### 2. Using Java's Built-In $O(n)$ `PriorityQueue(Collection)` Constructor

```java
import java.util.Arrays;
import java.util.List;
import java.util.PriorityQueue;

public class BuiltInHeapify {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(60, 50, 80, 40, 30, 10, 70, 20, 90);

        // Passing a Collection uses Floyd's O(n) heapify internally!
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(list);
        System.out.println("Min: " + minHeap.peek()); // 10
    }
}
```

> **Java Gotcha:**
> - `new PriorityQueue<>(collection)` runs in **$O(n)$** time (it calls `heapify()` internally).
> - Adding elements one by one in a loop (`for (int x : arr) pq.offer(x);`) takes **$O(n \log n)$** time.
> - Also note: if you need a **custom `Comparator`** AND want $O(n)$ heapify in Java, `PriorityQueue` does *not* have a `(Collection, Comparator)` constructor—you would either implement `Comparable` on your class or write your own 15-line `heapify()` helper when $O(n)$ build time truly matters!

### Time & Space Complexity

| Algorithm | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| Bottom-Up `heapify(arr)` | $O(n)$ | $O(1)$ in-place | Uses `siftDown` from `n/2 - 1` down to `0` |
| Top-Down ($n$ calls to `push`) | $O(n \log n)$ | $O(n)$ | Uses `siftUp` on each element |
| **Heap Sort** (`heapify` + $n$ pops) | $O(n \log n)$ | $O(1)$ in-place | Not stable, but guaranteed $O(n \log n)$ worst-case |

### Closing Notes

- **Start at `n / 2 - 1` (0-indexed):** Every index $\ge n / 2$ is a leaf and already satisfies the heap property.
- **Heapify unlocks $O(n + k \log n)$ Top-K:** If you have all $n$ elements upfront and $k$ is small, heapifying the array in $O(n)$ and popping $k$ times takes $O(n + k \log n)$—often faster than $O(n \log k)$!
- **Heapify is the first half of Heap Sort:** Build a Max-Heap in $O(n)$, then repeatedly swap the root (max) to the end of the array and shrink the heap size by 1, calling `siftDown` each time. Result: an in-place, $O(n \log n)$ worst-case sorting algorithm with $O(1)$ extra space!
- **Know the intuition for interviews:** Interviewers frequently ask *"What is the time complexity of building a heap from an array, and why?"* Be ready to explain: *"Half the nodes are leaves doing 0 work, a quarter do at most 1 swap, an eighth do at most 2 swaps—the geometric series converges to $O(n)$."*

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Sort an Array (Try Heap Sort!) | Medium | — | [LeetCode 912](https://leetcode.com/problems/sort-an-array/) |
| [ ] | Top K Frequent Elements | Medium | [NeetCode](https://neetcode.io/problems/top-k-elements-in-list) | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements/) |
| [ ] | Find K Pairs with Smallest Sums | Medium | — | [LeetCode 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) |
| [ ] | Build Min Heap | Easy | — | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/binary-heap-operations/1) |

### Hints

<details>
<summary>Hint: Sort an Array (Heap Sort)</summary>

Build a **Max-Heap** in-place in $O(n)$ using `heapify`. Then loop `end` from `n - 1` down to `1`: swap `nums[0]` (the max) with `nums[end]`, and call `siftDown(nums, end, 0)` to restore the Max-Heap on the remaining prefix!
- **Target Complexity:** Time $O(n \log n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Top K Frequent Elements</summary>

Count frequencies in a `HashMap`. You can either maintain a Min-Heap of size `k` ($O(n \log k)$) or build a Max-Heap of all unique entries via heapify and pop `k` times ($O(n + k \log n)$). (Even faster: Bucket Sort achieves $O(n)$!)
- **Target Complexity:** Time $O(n \log k)$ or $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Find K Pairs with Smallest Sums</summary>

Seed a Min-Heap with `(nums1[i] + nums2[0], i, 0)` for `i = 0 .. min(k, nums1.length) - 1`. Pop the smallest pair `(sum, i, j)` and push its next neighbor `(nums1[i] + nums2[j + 1], i, j + 1)` if `j + 1 < nums2.length`. Repeat `k` times.
- **Target Complexity:** Time $O(k \log k)$, Space $O(k)$.

</details>

<details>
<summary>Hint: Build Min Heap (GeeksforGeeks)</summary>

Implement `insertKey` (sift up), `extractMin` (swap with last + sift down), and `deleteKey` (decrease key to `Integer.MIN_VALUE`, sift up to root, then `extractMin`).
- **Target Complexity:** Time $O(\log n)$ per op, Space $O(n)$.

</details>
