# 14. Permutations

> **Course:** Advanced Algorithms > **Section:** Backtracking | **Prev:** [13. Combinations](./13-combinations.md) | **Next:** [15. Dijkstra's Algorithm](../06-graphs/15-dijkstras.md)

---

## Video Resource

- **Video:** [NeetCode — Permutations & Permutations II (Backtracking)](https://www.youtube.com/results?search_query=NeetCode+Permutations+Backtracking) (Free on YouTube)
- **Interactive Visualizer:** [Recursion Tree Visualizer — Permutations](https://recursion.vercel.app/)

---

## Detailed Explanation

### Intuition & Mental Model

In **subsets** and **combinations**, order did not matter (`[1, 2]` == `[2, 1]`). In **permutations**, **order is everything**: `[1, 2, 3]` and `[1, 3, 2]` are two completely different permutations.

For `n` distinct elements, how many permutations exist?
- For position 0, you have **$n$** choices.
- For position 1, you have **$n - 1$** remaining choices.
- ...
- For position $n - 1$, you have **$1$** choice.

Total permutations = $n \times (n - 1) \times \dots \times 1 = n!$ (factorial).

Because we can pick an element that appears *earlier* in the array than the previous choice (e.g., picking `1` after `2`), we **cannot** use a `start` index like we did in Combinations. Instead, every recursion level loops over **all** indices `0..n-1` and uses a mechanism to avoid reusing an element already in the current `path`.

There are two classic approaches:
1. **`boolean[] used` array** — tracks which indices are currently in `path`. Clean, preserves lexicographical order, and makes **Permutations II (with duplicates)** super clean.
2. **In-place Swapping** — divides the array into `[fixed prefix | remaining choices]` at index `start` and swaps `nums[start]` with `nums[i]` for `i = start..n-1`. Uses no extra `used[]` array or `path` list, though it does not preserve lexicographical order.

---

### Visualization: Permutation Decision Tree

For `nums = [1, 2, 3]`, there are $3! = 6$ leaves:

```
                              []
                /             |             \
              [1]            [2]            [3]           (3 choices)
            /     \        /     \        /     \
         [1,2]   [1,3]  [2,1]   [2,3]  [3,1]   [3,2]      (2 choices each)
           |       |      |       |      |       |
        [1,2,3] [1,3,2][2,1,3] [2,3,1][3,1,2] [3,2,1]     (1 choice each)
```

#### Comparing `boolean[] used` vs In-Place Swapping

```
Approach A: boolean[] used                  Approach B: In-Place Swap (start = 1)
nums = [1, 2, 3]                            nums = [1 | 2, 3]
path = [2], used = [F, T, F]                            ^start
Loop i = 0..2:                              Swap(start=1, i=1) -> [1, 2 | 3]
  i=0: !used[0] -> pick 1 -> [2, 1]         Swap(start=1, i=2) -> [1, 3 | 2]
  i=1:  used[1] -> skip                     (Swap back on backtrack!)
  i=2: !used[2] -> pick 3 -> [2, 3]
```

---

### Handling Duplicates (Permutations II)

Suppose `nums = [1, 1, 2]`. There are only $\frac{3!}{2!} = 3$ unique permutations: `[1, 1, 2]`, `[1, 2, 1]`, `[2, 1, 1]`.

1. **Sort `nums`** so duplicates are adjacent.
2. In the `boolean[] used` loop, skip `i` if:
   ```java
   if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) {
       continue;
   }
   ```
   **Why `!used[i - 1]`?**
   - If `used[i - 1]` is `true`, we are currently **inside** the branch that already picked the first `1`, so picking the second `1` is valid (building `[1, 1, ...]`).
   - If `used[i - 1]` is `false`, we **just backtracked** out of the branch that started with the first `1` at this exact level. Starting another branch with an identical `1` at the same level would generate duplicate permutations!

---

### Java Pattern Templates

#### Template 1: `boolean[] used` (Recommended — Clean & Handles Duplicates)

```java
import java.util.*;

public class PermutationsPattern {

    // Distinct elements
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        boolean[] used = new boolean[nums.length];
        backtrack(nums, used, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, boolean[] used,
                           List<Integer> path, List<List<Integer>> result) {
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;

            used[i] = true;
            path.add(nums[i]);

            backtrack(nums, used, path, result);

            path.remove(path.size() - 1); // Backtrack
            used[i] = false;
        }
    }

    // With duplicates (Permutations II)
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        boolean[] used = new boolean[nums.length];
        backtrackUnique(nums, used, new ArrayList<>(), result);
        return result;
    }

    private void backtrackUnique(int[] nums, boolean[] used,
                                 List<Integer> path, List<List<Integer>> result) {
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            // Skip duplicate at the same recursion level
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;

            used[i] = true;
            path.add(nums[i]);

            backtrackUnique(nums, used, path, result);

            path.remove(path.size() - 1);
            used[i] = false;
        }
    }
}
```

#### Template 2: In-Place Swapping (Distinct Elements)

```java
import java.util.*;

public class PermutationsSwap {

    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(0, nums, result);
        return result;
    }

    private void backtrack(int start, int[] nums, List<List<Integer>> result) {
        if (start == nums.length) {
            List<Integer> perm = new ArrayList<>(nums.length);
            for (int num : nums) perm.add(num);
            result.add(perm);
            return;
        }

        for (int i = start; i < nums.length; i++) {
            swap(nums, start, i);
            backtrack(start + 1, nums, result);
            swap(nums, start, i); // Backtrack: restore original order
        }
    }

    private void swap(int[] nums, int a, int b) {
        int tmp = nums[a];
        nums[a] = nums[b];
        nums[b] = tmp;
    }
}
```

---

### Time & Space Complexity

| Approach | Time Complexity | Auxiliary Space (excluding output) | Output Space |
|---|---|---|---|
| `boolean[] used` | $O(n \cdot n!)$ | $O(n)$ (`used` + `path` + call stack) | $O(n \cdot n!)$ |
| In-Place Swapping | $O(n \cdot n!)$ | $O(n)$ (call stack only) | $O(n \cdot n!)$ |

- **Why $O(n \cdot n!)$?** There are $n!$ leaves in the recursion tree, and at each leaf we copy `n` elements into `result`. (The internal nodes sum to $\sum_{k=0}^{n-1} \frac{n!}{(n-k)!} \approx e \cdot n!$, which is dominated by $n \cdot n!$.)

---

### Closing Notes

- **Subsets vs Combinations vs Permutations cheat sheet:**
  - **Subsets:** `for (i = start..n-1)`, record at every node, $O(n \cdot 2^n)$.
  - **Combinations:** `for (i = start..n-1)`, record when `path.size() == k`, $O(k \cdot \binom{n}{k})$.
  - **Permutations:** `for (i = 0..n-1)` + `boolean[] used`, record when `path.size() == n`, $O(n \cdot n!)$.
- **Never use `path.contains(nums[i])`:** Checking `List.contains` is $O(n)$ and breaks if `nums` has duplicate values. Always use `boolean[] used` (which is $O(1)$ and index-based).
- **Factorial explodes fast:** $10! = 3{,}628{,}800$ and $12! = 479{,}001{,}600$. Whenever you see input constraints like `n <= 8` or `n <= 10`, think **permutations / backtracking**!

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Permutations | Medium | [NeetCode](https://neetcode.io/problems/permutations) | [LeetCode 46](https://leetcode.com/problems/permutations/) |
| [ ] | Permutations II | Medium | [NeetCode](https://neetcode.io/problems/permutations-ii) | [LeetCode 47](https://leetcode.com/problems/permutations-ii/) |
| [ ] | N-Queens | Hard | [NeetCode](https://neetcode.io/problems/n-queens) | [LeetCode 51](https://leetcode.com/problems/n-queens/) |
| [ ] | Next Permutation | Medium | — | [LeetCode 31](https://leetcode.com/problems/next-permutation/) |
| [ ] | Creating Strings | Easy | — | [CSES 1622](https://cses.fi/problemset/task/1622) |

### Hints

<details>
<summary>Hint: Permutations</summary>

Use the `boolean[] used` backtracking template looping `i` from `0` to `nums.length - 1`. Skip `used[i]`, mark `used[i] = true`, add `nums[i]` to `path`, recurse, then undo both.
- **Target Complexity:** Time $O(n \cdot n!)$, Space $O(n)$ auxiliary.
</details>

<details>
<summary>Hint: Permutations II</summary>

Sort `nums` first. Add the single line `if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;` inside the loop so duplicate values at the same recursion depth are never chosen twice.
- **Target Complexity:** Time $O(n \cdot n!)$, Space $O(n)$ auxiliary.
</details>

<details>
<summary>Hint: N-Queens</summary>

Place one queen per row `r` from `0` to `n - 1` (so the column choices form a permutation of `0..n-1`!). Maintain three `boolean[]` sets in $O(1)$: `cols[c]`, `diag1[r - c + n]` (main diagonal), and `diag2[r + c]` (anti-diagonal).
- **Target Complexity:** Time $O(n!)$, Space $O(n^2)$ for the board.
</details>

<details>
<summary>Hint: Next Permutation</summary>

Do not generate all permutations! Scan from right to left to find the first index `i` where `nums[i] < nums[i + 1]` (the pivot). Swap `nums[i]` with the rightmost element `nums[j] > nums[i]`, then reverse the suffix `nums[i+1..n-1]`.
- **Target Complexity:** Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Creating Strings (CSES 1622)</summary>

Sort the character array of the input string and run the exact Permutations II (`boolean[] used`) algorithm. Because `chars` is sorted and we try indices left-to-right, the output is automatically in alphabetical order!
- **Target Complexity:** Time $O(n \cdot n!)$, Space $O(n)$ auxiliary.
</details>
