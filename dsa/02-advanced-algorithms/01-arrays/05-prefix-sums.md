# 05. Prefix Sums

> **Course:** Advanced Algorithms > **Section:** Arrays | **Prev:** [04. Two Pointers](./04-two-pointers.md) | **Next:** [06. Fast and Slow Pointers](../02-linked-lists/06-fast-and-slow-pointers.md)

## Video Resource

- **Video:** [NeetCode — Subarray Sum Equals K (Prefix Sums + HashMap)](https://www.youtube.com/results?search_query=NeetCode+Subarray+Sum+Equals+K+Prefix+Sum) (Free on YouTube)
- **Visualizer:** [Algorithm Visualizer — Prefix Sum](https://algorithm-visualizer.org/)

---

## Detailed Explanation

### The Intuition & Mental Model

Suppose you have an immutable array `nums` and must answer $Q$ queries of the form:
> *"What is the sum of elements from index `L` to `R` inclusive?"*

Summing `nums[L..R]` on every query takes $O(n)$ per query, or $O(n \cdot Q)$ total. If $n = 10^5$ and $Q = 10^5$, that's $10^{10}$ operations (Time Limit Exceeded).

A **Prefix Sum** array precomputes the cumulative sum from the start of the array up to every index in $O(n)$ time. Using a **1-indexed padding** (`prefix[0] = 0`, where `prefix[i + 1] = nums[0] + ... + nums[i]`):

$$\text{rangeSum}(L, R) = \text{prefix}[R + 1] - \text{prefix}[L]$$

Any range sum query now takes **$O(1)$** time!

#### Extension 1: 2D Prefix Sums (Matrix Region Queries)

For a 2D matrix, define `pre[r + 1][c + 1]` as the sum of the rectangle from `(0, 0)` to `(r, c)`. By the **Principle of Inclusion-Exclusion**:
- **Build:** `pre[r+1][c+1] = matrix[r][c] + pre[r][c+1] + pre[r+1][c] - pre[r][c]`
- **Query `(r1, c1)` to `(r2, c2)`:** `pre[r2+1][c2+1] - pre[r1][c2+1] - pre[r2+1][c1] + pre[r1][c1]`

#### Extension 2: Prefix Sum + HashMap (Subarray Sum Equals `k`)

When an array contains **negative numbers**, Sliding Window fails because the sum is not monotonic. Instead, rewrite the condition:

$$\text{sum}(L..R) = k \iff \text{prefix}[R + 1] - \text{prefix}[L] = k \iff \text{prefix}[L] = \text{prefix}[R + 1] - k$$

As we scan `R` from left to right maintaining `curSum = prefix[R + 1]`, we simply ask a `HashMap<Integer, Integer>` (mapping `prefixSum -> frequency`):
*"How many earlier prefixes had sum equal to `curSum - k`?"*

---

### Visualization Diagram

#### 1D Prefix Sum Array (with `prefix[0] = 0` sentinel)

```text
Index:        0    1    2    3    4
nums:       [ 2,  -1,   3,  -3,   4 ]

Index:        0    1    2    3    4    5
prefix:     [ 0,   2,   1,   4,   1,   5 ]
                   ^              ^
                   |              |
Query sum(1..3) = prefix[4] - prefix[1] = 1 - 2 = -1
Check: nums[1] + nums[2] + nums[3] = (-1) + 3 + (-3) = -1
```

#### 2D Inclusion-Exclusion Diagram

```text
  (0,0)        c1         c2
    +----------+----------+
    |  + Add   |  - Sub   |   <-- pre[r1][c1] was subtracted twice,
    | (overlap)|  (top)   |       so add it back once!
 r1 +----------+----------+
    |  - Sub   |  TARGET  |
    |  (left)  | (r1..r2, |
 r2 +----------+  c1..c2) +
```

```mermaid
flowchart LR
    A["curSum = 0<br/>map = {0: 1}"] --> B["For each num in nums"]
    B --> C["curSum += num"]
    C --> D["count += map.getOrDefault(curSum - k, 0)"]
    D --> E["map.merge(curSum, 1, Integer::sum)"]
    E --> B
```

---

### Java Pattern Templates

#### 1. 1D Prefix Sum (Range Sum Query)

```java
public class PrefixSum1D {
    private final int[] prefix;

    public PrefixSum1D(int[] nums) {
        prefix = new int[nums.length + 1];
        for (int i = 0; i < nums.length; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }

    // Inclusive range [left, right] in O(1)
    public int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
}
```

#### 2. 2D Prefix Sum (Matrix Region Query)

```java
public class PrefixSum2D {
    private final int[][] pre;

    public PrefixSum2D(int[][] matrix) {
        int rows = matrix.length;
        int cols = matrix[0].length;
        pre = new int[rows + 1][cols + 1];

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                pre[r + 1][c + 1] = matrix[r][c]
                        + pre[r][c + 1]
                        + pre[r + 1][c]
                        - pre[r][c];
            }
        }
    }

    // Inclusive rectangle (r1, c1) to (r2, c2) in O(1)
    public int sumRegion(int r1, int c1, int r2, int c2) {
        return pre[r2 + 1][c2 + 1]
                - pre[r1][c2 + 1]
                - pre[r2 + 1][c1]
                + pre[r1][c1];
    }
}
```

#### 3. Prefix Sum + HashMap (`Subarray Sum Equals K`)

```java
import java.util.HashMap;
import java.util.Map;

public class SubarraySumEqualsK {

    public static int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> prefixCount = new HashMap<>();
        prefixCount.put(0, 1); // Base case: empty prefix has sum 0

        int curSum = 0;
        int count = 0;

        for (int num : nums) {
            curSum += num;
            count += prefixCount.getOrDefault(curSum - k, 0);
            prefixCount.put(curSum, prefixCount.getOrDefault(curSum, 0) + 1);
        }
        return count;
    }
}
```

---

### Time & Space Complexity

| Variant | Build Time | Query Time | Space Complexity |
| :--- | :---: | :---: | :---: |
| **1D Prefix Sum** | $O(n)$ | $O(1)$ | $O(n)$ |
| **2D Prefix Sum** | $O(R \cdot C)$ | $O(1)$ | $O(R \cdot C)$ |
| **Prefix Sum + HashMap** | $O(n)$ total | — | $O(n)$ |

---

### Closing Notes

1. **Always allocate `n + 1` (or `(R + 1) x (C + 1)`) with a leading `0`:** This sentinel eliminates every `if (left == 0)` boundary branch in both 1D and 2D prefix sums.
2. **Seed the HashMap with `{0: 1}`:** In *Subarray Sum Equals K*, if a valid subarray starts at index `0`, then `curSum - k == 0`. Without `prefixCount.put(0, 1)`, you will miss every subarray starting at index `0`.
3. **Immutable vs. Mutable:** Prefix sums shine when the array is **static** (no updates). If elements are updated frequently between queries, updating a prefix sum takes $O(n)$—use a **Segment Tree** or **Fenwick Tree (BIT)** instead ($O(\log n)$ update & query).
4. **Use `long[]` when sums can overflow `int`:** Whenever `n` is up to $10^5$ and values are up to $10^9$ (like CSES), store prefix sums in `long[]`.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Range Sum Query - Immutable | Easy | [NeetCode](https://neetcode.io/problems/range-sum-query-immutable) | [LeetCode 303](https://leetcode.com/problems/range-sum-query-immutable/) |
| [ ] | Range Sum Query 2D - Immutable | Medium | [NeetCode](https://neetcode.io/problems/range-sum-query-2d-immutable) | [LeetCode 304](https://leetcode.com/problems/range-sum-query-2d-immutable/) |
| [ ] | Find Pivot Index | Easy | — | [LeetCode 724](https://leetcode.com/problems/find-pivot-index/) |
| [ ] | Subarray Sum Equals K | Medium | [NeetCode](https://neetcode.io/problems/subarray-sum-equals-k) | [LeetCode 560](https://leetcode.com/problems/subarray-sum-equals-k/) |
| [ ] | Static Range Sum Queries | Easy | — | [CSES 1646](https://cses.fi/problemset/task/1646) |

### Hints

<details>
<summary>Hint: Range Sum Query - Immutable</summary>
Precompute `prefix` of length `n + 1` in the constructor so `sumRange(left, right)` is simply `prefix[right + 1] - prefix[left]`.
<br><b>Target:</b> Build $O(n)$, Query $O(1)$, Space $O(n)$.
</details>

<details>
<summary>Hint: Range Sum Query 2D - Immutable</summary>
Build an `(R + 1) x (C + 1)` 2D prefix sum table using inclusion-exclusion. Answer each `sumRegion` query in $O(1)$ with 4 array lookups.
<br><b>Target:</b> Build $O(R \cdot C)$, Query $O(1)$, Space $O(R \cdot C)$.
</details>

<details>
<summary>Hint: Find Pivot Index</summary>
Compute `totalSum` first. Then scan left-to-right maintaining `leftSum`. At index `i`, `rightSum = totalSum - leftSum - nums[i]`. Return `i` as soon as `leftSum == rightSum`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Subarray Sum Equals K</summary>
Use the Prefix Sum + HashMap template. Seed the map with `(0, 1)`, accumulate `curSum`, add `map.getOrDefault(curSum - k, 0)` to your answer, and then increment `curSum`'s count in the map. Make sure to query *before* inserting `curSum` (crucial when `k == 0`).
<br><b>Target:</b> Time $O(n)$, Space $O(n)$.
</details>

<details>
<summary>Hint: Static Range Sum Queries (CSES 1646)</summary>
Classic 1D prefix sums on 1-indexed input queries `[a, b]`. Remember to use `long[]` for the prefix array and `BufferedReader` / `StringBuilder` for fast I/O in Java.
<br><b>Target:</b> Build $O(n)$, Query $O(1)$, Space $O(n)$.
</details>
