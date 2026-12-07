# 21. Longest Common Subsequence (LCS)

> **Course:** Advanced Algorithms > **Section:** Dynamic Programming | **Prev:** [20. Unbounded Knapsack](./20-unbounded-knapsack.md) | **Next:** [22. Palindromes](./22-palindromes.md)

---

## Video Resource

- **Video:** [NeetCode — Longest Common Subsequence (2D Dynamic Programming)](https://www.youtube.com/results?search_query=NeetCode+Longest+Common+Subsequence+DP) (Free on YouTube)
- **Interactive Visualizer:** [USFCA — Longest Common Subsequence Visualizer](https://www.cs.usfca.edu/~galles/visualization/DPLCS.html)

---

## Detailed Explanation

### Intuition & Mental Model

Given two strings `s1` (length $m$) and `s2` (length $n$), a **subsequence** is formed by deleting zero or more characters **without changing the relative order** of the remaining characters (unlike a *substring*, characters do **not** have to be contiguous).
- Example: `"ace"` is a subsequence of `"abcde"`, while `"aec"` is not.

The **Longest Common Subsequence (LCS)** problem asks for the length of the longest string that is a subsequence of **both** `s1` and `s2`. (This is the exact algorithm behind `git diff` and DNA sequence alignment!)

Think about comparing the **last characters** of prefixes `s1[0..i-1]` and `s2[0..j-1]`:
1. **Characters match (`s1[i - 1] == s2[j - 1]`):**
   We definitely include this matching character in our LCS! Strip both characters and add `1` to the diagonal subproblem:
   $$dp[i][j] = 1 + dp[i - 1][j - 1]$$
2. **Characters do NOT match (`s1[i - 1] != s2[j - 1]`):**
   They can't both be the end of the LCS. We try dropping the last character of `s1` (**up**: `dp[i - 1][j]`) OR dropping the last character of `s2` (**left**: `dp[i][j - 1]`), and take the larger one:
   $$dp[i][j] = \max(dp[i - 1][j],\ dp[i][j - 1])$$

---

### Visualization: The 2D String DP Grid

Let `s1 = "abcde"` and `s2 = "ace"`:

```
           ""    a    c    e
      -----------------------
  ""  |    0     0    0    0
  a   |    0   ↘ 1  → 1  → 1     ('a' == 'a' -> 1 + dp[0][0] = 1)
  b   |    0   ↓ 1    1    1     ('b' != 'a','c','e' -> max(up, left))
  c   |    0     1  ↘ 2  → 2     ('c' == 'c' -> 1 + dp[2][1] = 2)
  d   |    0     1    2    2
  e   |    0     1    2  ↘ 3     ('e' == 'e' -> 1 + dp[4][2] = 3)

LCS length = dp[5][3] = 3 ("ace")
```

Notice the three directional arrows in 2D string DP:
- **Diagonal (`↖`)**: Match / consume one character from **both** strings (`dp[i - 1][j - 1]`).
- **Up (`↑`)**: Skip / delete character from `s1` (`dp[i - 1][j]`).
- **Left (`←`)**: Skip / delete character from `s2` (`dp[i][j - 1]`).

---

### The 2D String DP Family (LCS & Edit Distance)

Once you master the LCS grid, you immediately unlock **Edit Distance (Levenshtein Distance)**, **Shortest Common Supersequence**, **Distinct Subsequences**, and **Longest Common Substring**:

| Problem | Match (`s1[i-1] == s2[j-1]`) | Mismatch (`s1[i-1] != s2[j-1]`) | Base Case (`i=0` or `j=0`) |
|---|---|---|---|
| **LCS** | `1 + dp[i-1][j-1]` | `max(dp[i-1][j], dp[i][j-1])` | `0` |
| **Longest Common Substring** | `1 + dp[i-1][j-1]` | `0` (must reset!) | `0` |
| **Edit Distance** | `dp[i-1][j-1]` (0 cost) | `1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])` (delete, insert, replace) | `dp[i][0] = i`, `dp[0][j] = j` |
| **Min Deletions to Make Equal** | Same as LCS: `m + n - 2 * LCS` | — | — |

---

### Java Pattern Templates

#### Template 1: 2D Tabulation (with Optional String Reconstruction)

```java
public class LCSPattern {

    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        // Extra row 0 and col 0 represent empty prefixes (value 0)
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    dp[i][j] = 1 + dp[i - 1][j - 1]; // Match: diagonal + 1
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]); // Max(up, left)
                }
            }
        }

        return dp[m][n];
    }

    // Bonus: Reconstruct the actual LCS string by walking backwards from (m, n)
    public String reconstructLCS(String s1, String s2, int[][] dp) {
        StringBuilder sb = new StringBuilder();
        int i = s1.length(), j = s2.length();
        while (i > 0 && j > 0) {
            if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                sb.append(s1.charAt(i - 1));
                i--;
                j--;
            } else if (dp[i - 1][j] > dp[i][j - 1]) {
                i--;
            } else {
                j--;
            }
        }
        return sb.reverse().toString();
    }
}
```

#### Template 2: Space-Optimized LCS ($O(\min(m, n))$ Space)

Since row `i` only ever reads from row `i - 1`, we only need two 1D rows (or a single row with a `prevDiag` variable):

```java
public class LCSSpaceOptimized {

    public int longestCommonSubsequence(String s1, String s2) {
        // Ensure s2 is the shorter string so space is O(min(m, n))
        if (s1.length() < s2.length()) {
            String tmp = s1;
            s1 = s2;
            s2 = tmp;
        }

        int m = s1.length(), n = s2.length();
        int[] dp = new int[n + 1];

        for (int i = 1; i <= m; i++) {
            int prevDiag = 0; // Holds dp[i - 1][j - 1]
            for (int j = 1; j <= n; j++) {
                int temp = dp[j]; // Save dp[i - 1][j] before overwriting
                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                    dp[j] = 1 + prevDiag;
                } else {
                    dp[j] = Math.max(dp[j], dp[j - 1]);
                }
                prevDiag = temp;
            }
        }
        return dp[n];
    }
}
```

---

### Time & Space Complexity

| Version | Time Complexity | Space Complexity |
|---|---|---|
| **2D Tabulation** | $O(m \cdot n)$ | $O(m \cdot n)$ |
| **1D Space-Optimized** | $O(m \cdot n)$ | $O(\min(m, n))$ |

---

### Closing Notes

- **Use 1-indexed DP (`new int[m + 1][n + 1]`):** Padding row `0` and column `0` with `0`s eliminates all `i == 0` / `j == 0` bounds-checking inside the nested loops. Just remember to compare `s1.charAt(i - 1)` with `s2.charAt(j - 1)`.
- **Subsequence vs Substring:** In Longest Common **Subsequence**, a mismatch takes `Math.max(up, left)`. In Longest Common **Substring**, a mismatch resets `dp[i][j] = 0` and you track `maxLen` globally across all cells!
- **Watch out for `prevDiag` in 1D optimization:** Saving `int temp = dp[j]` *before* updating `dp[j]` is essential because `dp[j]` gets overwritten with `dp[i][j]`, and the next column `j + 1` needs the old `dp[i - 1][j]` as its diagonal.
- **Edit Distance connection:** In Edit Distance, `dp[i][0] = i` and `dp[0][j] = j` (converting a string of length `i` to `""` requires `i` deletions), whereas in LCS those borders are `0`.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Longest Common Subsequence | Medium | [NeetCode](https://neetcode.io/problems/longest-common-subsequence) | [LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence/) |
| [ ] | Edit Distance | Medium | [NeetCode](https://neetcode.io/problems/edit-distance) | [LeetCode 72](https://leetcode.com/problems/edit-distance/) |
| [ ] | Distinct Subsequences | Hard | [NeetCode](https://neetcode.io/problems/count-subsequences) | [LeetCode 115](https://leetcode.com/problems/distinct-subsequences/) |
| [ ] | Delete Operation for Two Strings | Medium | — | [LeetCode 583](https://leetcode.com/problems/delete-operation-for-two-strings/) |
| [ ] | Edit Distance (CSES) | Medium | — | [CSES 1639](https://cses.fi/problemset/task/1639) |

### Hints

<details>
<summary>Hint: Longest Common Subsequence</summary>

Direct application of the `dp[m + 1][n + 1]` template: match -> `1 + dp[i - 1][j - 1]`, mismatch -> `Math.max(dp[i - 1][j], dp[i][j - 1])`.
- **Target Complexity:** Time $O(mn)$, Space $O(\min(m, n))$.
</details>

<details>
<summary>Hint: Edit Distance</summary>

Initialize `dp[i][0] = i` and `dp[0][j] = j`. If `word1[i-1] == word2[j-1]`, `dp[i][j] = dp[i-1][j-1]`. Else `dp[i][j] = 1 + Math.min(dp[i-1][j-1], Math.min(dp[i-1][j], dp[i][j-1]))` (replace, delete, insert).
- **Target Complexity:** Time $O(mn)$, Space $O(\min(m, n))$.
</details>

<details>
<summary>Hint: Distinct Subsequences</summary>

Let `dp[i][j]` = number of ways `s[0..i-1]` forms `t[0..j-1]`. Base case: `dp[i][0] = 1` (empty `t` is formed in 1 way). Always carry over `dp[i-1][j]` (skip `s[i-1]`); if `s[i-1] == t[j-1]`, also add `dp[i-1][j-1]` (use `s[i-1]`).
- **Target Complexity:** Time $O(mn)$, Space $O(n)$.
</details>

<details>
<summary>Hint: Delete Operation for Two Strings</summary>

To make `word1` and `word2` equal with minimum deletions, keep their **LCS** intact and delete everything else! Answer = `word1.length() + word2.length() - 2 * lcs(word1, word2)`.
- **Target Complexity:** Time $O(mn)$, Space $O(\min(m, n))$.
</details>

<details>
<summary>Hint: Edit Distance (CSES 1639)</summary>

Identical to LeetCode 72 with string lengths up to `5000`. Using the 1D / 2-row space optimization (`int[] prev`, `int[] curr`) avoids allocating a $5001 \times 5001$ int matrix (~100 MB) and runs much faster due to CPU cache locality!
- **Target Complexity:** Time $O(mn)$, Space $O(n)$.
</details>
