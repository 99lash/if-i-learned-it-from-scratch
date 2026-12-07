# 11. Merge Sort

> **Course:** DSA for Beginners > **Section:** Sorting | **Prev:** [10. Insertion Sort](./10-insertion-sort.md) | **Next:** [12. Quick Sort](./12-quick-sort.md)

---

## Video Resource

- **Video:** [Merge Sort Algorithm Explained (Abdul Bari / MyCodeSchool)](https://www.youtube.com/results?search_query=mycodeschool+merge+sort+algorithm) — Step-by-step trace of the divide-and-conquer split and two-pointer merge.
- **Visualizer:** [VisuAlgo Sorting Visualizer (Merge Sort)](https://visualgo.net/en/sorting) — Select **MER** to watch subarrays split and merge back in sorted order.

---

## Detailed Explanation

### Intuition & Mental Model

**Merge Sort** is the quintessential **Divide and Conquer** algorithm. Instead of trying to sort a huge array all at once in $O(n^2)$ time, it follows three simple steps:

1. **Divide**: Split the array in half at `mid = left + (right - left) / 2`.
2. **Conquer**: Recursively sort the left half and the right half. (Base case: a subarray of size 0 or 1 is already sorted!)
3. **Combine (Merge)**: Merge the two sorted halves into one sorted array using **two pointers** in $O(n)$ time.

The magic is in the **Merge** step: combining two already-sorted arrays is effortless—just compare their front elements, take the smaller one, and advance that pointer.

### Visualization: Split & Merge Tree

```text
                       [38, 27, 43, 3, 9, 82, 10]
                       /                        \
            [38, 27, 43, 3]                  [9, 82, 10]        <- DIVIDE
            /             \                  /         \
       [38, 27]         [43, 3]          [9, 82]      [10]
       /      \         /     \          /     \        |
     [38]    [27]     [43]    [3]      [9]    [82]    [10]      <- BASE CASES
       \      /         \     /          \     /        |
       [27, 38]         [3, 43]          [9, 82]      [10]      <- MERGE
            \             /                  \         /
            [3, 27, 38, 43]                  [9, 10, 82]
                       \                        /
                       [3, 9, 10, 27, 38, 43, 82]               <- SORTED!
```

### Why is it Always $O(n \log n)$?

Look at the tree above:
- **Height of the tree**: Every split divides the array size by 2, so there are $\log_2 n$ levels.
- **Work per level**: Across every single level, all the subarrays combined contain exactly $n$ elements, so merging an entire level takes $O(n)$ work.
- **Total work**: $(\text{number of levels}) \times (\text{work per level}) = O(\log n) \times O(n) = O(n \log n)$.

Unlike Quick Sort or Insertion Sort, Merge Sort does the exact same amount of splitting regardless of whether the input is sorted, reversed, or random—guaranteeing **$O(n \log n)$ even in the worst case**.

---

### Java Implementation

```java
public class MergeSort {

    public static void mergeSort(int[] arr) {
        if (arr == null || arr.length <= 1) {
            return;
        }
        // Allocate ONE reusable auxiliary buffer of size n (avoids O(n log n) GC allocations)
        int[] temp = new int[arr.length];
        sort(arr, temp, 0, arr.length - 1);
    }

    private static void sort(int[] arr, int[] temp, int left, int right) {
        if (left >= right) {
            return; // Base case: 0 or 1 element
        }
        int mid = left + (right - left) / 2;
        sort(arr, temp, left, mid);
        sort(arr, temp, mid + 1, right);
        merge(arr, temp, left, mid, right);
    }

    private static void merge(int[] arr, int[] temp, int left, int mid, int right) {
        // Copy both halves into temp
        for (int i = left; i <= right; i++) {
            temp[i] = arr[i];
        }

        int i = left;      // Pointer for left half  [left..mid]
        int j = mid + 1;   // Pointer for right half [mid+1..right]
        int k = left;      // Write pointer for arr

        while (i <= mid && j <= right) {
            // Use '<=' (not '<') to preserve STABILITY!
            if (temp[i] <= temp[j]) {
                arr[k++] = temp[i++];
            } else {
                arr[k++] = temp[j++];
            }
        }

        // Copy any remaining elements from left half
        // (Remaining right-half elements are already in place in arr!)
        while (i <= mid) {
            arr[k++] = temp[i++];
        }
    }
}
```

#### Java Gotchas & Engineering Tips
- **Single `temp` buffer**: Allocating `new int[...]` inside every `merge()` call creates $O(n)$ tiny arrays on the heap and pressures the Garbage Collector. Allocating one `int[] temp = new int[arr.length]` up front keeps space strictly $O(n)$ and runs significantly faster.
- **Stability**: Notice `if (temp[i] <= temp[j])`. When two elements are equal, taking from the **left** half first guarantees their original order is preserved.
- **Linked Lists**: Merge Sort is the **best** sorting algorithm for linked lists (`LeetCode 148`) because merging linked lists requires **$O(1)$ extra node space** (just pointer rewiring, no `temp` array) and doesn't need random index access!

---

### Time & Space Complexity

| Case | Time Complexity | Space Complexity | Why? |
| :--- | :--- | :--- | :--- |
| **Best Case** | $O(n \log n)$ | $O(n)$ | Always splits $\log n$ levels and merges $n$ elements per level. |
| **Average Case** | $O(n \log n)$ | $O(n)$ | Same divide-and-conquer recurrence: $T(n) = 2T(n/2) + O(n)$. |
| **Worst Case** | $O(n \log n)$ | $O(n)$ | Guaranteed $O(n \log n)$—immune to adversarial inputs. Auxiliary array takes $O(n)$ space (plus $O(\log n)$ call stack). |

---

### Closing Notes

- **Guaranteed $O(n \log n)$ + Stable**: Choose Merge Sort whenever you need guaranteed worst-case performance or stability (e.g., sorting objects by multiple keys).
- **Trade-off is $O(n)$ extra space**: On arrays, Merge Sort is **not** in-place—it requires an $O(n)$ temporary buffer.
- **Divide & Conquer unlocks harder problems**: The merge step can count **inversions** (pairs where $i < j$ and `arr[i] > arr[j]`) in $O(n \log n)$ instead of $O(n^2)$.
- **External sorting**: When data is too large to fit in RAM (e.g., sorting a 100 GB file on disk), Merge Sort is used because it reads data sequentially in chunks and merges them.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Sort an Array | Medium | — | [LeetCode 912](https://leetcode.com/problems/sort-an-array/) |
| [ ] | Merge Sorted Array | Easy | — | [LeetCode 88](https://leetcode.com/problems/merge-sorted-array/) |
| [ ] | Sort List | Medium | — | [LeetCode 148](https://leetcode.com/problems/sort-list/) |
| [ ] | Merge k Sorted Lists | Hard | [NeetCode](https://neetcode.io/problems/merge-k-sorted-linked-lists) | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists/) |
| [ ] | Count Inversions | Medium | — | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1) |

### Hints

<details>
<summary>Hint: Sort an Array</summary>

- **Approach**: Implement Merge Sort with a single reusable `temp` array. Unlike unrandomized Quick Sort, Merge Sort passes all adversarial test cases without TLE.
- **Target Complexity**: Time $O(n \log n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Merge Sorted Array</summary>

- **Approach**: Since `nums1` has extra trailing zeros at the end, merge from **back to front** (`p1 = m - 1`, `p2 = n - 1`, `write = m + n - 1`). Placing the larger element at `write` avoids overwriting unprocessed elements in `nums1` and achieves $O(1)$ extra space!
- **Target Complexity**: Time $O(m + n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Sort List</summary>

- **Approach**: Apply Merge Sort on a singly linked list! Find the middle using fast/slow pointers, split the list by setting `midPrev.next = null`, recursively sort both halves, and merge the two sorted lists with a dummy head.
- **Target Complexity**: Time $O(n \log n)$, Space $O(\log n)$ recursion stack.

</details>

<details>
<summary>Hint: Merge k Sorted Lists</summary>

- **Approach**: Apply divide-and-conquer just like Merge Sort! Pair up the $k$ lists and merge each pair, reducing $k \to k/2 \to k/4 \to \dots \to 1$ in $\log k$ rounds. (Alternatively, use a Min-Heap of size $k$.)
- **Target Complexity**: Time $O(N \log k)$ where $N$ is total nodes, Space $O(\log k)$ recursive (or $O(1)$ iterative bottom-up).

</details>

<details>
<summary>Hint: Count Inversions</summary>

- **Approach**: During the Merge step of Merge Sort, whenever `temp[i] > temp[j]`, every remaining element in the left half (`temp[i..mid]`) is also greater than `temp[j]`. Add `(mid - i + 1)` to your `long` inversion counter!
- **Target Complexity**: Time $O(n \log n)$, Space $O(n)$.

</details>
