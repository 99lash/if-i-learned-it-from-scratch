# 15. Search Range

> **Course:** DSA for Beginners > **Section:** Binary Search | **Prev:** [14. Search Array](./14-search-array.md) | **Next:** [16. Binary Tree](../06-trees/16-binary-tree.md)

---

## Video Resource

- **Video:** [Binary Search on Answer Space (NeetCode / Errichto)](https://www.youtube.com/results?search_query=neetcode+koko+eating+bananas+binary+search+on+answer) — How to apply binary search when there is NO sorted array, only a monotonic condition.
- **Visualizer:** [VisuAlgo Binary Search](https://visualgo.net/en/bst) — Visualize halving a search space.

---

## Detailed Explanation

### Intuition & Mental Model

In [14. Search Array](./14-search-array.md), we binary searched for a target inside a **sorted array**.
Now comes the biggest "aha!" moment in Binary Search: **you don't actually need a sorted array!**

Binary Search works on **any** search range `[low, high]` as long as there is a **monotonic predicate** `isFeasible(x)` — meaning the answers form a clean split of `False ... False, True ... True` (or `True ... True, False ... False`):

```text
Answer space x:    1    2    3    4    5    6    7    8    9   10
isFeasible(x):     F    F    F    F    T    T    T    T    T    T
                                       ^
                          First True = Minimum Valid Answer!
```

This pattern is called **Binary Search on Answer Space** (or **Search Range**).

### Classic Example: Koko Eating Bananas (LeetCode 875)

Koko has `piles` of bananas and `h` hours. She chooses an eating speed `k` (bananas per hour). Each hour she eats up to `k` bananas from one pile. What is the **minimum** integer speed `k` so she finishes all piles within `h` hours?

Notice the monotonicity:
- If speed `k` is fast enough to finish in $\le h$ hours (`canFinish(k) == true`), then every faster speed `k + 1, k + 2, ...` is **also** fast enough!
- If speed `k` is too slow (`canFinish(k) == false`), then every slower speed `1, ..., k - 1` is **also** too slow!

So we binary search directly on the **speed range** `k` from `low = 1` to `high = max(piles)`:

```text
Example: piles = [3, 6, 7, 11], h = 8
Search range for speed k: [1 .. 11]

k:            1   2   3   4   5   6   7   8   9  10  11
hours(k):    27  15  10   8   8   6   5   5   5   5   4
<= 8 hrs?:    F   F   F   T   T   T   T   T   T   T   T
                          ^
Step 1: L=1,  R=11 -> mid=6 -> hours=6 <= 8 (True)  -> save ans=6, R=5
Step 2: L=1,  R=5  -> mid=3 -> hours=10 > 8 (False) -> L=4
Step 3: L=4,  R=5  -> mid=4 -> hours=8 <= 8 (True)  -> save ans=4, R=3
Loop ends (L > R) -> Minimum speed is ans = 4!
```

Instead of checking every speed $1, 2, \dots, M$ in $O(n \cdot M)$ time, we find the exact minimum speed in **$O(n \log M)$** time!

---

### Java Implementation

#### 1. Reusable Binary Search on Answer Template

```java
public class SearchRangeTemplate {

    // Finds the MINIMUM x in [low, high] where isFeasible(x) is true
    public static int findMinValid(int low, int high) {
        int ans = high; // or -1 if no valid answer is guaranteed
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (isFeasible(mid)) {
                ans = mid;      // mid works! Record it and try to find a smaller valid x
                high = mid - 1;
            } else {
                low = mid + 1;  // mid failed! Must try larger values
            }
        }
        return ans;
    }

    private static boolean isFeasible(int x) {
        // Problem-specific monotonic check: F, F, ..., F, T, T, ..., T
        return true;
    }
}
```

#### 2. Complete Example: Koko Eating Bananas

```java
public class KokoEatingBananas {

    public static int minEatingSpeed(int[] piles, int h) {
        int low = 1;
        int high = 0;
        for (int pile : piles) {
            high = Math.max(high, pile);
        }

        int ans = high;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (canFinish(piles, h, mid)) {
                ans = mid;      // Speed works; try slower
                high = mid - 1;
            } else {
                low = mid + 1;  // Too slow; must eat faster
            }
        }
        return ans;
    }

    private static boolean canFinish(int[] piles, int h, int speed) {
        long hours = 0; // Use long! Sum of hours can overflow int when speed = 1
        for (int pile : piles) {
            // Integer ceiling division: ceil(pile / speed) == (pile + speed - 1) / speed
            hours += (pile + speed - 1L) / speed;
            if (hours > h) {
                return false; // Early exit optimization
            }
        }
        return true;
    }
}
```

#### Java Gotchas
- **Integer Ceiling Division**: Instead of `(int) Math.ceil((double) pile / speed)` (which has floating-point overhead and precision pitfalls for large `long` values), use integer arithmetic: `(pile + speed - 1L) / speed` (for positive integers).
- **Accumulator Overflow**: In `canFinish`, if `piles` has $10^4$ elements each of size $10^9$ and `speed = 1`, `hours` can reach $10^{13}$, overflowing 32-bit `int`! Always accumulate in a `long`.

---

### Time & Space Complexity

Let $M = \text{high} - \text{low} + 1$ be the size of the answer range, and $O(f(n))$ be the cost of one `isFeasible(mid)` check.

| Metric | Complexity | Why? |
| :--- | :--- | :--- |
| **Time Complexity** | $O(f(n) \cdot \log M)$ | Binary search calls `isFeasible` at most $\lceil \log_2 M \rceil$ times. For Koko, $f(n) = O(n)$, so $O(n \log(\max(\text{piles})))$. |
| **Space Complexity** | $O(1)$ | Only a few integer/long variables are used. |

---

### Closing Notes

- **How to recognize this pattern**: Look for phrases like *"find the **minimum** capacity / speed / days such that..."* or *"find the **maximum** distance / value such that..."* where verifying a candidate answer `x` is easy (usually $O(n)$).
- **Finding Maximum Valid (`T, T, ..., T, F, F`)**: Flip the branches! When `isFeasible(mid)` is `true`, save `ans = mid` and push **right** (`low = mid + 1`); when `false`, push **left** (`high = mid - 1`).
- **Tight bounds matter less than safe bounds**: Because $\log_2(10^9) \approx 30$ and $\log_2(10^{18}) \approx 60$, doubling `high` only adds **1** extra iteration—so always err on the side of a safe `low` and `high` (just watch out for `long` overflow!).
- **Interactive API problems** (like *First Bad Version* and *Guess Number*) are the exact same pattern, except the problem hands you `isFeasible(mid)` as a black-box API!

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Guess Number Higher or Lower | Easy | — | [LeetCode 374](https://leetcode.com/problems/guess-number-higher-or-lower/) |
| [ ] | First Bad Version | Easy | — | [LeetCode 278](https://leetcode.com/problems/first-bad-version/) |
| [ ] | Koko Eating Bananas | Medium | [NeetCode](https://neetcode.io/problems/eating-bananas) | [LeetCode 875](https://leetcode.com/problems/koko-eating-bananas/) |
| [ ] | Capacity To Ship Packages Within D Days | Medium | — | [LeetCode 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) |
| [ ] | Factory Machines | Medium | — | [CSES 1620](https://cses.fi/problemset/task/1620) |

### Hints

<details>
<summary>Hint: Guess Number Higher or Lower</summary>

- **Approach**: Binary search the integer range `[1, n]` using the provided `guess(mid)` API (`0` = found, `-1` = too high $\implies$ `high = mid - 1`, `1` = too low $\implies$ `low = mid + 1`). Remember `mid = low + (high - low) / 2` because `n` can be `Integer.MAX_VALUE`!
- **Target Complexity**: Time $O(\log n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: First Bad Version</summary>

- **Approach**: The versions look like `F, F, ..., F, T, T, ..., T`. Binary search `[1, n]`: if `isBadVersion(mid)` is `true`, record `ans = mid` and search left (`high = mid - 1`); else search right (`low = mid + 1`).
- **Target Complexity**: Time $O(\log n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Koko Eating Bananas</summary>

- **Approach**: Binary search eating speed `k` in `[1, max(piles)]`. For each candidate `k`, sum `ceil(pile / k)` using `(pile + k - 1L) / k` in a `long` and check if total hours $\le h$.
- **Target Complexity**: Time $O(n \log(\max(\text{piles})))$, Space $O(1)$.

</details>

<details>
<summary>Hint: Capacity To Ship Packages Within D Days</summary>

- **Approach**: Binary search ship capacity `cap` in `[max(weights), sum(weights)]`. Greedily pack consecutive weights into the current day until adding the next weight exceeds `cap`, then start a new day. Check if total days used $\le \text{days}$.
- **Target Complexity**: Time $O(n \log(\text{sum}(\text{weights})))$, Space $O(1)$.

</details>

<details>
<summary>Hint: Factory Machines</summary>

- **Approach**: Binary search the total time `T` in `[1, min(k) * t]` (use `long`! Values up to $10^{18}$). In time `T`, machine $i$ produces `T / k[i]` products. Check if $\sum (T / k_i) \ge t$, breaking early once the sum reaches `t` to prevent `long` overflow!
- **Target Complexity**: Time $O(n \log(\min(k) \cdot t))$, Space $O(1)$.

</details>
