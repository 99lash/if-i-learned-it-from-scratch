# 13. Bucket Sort

> **Course:** DSA for Beginners > **Section:** Sorting | **Prev:** [12. Quick Sort](./12-quick-sort.md) | **Next:** [14. Search Array](../05-binary-search/14-search-array.md)

---

## Video Resource

- **Video:** [Bucket Sort & Counting Sort Explained (NeetCode / Abdul Bari)](https://www.youtube.com/results?search_query=bucket+sort+counting+sort+algorithm+O(n)) — How non-comparison sorts break the $O(n \log n)$ barrier when values fall in a bounded range.
- **Visualizer:** [USFCA Counting & Bucket Sort Visualizer](https://www.cs.usfca.edu/~galles/visualization/BucketSort.html) — Watch elements get distributed into buckets and collected in sorted order.

---

## Detailed Explanation

### Intuition & Mental Model

Every **comparison-based** sorting algorithm (Insertion Sort, Merge Sort, Quick Sort, Heap Sort) has a mathematical lower bound of **$\Omega(n \log n)$** in the worst case. Why? Because comparing two elements only gives 1 bit of information, and distinguishing between $n!$ possible permutations requires at least $\log_2(n!) = \Omega(n \log n)$ comparisons.

**So how can Bucket Sort (and Counting Sort) run in $O(n)$ time?**
By **not comparing elements to each other**! Instead, when we know the input values fall within a **small, bounded range** (like `[0, 1, 2]`, exam scores `0..100`, or lowercase letters `'a'..'z'`), we create one **bucket** per possible value (or sub-range), drop each element directly into its bucket, and read the buckets back in order.

### Two Flavors of Bucket Sort in Interviews

1. **Counting / Frequency Buckets** (when values are integers in a small range `0..k`):
   - Create an `int[] counts = new int[k + 1]`.
   - Count how many times each value appears.
   - Overwrite the original array by repeating each value `counts[val]` times.
2. **Frequency-Indexed List Buckets** (e.g., *Top K Frequent Elements*):
   - Since no element can appear more than `n` times, create `List<Integer>[] buckets = new List[n + 1]` where `buckets[freq]` holds all elements that appeared `freq` times.
   - Walk `buckets` from `n` down to `1` to collect the top $k$ elements in **$O(n)$** time (beating $O(n \log n)$ sorting and $O(n \log k)$ heaps!).

### Visualization: Counting Bucket Sort

Sorting `[2, 1, 2, 0, 0, 2]` where every value is guaranteed to be in `{0, 1, 2}`:

```text
Input:  [ 2, 1, 2, 0, 0, 2 ]

Step 1: Count into buckets (index = value, entry = frequency)
        Bucket 0:  [ 2 ]   (two 0s)
        Bucket 1:  [ 1 ]   (one 1)
        Bucket 2:  [ 3 ]   (three 2s)

Step 2: Emit buckets in order 0 -> 1 -> 2
        Emit 0 x2 -> [ 0, 0, ... ]
        Emit 1 x1 -> [ 0, 0, 1, ... ]
        Emit 2 x3 -> [ 0, 0, 1, 2, 2, 2 ]   (SORTED in O(n)!)
```

---

### Java Implementation

#### 1. Counting Bucket Sort (Bounded Integer Range `0..maxVal`)

```java
public class BucketSort {

    // Sorts an array of integers in range [0, maxVal] in O(n + k) time
    public static void countingBucketSort(int[] arr, int maxVal) {
        int[] counts = new int[maxVal + 1];

        // 1. Count frequency of each value
        for (int num : arr) {
            counts[num]++;
        }

        // 2. Overwrite arr in sorted order
        int writeIdx = 0;
        for (int val = 0; val <= maxVal; val++) {
            for (int c = 0; c < counts[val]; c++) {
                arr[writeIdx++] = val;
            }
        }
    }
}
```

#### 2. Frequency-Indexed Buckets (Top K Frequent Elements Pattern)

```java
import java.util.*;

public class FrequencyBuckets {

    public static int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freqMap = new HashMap<>();
        for (int num : nums) {
            freqMap.put(num, freqMap.getOrDefault(num, 0) + 1);
        }

        // buckets[f] stores all numbers that appeared exactly f times
        @SuppressWarnings("unchecked")
        List<Integer>[] buckets = new ArrayList[nums.length + 1];
        for (Map.Entry<Integer, Integer> entry : freqMap.entrySet()) {
            int freq = entry.getValue();
            if (buckets[freq] == null) {
                buckets[freq] = new ArrayList<>();
            }
            buckets[freq].add(entry.getKey());
        }

        // Collect k elements starting from highest possible frequency
        int[] result = new int[k];
        int idx = 0;
        for (int freq = buckets.length - 1; freq >= 0 && idx < k; freq--) {
            if (buckets[freq] != null) {
                for (int num : buckets[freq]) {
                    result[idx++] = num;
                    if (idx == k) {
                        break;
                    }
                }
            }
        }
        return result;
    }
}
```

#### Java Gotchas
- **Generic array creation**: Java does not allow `new ArrayList<Integer>[n + 1]` directly (generic array creation error). Either use `List<List<Integer>>` or raw `new ArrayList[n + 1]` with `@SuppressWarnings("unchecked")`.
- **Negative numbers**: If values fall in `[-1000, 1000]`, shift every value by an `offset = -minVal` (so `counts[num - minVal]++`), then add `minVal` back when writing out.

---

### Time & Space Complexity

Let $n$ = number of elements and $k$ = range of values (number of buckets).

| Variant | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Counting Bucket Sort** | $O(n + k)$ | $O(k)$ | Linear $O(n)$ when $k = O(n)$; terrible if $k \gg n$ (e.g., sorting 5 numbers up to $10^9$). |
| **General Bucket Sort** (floats in $[0, 1)$) | $O(n + k)$ avg / $O(n^2)$ worst | $O(n + k)$ | Assumes uniform distribution; worst case happens if all elements land in one bucket. |
| **Frequency Buckets** | $O(n)$ | $O(n)$ | Frequencies are always bounded by `1..n`, guaranteeing strict $O(n)$ time! |

---

### Closing Notes

- **The $O(n)$ superpower requires a bounded range**: Bucket Sort is NOT a general replacement for Merge Sort or Quick Sort—only use it when the value range (or frequency range) is small.
- **Stability**: Simple overwrite counting sort (shown above) works on primitive values so stability doesn't matter; when sorting objects with satellite data, using `List<T>[] buckets` and appending in order makes Bucket Sort **stable**.
- **Spot the interview clue**: Whenever a problem says *"values are between 0 and 100"*, *"lowercase English letters"*, or *"return the $k$ most frequent elements in better than $O(n \log n)$"*, immediately think **Bucket Sort / Counting Sort**!
- **Sorting Summary**:
  - Small / nearly sorted $\rightarrow$ **Insertion Sort** ($O(n)$ best, stable, in-place)
  - Guaranteed $O(n \log n)$ / stability / linked lists $\rightarrow$ **Merge Sort** ($O(n)$ space)
  - Fastest general-purpose in-place array sort $\rightarrow$ **Quick Sort** ($O(n \log n)$ avg, unstable)
  - Bounded value or frequency range $\rightarrow$ **Bucket Sort** ($O(n + k)$)

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Sort Colors | Medium | — | [LeetCode 75](https://leetcode.com/problems/sort-colors/) |
| [ ] | Top K Frequent Elements | Medium | [NeetCode](https://neetcode.io/problems/top-k-elements-in-list) | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements/) |
| [ ] | Sort Characters By Frequency | Medium | — | [LeetCode 451](https://leetcode.com/problems/sort-characters-by-frequency/) |
| [ ] | Counting Sort 2 | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/countingsort2/problem) |

### Hints

<details>
<summary>Hint: Sort Colors</summary>

- **Approach**: Since values are strictly `{0, 1, 2}`, create `int[] counts = new int[3]`, count occurrences in pass 1, and overwrite `nums` in pass 2. (For a single-pass $O(1)$ follow-up, use the 3-way Dutch National Flag partition from Lesson 12.)
- **Target Complexity**: Time $O(n)$, Space $O(1)$ (bucket array has fixed size 3).

</details>

<details>
<summary>Hint: Top K Frequent Elements</summary>

- **Approach**: Build a `HashMap<Integer, Integer>` of frequencies, then place each number into `buckets[freq]` (where `buckets` has length `nums.length + 1`). Iterate `buckets` from highest index down to `1` and collect the first `k` elements.
- **Target Complexity**: Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Sort Characters By Frequency</summary>

- **Approach**: Count each character's frequency (using an `int[128]` ASCII array or `HashMap`), group characters into frequency buckets of size `s.length() + 1`, and append each character `freq` times into a `StringBuilder` from highest frequency down to `1`.
- **Target Complexity**: Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Counting Sort 2</summary>

- **Approach**: Input integers are guaranteed to be in `0..99`. Use a frequency array of size 100 and emit each value `counts[v]` times.
- **Target Complexity**: Time $O(n + 100) = O(n)$, Space $O(100) = O(1)$.

</details>
