# 04. Two Pointers

> **Course:** Advanced Algorithms > **Section:** Arrays | **Prev:** [03. Sliding Window (Variable)](./03-sliding-window-variable.md) | **Next:** [05. Prefix Sums](./05-prefix-sums.md)

## Video Resource

- **Video:** [NeetCode — Two Pointers Pattern (Two Sum II & Container With Most Water)](https://www.youtube.com/results?search_query=NeetCode+Two+Sum+II+Two+Pointers) (Free on YouTube)
- **Visualizer:** [Algorithm Visualizer — Two Pointers](https://algorithm-visualizer.org/)

---

## Detailed Explanation

### The Intuition & Mental Model

The **Two Pointers** technique replaces an $O(n^2)$ nested loop with an $O(n)$ linear scan (and $O(1)$ extra space) by maintaining two indices that move in a coordinated way.

There are **two core variants** of Two Pointers on arrays and strings:

1. **Opposite-Direction Pointers (Converging `L` and `R`):**
   - Start `L = 0` at the beginning and `R = n - 1` at the end.
   - Used on **palindromes** (comparing mirrored characters) and **sorted arrays** (e.g., Two Sum II, 3Sum, Container With Most Water).
   - Because the array is sorted, comparing `nums[L] + nums[R]` against `target` lets us **eliminate an entire row or column** of candidate pairs in one step:
     - Sum too small? Move `L++` to increase the sum.
     - Sum too large? Move `R--` to decrease the sum.

2. **Same-Direction Pointers (Read / Write):**
   - Both `write` (slow) and `read` (fast) start at `0`.
   - `read` scans every element; `write` marks the boundary of the valid/compacted prefix.
   - Used for **in-place array filtering and deduplication** (e.g., Remove Duplicates from Sorted Array, Move Zeroes) in $O(1)$ space.

---

### Visualization Diagram

#### Variant 1: Opposite-Direction (`Two Sum II` on `nums = [1, 3, 4, 5, 7, 11]`, `target = 9`)

```text
Index:    0   1   2   3   4   5
nums:   [ 1,  3,  4,  5,  7, 11 ]
          L                   R     1 + 11 = 12 > 9  --> R-- (11 is too big even with smallest)

        [ 1,  3,  4,  5,  7, 11 ]
          L               R         1 +  7 =  8 < 9  --> L++ (1 is too small even with 7)

        [ 1,  3,  4,  5,  7, 11 ]
              L           R         3 +  7 = 10 > 9  --> R--

        [ 1,  3,  4,  5,  7, 11 ]
              L       R             3 +  5 =  8 < 9  --> L++

        [ 1,  3,  4,  5,  7, 11 ]
                  L   R             4 +  5 =  9 == 9 --> FOUND! (indices 2, 3)
```

#### Variant 2: Same-Direction Read/Write (In-Place Deduplication on `[1, 1, 2, 2, 3]`)

```text
Initial:  [ 1, 1, 2, 2, 3 ]   write = 1, read = 1
read=1:   nums[1] == nums[0] (dup) -> skip
read=2:   nums[2] != nums[1]       -> nums[write] = 2, write = 2  => [1, 2, 2, 2, 3]
read=3:   nums[3] == nums[2] (dup) -> skip
read=4:   nums[4] != nums[3]       -> nums[write] = 3, write = 3  => [1, 2, 3, 2, 3]
                                                                      ^^^^^^^ valid prefix (len = 3)
```

```mermaid
flowchart LR
    subgraph Opposite["Opposite-Direction (Sorted / Palindrome)"]
        O1["L = 0, R = n - 1"] --> O2{"L < R ?"}
        O2 -- "Yes" --> O3["Evaluate (L, R)<br/>Move L++ or R-- (or both)"]
        O3 --> O2
        O2 -- "No" --> O4["Done"]
    end

    subgraph SameDir["Same-Direction (In-Place Filter)"]
        S1["write = 0"] --> S2["for read = 0 to n - 1"]
        S2 --> S3{"Keep nums[read] ?"}
        S3 -- "Yes" --> S4["nums[write++] = nums[read]"]
        S3 -- "No" --> S2
        S4 --> S2
    end
```

---

### Java Pattern Templates

#### 1. Opposite-Direction: Sorted Two Sum

```java
public class OppositeTwoPointers {

    // Returns 0-indexed pair {L, R} such that nums[L] + nums[R] == target
    public static int[] twoSumSorted(int[] nums, int target) {
        int L = 0;
        int R = nums.length - 1;

        while (L < R) {
            int sum = nums[L] + nums[R];
            if (sum > target) {
                R--;
            } else if (sum < target) {
                L++;
            } else {
                return new int[]{L, R};
            }
        }
        return new int[]{-1, -1};
    }
}
```

#### 2. Opposite-Direction: Palindrome Check (Skipping Non-Alphanumeric)

```java
public class PalindromeTwoPointers {

    public static boolean isPalindrome(String s) {
        int L = 0;
        int R = s.length() - 1;

        while (L < R) {
            while (L < R && !Character.isLetterOrDigit(s.charAt(L))) {
                L++;
            }
            while (L < R && !Character.isLetterOrDigit(s.charAt(R))) {
                R--;
            }
            if (Character.toLowerCase(s.charAt(L)) != Character.toLowerCase(s.charAt(R))) {
                return false;
            }
            L++;
            R--;
        }
        return true;
    }
}
```

#### 3. Same-Direction: In-Place Deduplication (Allowing at Most `k` Duplicates)

```java
public class ReadWriteTwoPointers {

    // Removes duplicates in-place from sorted array, keeping at most k copies of each value.
    // Returns the new logical length.
    public static int removeDuplicatesAtMostK(int[] nums, int k) {
        int write = 0;

        for (int read = 0; read < nums.length; read++) {
            // Keep element if we haven't written k elements yet,
            // OR it differs from the element k positions behind write.
            if (write < k || nums[read] != nums[write - k]) {
                nums[write] = nums[read];
                write++;
            }
        }
        return write;
    }
}
```

---

### Time & Space Complexity

| Pattern | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Opposite-Direction** | $O(n)$ | $O(1)$ | Each iteration strictly shrinks `R - L` by at least 1. (If input must be sorted first, add $O(n \log n)$.) |
| **Same-Direction (Read/Write)** | $O(n)$ | $O(1)$ | `read` visits each element once; modifies the array in-place. |

---

### Closing Notes

1. **Always check `L < R` inside inner `while` loops:** When skipping spaces, punctuation, or duplicate values (like in Valid Palindrome or 3Sum), forgetting `L < R` in the inner loop causes `IndexOutOfBoundsException`.
2. **Greedy pointer movement proof:** In problems like *Container With Most Water*, always move the pointer at the **shorter** wall. Moving the taller wall can never increase the height (bounded by the shorter wall) while strictly decreasing the width.
3. **Avoid `L <= R` unless a single middle element matters:** For pairs of distinct indices (like Two Sum II), `L < R` ensures you never pair an element with itself.
4. **Same-direction `write` invariant:** At every step, `nums[0 .. write - 1]` is guaranteed to be the valid compacted result for everything `read` has inspected so far.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Valid Palindrome | Easy | [NeetCode](https://neetcode.io/problems/is-palindrome) | [LeetCode 125](https://leetcode.com/problems/valid-palindrome/) |
| [ ] | Two Sum II - Input Array Is Sorted | Medium | [NeetCode](https://neetcode.io/problems/two-integer-sum-ii) | [LeetCode 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) |
| [ ] | Container With Most Water | Medium | [NeetCode](https://neetcode.io/problems/max-water-container) | [LeetCode 11](https://leetcode.com/problems/container-with-most-water/) |
| [ ] | Trapping Rain Water | Hard | [NeetCode](https://neetcode.io/problems/trapping-rain-water) | [LeetCode 42](https://leetcode.com/problems/trapping-rain-water/) |
| [ ] | Remove Duplicates from Sorted Array II | Medium | — | [LeetCode 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) |

### Hints

<details>
<summary>Hint: Valid Palindrome</summary>
Place `L = 0` and `R = s.length() - 1`. Skip non-alphanumeric characters with `Character.isLetterOrDigit`, then compare lowercase characters. Return `false` on the first mismatch.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Two Sum II - Input Array Is Sorted</summary>
Start `L = 0` and `R = numbers.length - 1`. If `numbers[L] + numbers[R] > target`, decrement `R`; if `< target`, increment `L`. Remember this problem expects **1-indexed** output `{L + 1, R + 1}`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Container With Most Water</summary>
Start with the widest container (`L = 0, R = n - 1`). Compute `area = Math.min(height[L], height[R]) * (R - L)`. Then advance whichever pointer has the smaller height (`if (height[L] < height[R]) L++; else R--;`).
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Trapping Rain Water</summary>
Water above index `i` equals `min(maxLeft, maxRight) - height[i]`. Instead of $O(n)$ prefix/suffix max arrays, use two pointers `L` and `R` tracking `leftMax` and `rightMax`. Whichever of `leftMax` and `rightMax` is smaller is the guaranteed bottleneck—advance that side and accumulate trapped water.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Remove Duplicates from Sorted Array II</summary>
Use the same-direction read/write template with `k = 2`. Only write `nums[read]` to `nums[write++]` if `write < 2 || nums[read] != nums[write - 2]`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>
