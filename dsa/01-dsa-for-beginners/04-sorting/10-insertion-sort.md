# 10. Insertion Sort

> **Course:** DSA for Beginners > **Section:** Sorting | **Prev:** [09. Fibonacci Sequence](../03-recursion/09-fibonacci-sequence.md) | **Next:** [11. Merge Sort](./11-merge-sort.md)

---

## Video Resource

- **Video:** [Insertion Sort Algorithm Explained (MyCodeSchool / Abdul Bari)](https://www.youtube.com/results?search_query=mycodeschool+insertion+sort+algorithm) — Clear step-by-step walkthrough of how the sorted prefix grows one element at a time.
- **Visualizer:** [VisuAlgo Sorting Visualizer (Insertion Sort)](https://visualgo.net/en/sorting) — Select **INS** to watch elements shift into their sorted positions.

---

## Detailed Explanation

### Intuition & Mental Model

Imagine sorting a hand of playing cards. You pick up cards one by one from the table. Your left hand always holds a **sorted** set of cards. When you pick up a new card, you scan right-to-left through your hand, shifting larger cards one slot to the right until you find the exact spot to **insert** the new card.

**Insertion Sort** works identically on an array:
- Treat the subarray `arr[0..0]` (just the first element) as already sorted.
- For each index `i` from `1` to `n - 1`:
  - Pick `key = arr[i]`.
  - Compare `key` with elements to its left (`j = i - 1` down to `0`).
  - While `arr[j] > key`, shift `arr[j]` one position to the right (`arr[j + 1] = arr[j]`).
  - Place `key` into the vacated slot `arr[j + 1]`.

### Visualization: Step-by-Step Trace

Sorting `[5, 2, 4, 6, 1, 3]`:

```text
Initial:   [ 5 | 2, 4, 6, 1, 3 ]    (sorted prefix | unsorted suffix)

i = 1 (key = 2):
  5 > 2 -> shift 5 right
  insert 2 at index 0
  Result:  [ 2, 5 | 4, 6, 1, 3 ]

i = 2 (key = 4):
  5 > 4 -> shift 5 right; 2 <= 4 -> stop
  insert 4 at index 1
  Result:  [ 2, 4, 5 | 6, 1, 3 ]

i = 3 (key = 6):
  5 <= 6 -> stop immediately! (0 shifts)
  Result:  [ 2, 4, 5, 6 | 1, 3 ]

i = 4 (key = 1):
  6, 5, 4, 2 all > 1 -> shift all right
  insert 1 at index 0
  Result:  [ 1, 2, 4, 5, 6 | 3 ]

i = 5 (key = 3):
  6, 5, 4 > 3 -> shift right; 2 <= 3 -> stop
  insert 3 at index 2
  Result:  [ 1, 2, 3, 4, 5, 6 ]     (DONE!)
```

### Key Properties: Stability & Adaptivity

1. **Stable**: A sorting algorithm is *stable* if equal elements keep their **original relative order**. In Insertion Sort, we only shift when `arr[j] > key` (strictly greater, **not** `>=`). Therefore, an equal element stops the shift and `key` is placed *after* it, preserving original order.
2. **In-Place**: It sorts directly inside the input array using $O(1)$ extra space.
3. **Adaptive (Best Case $O(n)$)**: If the array is already sorted (or nearly sorted), the inner `while` loop terminates immediately on every step, running in **$O(n)$** time! Because of this low overhead, real-world hybrid sorts like Java's **TimSort** and **Dual-Pivot Quicksort** switch to Insertion Sort for small subarrays (typically length $\le 32$ or $44$).

---

### Java Implementation

```java
public class InsertionSort {

    // In-place, stable Insertion Sort (shifting version - faster than repeated swaps)
    public static void insertionSort(int[] arr) {
        for (int i = 1; i < arr.length; i++) {
            int key = arr[i];
            int j = i - 1;

            // Shift elements strictly greater than key one position right
            while (j >= 0 && arr[j] > key) {
                arr[j + 1] = arr[j];
                j--;
            }
            arr[j + 1] = key;
        }
    }
}
```

#### Java Collections API Note
In production Java code, you rarely write sorting from scratch unless solving a custom algorithmic problem:
- `Arrays.sort(int[] a)` uses **Dual-Pivot Quicksort** ($O(n \log n)$ average, unstable, switches to Insertion Sort for small subarrays).
- `Arrays.sort(T[] a)` and `Collections.sort(List<T> list)` use **TimSort** (a hybrid of Merge Sort + Insertion Sort, $O(n \log n)$ worst-case, **stable**, $O(n)$ on already-sorted input).

---

### Time & Space Complexity

| Case | Time Complexity | Space Complexity | When does it happen? |
| :--- | :--- | :--- | :--- |
| **Best Case** | $O(n)$ | $O(1)$ | Array is already sorted (inner `while` runs 0 times per element). |
| **Average Case** | $O(n^2)$ | $O(1)$ | Random order (on average, each element shifts past half the sorted prefix). |
| **Worst Case** | $O(n^2)$ | $O(1)$ | Reverse-sorted array ($1 + 2 + \dots + (n - 1) = \frac{n(n-1)}{2}$ shifts). |

---

### Closing Notes

- **Shift, don't swap**: Shifting (`arr[j + 1] = arr[j]`) does 1 write per step instead of 3 writes per swap, making it noticeably faster in practice.
- **Strict inequality `>` preserves stability**: Changing `arr[j] > key` to `arr[j] >= key` breaks stability without improving speed.
- **Not obsolete**: Even though $O(n^2)$ is slow for large inputs ($n = 10^5$), Insertion Sort beats $O(n \log n)$ sorts on small arrays ($n \le 32$) and nearly-sorted data due to tiny constant factors and excellent CPU cache locality.
- **Online algorithm**: Insertion Sort can sort elements as they arrive one by one, without needing the full array up front.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Insertion Sort List | Medium | — | [LeetCode 147](https://leetcode.com/problems/insertion-sort-list/) |
| [ ] | Sort an Array | Medium | — | [LeetCode 912](https://leetcode.com/problems/sort-an-array/) |
| [ ] | Sort the People | Easy | — | [LeetCode 2418](https://leetcode.com/problems/sort-the-people/) |
| [ ] | Insertion Sort - Part 2 | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/insertionsort2/problem) |

### Hints

<details>
<summary>Hint: Insertion Sort List</summary>

- **Approach**: Maintain a `dummy` node at the start of the sorted list. For each `curr` node in the original list, if `curr.val >= prev.val` it is already in place (fast path!). Otherwise, scan from `dummy` to find the insertion spot and relink pointers.
- **Target Complexity**: Time $O(n^2)$ worst / $O(n)$ best, Space $O(1)$.

</details>

<details>
<summary>Hint: Sort an Array</summary>

- **Approach**: Try Insertion Sort first to see why $O(n^2)$ hits Time Limit Exceeded (TLE) when $n = 5 \times 10^4$. Then revisit this exact problem after learning Merge Sort / Quick Sort in the next two lessons!
- **Target Complexity**: $O(n \log n)$ needed to pass all test cases.

</details>

<details>
<summary>Hint: Sort the People</summary>

- **Approach**: With $n \le 1000$, you can practice writing Insertion Sort directly in descending order by `heights[i]`, shifting both `heights` and `names` in lockstep (or pair indices and use `Arrays.sort`).
- **Target Complexity**: Time $O(n^2)$ with Insertion Sort (passes easily for $n \le 1000$) or $O(n \log n)$ with built-in sort, Space $O(1)$ / $O(n)$.

</details>

<details>
<summary>Hint: Insertion Sort - Part 2</summary>

- **Approach**: Standard Insertion Sort on `arr[1..n-1]`, printing the full array state after each outer loop iteration `i`.
- **Target Complexity**: Time $O(n^2)$, Space $O(1)$.

</details>
