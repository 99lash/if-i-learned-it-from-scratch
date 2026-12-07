# 11. Two Heaps

> **Course:** Advanced Algorithms > **Section:** Heaps | **Prev:** [10. Iterative DFS](../03-trees/10-iterative-dfs.md) | **Next:** [12. Subsets](../05-backtracking/12-subsets.md)

## Video Resource

- **Video:** [NeetCode — Find Median from Data Stream (Two Heaps Pattern)](https://www.youtube.com/results?search_query=NeetCode+Find+Median+from+Data+Stream+Two+Heaps) (Free on YouTube)
- **Visualizer:** [VisuAlgo — Binary Heap](https://visualgo.net/en/heap)

---

## Detailed Explanation

### The Intuition & Mental Model

Suppose numbers arrive one at a time in a continuous **data stream**, and at any moment you must report the **median** of all numbers seen so far.

- Keeping a sorted array takes $O(n)$ per insertion (shifting elements).
- Sorting on every query takes $O(n \log n)$ per query.

The **Two Heaps** pattern solves this with **$O(\log n)$ insertion** and **$O(1)$ median lookup**!

The key insight: **you don't need the entire dataset sorted — you only need instant access to the middle 1 or 2 elements.**

Split the numbers into two balanced halves:
1. **`small` (Max-Heap):** stores the **smaller half** of the numbers. Its root (`small.peek()`) is the **largest** element of the lower half.
2. **`large` (Min-Heap):** stores the **larger half** of the numbers. Its root (`large.peek()`) is the **smallest** element of the upper half.

#### Two Invariants We Maintain After Every Insert

1. **Order Invariant:** Every element in `small` $\le$ every element in `large` (equivalently, `small.peek() <= large.peek()`).
2. **Size Balance Invariant:** Their sizes differ by at most 1:
   `small.size() == large.size()` OR `small.size() == large.size() + 1` (if we favor `small` on odd counts).

With both invariants satisfied:
- If total count is **odd**: median is `small.peek()` in $O(1)$!
- If total count is **even**: median is `(small.peek() + large.peek()) / 2.0` in $O(1)$!

---

### Visualization Diagram

Stream: `[2, 7, 3, 5, 10, 4]` (sorted order would be `[2, 3, 4 | 5, 7, 10]`):

```text
      small (Max-Heap)               large (Min-Heap)
     Lower Half (<= 4)              Upper Half (>= 5)
     =================              =================
            [4]  <--- peek() --->  [5]
           /   \                  /   \
         [2]   [3]              [7]   [10]

Order check:  max(small) = 4  <=  5 = min(large)   (VALID!)
Size check:   |small| = 3     ==  3 = |large|      (BALANCED!)
Median (even): (4 + 5) / 2.0 = 4.5
```

```mermaid
flowchart TD
    A["addNum(num)"] --> B["Push num into small (Max-Heap)"]
    B --> C["Move small.poll() -> large (Min-Heap)<br/>(guarantees Order Invariant)"]
    C --> D{"large.size() > small.size() ?"}
    D -- "Yes" --> E["Move large.poll() -> small<br/>(guarantees Balance Invariant)"]
    D -- "No" --> F["Done!"]
    E --> F
```

> Notice how clean that 3-step `addNum` flow is! Pushing to `small`, immediately spilling `small.poll()` to `large`, and rebalancing if `large` gets bigger than `small` handles **every** ordering and size edge case in 5 lines with zero complex `if/else` branches.

---

### Java Pattern Template

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class MedianFinder {
    // Max-heap for the smaller half
    private final PriorityQueue<Integer> small;
    // Min-heap for the larger half
    private final PriorityQueue<Integer> large;

    public MedianFinder() {
        // Use Comparator.reverseOrder() instead of (a, b) -> b - a to avoid integer overflow!
        this.small = new PriorityQueue<>(Comparator.reverseOrder());
        this.large = new PriorityQueue<>();
    }

    // O(log n)
    public void addNum(int num) {
        // 1. Always insert into small first
        small.offer(num);
        // 2. Ensure every element in small <= every element in large
        large.offer(small.poll());
        // 3. Maintain size invariant: small.size() >= large.size() (by at most 1)
        if (large.size() > small.size()) {
            small.offer(large.poll());
        }
    }

    // O(1)
    public double findMedian() {
        if (small.size() > large.size()) {
            return small.peek();
        }
        return ((long) small.peek() + (long) large.peek()) / 2.0;
    }
}
```

#### Step-by-Step Trace (`addNum` for `5, 2, 10, 4`)

| Action | `small` (Max-Heap) | `large` (Min-Heap) | `findMedian()` |
| :--- | :--- | :--- | :---: |
| `addNum(5)` | `[5]` → poll `5` to `large` → rebalance → `[5]` | `[]` | `5.0` |
| `addNum(2)` | `[5, 2]` → poll `5` to `large` → `[2]` | `[5]` | `(2 + 5) / 2.0 = 3.5` |
| `addNum(10)` | `[10, 2]` → poll `10` to `large` → `[2]`, `large=[5, 10]` → rebalance → `[5, 2]` | `[10]` | `5.0` |
| `addNum(4)` | `[5, 4, 2]` → poll `5` to `large` → `[4, 2]` | `[5, 10]` | `(4 + 5) / 2.0 = 4.5` |

---

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Explanation |
| :--- | :---: | :---: | :--- |
| **`addNum(num)`** | $O(\log n)$ | $O(1)$ per call | At most 3 heap pushes/polls (`offer`/`poll`), each $O(\log n)$. |
| **`findMedian()`** | $O(1)$ | $O(1)$ | Reads `peek()` from one or both heaps. |
| **Total Space** | — | $O(n)$ | All $n$ elements from the stream are stored across the two heaps. |

---

### Closing Notes

1. **Avoid `(a, b) -> b - a` in Java `PriorityQueue`:** If `a = Integer.MIN_VALUE` and `b = 1`, `b - a` overflows 32-bit `int` and silently breaks heap ordering! Always use `Comparator.reverseOrder()` or `(a, b) -> Integer.compare(b, a)`.
2. **Cast to `long` before averaging:** `(small.peek() + large.peek()) / 2.0` can overflow `int` if both values are near `Integer.MAX_VALUE` (crucial in *Sliding Window Median*). Cast to `long` or `double` first.
3. **Lazy Deletion for Sliding Window Median:** Standard `PriorityQueue.remove(Object)` is $O(n)$. To remove expired elements in $O(\log n)$ amortized, track deleted values in a `HashMap<Integer, Integer> delayed` and prune them only when they surface at `peek()` (or use two `TreeSet`s of indices).
4. **Beyond Medians:** The Two Heaps pattern also solves **Maximize Capital (IPO)** — one min-heap sorted by required capital unlocks affordable projects into a max-heap sorted by profit!

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Find Median from Data Stream | Hard | [NeetCode](https://neetcode.io/problems/find-median-in-a-data-stream) | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream/) |
| [ ] | Sliding Window Median | Hard | — | [LeetCode 480](https://leetcode.com/problems/sliding-window-median/) |
| [ ] | IPO | Hard | [NeetCode](https://neetcode.io/problems/ipo) | [LeetCode 502](https://leetcode.com/problems/ipo/) |
| [ ] | Find the Running Median | Hard | — | [HackerRank](https://www.hackerrank.com/challenges/find-the-running-median/problem) |

### Hints

<details>
<summary>Hint: Find Median from Data Stream</summary>
Implement the exact Two Heaps `MedianFinder` template above with `small` (max-heap) and `large` (min-heap).
<br><b>Target:</b> `addNum` $O(\log n)$, `findMedian` $O(1)$, Space $O(n)$.
</details>

<details>
<summary>Hint: Sliding Window Median</summary>
Maintain two heaps (`small` and `large`) with **lazy deletion** (`HashMap<Integer, Integer> delayed`) and logical size counters (`smallSize`, `largeSize`). Whenever an element slides out of the window, mark it in `delayed`, decrement its heap's logical size, rebalance, and prune any delayed elements sitting at the top of either heap. Watch for `int` overflow when averaging!
<br><b>Target:</b> Time $O(n \log k)$, Space $O(n)$.
</details>

<details>
<summary>Hint: IPO</summary>
Use two heaps with different keys: a **min-heap** `minCapital` storing all `(capital, profit)` pairs ordered by `capital`, and a **max-heap** `maxProfit` storing profits of currently affordable projects. Repeat `k` times: move every project with `capital <= w` from `minCapital` into `maxProfit`; if `maxProfit` is empty, break; otherwise add `maxProfit.poll()` to `w`.
<br><b>Target:</b> Time $O(n \log n + k \log n)$, Space $O(n)$.
</details>

<details>
<summary>Hint: Find the Running Median (HackerRank)</summary>
Identical to Find Median from Data Stream: insert each number into the Two Heaps structure and format the resulting median to 1 decimal place (`String.format("%.1f", median)`).
<br><b>Target:</b> Time $O(n \log n)$, Space $O(n)$.
</details>
