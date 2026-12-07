# 09. Fibonacci Sequence

> **Course:** DSA for Beginners > **Section:** Recursion | **Prev:** [08. Factorial](./08-factorial.md) | **Next:** [10. Insertion Sort](../04-sorting/10-insertion-sort.md)

---

## Video Resource

- **Video:** [Fibonacci & Two-Branch Recursion (NeetCode / Abdul Bari)](https://www.youtube.com/results?search_query=fibonacci+recursion+tree+time+complexity+2%5En) — Visual breakdown of why naive Fibonacci takes $O(2^n)$ time and how its recursion tree looks.
- **Visualizer:** [VisuAlgo Recursion Tree / DAG](https://visualgo.net/en/recursion) — Draw the recursion tree for `fib(n)` and see duplicate subproblems light up.

---

## Detailed Explanation

### Intuition & Mental Model

In [08. Factorial](./08-factorial.md), each recursive call made **one** recursive call (a straight line). Now consider **two-branch recursion**, where each call spawns **two** recursive calls, forming a **binary tree** of calls.

The **Fibonacci Sequence** starts with $0$ and $1$, and every subsequent number is the sum of the two preceding numbers:

$$0,\; 1,\; 1,\; 2,\; 3,\; 5,\; 8,\; 13,\; 21,\; 34,\; \dots$$

Its recurrence relation is:

$$F(n) = \begin{cases} 0 & \text{if } n = 0 \\ 1 & \text{if } n = 1 \\ F(n - 1) + F(n - 2) & \text{if } n \ge 2 \end{cases}$$

### Visualization: The Recursion Tree & Exponential Explosion

Let's trace `fib(5)`. Notice how `fib(3)` is computed **2 times**, `fib(2)` is computed **3 times**, and `fib(1)` is computed **5 times**:

```mermaid
flowchart TD
    F5["fib(5)"] --> F4["fib(4)"]
    F5 --> F3b["fib(3) *"]
    F4 --> F3a["fib(3) *"]
    F4 --> F2b["fib(2) **"]
    F3a --> F2a["fib(2) **"]
    F3a --> F1a["fib(1)"]
    F2a --> F1b["fib(1)"]
    F2a --> F0a["fib(0)"]
    F2b --> F1c["fib(1)"]
    F2b --> F0b["fib(0)"]
    F3b --> F2c["fib(2) **"]
    F3b --> F1d["fib(1)"]
    F2c --> F1e["fib(1)"]
    F2c --> F0c["fib(0)"]
```

Every level of the tree roughly **doubles** the number of calls:

```text
Level 0:            fib(n)                     ->  1 call   (2^0)
Level 1:     fib(n-1)     fib(n-2)             ->  2 calls  (2^1)
Level 2:   f(n-2) f(n-3) f(n-3) f(n-4)         ->  4 calls  (2^2)
...
Level k:   ...                                 ->  2^k calls
```

Total nodes in a binary tree of height $n$:

$$1 + 2 + 4 + \dots + 2^n = 2^{n+1} - 1 = O(2^n)$$

*(Technically the tight bound is $O(\phi^n)$ where $\phi \approx 1.618$ is the golden ratio, since the right branch shrinks by 2 instead of 1, but in interviews $O(2^n)$ is the standard upper bound.)*

### Why Space Complexity is $O(n)$, NOT $O(2^n)$

A very common misconception is thinking the space complexity is $O(2^n)$. It is **not**!
The JVM executes recursion **depth-first** (left branch completely finishes and pops off the stack before the right branch starts). At any single moment, the maximum number of stack frames on the call stack equals the **height** of the recursion tree, which is $n$.

---

### Java Implementation

```java
public class Fibonacci {

    // 1. Naive Two-Branch Recursion: Time O(2^n), Space O(n)
    // Great for understanding recursion trees, terrible for n > 40!
    public static int fibRecursive(int n) {
        if (n <= 1) {
            return n;
        }
        return fibRecursive(n - 1) + fibRecursive(n - 2);
    }

    // 2. Preview of Optimization — Iterative (Bottom-Up): Time O(n), Space O(1)
    // We'll explore Memoization & Dynamic Programming deeply in Section 12!
    public static int fibIterative(int n) {
        if (n <= 1) {
            return n;
        }
        int prev2 = 0; // F(0)
        int prev1 = 1; // F(1)
        for (int i = 2; i <= n; i++) {
            int curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

#### Java Gotcha: Execution Order & Overflow
- In `fibRecursive(n - 1) + fibRecursive(n - 2)`, Java always evaluates the left operand `fibRecursive(n - 1)` **completely** before calling `fibRecursive(n - 2)`.
- `fib(46) = 1,836,311,903` is the largest Fibonacci number that fits in a signed 32-bit `int`. For $n \ge 47$, use `long` (fits up to `fib(92)`).

---

### Time & Space Complexity

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Naive Recursion** | $O(2^n)$ | $O(n)$ | Recomputes overlapping subproblems exponentially; stack depth is $n$. |
| **Memoization (Top-Down DP)** | $O(n)$ | $O(n)$ | Caches each `fib(k)` once in an array/map (covered in Dynamic Programming). |
| **Iterative (Bottom-Up)** | $O(n)$ | $O(1)$ | Keeps only the last two values in variables. |

---

### Closing Notes

- **Branching factor determines time**: A recursion tree with branching factor $b$ and depth $d$ takes roughly $O(b^d)$ time. Here $b = 2, d = n \implies O(2^n)$.
- **Tree height determines space**: Recursive space complexity is proportional to the **maximum call stack depth** (height of the tree), not the total number of calls.
- **Overlapping subproblems are a red flag**: Whenever your recursion tree repeats the same inputs (like `fib(3)` and `fib(2)`), that is the signal that **Dynamic Programming** can dramatically speed it up.
- **Two-branch recursion is still essential**: When subproblems do *not* overlap (like Merge Sort or tree traversals), two-branch recursion is the exact right tool.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Fibonacci Number | Easy | — | [LeetCode 509](https://leetcode.com/problems/fibonacci-number/) |
| [ ] | Climbing Stairs | Easy | [NeetCode](https://neetcode.io/problems/climbing-stairs) | [LeetCode 70](https://leetcode.com/problems/climbing-stairs/) |
| [ ] | N-th Tribonacci Number | Easy | — | [LeetCode 1137](https://leetcode.com/problems/n-th-tribonacci-number/) |
| [ ] | Tower of Hanoi | Medium | — | [CSES 2165](https://cses.fi/problemset/task/2165) |

### Hints

<details>
<summary>Hint: Fibonacci Number</summary>

- **Approach**: Implement the naive recursive version first to verify it works for small $n \le 30$, then rewrite it iteratively with two variables (`prev2`, `prev1`) to bring time from $O(2^n)$ down to $O(n)$.
- **Target Complexity**: Time $O(n)$, Space $O(1)$ (iterative).

</details>

<details>
<summary>Hint: Climbing Stairs</summary>

- **Approach**: To reach step $n$, your last move was either 1 step from $n - 1$ or 2 steps from $n - 2$. So `ways(n) = ways(n - 1) + ways(n - 2)` — it is literally Fibonacci shifted by 1! Note: naive recursion will Time Limit Exceed (TLE) for $n = 45$, so use memoization or an iterative loop.
- **Target Complexity**: Time $O(n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: N-th Tribonacci Number</summary>

- **Approach**: Same pattern as Fibonacci, except each term is the sum of the previous **three** terms: $T(n) = T(n-1) + T(n-2) + T(n-3)$ with $T(0)=0, T(1)=1, T(2)=1$. Naive recursion would be $O(3^n)$; track 3 rolling variables instead.
- **Target Complexity**: Time $O(n)$, Space $O(1)$.

</details>

<details>
<summary>Hint: Tower of Hanoi</summary>

- **Approach**: Classic two-branch recursion where subproblems do NOT overlap. To move $n$ disks from `from` to `to` using `aux`: (1) move $n - 1$ disks from `from` to `aux`, (2) move the largest disk from `from` to `to`, (3) move $n - 1$ disks from `aux` to `to`. Total moves is always $2^n - 1$.
- **Target Complexity**: Time $O(2^n)$ (optimal since you must print $2^n - 1$ moves), Space $O(n)$.

</details>
