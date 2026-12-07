# 00. Introduction & Big-O Complexity

> **Course:** DSA for Beginners > **Section:** About | **Prev:** [DSA Roadmap](../../README.md) | **Next:** [01. RAM](../01-arrays/01-ram.md)

## Video Resource

- **Video:** [Big-O Notation — Full Course (NeetCode on YouTube)](https://www.youtube.com/results?search_query=NeetCode+Big-O+Notation+Full+Course) — Clear, interview-focused walkthrough of every Big-O complexity class with real code examples.
- **Visualizer:** [Big-O Cheat Sheet & Growth Chart](https://www.bigocheatsheet.com/) — Interactive complexity reference comparing data structures and sorting algorithms.

## Detailed Explanation

### Why Data Structures & Algorithms?

Writing code that *works* is only half the battle. Writing code that still works when your input grows from **10 users to 10 million users** is what separates a prototype from production engineering.

- **Data Structures** determine *how* data is organized in memory so that specific operations (lookup, insertion, deletion, search) are fast.
- **Algorithms** are step-by-step procedures that operate on those data structures to solve a problem cleanly and efficiently.

### The Mental Model for Big-O Notation

When we ask *"How fast is this algorithm?"*, measuring wall-clock time in milliseconds is unreliable—your laptop is faster than a Raspberry Pi, and background processes skew results. Instead, we measure **how the number of operations grows as the input size $n$ grows toward infinity**.

That growth rate is **Big-O notation** ($O(\cdot)$), which represents the **asymptotic upper bound** (worst-case growth).

Two golden rules for simplifying Big-O:
1. **Drop constants:** $O(2n)$ and $O(n + 500)$ both simplify to $O(n)$. As $n \to \infty$, constant multipliers don't change the *shape* of the curve.
2. **Keep only the dominant term:** $O(n^2 + n + 10)$ simplifies to $O(n^2)$. When $n = 10{,}000$, $n^2 = 100{,}000{,}000$ completely dwarfs $n = 10{,}000$.

### Growth Rate Visualization

```
Operations (Time)
  ^
  |  O(2^n)   O(n^2)
  |    |      /
  |    |     /       O(n log n)
  |    |    /       /
  |    |   /      /        O(n)
  |    |  /     /        /
  |    | /    /        /
  |    |/   /        /         O(log n)
  |    |  /        /       ___/
  |    | /       /   _____/
  |____|/______/____/_______________ O(1)
  +----------------------------------------> Input Size (n)
```

Concrete numbers make the difference obvious:

| Complexity | Name | $n = 10$ | $n = 100$ | $n = 1{,}000$ | Typical Example |
| :--- | :--- | ---: | ---: | ---: | :--- |
| $O(1)$ | Constant | 1 | 1 | 1 | Array index lookup `arr[i]` |
| $O(\log n)$ | Logarithmic | ~3 | ~7 | ~10 | Binary search |
| $O(n)$ | Linear | 10 | 100 | 1,000 | Single loop scanning an array |
| $O(n \log n)$ | Linearithmic | ~33 | ~664 | ~9,966 | Merge sort, `Arrays.sort()` |
| $O(n^2)$ | Quadratic | 100 | 10,000 | 1,000,000 | Nested loops over all pairs |
| $O(2^n)$ | Exponential | 1,024 | $1.26 \times 10^{30}$ | Universe heat death | Naive recursive Fibonacci / subsets |

> **Rule of thumb for coding platforms (LeetCode / CSES):** Modern judges execute roughly **$10^8$ simple operations per second**. If $n \le 10^5$, an $O(n^2)$ algorithm ($10^{10}$ ops) will **Time Limit Exceeded (TLE)**—you need $O(n \log n)$ or $O(n)$.

### Time Complexity vs. Space Complexity

- **Time Complexity** counts the number of elementary operations as a function of $n$.
- **Space Complexity** counts the **auxiliary memory** your algorithm allocates (arrays, hash maps, recursion call stack frames) as a function of $n$. Input storage itself is usually excluded unless stated otherwise.

### Java Examples of Common Complexity Classes

```java
import java.util.HashMap;
import java.util.Map;

public class BigOExamples {

    // O(1) Time | O(1) Space — Constant
    // Independent of array length; direct offset calculation in memory.
    public static int getFirst(int[] nums) {
        return nums[0];
    }

    // O(n) Time | O(1) Space — Linear
    // Visits each element once; only uses one extra integer variable.
    public static int sumArray(int[] nums) {
        int total = 0;
        for (int num : nums) {
            total += num;
        }
        return total;
    }

    // O(n^2) Time | O(1) Space — Quadratic
    // For every element, compares against every subsequent element.
    public static boolean hasDuplicateBruteForce(int[] nums) {
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] == nums[j]) {
                    return true;
                }
            }
        }
        return false;
    }

    // O(n) Time | O(n) Space — Trading space for speed!
    // Stores seen values in a HashMap/HashSet for O(1) average lookup.
    public static boolean hasDuplicateOptimal(int[] nums) {
        Map<Integer, Boolean> seen = new HashMap<>();
        for (int num : nums) {
            if (seen.containsKey(num)) {
                return true;
            }
            seen.put(num, true);
        }
        return false;
    }

    // O(log n) Time | O(1) Space — Logarithmic
    // Halves the search space on every iteration.
    public static int countHalvings(int n) {
        int steps = 0;
        while (n > 1) {
            n /= 2;
            steps++;
        }
        return steps;
    }
}
```

### Java Gotcha: Hidden $O(n)$ Operations

Not every single line of Java is $O(1)$! Watch out for hidden loops inside library methods:

- `String s = ""; s += "a";` inside a loop is **$O(n^2)$** overall because Java `String` is immutable and copies the entire string on every concatenation. Use `StringBuilder` for **$O(n)$** total time.
- `list.contains(x)` on an `ArrayList` is **$O(n)$**, whereas `set.contains(x)` on a `HashSet` is **$O(1)$** average.
- `Arrays.copyOf(arr, n)` is **$O(n)$**.

### Time & Space Complexity Summary

| Pattern in Code | Time Complexity | Why |
| :--- | :--- | :--- |
| Direct arithmetic, variable assignment, `arr[i]` | $O(1)$ | Fixed number of CPU instructions |
| Loop multiplying/dividing counter by 2 | $O(\log n)$ | Runs $\log_2 n$ iterations |
| Single loop `0 .. n-1` | $O(n)$ | Visits each element once |
| Two sequential loops `0 .. n-1` then `0 .. n-1` | $O(n)$ | $O(n + n) = O(2n) = O(n)$ |
| Two loops over *different* inputs `n` and `m` | $O(n + m)$ | Cannot drop a separate variable! |
| Nested loops `0 .. n-1` and `0 .. n-1` | $O(n^2)$ | $n$ iterations $\times$ $n$ iterations |
| Nested loops over `n` and `m` | $O(n \cdot m)$ | $n$ outer $\times$ $m$ inner |

### Closing Notes

- **Never confuse different input variables:** If a function takes two arrays of sizes $n$ and $m$, looping over both sequentially is $O(n + m)$, NOT $O(n)$.
- **Time-Space Tradeoff:** Many interview optimizations reduce time from $O(n^2)$ to $O(n)$ by spending $O(n)$ extra space (e.g., a `HashMap` or `HashSet`).
- **Always check constraints first:** On LeetCode, reading `1 <= nums.length <= 10^5` immediately tells you what target complexity you need before writing a single line of code.
- **Amortized vs. Worst-Case:** Sometimes an operation is expensive occasionally (like resizing an `ArrayList`) but cheap on average—we'll formalize this in [03. Dynamic Arrays](../01-arrays/03-dynamic-arrays.md).

## Suggested Problems

Warm up with a few classic problems where noticing Big-O complexity immediately guides you from a brute-force solution to an optimal one.

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Contains Duplicate | Easy | [NeetCode](https://neetcode.io/problems/duplicate-integer) | [LeetCode #217](https://leetcode.com/problems/contains-duplicate/) |
| [ ] | Two Sum | Easy | [NeetCode](https://neetcode.io/problems/two-integer-sum) | [LeetCode #1](https://leetcode.com/problems/two-sum/) |
| [ ] | Valid Anagram | Easy | [NeetCode](https://neetcode.io/problems/is-anagram) | [LeetCode #242](https://leetcode.com/problems/valid-anagram/) |
| [ ] | Missing Number | Easy | [NeetCode](https://neetcode.io/problems/missing-number) | [LeetCode #268](https://leetcode.com/problems/missing-number/) |
| [ ] | Weird Algorithm (Collatz) | Easy | — | [CSES #1068](https://cses.fi/problemset/task/1068) |

### Hints

<details>
<summary>Hint: Contains Duplicate</summary>
Brute force checks every pair in $O(n^2)$ time. Can you remember which elements you've already seen in $O(1)$ average lookup time using a `HashSet<Integer>`?  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Two Sum</summary>
Instead of checking every pair $(i, j)$ in $O(n^2)$, as you iterate through `nums[i]`, ask: *"Have I already seen `target - nums[i]`?"* Store each value and its index in a `HashMap<Integer, Integer>`.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Valid Anagram</summary>
Two strings are anagrams if they have the exact same frequency of every character. Since lowercase English letters are only 26 characters, you can count them in a fixed `int[26]` array (increment for `s`, decrement for `t`, verify all zeros).  
**Target:** $O(n)$ Time, $O(1)$ Space (26-element array).
</details>

<details>
<summary>Hint: Missing Number</summary>
The sum of integers from $0$ to $n$ is given by Gauss's formula $\frac{n(n+1)}{2}$. Subtract the actual sum of the array to find the missing number without sorting or extra space!  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>

<details>
<summary>Hint: Weird Algorithm (CSES)</summary>
Simulate the process directly, but watch out for **32-bit integer overflow**! When $n$ starts near $10^6$, multiplying by $3$ repeatedly exceeds `Integer.MAX_VALUE` ($2^{31}-1$). Use Java `long` instead of `int`.  
**Target:** Simulation in $O(\text{steps})$ Time, $O(1)$ Space.
</details>
