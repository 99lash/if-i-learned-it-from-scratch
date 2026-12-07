# 34. Bit Operations

> **Course:** DSA for Beginners > **Section:** Bit Manipulation | **Prev:** [33. 2-Dimension DP](../11-dynamic-programming/33-2d-dp.md) | **Next:** [Advanced 01. Kadane's Algorithm](../../02-advanced-algorithms/01-arrays/01-kadanes-algorithm.md)

## Video Resource

- **Video:** [Bit Manipulation Explained — NeetCode / CS50](https://www.youtube.com/results?search_query=neetcode+bit+manipulation+single+number+number+of+1+bits) (Free on YouTube)
- **Interactive Visualizer:** [Bitwise Visualizer (Binary & Shifts)](https://visualgo.net/en/bitmask)

## Detailed Explanation

### Intuition & Mental Model

Under the hood, computers don't store decimal numbers—they store sequences of **bits** (`0`s and `1`s). In Java, an `int` is always a **32-bit signed two's complement integer** (and a `long` is 64-bit).

Bitwise operators let us manipulate individual bits directly in a single CPU instruction ($O(1)$ time, $O(1)$ space). Mastering just **6 operators** and **5 idioms** unlocks an entire category of interview problems!

### The Java Bitwise Operators

| Operator | Name | Example (4-bit) | What It Does |
| :---: | :--- | :--- | :--- |
| `&` | AND | `1010 & 1100 = 1000` | `1` only if **both** bits are `1` (used to **check** or **clear** bits) |
| `\|` | OR | `1010 \| 1100 = 1110` | `1` if **either** bit is `1` (used to **set** bits) |
| `^` | XOR | `1010 ^ 1100 = 0110` | `1` if bits are **different** (used to **toggle** or **cancel pairs**) |
| `~` | NOT | `~1010 = 0101` | Flips every bit (`0 -> 1`, `1 -> 0`) |
| `<<` | Left Shift | `0011 << 1 = 0110` | Shifts left, fills right with `0` ($\times 2^k$) |
| `>>` | Arithmetic Right Shift | `1100 >> 1 = 1110` | Shifts right, **preserves sign bit** (fills left with `1` for negative numbers) |
| `>>>` | Logical (Unsigned) Right Shift | `1100 >>> 1 = 0110` | Shifts right, **always fills left with `0`** (Java-specific!) |

### Visualization

```
1. XOR Pair Cancellation (a ^ a = 0, a ^ 0 = a):
   nums = [4, 1, 2, 1, 2]
   4 ^ 1 ^ 2 ^ 1 ^ 2 = 4 ^ (1 ^ 1) ^ (2 ^ 2) = 4 ^ 0 ^ 0 = 4!

2. Brian Kernighan's Trick: n & (n - 1) clears the LOWEST set bit!
   n       = 1 0 1 1 0 0  (44)
   n - 1   = 1 0 1 0 1 1  (43)   <-- lowest '1' becomes '0', trailing '0's become '1's
   -----------------------
   n&(n-1) = 1 0 1 0 0 0  (40)   <-- lowest set bit is GONE!

   Repeat until n == 0 -> loop runs ONLY once per '1' bit!
```

### The 5 Essential Bitwise Idioms

1. **Check if the $i$-th bit is `1`**: `(n & (1 << i)) != 0` (or `((n >>> i) & 1) == 1`)
2. **Set the $i$-th bit to `1`**: `n | (1 << i)`
3. **Clear the $i$-th bit to `0`**: `n & ~(1 << i)`
4. **Toggle (flip) the $i$-th bit**: `n ^ (1 << i)`
5. **Check if `n` is a Power of Two**: `n > 0 && (n & (n - 1)) == 0` *(a power of two has exactly one `1` bit, so clearing the lowest set bit leaves `0`!)*

### Java Implementation

```java
public class BitOperations {

    // 1. Count set bits (Hamming Weight) using Brian Kernighan's algorithm
    // Time: O(k) where k = number of 1-bits (at most 32), Space: O(1)
    public static int countSetBits(int n) {
        int count = 0;
        while (n != 0) {
            n &= (n - 1); // clears the lowest set bit
            count++;
        }
        return count;
    }

    // 2. Count set bits using unsigned right shift (>>>)
    // IMPORTANT in Java: use >>> (NOT >>) so negative ints terminate!
    public static int countSetBitsShift(int n) {
        int count = 0;
        while (n != 0) {
            count += (n & 1);
            n >>>= 1;
        }
        return count;
    }

    // 3. Find the single non-duplicate number in an array where every other number appears twice
    // Time: O(n), Space: O(1)
    public static int singleNumber(int[] nums) {
        int xor = 0;
        for (int num : nums) {
            xor ^= num;
        }
        return xor;
    }

    // 4. Reverse all 32 bits of an integer
    // Time: O(1) (32 iterations), Space: O(1)
    public static int reverseBits(int n) {
        int res = 0;
        for (int i = 0; i < 32; i++) {
            res = (res << 1) | (n & 1);
            n >>>= 1;
        }
        return res;
    }

    // 5. Common single-bit helpers (0-indexed from the right)
    public static boolean isBitSet(int n, int i) { return (n & (1 << i)) != 0; }
    public static int setBit(int n, int i)       { return n | (1 << i); }
    public static int clearBit(int n, int i)     { return n & ~(1 << i); }
    public static int toggleBit(int n, int i)    { return n ^ (1 << i); }
    public static boolean isPowerOfTwo(int n)    { return n > 0 && (n & (n - 1)) == 0; }
}
```

### Critical Java Bit Manipulation Gotchas

- **Always use `>>>` instead of `>>` when looping `while (n != 0)`**: In Java, `int` is signed. If `n` is negative (sign bit = `1`), `n >>= 1` keeps shifting in `1`s on the left and loops forever at `-1` (`0xFFFFFFFF`). `n >>>= 1` shifts in `0`s and always terminates!
- **Operator precedence trap**: In Java, `==` and `!=` have **higher precedence** than `&`, `|`, and `^`! Always parenthesize bitwise expressions: write `(n & 1) == 0`, NEVER `n & 1 == 0` (which won't even compile in Java).
- **Use `1L << i` for 64-bit masks**: `1 << 35` does NOT overflow to `0` in Java—it wraps modulo 32 (`1 << 3`)! Always use `1L << i` when `i >= 32`.
- **Built-in Java helpers**: `Integer.bitCount(n)` (popcount), `Integer.highestOneBit(n)`, `Integer.lowestOneBit(n)`, `Integer.toBinaryString(n)`.

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Why? |
| :--- | :---: | :---: | :--- |
| Single bitwise op (`&`, `\|`, `^`, `<<`, `>>>`) | $O(1)$ | $O(1)$ | Single CPU instruction on 32/64-bit word |
| Count set bits (Brian Kernighan) | $O(1)$ (at most 32 steps) | $O(1)$ | Loops once per `1`-bit in fixed 32-bit `int` |
| Reverse 32 bits | $O(1)$ (32 steps) | $O(1)$ | Fixed 32 iterations |
| Single Number (XOR sweep) | $O(n)$ | $O(1)$ | Single pass through array, zero extra memory |

### Closing Notes

- Remember the **three laws of XOR**: `x ^ x = 0`, `x ^ 0 = x`, and XOR is **commutative & associative** (order doesn't matter).
- Remember **Brian Kernighan's trick**: `n & (n - 1)` strips the lowest set bit. It immediately solves both *Number of 1 Bits* and *Power of Two*.
- In Java, always parenthesize bitwise operations (`(n & (1 << i)) != 0`) and prefer `>>>` when shifting through all 32 bits of an `int`.
- Congratulations—you have completed **Course 1: DSA for Beginners**! Next up is **Course 2: Advanced Algorithms**, starting with Kadane's Algorithm.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Single Number | Easy | [NeetCode](https://neetcode.io/problems/single-number) | [LeetCode 136](https://leetcode.com/problems/single-number/) |
| [ ] | Number of 1 Bits | Easy | [NeetCode](https://neetcode.io/problems/number-of-one-bits) | [LeetCode 191](https://leetcode.com/problems/number-of-1-bits/) |
| [ ] | Counting Bits | Easy | [NeetCode](https://neetcode.io/problems/counting-bits) | [LeetCode 338](https://leetcode.com/problems/counting-bits/) |
| [ ] | Reverse Bits | Easy | [NeetCode](https://neetcode.io/problems/reverse-bits) | [LeetCode 190](https://leetcode.com/problems/reverse-bits/) |
| [ ] | Missing Number | Easy | [NeetCode](https://neetcode.io/problems/missing-number) | [LeetCode 268](https://leetcode.com/problems/missing-number/) |

### Hints

<details>
<summary>Hint: Single Number</summary>

Initialize `int res = 0;` and XOR every number in `nums` into `res`. Every pair cancels out (`a ^ a = 0`), leaving only the unique number.
- **Target Complexity:** $O(n)$ time, $O(1)$ space.
</details>

<details>
<summary>Hint: Number of 1 Bits</summary>

Use Brian Kernighan's trick: `while (n != 0) { n &= (n - 1); count++; }`. It works for both positive and negative (unsigned-interpreted) 32-bit integers in Java!
- **Target Complexity:** $O(1)$ time (at most 32 iterations), $O(1)$ space.
</details>

<details>
<summary>Hint: Counting Bits</summary>

Combine Bit Manipulation with 1D DP! For any `i >= 1`, `i >> 1` has the exact same bits as `i` except the last bit (`i & 1`). Therefore: `dp[i] = dp[i >> 1] + (i & 1)`.
- **Target Complexity:** $O(n)$ time, $O(n)$ space (for the output array).
</details>

<details>
<summary>Hint: Reverse Bits</summary>

Loop 32 times: shift `res` left by 1, OR in the lowest bit of `n` (`n & 1`), then unsigned-right-shift `n >>>= 1`.
- **Target Complexity:** $O(1)$ time, $O(1)$ space.
</details>

<details>
<summary>Hint: Missing Number</summary>

XOR all indices `0..n` together with all elements in `nums`. Every present number cancels with its matching index, leaving only the missing number! (Or use Gauss's sum `n * (n + 1) / 2 - sum(nums)`.)
- **Target Complexity:** $O(n)$ time, $O(1)$ space.
</details>
