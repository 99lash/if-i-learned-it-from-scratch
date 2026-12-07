# 12. Quick Sort

> **Course:** DSA for Beginners > **Section:** Sorting | **Prev:** [11. Merge Sort](./11-merge-sort.md) | **Next:** [13. Bucket Sort](./13-bucket-sort.md)

---

## Video Resource

- **Video:** [Quick Sort Algorithm Explained (MyCodeSchool / Abdul Bari)](https://www.youtube.com/results?search_query=mycodeschool+quicksort+algorithm+partition) — Clear walkthrough of partitioning, recursion, and why randomized pivot prevents $O(n^2)$.
- **Visualizer:** [VisuAlgo Sorting Visualizer (Quick Sort)](https://visualgo.net/en/sorting) — Select **QUI** (and **R-Q** for Randomized Quick Sort) to see partitioning live.

---

## Detailed Explanation

### Intuition & Mental Model

Like Merge Sort, **Quick Sort** uses **Divide and Conquer**, except it does all the hard work **before** recursing instead of after:

1. **Choose a Pivot**: Pick an element from the subarray (e.g., the last element, middle element, or a random element).
2. **Partition**: Rearrange the subarray **in-place** so that:
   - All elements $\le \text{pivot}$ are on the **left**.
   - All elements $> \text{pivot}$ are on the **right**.
   - The pivot lands in its **final sorted position**!
3. **Recurse**: Recursively Quick Sort the left side and the right side. (No merge step needed!)

### Visualization: Lomuto Partition Scheme

Let's partition `[4, 7, 2, 6, 1, 5]` with `pivot = 5` (last element).
We keep a write pointer `p = left` marking the boundary of elements $\le \text{pivot}$:

```text
Array: [ 4, 7, 2, 6, 1, | 5 ]     pivot = 5, p = 0
         ^
i = 0: arr[0] = 4 <= 5 -> swap(arr[0], arr[p=0]), p++  => [ 4, 7, 2, 6, 1, 5 ]  (p=1)
i = 1: arr[1] = 7 >  5 -> skip                         => [ 4, 7, 2, 6, 1, 5 ]  (p=1)
i = 2: arr[2] = 2 <= 5 -> swap(arr[2], arr[p=1]), p++  => [ 4, 2, 7, 6, 1, 5 ]  (p=2)
i = 3: arr[3] = 6 >  5 -> skip                         => [ 4, 2, 7, 6, 1, 5 ]  (p=2)
i = 4: arr[4] = 1 <= 5 -> swap(arr[4], arr[p=2]), p++  => [ 4, 2, 1, 6, 7, 5 ]  (p=3)

Final step: swap pivot (arr[5]) with arr[p=3]:
       [ 4, 2, 1, | 5 |, 7, 6 ]
         <= 5     pivot   > 5
```

`5` is now at index `3`—its **exact final sorted position**! Now we recurse on `[4, 2, 1]` and `[7, 6]`.

### Lomuto vs. Hoare Partition & Pivot Choice

- **Lomuto Partition** (shown above): Very easy to write and memorize. However, if all elements are equal (e.g., `[5, 5, 5, 5, 5]`), Lomuto produces unbalanced splits ($n-1$ and $0$) and degrades to $O(n^2)$!
- **Hoare Partition**: Uses two pointers moving inward from both ends (`i` from left, `j` from right), swapping elements on the wrong side of the pivot. It does ~3x fewer swaps than Lomuto and handles duplicate elements much better.
- **Why Randomize the Pivot?** If you always pick the last element and the input is already sorted (`[1, 2, 3, 4, 5]`), every partition splits into sizes $n-1$ and $0$, giving $O(n^2)$ time! Picking a **random pivot** (or median-of-three) makes worst-case $O(n^2)$ astronomically unlikely.

```text
  Balanced Pivot (Average: O(n log n))        Bad Pivot (Worst: O(n^2))
              [n]                                      [n]
            /     \                                   /   \
         [n/2]   [n/2]                              [n-1]  [0]
         /   \   /   \                              /
       [n/4] ...   [n/4]                         [n-2]
       Height = log n                            Height = n
```

---

### Java Implementation

```java
import java.util.Random;

public class QuickSort {
    private static final Random RAND = new Random();

    public static void quickSort(int[] arr) {
        if (arr == null || arr.length <= 1) {
            return;
        }
        sort(arr, 0, arr.length - 1);
    }

    private static void sort(int[] arr, int left, int right) {
        if (left >= right) {
            return;
        }
        int pivotIndex = partitionLomuto(arr, left, right);
        sort(arr, left, pivotIndex - 1);
        sort(arr, pivotIndex + 1, right);
    }

    // Randomized Lomuto Partition
    private static int partitionLomuto(int[] arr, int left, int right) {
        // Pick a random pivot and move it to arr[right]
        int randomIdx = left + RAND.nextInt(right - left + 1);
        swap(arr, randomIdx, right);

        int pivot = arr[right];
        int p = left; // Boundary for elements <= pivot

        for (int i = left; i < right; i++) {
            if (arr[i] <= pivot) {
                swap(arr, i, p);
                p++;
            }
        }
        // Place pivot in its final sorted position
        swap(arr, p, right);
        return p;
    }

    private static void swap(int[] arr, int i, int j) {
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }
}
```

#### Bonus: 3-Way Partition (Dutch National Flag)
When arrays have **many duplicate values**, standard Lomuto still degrades to $O(n^2)$. A **3-way partition** divides the array into `< pivot`, `== pivot`, and `> pivot` in one pass (this is also the exact solution to **Sort Colors**, LeetCode 75!).

---

### Time & Space Complexity

| Case | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Best Case** | $O(n \log n)$ | $O(\log n)$ | Pivot splits array evenly every time; $O(\log n)$ recursion stack. |
| **Average Case** | $O(n \log n)$ | $O(\log n)$ | Randomized pivot guarantees expected $O(n \log n)$ with tiny constants. |
| **Worst Case** | $O(n^2)$ | $O(n)$ | Unbalanced partitions (e.g., already sorted with fixed pivot, or all duplicates in Lomuto). |

---

### Closing Notes

- **In-place & cache-friendly**: Quick Sort doesn't allocate an $O(n)$ temporary array like Merge Sort, making it faster in practice on primitive arrays (which is why Java's `Arrays.sort(int[])` uses Dual-Pivot Quicksort).
- **Unstable**: Swapping non-adjacent elements across the pivot can reorder equal elements. If you need stability, use Merge Sort (or `Arrays.sort(Object[])` / TimSort).
- **QuickSelect ($O(n)$ average)**: The exact same `partition()` function solves "Find the $k$-th largest/smallest element" in **$O(n)$ average time** by recursing into only *one* side of the pivot!
- **Always randomize your pivot** in interviews and coding contests to avoid $O(n^2)$ traps on sorted inputs.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Kth Largest Element in an Array | Medium | [NeetCode](https://neetcode.io/problems/kth-largest-element-in-an-array) | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| [ ] | Sort Colors | Medium | — | [LeetCode 75](https://leetcode.com/problems/sort-colors/) |
| [ ] | K Closest Points to Origin | Medium | [NeetCode](https://neetcode.io/problems/k-closest-points-to-origin) | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin/) |
| [ ] | Sort an Array | Medium | — | [LeetCode 912](https://leetcode.com/problems/sort-an-array/) |
| [ ] | Quicksort 1 - Partition | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/quicksort1/problem) |

### Hints

<details>
<summary>Hint: Kth Largest Element in an Array</summary>

- **Approach**: Use **QuickSelect** (Quick Sort's partition step). The $k$-th largest element belongs at index `target = n - k`. Partition the array: if `pivotIdx == target`, return it; otherwise recurse ONLY on the side containing `target`. (Note: use 3-way partition or a Min-Heap of size $k$ if there are many duplicates.)
- **Target Complexity**: Time $O(n)$ average (QuickSelect) or $O(n \log k)$ (Min-Heap), Space $O(1)$ / $O(k)$.

</details>

<details>
<summary>Hint: Sort Colors</summary>

- **Approach**: This is the **3-Way Partition (Dutch National Flag)** problem with `pivot = 1`. Maintain `low` (boundary of 0s), `mid` (current), and `high` (boundary of 2s). If `nums[mid] == 0`, swap with `low` and increment both; if `1`, increment `mid`; if `2`, swap with `high` and decrement `high` (do NOT increment `mid` yet!).
- **Target Complexity**: Time $O(n)$ single pass, Space $O(1)$.

</details>

<details>
<summary>Hint: K Closest Points to Origin</summary>

- **Approach**: Compare points by squared Euclidean distance `x*x + y*y` (no `Math.sqrt` needed!). Use QuickSelect to partition the first $k$ closest points to the left side of the array, or use a Max-Heap of size $k$.
- **Target Complexity**: Time $O(n)$ average with QuickSelect, Space $O(1)$.

</details>

<details>
<summary>Hint: Sort an Array</summary>

- **Approach**: If solving with Quick Sort, standard Lomuto will TLE on the all-duplicates test case! Use **Randomized 3-Way Quick Sort** (Dutch National Flag partition) so duplicate elements are skipped in one shot.
- **Target Complexity**: Time $O(n \log n)$ expected, Space $O(\log n)$.

</details>

<details>
<summary>Hint: Quicksort 1 - Partition</summary>

- **Approach**: Partition the array around `pivot = arr[0]` into elements `< pivot`, `== pivot`, and `> pivot`. Great warm-up for understanding partitioning mechanics.
- **Target Complexity**: Time $O(n)$, Space $O(n)$ (or $O(1)$ in-place).

</details>
