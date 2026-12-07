# 08. Factorial

> **Course:** DSA for Beginners > **Section:** Recursion | **Prev:** [07. Queues](../02-linked-lists/07-queues.md) | **Next:** [09. Fibonacci Sequence](./09-fibonacci-sequence.md)

---

## Video Resource

- **Video:** [Recursion in Programming - Full Course (freeCodeCamp / MyCodeSchool)](https://www.youtube.com/results?search_query=mycodeschool+recursion+call+stack+factorial) — Clear visual walkthrough of how recursion uses the system call stack.
- **Visualizer:** [USFCA Recursion Visualizer (Factorial)](https://www.cs.usfca.edu/~galles/visualization/RecFact.html) — Watch stack frames get pushed and popped in real time.

---

## Detailed Explanation

### Intuition & Mental Model

**Recursion** is when a function solves a problem by calling **itself** on a smaller version of the same problem.

Every recursive function has two mandatory parts:
1. **Base Case**: The smallest, trivial subproblem that stops the recursion. Without a base case, the function calls itself forever until Java throws a `StackOverflowError`.
2. **Recursive Case**: The rule that breaks the current problem down into a smaller subproblem and combines the result.

The classic example of **one-branch recursion** (where each call makes at most **one** recursive call) is the **Factorial** of a non-negative integer $n$, written $n!$:

$$n! = n \times (n - 1) \times (n - 2) \times \dots \times 2 \times 1$$

Notice the self-similar structure:
- $5! = 5 \times 4!$
- $4! = 4 \times 3!$
- $3! = 3 \times 2!$
- $2! = 2 \times 1!$
- $1! = 1$ (and by definition, $0! = 1$)

So we can express it as a recurrence relation:

$$\text{factorial}(n) = \begin{cases} 1 & \text{if } n \le 1 \\ n \times \text{factorial}(n - 1) & \text{if } n > 1 \end{cases}$$

### Visualization: The Call Stack

When `factorial(4)` runs, Java allocates a **stack frame** on the JVM call stack for each function call. Each frame pauses while waiting for the next call to return, then resumes as the stack **unwinds**:

```text
  PHASE 1: Winding (Pushing frames)        PHASE 2: Unwinding (Popping frames)

  +-------------------------+              +-------------------------+
  | factorial(1) -> base: 1 |              | factorial(1) returns  1 |
  +-------------------------+              +-------------------------+
  | factorial(2) waits 2*?  |              | factorial(2) = 2 * 1 = 2|
  +-------------------------+              +-------------------------+
  | factorial(3) waits 3*?  |              | factorial(3) = 3 * 2 = 6|
  +-------------------------+              +-------------------------+
  | factorial(4) waits 4*?  |              | factorial(4) = 4 * 6 =24|
  +-------------------------+              +-------------------------+
       Call Stack grows                          Call Stack shrinks
```

```mermaid
flowchart TD
    A["factorial(4)"] -->|"calls"| B["factorial(3)"]
    B -->|"calls"| C["factorial(2)"]
    C -->|"calls"| D["factorial(1) [Base Case]"]
    D -.->|"returns 1"| C
    C -.->|"returns 2 * 1 = 2"| B
    B -.->|"returns 3 * 2 = 6"| A
    A -.->|"returns 4 * 6 = 24"| E["Final Result: 24"]
```

Notice that because each call makes only **one** recursive call, the call graph is a straight chain of depth $n$. That is why it is called **one-branch recursion**.

---

### Java Implementation

#### 1. Recursive vs. Iterative Implementation

```java
public class Factorial {

    // One-branch recursion: Time O(n), Space O(n) due to call stack
    public static long factorialRecursive(int n) {
        if (n < 0) {
            throw new IllegalArgumentException("n must be non-negative");
        }
        // Base case
        if (n <= 1) {
            return 1L;
        }
        // Recursive case
        return n * factorialRecursive(n - 1);
    }

    // Iterative approach: Time O(n), Space O(1)
    public static long factorialIterative(int n) {
        if (n < 0) {
            throw new IllegalArgumentException("n must be non-negative");
        }
        long result = 1L;
        for (int i = 2; i <= n; i++) {
            result *= i;
        }
        return result;
    }
}
```

#### 2. Java Gotchas: Integer Overflow & Tail Call Optimization

- **Overflow**: `int` overflows at $13!$ (`13! = 6,227,020,800 > 2,147,483,647`), and even `long` overflows at $21!$. For arbitrary-precision factorials in Java, use `java.math.BigInteger`:

```java
import java.math.BigInteger;

public static BigInteger factorialBig(int n) {
    BigInteger result = BigInteger.ONE;
    for (int i = 2; i <= n; i++) {
        result = result.multiply(BigInteger.valueOf(i));
    }
    return result;
}
```

- **No Tail Call Optimization (TCO) in Java**: Unlike Scheme or Scala, the JVM does **not** optimize tail recursion into a loop. Deep recursion (typically $n \approx 10{,}000+$ depending on stack size) will throw a `StackOverflowError`. Whenever a problem is simple one-branch recursion, converting it to an iterative loop saves $O(n)$ stack space.

---

### Time & Space Complexity

| Approach | Time Complexity | Space Complexity | Why? |
| :--- | :--- | :--- | :--- |
| **Recursive** | $O(n)$ | $O(n)$ | Makes $n$ function calls; up to $n$ stack frames live on the call stack simultaneously. |
| **Iterative** | $O(n)$ | $O(1)$ | Loops $n$ times using only a constant number of variables. |

---

### Closing Notes

- **Trust the recursive leap of faith**: Assume `factorial(n - 1)` already returns the right answer, and focus only on how to compute `factorial(n)` from it.
- **Always check your base case first**: Ensure every recursive step strictly moves closer to the base case (`n - 1` moves toward `1`).
- **One-branch recursion $\iff$ a loop**: Any one-branch recursive algorithm can be rewritten iteratively to reduce space complexity from $O(n)$ to $O(1)$.
- **Watch for overflow**: Factorials grow faster than exponentials ($n! \gg 2^n$). Use `long` or `BigInteger` in Java when $n \ge 13$.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Reverse Linked List (Recursive) | Easy | [NeetCode](https://neetcode.io/problems/reverse-a-linked-list) | [LeetCode 206](https://leetcode.com/problems/reverse-linked-list/) |
| [ ] | Pow(x, n) | Medium | [NeetCode](https://neetcode.io/problems/pow-x-n) | [LeetCode 50](https://leetcode.com/problems/powx-n/) |
| [ ] | Power of Two | Easy | — | [LeetCode 231](https://leetcode.com/problems/power-of-two/) |
| [ ] | Recursion: Factorial | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/30-recursion/problem) |
| [ ] | Weird Algorithm | Easy | — | [CSES 1068](https://cses.fi/problemset/task/1068) |

### Hints

<details>
<summary>Hint: Reverse Linked List (Recursive)</summary>

- **Approach**: Base case is `head == null || head.next == null`. Recursively reverse `head.next` to get `newHead`. Then point `head.next.next = head` and `head.next = null` to reverse the current link.
- **Target Complexity**: Time $O(n)$, Space $O(n)$ (recursion stack).

</details>

<details>
<summary>Hint: Pow(x, n)</summary>

- **Approach**: Instead of multiplying $n$ times ($O(n)$), use binary exponentiation (one-branch recursion halving $n$ each step): `half = pow(x, n / 2)`. If `n` is even, return `half * half`; if odd, multiply by one extra `x`. Watch out for `n == Integer.MIN_VALUE` by converting `n` to `long`.
- **Target Complexity**: Time $O(\log n)$, Space $O(\log n)$ recursive (or $O(1)$ iterative).

</details>

<details>
<summary>Hint: Power of Two</summary>

- **Approach**: Base cases: if `n <= 0` return `false`; if `n == 1` return `true`. Recursive step: if `n % 2 != 0` return `false`, otherwise return `isPowerOfTwo(n / 2)`. (Bonus: bit trick `n > 0 && (n & (n - 1)) == 0` does it in $O(1)$!)
- **Target Complexity**: Time $O(\log n)$, Space $O(\log n)$ recursive.

</details>

<details>
<summary>Hint: Recursion: Factorial</summary>

- **Approach**: Direct implementation of `factorial(n) = n * factorial(n - 1)` with base case `n <= 1` returning `1`. Use `long` if $n$ can exceed 12.
- **Target Complexity**: Time $O(n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Weird Algorithm</summary>

- **Approach**: Simulate the Collatz conjecture recursively (or iteratively): print `n`; base case `n == 1`; if `n` is even recurse on `n / 2`, else recurse on `3 * n + 1`. Make sure to use `long` in Java because intermediate values easily overflow 32-bit `int`!
- **Target Complexity**: Depends on stopping time of $n$; use `long` and `StringBuilder` for fast output.

</details>
