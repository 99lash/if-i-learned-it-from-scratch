# 13. Combinations

> **Course:** Advanced Algorithms > **Section:** Backtracking | **Prev:** [12. Subsets](./12-subsets.md) | **Next:** [14. Permutations](./14-permutations.md)

---

## Video Resource

- **Video:** [NeetCode — Combinations & Combination Sum (Backtracking)](https://www.youtube.com/results?search_query=NeetCode+Combinations+Combination+Sum+Backtracking) (Free on YouTube)
- **Interactive Visualizer:** [Recursion Tree Visualizer — Combinations](https://recursion.vercel.app/)

---

## Detailed Explanation

### Intuition & Mental Model

A **combination** is simply a **subset of a fixed size `k`** (or a subset satisfying a target constraint such as summing to `target`). Order still does **not** matter: `[1, 2]` and `[2, 1]` are the same combination.

From combinatorics, the number of ways to choose $k$ elements from $n$ distinct elements is the binomial coefficient:
$$\binom{n}{k} = \frac{n!}{k!(n - k)!}$$

To prevent generating duplicate orderings like `[1, 2]` and `[2, 1]`, we enforce a strict **forward-only rule**: once we pick element `i`, the next recursive call can only consider elements at index `>= i + 1` (or `>= i` if unlimited reuse is allowed, as in Combination Sum).

---

### Visualization: Decision Tree & Pruning

For `n = 4, k = 2` (choose 2 numbers from `[1, 2, 3, 4]`):

```
                         []  (need 2)
            /         |            |           \
          [1]        [2]          [3]         [4] (PRUNED!)
        /  |  \      /  \          |
    [1,2][1,3][1,4] [2,3][2,4]   [3,4]
```

#### The Power of Upper-Bound Pruning

Look at the `[4]` branch at the root: we still need `k - path.size() = 2` elements, but starting at `4`, there is only `4 - 4 + 1 = 1` element left! Exploring `[4]` can **never** produce a valid combination of size `2`.

In general, if we need `need = k - path.size()` more elements, the largest valid starting number `i` is:
$$i_{\max} = n - \text{need} + 1 = n - (k - \text{path.size()}) + 1$$

Replacing `i <= n` with `i <= n - (k - path.size()) + 1` prunes every dead branch **before** making a recursive call.

---

### The Three Combination Patterns

Most interview combination problems are slight variations of one template:

```mermaid
flowchart LR
    A["Combination Problem"] --> B["Fixed size k<br/>(no reuse)"]
    A --> C["Target sum<br/>(unlimited reuse)"]
    A --> D["Target sum<br/>(each used once + duplicates)"]
    B --> B1["Recurse with i + 1<br/>Stop when path.size() == k"]
    C --> C1["Recurse with i (same index!)<br/>Stop when target == 0"]
    D --> D1["Sort + skip i > start && a[i]==a[i-1]<br/>Recurse with i + 1"]
```

Notice the subtle difference in the recursive index:
- **No reuse of same element:** `backtrack(i + 1, ...)`
- **Unlimited reuse of same element (Combination Sum I):** `backtrack(i, ...)` — we stay at `i` so we can pick `candidates[i]` again, while still never going backward to `i - 1` (preventing `[2, 3]` and `[3, 2]`).

---

### Java Pattern Templates

#### Template 1: Choose `k` from `1..n` with Pruning

```java
import java.util.*;

public class CombinationsPattern {

    public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(1, n, k, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int start, int n, int k, List<Integer> path, List<List<Integer>> result) {
        if (path.size() == k) {
            result.add(new ArrayList<>(path));
            return;
        }

        // Pruning: ensure enough elements remain to reach size k
        int need = k - path.size();
        int maxStart = n - need + 1;

        for (int i = start; i <= maxStart; i++) {
            path.add(i);
            backtrack(i + 1, n, k, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

#### Template 2: Combination Sum (Unlimited Reuse + Early Break)

```java
import java.util.*;

public class CombinationSumPattern {

    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        Arrays.sort(candidates); // Enables early pruning when candidates[i] > remaining
        List<List<Integer>> result = new ArrayList<>();
        backtrack(0, candidates, target, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int start, int[] candidates, int remaining,
                           List<Integer> path, List<List<Integer>> result) {
        if (remaining == 0) {
            result.add(new ArrayList<>(path));
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            // Because array is sorted, no later candidate can fit either
            if (candidates[i] > remaining) {
                break;
            }
            path.add(candidates[i]);
            // Pass 'i' (not 'i + 1') because we can reuse candidates[i]
            backtrack(i, candidates, remaining - candidates[i], path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

#### Step-by-Step Trace (`candidates = [2, 3, 6, 7], target = 7`)

| Step | Call (`start`, `remaining`, `path`) | Decision | Result |
|---|---|---|---|
| 1 | `(0, 7, [])` | Pick `2` -> `(0, 5, [2])` | `[]` |
| 2 | `(0, 5, [2])` | Pick `2` -> `(0, 3, [2,2])` | `[]` |
| 3 | `(0, 3, [2,2])` | Pick `2` -> `(0, 1, [2,2,2])` | `[]` |
| 4 | `(0, 1, [2,2,2])` | `candidates[0] = 2 > 1` -> **break!** Backtrack | `[]` |
| 5 | `(0, 3, [2,2])` | Next `i=1 (3)` -> `(1, 0, [2,2,3])` -> **Match!** | `[[2,2,3]]` |
| 6 | `(0, 5, [2])` | `i=1 (3)` -> `(1, 2, [2,3])` -> `3 > 2` break | `[[2,2,3]]` |
| 7 | `(0, 7, [])` | `i=1 (3)` -> `[3,3]` (rem 1 break); `i=2 (6)` -> rem 1 break | `[[2,2,3]]` |
| 8 | `(0, 7, [])` | `i=3 (7)` -> `(3, 0, [7])` -> **Match!** | `[[2,2,3], [7]]` |

---

### Time & Space Complexity

| Problem | Time Complexity | Auxiliary Space | Why |
|---|---|---|---|
| Combinations (`n` choose `k`) | $O\left(k \cdot \binom{n}{k}\right)$ | $O(k)$ | $\binom{n}{k}$ valid combinations, each copied in $O(k)$ time; max recursion depth is $k$. |
| Combination Sum (reuse allowed) | $O\left(n^{\frac{T}{M} + 1}\right)$ (or $O(2^{T/M})$ in include/exclude form) | $O(T / M)$ | $T$ = target, $M$ = smallest candidate. Maximum recursion depth is $T / M$. |
| Combination Sum II (no reuse) | $O(n \cdot 2^n)$ | $O(n)$ | Same worst-case bound as Subsets II. |

---

### Closing Notes

- **Forward-only index (`start`) eliminates permutations:** Never start the loop at `0` for combinations; starting at `start` guarantees elements are chosen in non-decreasing index order.
- **Sorting unlocks two superpowers:** (1) `if (candidates[i] > remaining) break;` prunes entire subtrees immediately, and (2) `if (i > start && candidates[i] == candidates[i - 1]) continue;` removes duplicate combinations in Combination Sum II.
- **`i` vs `i + 1`:** Ask yourself: *"Can I pick the same index again?"* If yes -> `backtrack(i, ...)`. If no -> `backtrack(i + 1, ...)`.
- **Negative numbers warning:** Early `break` when `candidates[i] > remaining` only works if all numbers are **positive** (which is standard for Combination Sum problems).

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Combinations | Medium | [NeetCode](https://neetcode.io/problems/combinations) | [LeetCode 77](https://leetcode.com/problems/combinations/) |
| [ ] | Combination Sum | Medium | [NeetCode](https://neetcode.io/problems/combination-target-sum) | [LeetCode 39](https://leetcode.com/problems/combination-sum/) |
| [ ] | Combination Sum II | Medium | [NeetCode](https://neetcode.io/problems/combination-target-sum-ii) | [LeetCode 40](https://leetcode.com/problems/combination-sum-ii/) |
| [ ] | Letter Combinations of a Phone Number | Medium | [NeetCode](https://neetcode.io/problems/combinations-of-a-phone-number) | [LeetCode 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) |
| [ ] | Combination Sum III | Medium | — | [LeetCode 216](https://leetcode.com/problems/combination-sum-iii/) |

### Hints

<details>
<summary>Hint: Combinations</summary>

Use the for-loop backtracking template from `start` to `n - (k - path.size()) + 1`. Record a copy of `path` when `path.size() == k`.
- **Target Complexity:** Time $O(k \cdot \binom{n}{k})$, Space $O(k)$ auxiliary.
</details>

<details>
<summary>Hint: Combination Sum</summary>

Sort `candidates`. In your for-loop from `start`, `break` if `candidates[i] > remaining`. Recurse with index `i` (not `i + 1`) to allow reusing the same number.
- **Target Complexity:** Time $O(2^{T/M})$, Space $O(T/M)$ auxiliary.
</details>

<details>
<summary>Hint: Combination Sum II</summary>

Sort `candidates`. Combine Combination Sum with Subsets II: pass `i + 1` (each element used at most once) AND skip duplicates at the same recursion level with `if (i > start && candidates[i] == candidates[i - 1]) continue;`.
- **Target Complexity:** Time $O(n \cdot 2^n)$, Space $O(n)$ auxiliary.
</details>

<details>
<summary>Hint: Letter Combinations of a Phone Number</summary>

Map digits `'2'..'9'` to their letter strings. At recursion depth `index`, iterate over the 3–4 letters mapped to `digits.charAt(index)`, append to a `StringBuilder`, recurse to `index + 1`, and `deleteCharAt(sb.length() - 1)` on backtrack. Handle empty `digits` upfront by returning an empty list.
- **Target Complexity:** Time $O(n \cdot 4^n)$, Space $O(n)$ auxiliary.
</details>

<details>
<summary>Hint: Combination Sum III</summary>

Choose `k` distinct numbers from `1..9` that sum to `n`. Use the Combinations template with `start` from `1` to `9`, tracking both `path.size() == k` and `remaining == 0`. Prune if `i > remaining` or if there aren't enough digits left.
- **Target Complexity:** Time $O(k \cdot \binom{9}{k})$, Space $O(k)$.
</details>
