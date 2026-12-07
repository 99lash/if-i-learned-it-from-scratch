# 12. Subsets

> **Course:** Advanced Algorithms > **Section:** Backtracking | **Prev:** [11. Two Heaps](../04-heaps/11-two-heaps.md) | **Next:** [13. Combinations](./13-combinations.md)

---

## Video Resource

- **Video:** [NeetCode — Subsets & Subsets II (Backtracking Explained)](https://www.youtube.com/results?search_query=NeetCode+Subsets+Backtracking) (Free on YouTube)
- **Interactive Visualizer:** [Recursion Tree Visualizer — Subsets](https://recursion.vercel.app/)

---

## Detailed Explanation

### Intuition & Mental Model

A **subset** (also called a subsequence of a set) of an array `nums` of length `n` is any selection of elements from `nums` where order does **not** matter and each element is chosen **at most once**. The collection of all subsets is known as the **Power Set**, and for `n` distinct elements there are always exactly **$2^n$** subsets (including the empty set `[]` and the full set).

Why $2^n$? Because for every element in `nums`, you face a simple **binary decision**:
1. **Include** `nums[i]` in the current subset.
2. **Exclude** `nums[i]` from the current subset.

Backtracking explores this binary **decision tree** using Depth-First Search (DFS). We maintain a single mutable `path` list (`List<Integer>`):
- **Choose:** add `nums[i]` to `path`.
- **Explore:** recurse to index `i + 1`.
- **Unchoose (Backtrack):** remove the last element from `path` so the "exclude" branch sees the clean state before `nums[i]` was added.

> **Important:** Whenever you reach a valid subset and add it to `result`, you **must** add a **snapshot copy** (`new ArrayList<>(path)`), not `path` itself. Otherwise, every entry in `result` points to the same mutable list, which ends up empty `[]` after backtracking finishes.

---

### Visualization: Binary Decision Tree

For `nums = [1, 2, 3]`, every root-to-leaf path represents one unique subset:

```
                              []  (i = 0)
                    /                        \
            include 1                      exclude 1
              [1]                              []              (i = 1)
           /       \                        /       \
       inc 2       exc 2                inc 2       exc 2
       [1,2]        [1]                  [2]          []       (i = 2)
       /   \       /   \                /   \        /   \
    inc 3 exc 3 inc 3 exc 3          inc 3 exc 3  inc 3 exc 3
  [1,2,3] [1,2] [1,3]  [1]          [2,3]   [2]    [3]    []   (i = 3: leaves)
```

Notice there are $2^3 = 8$ leaves, and each leaf is a distinct subset.

#### Alternative View: For-Loop Backtracking Tree

You can also collect `new ArrayList<>(path)` at **every node** (not just leaves) by iterating `j` from `start` to `n - 1`:

```mermaid
flowchart TD
    R["[] (record)"] --> A["[1] (record)"]
    R --> B["[2] (record)"]
    R --> C["[3] (record)"]
    A --> A1["[1, 2] (record)"]
    A --> A2["[1, 3] (record)"]
    A1 --> A11["[1, 2, 3] (record)"]
    B --> B1["[2, 3] (record)"]
```

Both trees generate the exact same 8 subsets. The **for-loop style** generalizes cleanly to **Subsets II (with duplicates)** and **Combinations**.

---

### Handling Duplicates (Subsets II)

What if `nums = [1, 2, 2]`? Naive backtracking produces `[1, 2]` twice (once using the first `2`, once using the second `2`).

To eliminate duplicate subsets without using a `HashSet`:
1. **Sort `nums` first** (`Arrays.sort(nums)`) so identical values are adjacent.
2. **In the include/exclude approach:** If you choose to **exclude** `nums[i]`, skip **all** consecutive copies of `nums[i]` (`while (i + 1 < nums.length && nums[i] == nums[i + 1]) i++;`). Why? Because any subset that skips the first `2` and takes the second `2` is identical to one that took the first `2` and skipped the second `2`.
3. **In the for-loop approach:** Skip duplicate choices **at the same recursion level**:
   ```java
   if (i > start && nums[i] == nums[i - 1]) continue;
   ```
   - `i == start` is allowed (picking the second `2` in a *deeper* call to form `[2, 2]`).
   - `i > start` with `nums[i] == nums[i - 1]` means we already started a branch with this value at this exact depth, so skip it.

```
nums = [1, 2, 2] (sorted)

                  []
           /      |       \
         [1]     [2]      (skip 2nd '2' at start=0!)
        /   \     |
     [1,2] (skip) [2,2]
       |
    [1,2,2]
```

---

### Java Pattern Templates

#### Template 1: Include / Exclude (Distinct Elements)

```java
import java.util.*;

public class SubsetsPattern {

    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> path = new ArrayList<>();
        dfs(0, nums, path, result);
        return result;
    }

    private void dfs(int index, int[] nums, List<Integer> path, List<List<Integer>> result) {
        // Base case: decided on all elements
        if (index == nums.length) {
            result.add(new ArrayList<>(path)); // Snapshot copy!
            return;
        }

        // Branch 1: Include nums[index]
        path.add(nums[index]);
        dfs(index + 1, nums, path, result);
        path.remove(path.size() - 1); // Backtrack

        // Branch 2: Exclude nums[index]
        dfs(index + 1, nums, path, result);
    }
}
```

#### Template 2: For-Loop Style with Duplicate Skipping (Subsets II)

```java
import java.util.*;

public class SubsetsWithDuplicates {

    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums); // Step 1: Sort to group duplicates
        List<List<Integer>> result = new ArrayList<>();
        backtrack(0, nums, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int start, int[] nums, List<Integer> path, List<List<Integer>> result) {
        result.add(new ArrayList<>(path)); // Every node is a valid subset

        for (int i = start; i < nums.length; i++) {
            // Skip duplicate elements at the same tree level
            if (i > start && nums[i] == nums[i - 1]) {
                continue;
            }
            path.add(nums[i]);
            backtrack(i + 1, nums, path, result);
            path.remove(path.size() - 1); // Backtrack
        }
    }
}
```

#### Step-by-Step Trace (`nums = [1, 2, 2]`)

| Step | Call (`start`, `path`) | Action | `result` |
|---|---|---|---|
| 1 | `start=0, []` | Record `[]`, pick `i=0 (1)` | `[[]]` |
| 2 | `start=1, [1]` | Record `[1]`, pick `i=1 (2)` | `[[], [1]]` |
| 3 | `start=2, [1,2]` | Record `[1,2]`, pick `i=2 (2)` (`i == start` allowed) | `[[], [1], [1,2]]` |
| 4 | `start=3, [1,2,2]` | Record `[1,2,2]`, loop ends, pop `2` | `[[], [1], [1,2], [1,2,2]]` |
| 5 | back at `start=1, [1]` | `i=2 (2)`: `i > 1 && nums[2] == nums[1]` -> **skip!** | unchanged |
| 6 | back at `start=0, []` | Pop `1`, pick `i=1 (2)` | unchanged |
| 7 | `start=2, [2]` | Record `[2]`, pick `i=2 (2)` | `[..., [2]]` |
| 8 | `start=3, [2,2]` | Record `[2,2]`, pop `2` | `[..., [2], [2,2]]` |
| 9 | back at `start=0, []` | `i=2 (2)`: `i > 0 && nums[2] == nums[1]` -> **skip!** | Done (6 unique subsets) |

---

### Time & Space Complexity

| Variant | Time Complexity | Auxiliary Space (excluding output) | Output Space |
|---|---|---|---|
| Subsets (distinct) | $O(n \cdot 2^n)$ | $O(n)$ recursion stack + `path` | $O(n \cdot 2^n)$ |
| Subsets II (with duplicates) | $O(n \log n + n \cdot 2^n) = O(n \cdot 2^n)$ | $O(n)$ recursion stack + `path` | $O(n \cdot 2^n)$ |

- **Why $O(n \cdot 2^n)$ and not $O(2^n)$?** There are $2^n$ subsets, and copying `new ArrayList<>(path)` takes $O(n)$ time on average (average subset size is $n/2$).

---

### Closing Notes

- **Always copy `path`:** Writing `result.add(path)` instead of `result.add(new ArrayList<>(path))` is the #1 backtracking bug in Java.
- **`i > start` vs `i > 0`:** In Subsets II, always check `i > start && nums[i] == nums[i - 1]`. Using `i > 0` would mistakenly block `[2, 2]` because it prevents picking a duplicate at a *deeper* recursion level.
- **Bitmask alternative:** For small `n <= 20` with distinct elements, you can also iterate `mask` from `0` to `(1 << n) - 1` and include `nums[i]` whenever `(mask & (1 << i)) != 0`.
- **When to recognize Subsets:** Any problem asking for "all subsets", "all subsequences", "power set", or "partition into subsets with target property" starts from this decision tree.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Subsets | Medium | [NeetCode](https://neetcode.io/problems/subsets) | [LeetCode 78](https://leetcode.com/problems/subsets/) |
| [ ] | Subsets II | Medium | [NeetCode](https://neetcode.io/problems/subsets-ii) | [LeetCode 90](https://leetcode.com/problems/subsets-ii/) |
| [ ] | Sum of All Subset XOR Totals | Easy | — | [LeetCode 1863](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) |
| [ ] | Partition Equal Subset Sum (Backtracking -> DP bridge) | Medium | [NeetCode](https://neetcode.io/problems/partition-equal-subset-sum) | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum/) |
| [ ] | Apple Division | Medium | — | [CSES 1623](https://cses.fi/problemset/task/1623) |

### Hints

<details>
<summary>Hint: Subsets</summary>

Use either the include/exclude DFS (record at `index == nums.length`) or the for-loop DFS (record at every node). Make sure to add `new ArrayList<>(path)` to `result` and remove the last element on backtrack.
- **Target Complexity:** Time $O(n \cdot 2^n)$, Space $O(n)$ auxiliary.
</details>

<details>
<summary>Hint: Subsets II</summary>

Sort `nums` first so duplicates sit next to each other. In the for-loop DFS, skip index `i` whenever `i > start && nums[i] == nums[i - 1]`.
- **Target Complexity:** Time $O(n \cdot 2^n)$, Space $O(n)$ auxiliary.
</details>

<details>
<summary>Hint: Sum of All Subset XOR Totals</summary>

Run the include/exclude DFS while passing `currentXor` as an integer parameter instead of building a `List<Integer>`. At `index == nums.length`, return `currentXor`. Sum the results of `dfs(index + 1, currentXor ^ nums[index])` and `dfs(index + 1, currentXor)`.
- **Target Complexity:** Time $O(2^n)$ (or $O(n)$ with bit-OR math trick), Space $O(n)$.
</details>

<details>
<summary>Hint: Partition Equal Subset Sum</summary>

First notice that if `totalSum` is odd, it's impossible. Otherwise, you are searching for a subset that sums to `totalSum / 2`. Start with the include/exclude subset recursion, then notice overlapping `(index, remainingSum)` states—this naturally motivates 0/1 Knapsack memoization!
- **Target Complexity:** Time $O(n \cdot \text{sum})$ with DP, Space $O(\text{sum})$.
</details>

<details>
<summary>Hint: Apple Division (CSES 1623)</summary>

With $n \le 20$, $2^{20} \approx 10^6$ is easily fast enough for backtracking. At each apple, either put it in Group A (`sumA + p[i]`) or Group B (`sumB + p[i]`). At `i == n`, minimize `Math.abs(sumA - sumB)`. Use `long` for sums to avoid 32-bit overflow.
- **Target Complexity:** Time $O(2^n)$, Space $O(n)$.
</details>
