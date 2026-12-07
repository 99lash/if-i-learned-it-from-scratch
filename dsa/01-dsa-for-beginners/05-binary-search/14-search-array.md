# 14. Search Array

> **Course:** DSA for Beginners > **Section:** Binary Search | **Prev:** [13. Bucket Sort](../04-sorting/13-bucket-sort.md) | **Next:** [15. Search Range](./15-search-range.md)

---

## Video Resource

- **Video:** [Binary Search Algorithm Explained (NeetCode / MyCodeSchool)](https://www.youtube.com/results?search_query=neetcode+binary+search+algorithm+explained) — Clear visual walkthrough of halving the search space and avoiding off-by-one bugs.
- **Visualizer:** [USFCA Binary Search Visualizer](https://www.cs.usfca.edu/~galles/visualization/Search.html) — Compare Linear Search vs. Binary Search side-by-side on a sorted array.

---

## Detailed Explanation

### Intuition & Mental Model

Imagine looking up a word in a 1,000-page dictionary. You don't flip page 1, page 2, page 3... ($O(n)$ linear search). You open straight to the **middle** (page 500):
- If your word comes *after* page 500, you throw away pages `1..500` instantly.
- If your word comes *before* page 500, you throw away pages `500..1000` instantly.

That is **Binary Search**. Because the array is **sorted**, checking a single middle element lets us eliminate **half** of the remaining search space every single step!

How fast is halving?
- $n = 1{,}000 \implies$ at most **10** checks ($\log_2 1000 \approx 10$)
- $n = 1{,}000{,}000 \implies$ at most **20** checks
- $n = 1{,}000{,}000{,}000 \implies$ at most **30** checks!

### Visualization: Tracing Binary Search

Searching for `target = 23` in `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]`:

```text
Index:     0   1   2   3   4   5   6   7   8   9
Array:   [ 2,  5,  8, 12, 16, 23, 38, 56, 72, 91 ]

Step 1:   L=0                  M=4                R=9
          arr[4] = 16 < 23  -->  discard [0..4], set L = M + 1 = 5

Step 2:                        L=5     M=7        R=9
          arr[7] = 56 > 23  -->  discard [7..9], set R = M - 1 = 6

Step 3:                        L=5 M=5 R=6
          arr[5] = 23 == 23 -->  FOUND at index 5!
```

### The Loop Invariant (How to Never Write an Infinite Loop)

Every bug in Binary Search comes from mixing up boundary conventions. Pick **one** clear invariant and stick to it:
- **Closed interval `[left, right]`** (both endpoints are still valid candidates):
  - Initialize `left = 0`, `right = arr.length - 1`.
  - Loop condition: `while (left <= right)` (when `left == right`, there is still 1 candidate left to check!).
  - Compute `mid = left + (right - left) / 2`.
  - If `arr[mid] < target`: `mid` and everything left of it are too small $\implies$ `left = mid + 1`.
  - If `arr[mid] > target`: `mid` and everything right of it are too large $\implies$ `right = mid - 1`.
  - Because `left` strictly increases or `right` strictly decreases on every iteration, the loop is **guaranteed to terminate**.

---

### Java Implementation

#### 1. Classic Binary Search (From Scratch)

```java
public class BinarySearch {

    // Returns index of target in sorted array, or -1 if not found
    public static int binarySearch(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;

        while (left <= right) {
            // Avoids integer overflow when left + right > Integer.MAX_VALUE
            int mid = left + (right - left) / 2;

            if (arr[mid] == target) {
                return mid;
            } else if (arr[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return -1; // Target not present
    }
}
```

#### 2. Finding First Occurrence (Lower Bound)
What if the sorted array has **duplicates** (e.g., `[1, 2, 2, 2, 3]`) and you want the **leftmost** index of `2`? Don't stop immediately when `arr[mid] == target`—record `ans = mid` and keep searching left (`right = mid - 1`):

```java
public static int findFirst(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    int ans = -1;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            ans = mid;       // Candidate found, but check if an earlier one exists
            right = mid - 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return ans;
}
```

#### 3. Java Built-In API & Gotchas
- `Arrays.binarySearch(arr, target)` and `Collections.binarySearch(list, target)` are built into Java.
- **Gotcha 1 (Negative return value)**: If `target` is NOT found, `Arrays.binarySearch` does **not** return `-1`! It returns `-(insertionPoint) - 1`. To recover the index where `target` would be inserted, compute `int insertIdx = -(idx + 1)`.
- **Gotcha 2 (Duplicates)**: If the array contains duplicate values, `Arrays.binarySearch` makes **no guarantee** about *which* duplicate index it returns. Write your own lower/upper bound binary search when duplicates matter.
- **Gotcha 3 (Midpoint Overflow)**: Never write `(left + right) / 2` in Java! If `left = 1_500_000_000` and `right = 2_000_000_000`, `left + right` overflows signed 32-bit `int` into a negative number, causing an `ArrayIndexOutOfBoundsException`. Always use `left + (right - left) / 2` (or `(left + right) >>> 1`).

---

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Why? |
| :--- | :--- | :--- | :--- |
| **Iterative Binary Search** | $O(\log n)$ | $O(1)$ | Search space halves each step: $n \to n/2 \to n/4 \to \dots \to 1$. |
| **Recursive Binary Search** | $O(\log n)$ | $O(\log n)$ | Same number of steps, but uses $O(\log n)$ call stack frames. |

---

### Closing Notes

- **Precondition**: Classic binary search requires the array to be **sorted** (or have a monotonic property, which we generalize in the next lesson!).
- **Always use `left + (right - left) / 2`**: This famous bug lived inside Java's own `Arrays.binarySearch` for 9 years before it was fixed in JDK 6.
- **Iterative > Recursive**: Prefer iterative binary search in Java—it is just as clean and uses $O(1)$ space instead of $O(\log n)$.
- **2D Sorted Matrix Trick**: A sorted $m \times n$ matrix can be treated as a virtual 1D sorted array of length $m \cdot n$ using `row = mid / n` and `col = mid % n`!

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Binary Search | Easy | [NeetCode](https://neetcode.io/problems/binary-search) | [LeetCode 704](https://leetcode.com/problems/binary-search/) |
| [ ] | Search a 2D Matrix | Medium | [NeetCode](https://neetcode.io/problems/search-2d-matrix) | [LeetCode 74](https://leetcode.com/problems/search-a-2d-matrix/) |
| [ ] | Search Insert Position | Easy | — | [LeetCode 35](https://leetcode.com/problems/search-insert-position/) |
| [ ] | Find First and Last Position of Element in Sorted Array | Medium | — | [LeetCode 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) |

### Hints

<details>
<summary>Hint: Binary Search</summary>

- **Approach**: Direct application of the closed-interval `[left, right]` template with `while (left <= right)` and `mid = left + (right - left) / 2`.
- **Target Complexity**: Time $O(\log n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Search a 2D Matrix</summary>

- **Approach**: Since each row is sorted and the first element of each row is greater than the last element of the previous row, the entire matrix is one big sorted 1D array of size `rows * cols`. Binary search `left = 0`, `right = rows * cols - 1`, mapping `mid` to `matrix[mid / cols][mid % cols]`.
- **Target Complexity**: Time $O(\log(m \cdot n))$, Space $O(1)$.

</details>

<details>
<summary>Hint: Search Insert Position</summary>

- **Approach**: Run standard binary search. If `target` is not found, when the `while (left <= right)` loop exits, `left` is guaranteed to point to the exact insertion index!
- **Target Complexity**: Time $O(\log n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Find First and Last Position of Element in Sorted Array</summary>

- **Approach**: Run two binary searches: one to find the leftmost index (when `nums[mid] == target`, save `ans = mid` and move `right = mid - 1`) and one to find the rightmost index (save `ans = mid` and move `left = mid + 1`).
- **Target Complexity**: Time $O(\log n)$, Space $O(1)$.

</details>
