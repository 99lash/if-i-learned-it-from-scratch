# 02. Sliding Window (Fixed Size)

> **Course:** Advanced Algorithms > **Section:** Arrays | **Prev:** [01. Kadane's Algorithm](./01-kadanes-algorithm.md) | **Next:** [03. Sliding Window (Variable)](./03-sliding-window-variable.md)

## Video Resource

- **Video:** [NeetCode — Sliding Window Technique (Contains Duplicate II & Fixed Window)](https://www.youtube.com/results?search_query=NeetCode+Contains+Duplicate+II+Sliding+Window) (Free on YouTube)
- **Visualizer:** [Algorithm Visualizer — Sliding Window](https://algorithm-visualizer.org/)

---

## Detailed Explanation

### The Intuition & Mental Model

Suppose you are asked a question about **every contiguous subarray (or substring) of a fixed length `k`** — for example:
- *"Find the maximum sum of any subarray of size `k`."*
- *"Are there two equal elements within distance `k` of each other?"*
- *"Find all starting indices of anagrams of pattern `p` (length `k`) inside string `s`."*

A naive nested-loop solution recomputes the window from scratch at every index, taking $O(n \cdot k)$ time.

The **Fixed-Size Sliding Window** eliminates redundant work by noticing that two adjacent windows of size `k` share **$k - 1$ overlapping elements**:

> **To slide the window one step to the right:**
> 1. **Add** the incoming element `nums[R]` entering on the right.
> 2. **Remove** the outgoing element `nums[L]` leaving on the left (once window size exceeds `k`).

Each element is added once and removed at most once, turning $O(n \cdot k)$ into $O(n)$.

---

### Visualization Diagram

Sliding a window of size `k = 3` across `nums = [2, 1, 5, 1, 3, 2]` to find the maximum sum:

```text
nums:   [ 2,  1,  5,  1,  3,  2 ]
          ^       ^
          L       R
Window 1: [2, 1, 5]           sum = 8   (best = 8)

Slide right -> drop nums[0]=2, add nums[3]=1:
          [ 2, | 1,  5,  1 |, 3,  2 ]
                 L       R
Window 2: [1, 5, 1]           sum = 8 - 2 + 1 = 7   (best = 8)

Slide right -> drop nums[1]=1, add nums[4]=3:
          [ 2,  1, | 5,  1,  3 |, 2 ]
                     L       R
Window 3: [5, 1, 3]           sum = 7 - 1 + 3 = 9   (best = 9)  <-- BEST!

Slide right -> drop nums[2]=5, add nums[5]=2:
          [ 2,  1,  5, | 1,  3,  2 |]
                         L       R
Window 4: [1, 3, 2]           sum = 9 - 5 + 2 = 6   (best = 9)
```

```mermaid
flowchart LR
    A["Initialize L = 0, windowState"] --> B["Loop R = 0 to n - 1"]
    B --> C["Expand: add nums[R] to windowState"]
    C --> D{"Window size > k ?<br/>(R - L + 1 > k)"}
    D -- "Yes" --> E["Shrink: remove nums[L]<br/>L++"]
    D -- "No" --> F{"Window size == k ?<br/>(R - L + 1 == k)"}
    E --> F
    F -- "Yes" --> G["Record / update answer"]
    F -- "No" --> B
    G --> B
```

---

### Java Pattern Templates

#### 1. Fixed Window Sum / Aggregate Template

```java
public class FixedSlidingWindow {

    public static int maxSumSubarrayOfSizeK(int[] nums, int k) {
        if (nums.length < k) {
            throw new IllegalArgumentException("Array length must be >= k");
        }

        int windowSum = 0;
        int maxSum = Integer.MIN_VALUE;
        int L = 0;

        for (int R = 0; R < nums.length; R++) {
            // 1. Add incoming element
            windowSum += nums[R];

            // 2. If window exceeds size k, remove outgoing element
            if (R - L + 1 > k) {
                windowSum -= nums[L];
                L++;
            }

            // 3. Once window has exact size k, evaluate answer
            if (R - L + 1 == k) {
                maxSum = Math.max(maxSum, windowSum);
            }
        }
        return maxSum;
    }
}
```

#### 2. Fixed Window with HashSet (Duplicate Check Within Size `k`)

```java
import java.util.HashSet;
import java.util.Set;

public class FixedWindowSet {

    // Returns true if any window of size <= k contains duplicate elements
    public static boolean containsNearbyDuplicate(int[] nums, int k) {
        Set<Integer> window = new HashSet<>();
        int L = 0;

        for (int R = 0; R < nums.length; R++) {
            // Keep window size <= k (distance between indices <= k)
            if (R - L > k) {
                window.remove(nums[L]);
                L++;
            }
            // add() returns false if nums[R] is already in the window
            if (!window.add(nums[R])) {
                return true;
            }
        }
        return false;
    }
}
```

#### Step-by-Step Trace (`containsNearbyDuplicate([1, 2, 3, 1], k = 3)`)

| `R` | `nums[R]` | `R - L > k`? | `window` before `add` | `window.add(nums[R])` | `L` |
| :-: | :-: | :-: | :--- | :-: | :-: |
| 0 | 1 | `0 - 0 > 3` (No) | `{}` | `true` → `{1}` | 0 |
| 1 | 2 | `1 - 0 > 3` (No) | `{1}` | `true` → `{1, 2}` | 0 |
| 2 | 3 | `2 - 0 > 3` (No) | `{1, 2}` | `true` → `{1, 2, 3}` | 0 |
| 3 | 1 | `3 - 0 > 3` (No) | `{1, 2, 3}` | `false` → **return `true`** | 0 |

---

### Time & Space Complexity

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Brute Force** | $O(n \cdot k)$ | $O(1)$ | Re-scans `k` elements at each of the `n - k + 1` positions. |
| **Fixed Window (Sum/Count)** | $O(n)$ | $O(1)$ | Constant work per step; only scalar variables. |
| **Fixed Window (HashSet / Freq Map)** | $O(n)$ | $O(\min(k, |\Sigma|))$ | At most `k` elements (or alphabet size $|\Sigma|$ like 26) in the map/set. |

---

### Closing Notes

1. **Window length formula:** For inclusive bounds `[L, R]`, the number of elements is always `R - L + 1`. Memorize this to avoid off-by-one bugs!
2. **Distance vs. Size:** Watch problem wording carefully. *"Subarray of size `k`"* means `R - L + 1 == k`, whereas *"indices `i` and `j` with `|i - j| <= k`"* (like Contains Duplicate II) means a window of up to **`k + 1` elements** (`R - L <= k`).
3. **Frequency array optimization:** For fixed-window string problems on lowercase English letters (e.g., anagrams / permutations), use `int[26]` instead of `HashMap<Character, Integer>` for much cleaner and faster $O(1)$ character updates.
4. **Never forget to shrink before/after updating:** When using a `HashSet`, shrink *before* checking for duplicates so you don't falsely collide with an expired element.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Contains Duplicate II | Easy | [NeetCode](https://neetcode.io/problems/contains-duplicate-ii) | [LeetCode 219](https://leetcode.com/problems/contains-duplicate-ii/) |
| [ ] | Number of Sub-arrays of Size K and Average >= Threshold | Medium | — | [LeetCode 1343](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/) |
| [ ] | Permutation in String | Medium | [NeetCode](https://neetcode.io/problems/permutation-in-string) | [LeetCode 567](https://leetcode.com/problems/permutation-in-string/) |
| [ ] | Find All Anagrams in a String | Medium | — | [LeetCode 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) |
| [ ] | Max Sum Subarray of Size K | Easy | — | [GeeksforGeeks](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1) |

### Hints

<details>
<summary>Hint: Contains Duplicate II</summary>
Maintain a `HashSet<Integer>` representing the active window of indices within distance `k`. Whenever `R - L > k`, remove `nums[L]` and increment `L`. If `window.add(nums[R])` returns `false`, you found a duplicate within distance `k`.
<br><b>Target:</b> Time $O(n)$, Space $O(\min(n, k))$.
</details>

<details>
<summary>Hint: Number of Sub-arrays of Size K and Average >= Threshold</summary>
Avoid floating-point division! Instead of `windowSum / k >= threshold`, check `windowSum >= k * threshold`. Maintain a fixed-size sliding window of length `k` and increment your counter whenever the window reaches size `k` and satisfies the sum condition.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Permutation in String</summary>
A permutation of `s1` is a substring of `s2` of fixed length `s1.length()` with the exact same character frequencies. Maintain two `int[26]` frequency arrays (or one array + a `matches` counter out of 26) and slide a window of size `s1.length()` across `s2`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$ (fixed 26-letter alphabet).
</details>

<details>
<summary>Hint: Find All Anagrams in a String</summary>
Identical pattern to Permutation in String, except instead of returning `true` on the first match, record the left pointer `L` into a result list every time the window frequency array matches `p`'s frequency array.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$ (excluding output list).
</details>

<details>
<summary>Hint: Max Sum Subarray of Size K (GeeksforGeeks)</summary>
Use the exact fixed-window sum template above. Note that sums can exceed `Integer.MAX_VALUE` on some platforms, so use `long` for `windowSum` and `maxSum`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>
