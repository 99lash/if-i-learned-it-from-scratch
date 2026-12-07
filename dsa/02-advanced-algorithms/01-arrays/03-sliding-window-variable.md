# 03. Sliding Window (Variable Size)

> **Course:** Advanced Algorithms > **Section:** Arrays | **Prev:** [02. Sliding Window (Fixed)](./02-sliding-window-fixed.md) | **Next:** [04. Two Pointers](./04-two-pointers.md)

## Video Resource

- **Video:** [NeetCode — Longest Substring Without Repeating Characters (Variable Sliding Window)](https://www.youtube.com/results?search_query=NeetCode+Longest+Substring+Without+Repeating+Characters) (Free on YouTube)
- **Visualizer:** [Algorithm Visualizer — Sliding Window](https://algorithm-visualizer.org/)

---

## Detailed Explanation

### The Intuition & Mental Model

When the subarray or substring length is **not fixed** — for example:
- *"Find the **longest** substring without repeating characters."*
- *"Find the **shortest** contiguous subarray whose sum is $\ge \text{target}$."*

We use a **Variable-Size Sliding Window** controlled by two pointers `L` (left) and `R` (right) that move strictly from left to right.

Think of the window like a **caterpillar**:
1. **Head (`R`) stretches forward** one step at a time to include a new element.
2. **Tail (`L`) catches up** inside a `while` loop whenever the window violates our constraint (for *longest* problems) or satisfies our constraint (for *shortest* problems).

#### Why is a `while` loop inside a `for` loop still $O(n)$?

This is the #1 beginner misconception! Seeing a nested `while` inside a `for` loop makes it *look* like $O(n^2)$, but analyze total pointer movements:
- `R` starts at `0` and moves right at most `n` times.
- `L` starts at `0` and **never moves backwards**; it moves right at most `n` times across the *entire* algorithm.
- Total iterations of both loops combined $\le 2n = O(n)$ amortized!

---

### Visualization Diagram

Trace: **Longest Substring Without Repeating Characters** on `s = "abcabcbb"`:

```text
s =  a  b  c  a  b  c  b  b
     0  1  2  3  4  5  6  7

R=0 ('a'): set={a}          window="a"    L=0  maxLen=1
R=1 ('b'): set={a,b}        window="ab"   L=0  maxLen=2
R=2 ('c'): set={a,b,c}      window="abc"  L=0  maxLen=3
R=3 ('a'): 'a' in set! -> shrink: remove s[0]='a', L=1
           add 'a' -> set={b,c,a} window="bca" L=1  maxLen=3
R=4 ('b'): 'b' in set! -> shrink: remove s[1]='b', L=2
           add 'b' -> set={c,a,b} window="cab" L=2  maxLen=3
R=5 ('c'): 'c' in set! -> shrink: remove s[2]='c', L=3
           add 'c' -> set={a,b,c} window="abc" L=3  maxLen=3
R=6 ('b'): 'b' in set! -> shrink: remove 'a' (L=4), remove 'b' (L=5)
           add 'b' -> set={c,b}   window="cb"  L=5  maxLen=3
R=7 ('b'): 'b' in set! -> shrink: remove 'c' (L=6), remove 'b' (L=7)
           add 'b' -> set={b}     window="b"   L=7  maxLen=3
```

```mermaid
flowchart TD
    A["L = 0, initialize window state"] --> B["for R = 0 to n - 1"]
    B --> C["Add nums[R] to window"]
    C --> D{"Longest or Shortest<br/>problem?"}
    D -- "Longest valid window" --> E["while (window is INVALID)<br/>remove nums[L], L++"]
    E --> F["Update maxLen = max(maxLen, R - L + 1)"]
    D -- "Shortest valid window" --> G["while (window is VALID)<br/>update minLen = min(minLen, R - L + 1)<br/>remove nums[L], L++"]
    F --> B
    G --> B
```

---

### Java Pattern Templates

There are two complementary templates—knowing which one to reach for makes 90% of variable sliding window problems mechanical:

#### Template A: Find the **Longest** Valid Window
*Shrink while the window is **invalid**; update answer **after** the `while` loop.*

```java
import java.util.HashSet;
import java.util.Set;

public class VariableWindowLongest {

    // LeetCode 3: Longest Substring Without Repeating Characters
    public static int lengthOfLongestSubstring(String s) {
        Set<Character> window = new HashSet<>();
        int L = 0;
        int maxLen = 0;

        for (int R = 0; R < s.length(); R++) {
            char c = s.charAt(R);
            // Shrink until window is valid again (no duplicate c)
            while (window.contains(c)) {
                window.remove(s.charAt(L));
                L++;
            }
            window.add(c);
            maxLen = Math.max(maxLen, R - L + 1);
        }
        return maxLen;
    }
}
```

#### Template B: Find the **Shortest** Valid Window
*Shrink while the window is **valid**; update answer **inside** the `while` loop.*

```java
public class VariableWindowShortest {

    // LeetCode 209: Minimum Size Subarray Sum (all elements positive)
    public static int minSubArrayLen(int target, int[] nums) {
        int L = 0;
        int total = 0;
        int minLen = Integer.MAX_VALUE;

        for (int R = 0; R < nums.length; R++) {
            total += nums[R];

            // Shrink as much as possible while still valid
            while (total >= target) {
                minLen = Math.min(minLen, R - L + 1);
                total -= nums[L];
                L++;
            }
        }
        return minLen == Integer.MAX_VALUE ? 0 : minLen;
    }
}
```

---

### Time & Space Complexity

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $O(n)$ | Both `L` and `R` traverse the array at most once ($\le 2n$ pointer advances), with $O(1)$ work per step. |
| **Space Complexity** | $O(1)$ to $O(k)$ | $O(1)$ for sum/count windows; $O(\min(n, |\Sigma|))$ when using a `HashSet`/`HashMap` for characters or distinct elements. |

---

### Closing Notes

1. **Monotonicity is mandatory:** Variable sliding window only works when expanding `R` moves the window monotonically in one direction and shrinking `L` reverses it. For example, *Minimum Size Subarray Sum* requires **positive numbers**—if negative numbers are allowed, shrinking `L` could increase the sum, breaking the invariant (use Prefix Sum + Monotonic Deque or HashMap instead).
2. **Longest vs. Shortest rule of thumb:**
   - **Longest:** `while (invalid) shrink;` → update answer *outside* the `while`.
   - **Shortest:** `while (valid) { update answer; shrink; }` → update answer *inside* the `while`.
3. **Sentinel check for Shortest:** Always initialize `minLen = Integer.MAX_VALUE` and check at the end whether a valid window was ever found (return `0` if not).
4. **Watch out for `HashMap` cleanup:** When tracking element frequencies in a `HashMap`, decrement the count when shrinking `L` and call `map.remove(key)` when its count hits `0` so `map.size()` accurately reflects the number of distinct elements in the window.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Minimum Size Subarray Sum | Medium | [NeetCode](https://neetcode.io/problems/minimum-size-subarray-sum) | [LeetCode 209](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| [ ] | Longest Substring Without Repeating Characters | Medium | [NeetCode](https://neetcode.io/problems/longest-substring-without-duplicates) | [LeetCode 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| [ ] | Longest Repeating Character Replacement | Medium | [NeetCode](https://neetcode.io/problems/longest-repeating-substring-with-replacement) | [LeetCode 424](https://leetcode.com/problems/longest-repeating-character-replacement/) |
| [ ] | Minimum Window Substring | Hard | [NeetCode](https://neetcode.io/problems/minimum-window-with-characters) | [LeetCode 76](https://leetcode.com/problems/minimum-window-substring/) |
| [ ] | Playlist | Medium | — | [CSES 1141](https://cses.fi/problemset/task/1141) |

### Hints

<details>
<summary>Hint: Minimum Size Subarray Sum</summary>
All numbers are positive, so use Template B (Shortest Valid Window). Expand `R` adding `nums[R]` to `total`. While `total >= target`, update `minLen = Math.min(minLen, R - L + 1)`, subtract `nums[L]`, and increment `L`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Longest Substring Without Repeating Characters</summary>
Use Template A (Longest Valid Window) with a `HashSet<Character>` (or an `int[128]` array storing last-seen indices to jump `L` directly). Shrink from `L` whenever `s.charAt(R)` is already in the window.
<br><b>Target:</b> Time $O(n)$, Space $O(\min(n, |\Sigma|))$.
</details>

<details>
<summary>Hint: Longest Repeating Character Replacement</summary>
A window `[L, R]` is valid if `(window length) - (maxFreq in window) <= k`, meaning we can replace all non-majority characters in at most `k` operations. Track character frequencies in `int[26]` and `maxFreq`. Shrink `L` whenever `(R - L + 1) - maxFreq > k`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Minimum Window Substring</summary>
Use Template B with two frequency maps (`need` for `t` and `window` for `s`) plus two counters: `have` and `needCount` (number of unique characters in `t` whose required count is met). Increment `have` when `window[c] == need[c]`. While `have == needCount`, record the shortest `[L, R]` and shrink `L`.
<br><b>Target:</b> Time $O(|s| + |t|)$, Space $O(|\Sigma|)$.
</details>

<details>
<summary>Hint: Playlist (CSES 1141)</summary>
Find the longest contiguous sequence of unique song IDs. This is identical to Longest Substring Without Repeating Characters, except elements are integers up to $10^9$—use a `HashMap<Integer, Integer>` mapping `songId -> lastIndex` (or `HashSet<Integer>`).
<br><b>Target:</b> Time $O(n)$, Space $O(n)$.
</details>
