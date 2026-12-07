# 01. Kadane's Algorithm

> **Course:** Advanced Algorithms > **Section:** Arrays | **Prev:** [Beginners 34. Bit Operations](../../01-dsa-for-beginners/12-bit-manipulation/34-bit-operations.md) | **Next:** [02. Sliding Window (Fixed)](./02-sliding-window-fixed.md)

## Video Resource

- **Video:** [NeetCode — Maximum Subarray (Kadane's Algorithm)](https://www.youtube.com/results?search_query=NeetCode+Maximum+Subarray+Kadane+Algorithm) (Free on YouTube)
- **Visualizer:** [Algorithm Visualizer — Kadane's Algorithm](https://algorithm-visualizer.org/) (Search "Kadane" or trace step-by-step on paper)

---

## Detailed Explanation

### The Intuition & Mental Model

Given an integer array `nums` (which may contain both positive and negative numbers), find the **contiguous subarray** (containing at least one element) that has the **largest sum**.

A brute-force approach checks every possible `(left, right)` pair in $O(n^2)$ time. Kadane's Algorithm solves this in a single $O(n)$ pass with $O(1)$ space using one simple greedy insight:

> **At every index `i`, ask one question:**
> *"Is it better to extend the previous subarray by adding `nums[i]`, or to abandon the previous subarray and start fresh at `nums[i]`?"*

If the running sum before `nums[i]` is **negative**, carrying it forward can only drag down `nums[i]` (and every future element). So we **reset** our running sum to `0` (equivalently, take `Math.max(nums[i], curSum + nums[i])`) and start a new subarray at `nums[i]`.

Think of it like a hiker collecting coins and paying tolls along a trail: if your net profit so far drops below zero, you would have been strictly better off starting your hike at the next mile marker with an empty wallet.

---

### Visualization Diagram

Trace on `nums = [4, -1, 2, -7, 3, 4]`:

```text
Index:     0     1     2     3     4     5
nums:    [ 4,   -1,    2,   -7,    3,    4 ]

i = 0:  curSum = max(4, 0 + 4)   =  4   | maxSum = 4   | window [0..0] -> [4]
i = 1:  curSum = max(-1, 4 - 1)  =  3   | maxSum = 4   | window [0..1] -> [4, -1]
i = 2:  curSum = max(2, 3 + 2)   =  5   | maxSum = 5   | window [0..2] -> [4, -1, 2]
i = 3:  curSum = max(-7, 5 - 7)  = -2   | maxSum = 5   | window [0..3] -> sum is negative!
i = 4:  curSum = max(3, -2 + 3)  =  3   | maxSum = 5   | RESET! start fresh at index 4 -> [3]
i = 5:  curSum = max(4, 3 + 4)   =  7   | maxSum = 7   | window [4..5] -> [3, 4]  <-- BEST!
```

```mermaid
flowchart LR
    A["curSum = 0, maxSum = nums[0]"] --> B["Read nums[i]"]
    B --> C{"curSum < 0 ?"}
    C -- "Yes (dead weight)" --> D["Reset: curSum = 0<br/>L = i"]
    C -- "No (helpful)" --> E["Keep current prefix"]
    D --> F["curSum += nums[i]"]
    E --> F
    F --> G{"curSum > maxSum ?"}
    G -- "Yes" --> H["Update maxSum = curSum<br/>bestL = L, bestR = i"]
    G -- "No" --> I["Next i"]
    H --> I
```

---

### Java Pattern Templates

#### 1. Standard Kadane's Algorithm (Maximum Sum Only)

```java
public class KadanesAlgorithm {

    public static int maxSubarraySum(int[] nums) {
        int maxSum = nums[0];
        int curSum = 0;

        for (int num : nums) {
            // If previous running sum is negative, discard it
            curSum = Math.max(curSum, 0);
            curSum += num;
            maxSum = Math.max(maxSum, curSum);
        }
        return maxSum;
    }
}
```

> **Alternative DP-style phrasing** (handles all-negative arrays naturally without worrying about reset order):
> ```java
> int maxSum = nums[0];
> int curSum = nums[0];
> for (int i = 1; i < nums.length; i++) {
>     curSum = Math.max(nums[i], curSum + nums[i]);
>     maxSum = Math.max(maxSum, curSum);
> }
> return maxSum;
> ```

#### 2. Tracking the Exact Subarray Indices `[bestL, bestR]` (Sliding Window View)

Kadane's Algorithm is actually a specialized sliding window where the left pointer `L` jumps to `R` whenever `curSum` drops below `0`:

```java
public class KadaneWithIndices {

    /**
     * Returns {bestL, bestR} (inclusive) of the maximum sum subarray.
     */
    public static int[] maxSubarrayIndices(int[] nums) {
        int maxSum = nums[0];
        int curSum = 0;
        int bestL = 0, bestR = 0;
        int L = 0;

        for (int R = 0; R < nums.length; R++) {
            if (curSum < 0) {
                curSum = 0;
                L = R; // Start a new subarray at R
            }
            curSum += nums[R];
            if (curSum > maxSum) {
                maxSum = curSum;
                bestL = L;
                bestR = R;
            }
        }
        return new int[]{bestL, bestR};
    }
}
```

#### Step-by-Step Trace (All-Negative Edge Case)

Suppose `nums = [-5, -2, -8, -1]`:
- Initialize `maxSum = nums[0] = -5`, `curSum = 0`, `L = 0`, `bestL = 0, bestR = 0`.
- `R = 0`: `curSum = 0` (not `< 0`), `curSum = -5`. `maxSum = -5`.
- `R = 1`: `curSum = -5 < 0` → reset `curSum = 0, L = 1`. `curSum = -2`. `-2 > -5` → `maxSum = -2, bestL = 1, bestR = 1`.
- `R = 2`: `curSum = -2 < 0` → reset `curSum = 0, L = 2`. `curSum = -8`. `maxSum` stays `-2`.
- `R = 3`: `curSum = -8 < 0` → reset `curSum = 0, L = 3`. `curSum = -1`. `-1 > -2` → `maxSum = -1, bestL = 3, bestR = 3`.
- Returns `maxSum = -1` at `[3, 3]`.

---

### Time & Space Complexity

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $O(n)$ | Single linear pass through the array; constant work per element. |
| **Space Complexity** | $O(1)$ | Only a few scalar variables (`curSum`, `maxSum`, and optional pointers). |

---

### Closing Notes

1. **Initialize `maxSum = nums[0]`, never `0`:** If every element in the array is negative (e.g., `[-3, -1, -4]`), initializing `maxSum = 0` would wrongly return `0` (an empty subarray) instead of `-1`.
2. **Reset *before* adding `nums[R]`:** If you reset `curSum` to `0` *after* updating `maxSum`, you still get the right sum, but resetting *before* adding makes tracking the left index `L = R` effortless and bug-free.
3. **Kadane's is 1D Dynamic Programming in disguise:** `dp[i] = max(nums[i], dp[i - 1] + nums[i])`. Because `dp[i]` only depends on `dp[i - 1]`, we compress the DP array down to a single variable `curSum`.
4. **Watch for overflow:** When array values can be large (e.g., $\pm 10^9$ with $n = 2 \cdot 10^5$, common on CSES/Codeforces), use `long` instead of `int` for `curSum` and `maxSum`.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Maximum Subarray | Medium | [NeetCode](https://neetcode.io/problems/maximum-subarray) | [LeetCode 53](https://leetcode.com/problems/maximum-subarray/) |
| [ ] | Maximum Sum Circular Subarray | Medium | [NeetCode](https://neetcode.io/problems/maximum-sum-circular-subarray) | [LeetCode 918](https://leetcode.com/problems/maximum-sum-circular-subarray/) |
| [ ] | Longest Turbulent Subarray | Medium | — | [LeetCode 978](https://leetcode.com/problems/longest-turbulent-subarray/) |
| [ ] | Maximum Subarray Sum | Medium | — | [CSES 1643](https://cses.fi/problemset/task/1643) |

### Hints

<details>
<summary>Hint: Maximum Subarray</summary>
Apply the standard Kadane's template directly. Maintain `curSum` (reset to `0` if negative before adding `nums[i]`) and `maxSum` (initialized to `nums[0]`).
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Maximum Sum Circular Subarray</summary>
A maximum circular subarray is either: (1) a normal non-wrapping subarray (standard Kadane's `maxSum`), OR (2) a wrapping subarray, which equals `totalSum - minSubarraySum`. Run both max-Kadane and min-Kadane in one pass. Watch out for the edge case where all elements are negative (`maxSum < 0`), in which case `totalSum - minSum == 0` (empty subarray) is invalid and you must return `maxSum`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Longest Turbulent Subarray</summary>
Use a Kadane-style sliding window with pointers `L` and `R`. Track the previous comparison sign (`<` or `>`). If the current pair `arr[R - 1]` vs `arr[R]` alternates sign, extend the window (`R++`); if the two elements are equal, jump `L = R`; if the sign repeats, jump `L = R - 1`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Maximum Subarray Sum (CSES 1643)</summary>
Classic Kadane's Algorithm, but `n` is up to $2 \cdot 10^5$ and values are up to $\pm 10^9$. Make sure to use `long` in Java for `curSum` and `maxSum` to prevent 32-bit integer overflow.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>
