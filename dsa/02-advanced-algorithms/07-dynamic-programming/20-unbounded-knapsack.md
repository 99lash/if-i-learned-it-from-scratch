# 20. Unbounded Knapsack

> **Course:** Advanced Algorithms > **Section:** Dynamic Programming | **Prev:** [19. 0/1 Knapsack](./19-0-1-knapsack.md) | **Next:** [21. Longest Common Subsequence](./21-lcs.md)

---

## Video Resource

- **Video:** [NeetCode — Coin Change & Coin Change II (Unbounded Knapsack)](https://www.youtube.com/results?search_query=NeetCode+Coin+Change+II+Unbounded+Knapsack) (Free on YouTube)
- **Interactive Visualizer:** [USFCA — Dynamic Programming Visualizations](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html)

---

## Detailed Explanation

### Intuition & Mental Model

In **0/1 Knapsack**, once you take item `i`, it's gone forever. In **Unbounded Knapsack**, you have an **infinite supply** of every item type — you can pick item `i` 0 times, 1 time, 2 times, or as many times as fits in the capacity `W`.

Classic real-world examples:
- **Coin Change:** Making change for `amount` using unlimited coins of each denomination.
- **Rod Cutting:** Cutting a rod of length `N` into pieces of reusable lengths to maximize profit.

Because we can reuse item `i`, the 2D recurrence changes by **just one character** (`dp[i]` instead of `dp[i - 1]` on the "take" branch!):

$$dp[i][c] = \max\Big(\underbrace{dp[i - 1][c]}_{\text{skip item } i-1},\quad \underbrace{val[i - 1] + dp[i][c - wt[i - 1]]}_{\text{take item } i-1 \text{ (stay on row } i \text{!)}}\Big)$$

And when we optimize to a 1D array `dp[0..W]`, that single difference flips the inner loop direction from **backwards** to **forwards**!

```
0/1 Knapsack (use <= 1 time):       for (int c = W; c >= w; c--)  // BACKWARDS
Unbounded Knapsack (unlimited use): for (int c = w; c <= W; c++)  // FORWARDS
```

Why? When `c` iterates **left-to-right**, `dp[c - w]` has **already been updated in the current iteration** with item `i`, so adding `val[i]` to `dp[c - w]` naturally allows item `i` to be included multiple times!

---

### Visualization: Combinations vs Permutations (CRITICAL Loop-Order Trap!)

When **counting ways** to reach a `target` (like Coin Change II vs Combination Sum IV), the **order of the two `for` loops** completely changes what you are counting!

Suppose `coins = [1, 2]`, `amount = 3`:

```
LOOP ORDER A: Outer = coins, Inner = amount (COMBINATIONS — order does NOT matter)
---------------------------------------------------------------------------------
After coin 1: dp = [1, 1, 1, 1]   (ways using only {1}: [1,1,1])
After coin 2: dp = [1, 1, 2, 2]   (ways using {1,2}: [1,1,1], [1,2])
Result: dp[3] = 2  (1+2 and 2+1 counted ONCE because 1s are always processed before 2s!)

LOOP ORDER B: Outer = amount, Inner = coins (PERMUTATIONS — order DOES matter)
---------------------------------------------------------------------------------
c = 1: dp[1] = dp[0] = 1                    ([1])
c = 2: dp[2] = dp[1] + dp[0] = 2            ([1,1], [2])
c = 3: dp[3] = dp[2] + dp[1] = 2 + 1 = 3    ([1,1,1], [2,1], [1,2])
Result: dp[3] = 3  (both [1,2] and [2,1] are counted!)
```

```mermaid
flowchart TD
    Q["Unbounded Counting Problem?"] --> A["Order does NOT matter<br/>(Coin Change II: [1,2] == [2,1])"]
    Q --> B["Order DOES matter<br/>(Combination Sum IV: [1,2] != [2,1])"]
    A --> A1["Outer loop: items/coins<br/>Inner loop: amount (forward)"]
    B --> B1["Outer loop: amount (forward)<br/>Inner loop: items/coins"]
```

Memorizing this distinction will save you hours of debugging in interviews!

---

### Java Pattern Templates

#### Template 1: Classic Unbounded Knapsack (Max Value)

```java
public class UnboundedKnapsackPattern {

    public int unboundedKnapsack(int[] wt, int[] val, int W) {
        int[] dp = new int[W + 1];

        for (int i = 0; i < wt.length; i++) {
            int w = wt[i];
            int v = val[i];
            // Forward loop allows unlimited reuse of item i
            for (int c = w; c <= W; c++) {
                dp[c] = Math.max(dp[c], v + dp[c - w]);
            }
        }
        return dp[W];
    }
}
```

#### Template 2: Coin Change — Minimum Coins to Make `amount`

```java
import java.util.*;

public class CoinChangeMin {

    public int coinChange(int[] coins, int amount) {
        int INF = amount + 1; // Safe sentinel: avoids Integer.MAX_VALUE + 1 overflow!
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, INF);
        dp[0] = 0;

        for (int coin : coins) {
            for (int a = coin; a <= amount; a++) {
                dp[a] = Math.min(dp[a], 1 + dp[a - coin]);
            }
        }
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

#### Template 3: Coin Change II — Count Unique Combinations

```java
public class CoinChangeWays {

    public int change(int amount, int[] coins) {
        int[] dp = new int[amount + 1];
        dp[0] = 1; // 1 way to make amount 0: pick no coins

        // Outer = coins, Inner = amount -> counts COMBINATIONS (no duplicate orderings)
        for (int coin : coins) {
            for (int a = coin; a <= amount; a++) {
                dp[a] += dp[a - coin];
            }
        }
        return dp[amount];
    }
}
```

---

### Time & Space Complexity

| Problem | Time Complexity | Space Complexity | Why |
|---|---|---|---|
| Unbounded Knapsack | $O(n \cdot W)$ | $O(W)$ | Outer loop $n$ items, inner loop up to $W$. |
| Coin Change (Min Coins) | $O(n \cdot \text{amount})$ | $O(\text{amount})$ | Same 1D forward-loop DP. |
| Coin Change II (Count Ways) | $O(n \cdot \text{amount})$ | $O(\text{amount})$ | Same 1D forward-loop DP. |

---

### Closing Notes

- **Never use `Integer.MAX_VALUE` as `INF` in min-DP:** Doing `1 + dp[a - coin]` when `dp[a - coin] == Integer.MAX_VALUE` overflows to `-2147483648` and corrupts `Math.min`! Always use `amount + 1` or `1_000_000_000`.
- **Combinations vs Permutations:**
  - `for (coin)` outside, `for (amount)` inside $\implies$ **Combinations** (`Coin Change II`).
  - `for (amount)` outside, `for (coin)` inside $\implies$ **Permutations** (`Combination Sum IV`, `Climbing Stairs`).
- **Min/Max doesn't care about loop order:** For *minimum coins* or *maximum value*, both loop orders produce the exact same optimal answer! Only *counting* problems depend on loop order.
- **0/1 vs Unbounded in one glance:** Same 1D array, same recurrence — **reverse loop** = use once, **forward loop** = use unlimited times.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Coin Change | Medium | [NeetCode](https://neetcode.io/problems/coin-change) | [LeetCode 322](https://leetcode.com/problems/coin-change/) |
| [ ] | Coin Change II | Medium | [NeetCode](https://neetcode.io/problems/coin-change-ii) | [LeetCode 518](https://leetcode.com/problems/coin-change-ii/) |
| [ ] | Perfect Squares | Medium | — | [LeetCode 279](https://leetcode.com/problems/perfect-squares/) |
| [ ] | Combination Sum IV | Medium | — | [LeetCode 377](https://leetcode.com/problems/combination-sum-iv/) |
| [ ] | Coin Combinations I & II | Medium | — | [CSES 1635](https://cses.fi/problemset/task/1635) |

### Hints

<details>
<summary>Hint: Coin Change</summary>

Initialize `dp[0] = 0` and all other entries to `amount + 1`. For each coin, loop `a` forward from `coin` to `amount` and update `dp[a] = Math.min(dp[a], 1 + dp[a - coin])`.
- **Target Complexity:** Time $O(n \cdot \text{amount})$, Space $O(\text{amount})$.
</details>

<details>
<summary>Hint: Coin Change II</summary>

Initialize `dp[0] = 1`. Put `coins` in the **outer** loop and `amount` (forward from `coin` to `amount`) in the **inner** loop, updating `dp[a] += dp[a - coin]` to count unordered combinations.
- **Target Complexity:** Time $O(n \cdot \text{amount})$, Space $O(\text{amount})$.
</details>

<details>
<summary>Hint: Perfect Squares</summary>

This is Coin Change (Min Coins) where the "coins" are all perfect squares $1, 4, 9, 16, \dots \le n$! Run the exact min-coins DP with squares `s = j * j`.
- **Target Complexity:** Time $O(n\sqrt{n})$, Space $O(n)$.
</details>

<details>
<summary>Hint: Combination Sum IV</summary>

Despite its name, this problem counts **ordered sequences** (`[1, 2]` and `[2, 1]` are distinct). Put `amount` (`1..target`) in the **outer** loop and `nums` in the **inner** loop: `if (num <= a) dp[a] += dp[a - num]`.
- **Target Complexity:** Time $O(n \cdot \text{target})$, Space $O(\text{target})$.
</details>

<details>
<summary>Hint: Coin Combinations I (CSES 1635)</summary>

Counts **ordered** ways modulo $10^9 + 7$ (outer loop = sum `1..x`, inner loop = coins). Then try [CSES 1636 (Coin Combinations II)](https://cses.fi/problemset/task/1636) right after — you literally just swap the two `for` loops!
- **Target Complexity:** Time $O(n \cdot x)$, Space $O(x)$.
</details>
