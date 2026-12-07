# 02. Static Arrays

> **Course:** DSA for Beginners > **Section:** Arrays | **Prev:** [01. RAM](./01-ram.md) | **Next:** [03. Dynamic Arrays](./03-dynamic-arrays.md)

## Video Resource

- **Video:** [Static Arrays — Data Structures Easy to Advanced (William Fiset on YouTube)](https://www.youtube.com/results?search_query=William+Fiset+Static+and+Dynamic+Arrays) — Crystal-clear explanation of fixed-capacity arrays, indexing, and why middle insertions cost $O(n)$.
- **Visualizer:** [VisuAlgo — Array / List Operations](https://visualgo.net/en/list) — Interactive step-by-step animation of array access, insertion, and shifting.

## Detailed Explanation

### What Is a Static Array?

A **static array** is a fixed-size, contiguous block of memory allocated once at creation time. In Java, standard arrays like `int[] arr = new int[5];` are static arrays—once allocated with capacity `5`, their length **cannot grow or shrink**.

Why distinguish between **capacity** and **length** (logical size)?
- **Capacity (`arr.length`)**: Total number of slots allocated in RAM.
- **Length (`size`)**: Number of *meaningful* elements currently stored (`0 <= size <= capacity`).

```
Capacity = 6, Logical Length (size) = 4

Index:     0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
Values: |  4  |  5  |  6  |  7  |  _  |  _  |
        +-----+-----+-----+-----+-----+-----+
                                  ^
                                 size = 4 (next free slot)
```

### Core Operations & Shifting Intuition

#### 1. Reading & Writing by Index — $O(1)$
Because elements are contiguous in RAM, reading `arr[i]` or overwriting `arr[i] = val` jumps straight to the memory address.

#### 2. Traversing — $O(n)$
Visiting every element from `0` to `size - 1` touches each slot once.

#### 3. Inserting / Deleting at the End — $O(1)$
If there is still free capacity (`size < capacity`), inserting at the end simply writes to `arr[size]` and increments `size`. Deleting from the end simply decrements `size` (and optionally clears the slot). **No elements need to move.**

#### 4. Inserting / Deleting at the Middle (or Beginning) — $O(n)$
Arrays must stay **contiguous**—no holes allowed in the middle!

- **Insert `99` at index `1`:** We must shift elements at indices `3 -> 4`, `2 -> 3`, `1 -> 2` **right-to-left** (so we don't overwrite values before moving them!), then write `arr[1] = 99`.

```
Before insert(1, 99):
Index:    0     1     2     3     4     5
        [ 4 ] [ 5 ] [ 6 ] [ 7 ] [ _ ] [ _ ]   size = 4
                \     \     \
                 \     \     \   shift right (start from end!)
                  v     v     v
        [ 4 ] [ 99] [ 5 ] [ 6 ] [ 7 ] [ _ ]   size = 5
```

- **Delete at index `1`:** We shift elements at indices `2 -> 1`, `3 -> 2`, `4 -> 3` **left-to-right** to close the gap, then decrement `size`.

```
Before removeAt(1):
Index:    0     1     2     3     4     5
        [ 4 ] [ 99] [ 5 ] [ 6 ] [ 7 ] [ _ ]   size = 5
                   /     /     /
                  /     /     /  shift left (start from index + 1)
                 v     v     v
        [ 4 ] [ 5 ] [ 6 ] [ 7 ] [ _ ] [ _ ]   size = 4
```

In the worst case (inserting or deleting at index `0`), all $n$ elements must shift $\implies$ **$O(n)$**.

### Java Implementation (From Scratch)

```java
public class StaticArray {
    private final int[] data;
    private int size;

    public StaticArray(int capacity) {
        this.data = new int[capacity];
        this.size = 0;
    }

    // O(1) — Read at index
    public int get(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
        return data[index];
    }

    // O(1) — Insert at end (if space remains)
    public void insertEnd(int value) {
        if (size == data.length) {
            throw new IllegalStateException("Static array is full!");
        }
        data[size] = value;
        size++;
    }

    // O(1) — Remove from end
    public int removeEnd() {
        if (size == 0) {
            throw new IllegalStateException("Array is empty!");
        }
        int removed = data[size - 1];
        data[size - 1] = 0; // optional cleanup
        size--;
        return removed;
    }

    // O(n) — Insert at arbitrary index (shift right-to-left)
    public void insertMiddle(int index, int value) {
        if (size == data.length) {
            throw new IllegalStateException("Static array is full!");
        }
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("Index: " + index);
        }
        // Shift from the right end down to index
        for (int i = size - 1; i >= index; i--) {
            data[i + 1] = data[i];
        }
        data[index] = value;
        size++;
    }

    // O(n) — Remove at arbitrary index (shift left-to-right)
    public int removeMiddle(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index);
        }
        int removed = data[index];
        // Shift from index + 1 up to size - 1
        for (int i = index + 1; i < size; i++) {
            data[i - 1] = data[i];
        }
        data[size - 1] = 0;
        size--;
        return removed;
    }

    // O(n) — Traverse and print
    public void print() {
        for (int i = 0; i < size; i++) {
            System.out.print(data[i] + " ");
        }
        System.out.println();
    }
}
```

### Java Built-In Static Arrays & `Arrays` Utility

```java
import java.util.Arrays;

int[] nums = new int[5];            // Fixed capacity 5, all zeros
int[] preset = {10, 20, 30, 40};    // Shorthand literal
int n = preset.length;              // Property (no parentheses!), NOT .length()

Arrays.fill(nums, -1);              // O(n) fill with -1
Arrays.sort(preset);                // O(n log n) Dual-Pivot Quicksort for primitives
int[] copy = Arrays.copyOf(preset, preset.length); // O(n) copy
```

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| Read / Write `arr[i]` | $O(1)$ | $O(1)$ | Direct offset arithmetic |
| Traverse all elements | $O(n)$ | $O(1)$ | Visits every element once |
| Insert at end (if not full) | $O(1)$ | $O(1)$ | Write at `arr[size++]` |
| Remove from end | $O(1)$ | $O(1)$ | Decrement `size` |
| Insert at index `i` (beginning/middle) | $O(n)$ | $O(1)$ | Shifts up to $n$ elements right |
| Remove at index `i` (beginning/middle) | $O(n)$ | $O(1)$ | Shifts up to $n$ elements left |
| Search unsorted array | $O(n)$ | $O(1)$ | Must scan element by element |

### Closing Notes

- **Shift direction matters!** When inserting, shift **right-to-left** (`i = size - 1` down to `index`). When deleting, shift **left-to-right** (`i = index + 1` up to `size - 1`). Reversing the loop direction overwrites your own data!
- **In-place two-pointer trick:** In interview problems like *Remove Element* or *Remove Duplicates*, shifting on every deletion would be $O(n^2)$. Instead, maintain a **write pointer `k`** and overwrite in a single $O(n)$ pass!
- **Java gotcha:** `arr.length` is a field (no `()`), `str.length()` is a method, and `list.size()` is a method.
- **Limitation:** Static arrays cannot grow once full—which brings us directly to [03. Dynamic Arrays](./03-dynamic-arrays.md).

## Suggested Problems

Practice in-place array manipulation using read/write pointers to avoid $O(n^2)$ repeated shifting!

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Remove Duplicates from Sorted Array | Easy | [NeetCode](https://neetcode.io/problems/remove-duplicates-from-sorted-array) | [LeetCode #26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) |
| [ ] | Remove Element | Easy | [NeetCode](https://neetcode.io/problems/remove-element) | [LeetCode #27](https://leetcode.com/problems/remove-element/) |
| [ ] | Shuffle the Array | Easy | — | [LeetCode #1470](https://leetcode.com/problems/shuffle-the-array/) |
| [ ] | Arrays - DS (Reverse Array) | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/arrays-ds/problem) |

### Hints

<details>
<summary>Hint: Remove Duplicates from Sorted Array</summary>
Since the array is sorted, duplicates are adjacent. Keep a slow pointer `l = 1` pointing to the next slot for a unique value, and scan with `r` from `1` to `n - 1`. Whenever `nums[r] != nums[r - 1]`, write `nums[l++] = nums[r]`.  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>

<details>
<summary>Hint: Remove Element</summary>
Maintain a write pointer `k = 0`. Loop `i` from `0` to `n - 1`: whenever `nums[i] != val`, copy `nums[k++] = nums[i]`. Return `k`. No shifting required!  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>

<details>
<summary>Hint: Shuffle the Array</summary>
Create a result array of size `2 * n`. For each `i` from `0` to `n - 1`, place `nums[i]` at `2 * i` and `nums[i + n]` at `2 * i + 1`.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Arrays - DS (Reverse Array)</summary>
Use two pointers `left = 0` and `right = n - 1`, swapping `arr[left]` and `arr[right]` while moving inward until `left >= right`.  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>
