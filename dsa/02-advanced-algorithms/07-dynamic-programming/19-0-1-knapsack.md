# 19. 0/1 Knapsack

> **Course:** Advanced Algorithms > **Section:** Dynamic Programming | **Prev:** [18. Topological Sort](../06-graphs/18-topological-sort.md) | **Next:** [20. Unbounded Knapsack](./20-unbounded-knapsack.md)

---

## Video Resource

- **Video:** [Striver (TakeUForward) — 0/1 Knapsack (Recursion -> Memoization -> Tabulation -> Space Optimization)](https://www.youtube.com/results?search_query=Striver+0+1+Knapsack+Dynamic+Programming) (Free on YouTube)
- **Interactive Visualizer:** [Algorithm Visualizer — 0/1 Knapsack](https://algorithm-visualizer.org/dynamic-programming/knapsack-problem)

---

## Detailed Explanation

### Intuition & Mental Model

Imagine you have a backpack with maximum weight capacity `W`, and `n` distinct items where item `i` has weight `wt[i]` and value `val[i]`. You want to maximize the total value packed into the backpack without exceeding `W`.

The **"0/1"** means each item is **indivisible and can be used at most once**: you either **skip it (0)** or **take it (1)**.

Notice the connection to **Subsets**:
- Brute-force tries all $2^n$ subsets (include/exclude each item).
- However, many subsets reach the **exact same state**: *"considering items `0..i-1` with remaining capacity `c`."*
- Dynamic Programming caches the answer to every `(i, c)` subproblem so we solve each state only **once**, turning $O(2^n)$ exponential time into **$O(n \cdot W)$** pseudo-polynomial time!

---

### State Definition & Recurrence

Let `dp[i][c]` = the **maximum value** achievable using a subset of the **first `i` items** (`0..i-1`) with knapsack capacity **`c`**.

- **Base cases:**
  - `dp[0][c] = 0` (0 items available -> value 0).
  - `dp[i][0] = 0` (0 capacity -> value 0).
- **Transition** for item `i - 1` (with weight `w = wt[i - 1]` and value `v = val[i - 1]`):
  - **Skip item:** `dp[i - 1][c]`
  - **Take item** (only if `w <= c`): `v + dp[i - 1][c - w]`
  $$dp[i][c] = \begin{cases} dp[i-1][c] & \text{if } w > c \\ \max\big(dp[i-1][c],\ v + dp[i-1][c - w]\big) & \text{if } w \le c \end{cases}$$

---

### Visualization: 2D DP Table & 1D Reverse-Loop Trick

Suppose `wt = [1, 3, 4]`, `val = [15, 20, 30]`, capacity `W = 4`:

```
                  Capacity c
Item (w, v)       0    1    2    3    4
----------------------------------------
0: (none)      |  0    0    0    0    0
1: (w=1, v=15) |  0   15   15   15   15
2: (w=3, v=20) |  0   15   15   20   35   <-- dp[2][4] = max(dp[1][4]=15, 20 + dp[1][1]=35)
3: (w=4, v=30) |  0   15   15   20   35   <-- dp[3][4] = max(dp[2][4]=35, 30 + dp[2][0]=30)

Answer = dp[3][4] = 35 (items 1 and 2: weights 1+3=4, values 15+20=35)
```

#### Why the 1D Space Optimization MUST Loop Backwards (`c` from `W` down to `w`)

Look at the dependency arrow for `dp[i][c]`:
- It reads `dp[i - 1][c]` (directly **above**) and `dp[i - 1][c - w]` (above and to the **left**).

If we compress the 2D table into a single 1D array `dp[0..W]`:
```
Iterating RIGHT-TO-LEFT (c = W down to w):
   dp[0] ... dp[c - w] ... dp[c] ... dp[W]
             ^^^^^^^^^     ^^^^^
             STILL row i-1!  computing row i  --> CORRECT! (each item used <= 1 time)

Iterating LEFT-TO-RIGHT (c = w up to W):
   dp[0] ... dp[c - w] ... dp[c] ... dp[W]
             ^^^^^^^^^
             ALREADY overwritten with row i!  --> WRONG for 0/1! (reuses same item multiple times!)
```

> **Golden Rule:**
> - **0/1 Knapsack** (each item **at most once**) -> 1D inner loop runs **BACKWARDS** (`for (int c = W; c >= w; c--)`).
> - **Unbounded Knapsack** (unlimited reuse) -> 1D inner loop runs **FORWARDS** (`for (int c = w; c <= W; c++)`).

---

### Java Pattern Templates

#### Template 1: 2D Tabulation (Easiest to Debug & Reconstruct Chosen Items)

```java
public class Knapsack01_2D {

    public int knapsack(int[] wt, int[] val, int W) {
        int n = wt.length;
        int[][] dp = new int[n + 1][W + 1];

        for (int i = 1; i <= n; i++) {
            int w = wt[i - 1];
            int v = val[i - 1];
            for (int c = 0; c <= W; c++) {
                dp[i][c] = dp[i - 1][c]; // Skip item
                if (w <= c) {
                    dp[i][c] = Math.max(dp[i][c], v + dp[i - 1][c - w]); // Take item
                }
            }
        }

        return dp[n][W];
    }
}
```

#### Template 2: 1D Space-Optimized (Reverse Loop — Standard Interview Solution)

```java
public class Knapsack01_1D {

    public int knapsack(int[] wt, int[] val, int W) {
        int[] dp = new int[W + 1];

        for (int i = 0; i < wt.length; i++) {
            int w = wt[i];
            int v = val[i];
            // MUST iterate backwards so each item is used at most once
            for (int c = W; c >= w; c--) {
                dp[c] = Math.max(dp[c], v + dp[c - w]);
            }
        }

        return dp[W];
    }
}
```

#### Classic Variant: Subset Sum (Boolean 0/1 Knapsack)

Can a subset of `nums` sum to `target`? Just change `int[] dp` to `boolean[] dp`, `dp[0] = true`, and `Math.max` to `||`:

```java
public boolean canPartitionTarget(int[] nums, int target) {
    boolean[] dp = new boolean[target + 1];
    dp[0] = true; // Sum 0 is always achievable (empty subset)

    for (int num : nums) {
        for (int s = target; s >= num; s--) {
            dp[s] = dp[s] || dp[s - num];
        }
    }
    return dp[target];
}
```

---

### Time & Space Complexity

| Version | Time Complexity | Space Complexity | Notes |
|---|---|---|---|
| **Recursion + Memoization** | $O(n \cdot W)$ | $O(n \cdot W)$ + $O(n)$ stack | Good when many capacities are unreachable. |
| **2D Tabulation** | $O(n \cdot W)$ | $O(n \cdot W)$ | Required if you must reconstruct which items were picked. |
| **1D Optimized** | $O(n \cdot W)$ | $O(W)$ | Best space efficiency for value/count/boolean queries. |

---

### Closing Notes

- **Spot 0/1 Knapsack in disguise:** Anytime you have a list of items, each can be used **at most once**, and you want to maximize/minimize/count ways to reach a **capacity / sum / budget**, it's 0/1 Knapsack!
- **Three common flavors:**
  - *Max value:* `dp[c] = Math.max(dp[c], v + dp[c - w])`, init `0`.
  - *Feasibility (Subset Sum):* `dp[s] = dp[s] || dp[s - num]`, init `dp[0] = true`.
  - *Counting ways:* `dp[s] += dp[s - num]`, init `dp[0] = 1`.
- **Order of loops in 1D:** Items MUST be the **outer** loop and capacity MUST be the **inner** loop (running backwards).
- **Reconstructing chosen items:** Using the 2D table, start at `(i = n, c = W)`. If `dp[i][c] != dp[i - 1][c]`, then item `i - 1` was taken (`c -= wt[i - 1]`), then decrement `i--`.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Partition Equal Subset Sum | Medium | [NeetCode](https://neetcode.io/problems/partition-equal-subset-sum) | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum/) |
| [ ] | Target Sum | Medium | [NeetCode](https://neetcode.io/problems/target-sum) | [LeetCode 494](https://leetcode.com/problems/target-sum/) |
| [ ] | Ones and Zeroes | Medium | — | [LeetCode 474](https://leetcode.com/problems/ones-and-zeroes/) |
| [ ] | Last Stone Weight II | Medium | — | [LeetCode 1049](https://leetcode.com/problems/last-stone-weight-ii/) |
| [ ] | Book Shop | Medium | — | [CSES 1158](https://cses.fi/problemset/task/1158) |

### Hints

<details>
<summary>Hint: Partition Equal Subset Sum</summary>

If `totalSum` is odd, return `false`. Otherwise, run the boolean 1D Subset Sum template with `target = totalSum / 2`.
- **Target Complexity:** Time $O(n \cdot \text{sum})$, Space $O(\text{sum})$.
</details>

<details>
<summary>Hint: Target Sum</summary>

Split `nums` into positive subset $P$ and negative subset $N$. We want $\text{sum}(P) - \text{sum}(N) = \text{target}$ and $\text{sum}(P) + \text{sum}(N) = \text{total}$. Adding them gives $\text{sum}(P) = (\text{total} + \text{target}) / 2$! Count subsets summing to that value using 1D counting 0/1 Knapsack (`dp[s] += dp[s - num]`, reverse loop). Guard against `|target| > total` or `(total + target)` being odd!
- **Target Complexity:** Time $O(n \cdot \text{total})$, Space $O(\text{total})$.
</details>

<details>
<summary>Hint: Ones and Zeroes</summary>

This is a **2-constraint 0/1 Knapsack** where each string costs `(zeros, ones)` and gives value `1`. Use a 2D array `dp[m + 1][n + 1]` and loop **both** `z` from `m` down to `zeros` and `o` from `n` down to `ones`: `dp[z][o] = Math.max(dp[z][o], 1 + dp[z - zeros][o - ones])`.
- **Target Complexity:** Time $O(L \cdot m \cdot n)$, Space $O(m \cdot n)$.
</details>

<details>
<summary>Hint: Last Stone Weight II</summary>

Smashing stones is equivalent to assigning `+` or `-` to each stone and minimizing the absolute difference between two groups. Find the largest achievable subset sum `s <= totalSum / 2` using 0/1 Knapsack, then return `totalSum - 2 * s`.
- **Target Complexity:** Time $O(n \cdot \text{sum})$, Space $O(\text{sum})$.
</details>

<details>
<summary>Hint: Book Shop (CSES 1158)</summary>

Direct textbook 0/1 Knapsack: each book has a price (weight) and pages (value), and you have budget `x` (`n <= 1000, x <= 10^5`). Use the 1D reverse-loop `int[] dp = new int[x + 1]` so it easily fits in memory and time limits.
- **Target Complexity:** Time $O(n \cdot x)$, Space $O(x)$.
</details>
