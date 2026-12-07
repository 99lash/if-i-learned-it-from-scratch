# 22. Palindromes

> **Course:** Advanced Algorithms > **Section:** Dynamic Programming | **Prev:** [21. Longest Common Subsequence](./21-lcs.md) | **Next:** [DSA Roadmap](../../README.md)

---

## Video Resource

- **Video:** [NeetCode — Longest Palindromic Substring & Palindromic Substrings](https://www.youtube.com/results?search_query=NeetCode+Longest+Palindromic+Substring) (Free on YouTube)
- **Interactive Visualizer:** [Algorithm Visualizer — Longest Palindromic Subsequence](https://algorithm-visualizer.org/dynamic-programming/longest-palindromic-subsequence)

---

## Detailed Explanation

### Intuition & Mental Model

A **palindrome** reads the same forwards and backwards (`"racecar"`, `"abba"`, `"a"`). Every palindrome has a beautiful recursive property:

> A string `s[l..r]` is a palindrome **if and only if** `s[l] == s[r]` **AND** the inner substring `s[l+1..r-1]` is also a palindrome!

Palindrome problems split cleanly into **two core patterns**:

1. **Palindromic Substrings (contiguous)** -> **Expand Around Center** ($O(n^2)$ time, **$O(1)$ space**!).
2. **Palindromic Subsequences (non-contiguous) / Min Cuts / Insertions** -> **2D Interval DP** ($O(n^2)$ time, $O(n^2)$ space) or **LCS with `reverse(s)`**!

---

### Pattern 1: Expand Around Center (For Substrings)

Instead of checking all $O(n^2)$ pairs `(l, r)` from the outside in (which costs $O(n^3)$), flip your perspective: **every palindrome has a center** and expands outward!

Wait — how many centers exist in a string of length `n`?
There are **`2n - 1`** centers:
- **`n` odd-length centers** at each single character `(i, i)` -> expands like `b` -> `aba` -> `cabac`.
- **`n - 1` even-length centers** between adjacent characters `(i, i + 1)` -> expands like `bb` -> `abba`.

```
s = "b a b a d"
     0 1 2 3 4

Odd center at i = 1 ('a'):
  l=1, r=1: "a"   (match!)
  l=0, r=2: "bab" (match! len = 3)
  l=-1 -> stop!

Even center at (1, 2) ('a','b'):
  l=1, r=2: 'a' != 'b' -> stop immediately!
```

Expanding from each of the `2n - 1` centers takes at most $O(n)$ steps, giving **$O(n^2)$ time and $O(1)$ auxiliary space** — beating 2D DP in both memory and real-world speed!

---

### Pattern 2: 2D Interval DP (For Palindromic Subsequences)

What if we want the **Longest Palindromic Subsequence (LPS)** — where characters do **not** need to be contiguous (e.g., `"bbbab"` -> `"bbbb"`, length `4`)?

Let `dp[i][j]` = length of the longest palindromic subsequence in substring `s[i..j]`.

- **Base case:** `dp[i][i] = 1` (every single character is a palindrome of length 1).
- **Transition** (for `i < j`):
  - If `s[i] == s[j]`: `dp[i][j] = 2 + dp[i + 1][j - 1]` (endpoints match -> wrap around inner substring!)
  - If `s[i] != s[j]`: `dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1])` (drop left endpoint OR drop right endpoint).

#### Critical Iteration Order for Interval DP!

Look at what `dp[i][j]` depends on:
- `dp[i + 1][j - 1]` (**down-left**)
- `dp[i + 1][j]` (**down**)
- `dp[i][j - 1]` (**left**)

```
          j-1     j
       +-------+-------+
   i   | left  | (i,j) |   <-- To compute (i, j), we need:
       +-------+-------+       DOWN (i+1, j), LEFT (i, j-1), DOWN-LEFT (i+1, j-1)
  i+1  | diag  | down  |
       +-------+-------+
```

Therefore, you **MUST** compute smaller intervals before larger intervals! Two clean ways:
1. **Bottom-up rows:** `for (int i = n - 1; i >= 0; i--)` and `for (int j = i + 1; j < n; j++)`.
2. **By substring length `len`:** `for (int len = 2; len <= n; len++)` and `for (int i = 0; i + len - 1 < n; i++)`.

> **Fun Shortcut:** `LPS(s)` is mathematically identical to **`LCS(s, reverse(s))`**! Knowing both the Interval DP and the LCS reduction makes you unstoppable on palindrome problems.

---

### Java Pattern Templates

#### Template 1: Expand Around Center (Longest Palindromic Substring)

```java
public class LongestPalindromicSubstring {

    public String longestPalindrome(String s) {
        if (s == null || s.length() < 2) return s;

        int bestStart = 0;
        int bestLen = 1;

        for (int i = 0; i < s.length(); i++) {
            // Odd-length palindromes centered at i
            int len1 = expand(s, i, i);
            // Even-length palindromes centered between i and i + 1
            int len2 = expand(s, i, i + 1);

            int len = Math.max(len1, len2);
            if (len > bestLen) {
                bestLen = len;
                // Formula works for BOTH odd and even lengths!
                bestStart = i - (len - 1) / 2;
            }
        }

        return s.substring(bestStart, bestStart + bestLen);
    }

    private int expand(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left--;
            right++;
        }
        // After loop exits, valid palindrome is (left + 1 .. right - 1)
        return right - left - 1;
    }
}
```

#### Template 2: 2D Interval DP (Longest Palindromic Subsequence)

```java
public class LongestPalindromicSubsequence {

    public int longestPalindromeSubseq(String s) {
        int n = s.length();
        int[][] dp = new int[n][n];

        // Fill bottom-up (i from n-1 down to 0) so dp[i+1][...] is always ready
        for (int i = n - 1; i >= 0; i--) {
            dp[i][i] = 1; // Single character is a palindrome of length 1
            for (int j = i + 1; j < n; j++) {
                if (s.charAt(i) == s.charAt(j)) {
                    dp[i][j] = 2 + dp[i + 1][j - 1];
                } else {
                    dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
                }
            }
        }

        return dp[0][n - 1];
    }
}
```

---

### Time & Space Complexity

| Algorithm | Problem | Time Complexity | Space Complexity |
|---|---|---|---|
| **Expand Around Center** | Longest / Count Palindromic Substrings | $O(n^2)$ | $O(1)$ |
| **2D Interval DP** | Longest Palindromic Subsequence | $O(n^2)$ | $O(n^2)$ (reducible to $O(n)$) |
| **Manacher's Algorithm** *(advanced)* | Longest Palindromic Substring | $O(n)$ | $O(n)$ |

---

### Closing Notes

- **Check BOTH odd and even centers:** Forgetting the even center `(i, i + 1)` misses palindromes like `"abba"` and `"cc"`.
- **The `bestStart = i - (len - 1) / 2` formula:** Double-check with examples!
  - Odd: `i = 1, len = 3 ("bab")` -> `1 - (3 - 1)/2 = 0` -> `s.substring(0, 3)`.
  - Even: `i = 1, len = 4 ("abba")` -> `1 - (4 - 1)/2 = 1 - 1 = 0` -> `s.substring(0, 4)`.
- **Interval DP loop direction:** Looping `i` from `0` to `n - 1` is a classic bug because `dp[i + 1][j - 1]` hasn't been computed yet! Always loop `i` **downwards** (`n - 1` to `0`) or loop by **interval length** `len = 2..n`.
- **Minimum insertions to make a string palindrome:** Equals `n - LPS(s)` (every character not in the longest palindromic subsequence needs one matching twin inserted!).

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Longest Palindromic Substring | Medium | [NeetCode](https://neetcode.io/problems/longest-palindromic-substring) | [LeetCode 5](https://leetcode.com/problems/longest-palindromic-substring/) |
| [ ] | Palindromic Substrings | Medium | [NeetCode](https://neetcode.io/problems/palindromic-substrings) | [LeetCode 647](https://leetcode.com/problems/palindromic-substrings/) |
| [ ] | Longest Palindromic Subsequence | Medium | [NeetCode](https://neetcode.io/problems/longest-palindromic-subsequence) | [LeetCode 516](https://leetcode.com/problems/longest-palindromic-subsequence/) |
| [ ] | Palindrome Partitioning | Medium | [NeetCode](https://neetcode.io/problems/palindrome-partitioning) | [LeetCode 131](https://leetcode.com/problems/palindrome-partitioning/) |
| [ ] | Minimum Insertion Steps to Make a String Palindrome | Hard | — | [LeetCode 1312](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) |

### Hints

<details>
<summary>Hint: Longest Palindromic Substring</summary>

Use the Expand Around Center template, checking both `(i, i)` and `(i, i + 1)` for every index `i` and tracking `bestStart` and `bestLen`.
- **Target Complexity:** Time $O(n^2)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Palindromic Substrings</summary>

Exact same Expand Around Center loop, except inside `expand(s, l, r)` increment `count++` on every matching `s.charAt(l) == s.charAt(r)` step instead of returning the length!
- **Target Complexity:** Time $O(n^2)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Longest Palindromic Subsequence</summary>

Use the 2D Interval DP template (`i` from `n - 1` down to `0`, `j` from `i + 1` to `n - 1`), OR simply return `LCS(s, new StringBuilder(s).reverse().toString())`.
- **Target Complexity:** Time $O(n^2)$, Space $O(n^2)$ (or $O(n)$ space-optimized).
</details>

<details>
<summary>Hint: Palindrome Partitioning</summary>

Combine **Backtracking** with palindrome checking: at `start`, try every `end` from `start` to `n - 1`. If `s[start..end]` is a palindrome, add it to `path` and recurse to `end + 1`. You can optionally precompute `boolean[][] isPal` using 2D Interval DP in $O(n^2)$ so every palindrome check is $O(1)$.
- **Target Complexity:** Time $O(n \cdot 2^n)$, Space $O(n)$ auxiliary (or $O(n^2)$ with DP table).
</details>

<details>
<summary>Hint: Minimum Insertion Steps to Make a String Palindrome</summary>

Keep the **Longest Palindromic Subsequence** untouched — every remaining character simply needs one matching character inserted on the opposite side. Answer = `s.length() - longestPalindromeSubseq(s)`.
- **Target Complexity:** Time $O(n^2)$, Space $O(n)$.
</details>
