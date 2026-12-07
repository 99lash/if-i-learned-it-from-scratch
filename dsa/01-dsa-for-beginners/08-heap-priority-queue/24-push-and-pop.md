# 24. Push and Pop

> **Course:** DSA for Beginners > **Section:** Heap / Priority Queue | **Prev:** [23. Heap Properties](./23-heap-properties.md) | **Next:** [25. Heapify](./25-heapify.md)

## Video Resource

- **Video:** [Heap Push and Pop (Percolate Up & Down) — NeetCode / William Fiset](https://www.youtube.com/results?search_query=william+fiset+priority+queue+binary+heap+insertion+removal) (Step-by-step animation of bubbling up and bubbling down)
- **Interactive Visualizer:** [USFCA — Min Heap Push & Pop](https://www.cs.usfca.edu/~galles/visualization/Heap.html)

## Detailed Explanation

### Intuition & Mental Model

Whenever we add or remove an element from a heap, we have **two jobs**:
1. Preserve the **Structure Property** (keep it a Complete Binary Tree with no gaps).
2. Restore the **Order Property** (keep every `parent <= children` in a Min-Heap).

The clever strategy for BOTH operations is: **preserve the shape first, then swap along a single root-to-leaf path to fix the order!**

#### 1. Push (Insert) — "Append & Percolate Up (Sift Up)"
1. **Keep the shape:** Append the new element at the **very end** of the array (the next open leaf slot on the bottom level).
2. **Fix the order:** Compare the new element with its **parent**. While it is smaller than its parent (in a Min-Heap), **swap** them and move up to the parent's index. Stop when you reach the root or when `parent <= current`.

#### 2. Pop (Extract Min) — "Swap Root with Last & Percolate Down (Sift Down)"
You can't just delete the root—that leaves a hole at the top! Instead:
1. Save `minVal = heap[1]` (the root) to return later.
2. **Keep the shape:** Move the **very last element** in the array into the root slot, and shrink the array size by `1`.
3. **Fix the order:** Compare the root with its **children**. If it is larger than at least one child, **swap it with the SMALLER child** (why the smaller child? Because the new parent must be $\le$ *both* children!). Repeat down the tree until both children are $\ge$ current, or you reach a leaf.

### Visualization

#### Push `17` into Min-Heap `[14, 19, 16, 21, 26, 19, 68]`

```
Step 1: Append 17 at end         Step 2: 17 < 21 (swap)           Step 3: 17 < 19 (swap)
          [14]                             [14]                             [14]
        /      \                         /      \                         /      \
     [19]      [16]                   [19]      [16]                   [17]      [16]
    /    \    /    \                 /    \    /    \                 /    \    /    \
  [21]  [26][19]  [68]   ==>       [17]  [26][19]  [68]   ==>       [19]  [26][19]  [68]
  /                                /                                /
[17]*                            [21]                             [21]
                                                                 (14 <= 17 -> STOP!)
```

#### Pop Min (`14`) from Min-Heap

```
Step 1: Move last (21) to root   Step 2: min(17,16)=16; swap      Step 3: min(19,68)=19; swap
          [21]*                            [16]                             [16]
        /      \                         /      \                         /      \
     [17]      [16]                   [17]      [21]*                  [17]      [19]
    /    \    /    \       ==>       /    \    /    \       ==>       /    \    /    \
  [19]  [26][19]  [68]             [19]  [26][19]  [68]             [19]  [26][21]  [68]
                                                                    (21 is leaf -> STOP!)
```

### Java Implementation

#### 1. From-Scratch `MinHeap` (1-Indexed ArrayList)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.NoSuchElementException;

public class MinHeap {
    private final List<Integer> heap;

    public MinHeap() {
        heap = new ArrayList<>();
        heap.add(0); // Dummy element at index 0 so root starts at index 1
    }

    public int size() {
        return heap.size() - 1;
    }

    public boolean isEmpty() {
        return size() == 0;
    }

    public int peek() {
        if (isEmpty()) {
            throw new NoSuchElementException("Heap is empty");
        }
        return heap.get(1);
    }

    // O(log n): Append at end, then Percolate Up
    public void push(int val) {
        heap.add(val);
        int i = heap.size() - 1;

        while (i > 1 && heap.get(i) < heap.get(i / 2)) {
            swap(i, i / 2);
            i = i / 2;
        }
    }

    // O(log n): Move last element to root, then Percolate Down
    public int pop() {
        if (isEmpty()) {
            throw new NoSuchElementException("Heap is empty");
        }
        if (heap.size() == 2) {
            return heap.remove(1);
        }

        int minVal = heap.get(1);
        // Move last element to root
        heap.set(1, heap.remove(heap.size() - 1));

        // Percolate down
        int i = 1;
        while (2 * i < heap.size()) {
            int left = 2 * i;
            int right = 2 * i + 1;

            // Pick the smaller child
            int smallest = left;
            if (right < heap.size() && heap.get(right) < heap.get(left)) {
                smallest = right;
            }

            if (heap.get(i) <= heap.get(smallest)) {
                break; // Heap property restored!
            }

            swap(i, smallest);
            i = smallest;
        }
        return minVal;
    }

    private void swap(int i, int j) {
        int temp = heap.get(i);
        heap.set(i, heap.get(j));
        heap.set(j, temp);
    }
}
```

#### 2. Java's Built-In `PriorityQueue` (What You Use in Interviews!)

```java
import java.util.PriorityQueue;

public class JavaPriorityQueueDemo {
    public static void main(String[] args) {
        // Default in Java is a MIN-HEAP
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        minHeap.offer(20);
        minHeap.offer(5);
        minHeap.offer(15);
        System.out.println("Min: " + minHeap.peek()); // 5
        System.out.println("Pop: " + minHeap.poll()); // 5

        // MAX-HEAP using a safe Comparator (NEVER use b - a due to overflow!)
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        maxHeap.offer(20);
        maxHeap.offer(5);
        maxHeap.offer(15);
        System.out.println("Max: " + maxHeap.peek()); // 20
        System.out.println("Pop: " + maxHeap.poll()); // 20

        // Custom object / pair heap (e.g., sort int[]{dist, id} by dist ascending)
        PriorityQueue<int[]> pairHeap = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        pairHeap.offer(new int[]{10, 1});
        pairHeap.offer(new int[]{3, 2});
        System.out.println("Closest id: " + pairHeap.poll()[1]); // 2
    }
}
```

> **Java Gotchas:**
> 1. **Default is Min-Heap:** `new PriorityQueue<>()` is always a **Min-Heap**. For a Max-Heap, pass `(a, b) -> Integer.compare(b, a)` (or `Collections.reverseOrder()`).
> 2. **Never use `(a, b) -> b - a`:** If `b = Integer.MAX_VALUE` and `a = -1`, `b - a` overflows to a negative number and corrupts the heap! Always use `Integer.compare(b, a)`.
> 3. **Iterating a `PriorityQueue` is NOT sorted:** Doing `for (int x : minHeap)` prints the raw internal heap array, NOT sorted order! You must repeatedly call `poll()` to get elements in sorted order.
> 4. **Never mutate a key's priority while it's inside the heap:** The heap will NOT re-percolate automatically. Remove it first, update it, and re-insert it (or push a new copy).

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| `peek()` | $O(1)$ | $O(1)$ | Direct array lookup at root |
| `push()` / `offer()` | $O(\log n)$ | $O(1)$ amortized | Percolates up at most $h = \log_2 n$ levels |
| `pop()` / `poll()` | $O(\log n)$ | $O(1)$ | Percolates down at most $h = \log_2 n$ levels |
| `remove(Object o)` in `PriorityQueue` | $O(n)$ | $O(1)$ | Linear scan to find `o`, then $O(\log n)$ sift |

### Closing Notes

- **Why swap with the SMALLER child on pop?** In a Min-Heap, if a node has children `16` and `17`, promoting `17` would violate `parent <= child` (`17 > 16`). Promoting the smaller child `16` guarantees `16 <= 17`!
- **Top-K Pattern:** To find the **$K$ largest** elements, use a **Min-Heap of size $K$** (evict the smallest whenever `size > K`). To find the **$K$ smallest** elements, use a **Max-Heap of size $K$** (evict the largest whenever `size > K`). It feels backwards at first, so practice it until it clicks!
- **Avoid `pq.remove(obj)` inside tight loops:** Removing an arbitrary element from Java's `PriorityQueue` takes $O(n)$ time. If you need $O(\log n)$ arbitrary deletion, use a `TreeMap` or lazy deletion!

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | K Closest Points to Origin | Medium | [NeetCode](https://neetcode.io/problems/k-closest-points-to-origin) | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin/) |
| [ ] | Kth Largest Element in an Array | Medium | [NeetCode](https://neetcode.io/problems/kth-largest-element-in-an-array) | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| [ ] | Task Scheduler | Medium | [NeetCode](https://neetcode.io/problems/task-scheduling) | [LeetCode 621](https://leetcode.com/problems/task-scheduler/) |
| [ ] | Merge K Sorted Lists | Hard | [NeetCode](https://neetcode.io/problems/merge-k-sorted-linked-lists) | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists/) |

### Hints

<details>
<summary>Hint: K Closest Points to Origin</summary>

Compare squared distances `x*x + y*y` (no need for `Math.sqrt`!). Maintain a **Max-Heap of size `k`** ordered by squared distance; whenever `maxHeap.size() > k`, `poll()` the farthest point.
- **Target Complexity:** Time $O(n \log k)$, Space $O(k)$.

</details>

<details>
<summary>Hint: Kth Largest Element in an Array</summary>

Maintain a **Min-Heap of size `k`**. Push each element; if `minHeap.size() > k`, `poll()`. After the loop, `minHeap.peek()` is the $k$-th largest!
- **Target Complexity:** Time $O(n \log k)$, Space $O(k)$.

</details>

<details>
<summary>Hint: Task Scheduler</summary>

Count task frequencies and push them into a **Max-Heap** (always execute the most frequent available task first). Use a `Queue<int[]>` storing `{remainingCount, availableTime}` to hold cooling-down tasks until `time == availableTime`.
- **Target Complexity:** Time $O(n \log 26) = O(n)$, Space $O(1)$ (at most 26 letters).

</details>

<details>
<summary>Hint: Merge K Sorted Lists</summary>

Push the head node of every non-empty list into a **Min-Heap** ordered by `node.val`. Repeatedly `poll()` the smallest node, attach it to your merged list, and if `node.next != null`, `offer(node.next)`.
- **Target Complexity:** Time $O(N \log k)$ (where $N$ = total nodes, $k$ = number of lists), Space $O(k)$.

</details>
