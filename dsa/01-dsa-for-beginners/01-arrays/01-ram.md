# 01. RAM (Random Access Memory)

> **Course:** DSA for Beginners > **Section:** Arrays | **Prev:** [00. Introduction](../00-about/00-introduction.md) | **Next:** [02. Static Arrays](./02-static-arrays.md)

## Video Resource

- **Video:** [How Computer Memory Works — Crash Course Computer Science (YouTube)](https://www.youtube.com/results?search_query=Crash+Course+Computer+Science+Memory+RAM) — Visual breakdown of bits, bytes, memory addresses, and why RAM enables $O(1)$ random access.
- **Bonus CS Perspective:** [CS50 Memory Lecture (YouTube)](https://www.youtube.com/results?search_query=CS50+Memory+lecture+addresses) — Great intuition for how variables and arrays physically live in RAM.

## Detailed Explanation

### What Is RAM?

Every variable, array, and object your Java program creates lives in **RAM (Random Access Memory)** while the program runs. You can think of RAM as a giant, contiguous strip of numbered mailboxes:

- Each mailbox holds **1 byte** (= **8 bits**, where each bit is a `0` or `1`).
- Each mailbox has a unique **memory address** (`0`, `1`, `2`, `3`, ..., up to billions of bytes).
- **"Random Access"** means the CPU can jump directly to *any* address (say, address `4,000,012`) in **$O(1)$ constant time**—it does *not* have to walk through addresses `0, 1, 2, ...` first.

```
Byte Address:   0x1000   0x1001   0x1002   0x1003   0x1004   0x1005   0x1006   0x1007
              +--------+--------+--------+--------+--------+--------+--------+--------+
RAM Contents: |00000000|00000000|00000000|00000101|00000000|00000000|00000000|00001001|
              +--------+--------+--------+--------+--------+--------+--------+--------+
              |<--------- 4 bytes = int 5 ------->|<--------- 4 bytes = int 9 ------->|
                            arr[0]                              arr[1]
```

### Bits, Bytes, and Java Primitive Sizes

Because 1 byte = 8 bits, a single byte can represent $2^8 = 256$ distinct values. Larger data types simply occupy multiple **contiguous** bytes:

| Java Type | Size (Bytes) | Size (Bits) | Range / Purpose |
| :--- | :---: | :---: | :--- |
| `byte` | 1 | 8 | $-128$ to $127$ |
| `boolean` | ~1 (JVM-dependent) | — | `true` / `false` |
| `short` | 2 | 16 | $-32{,}768$ to $32{,}767$ |
| `char` | 2 | 16 | UTF-16 character (`0` to `65,535`) |
| `int` | **4** | **32** | $-2^{31}$ to $2^{31}-1$ ($\approx \pm 2.1 \times 10^9$) |
| `float` | 4 | 32 | 32-bit IEEE 754 floating point |
| `long` | **8** | **64** | $-2^{63}$ to $2^{63}-1$ ($\approx \pm 9.2 \times 10^{18}$) |
| `double` | 8 | 64 | 64-bit IEEE 754 floating point |

### Why Contiguous Storage Matters: The $O(1)$ Formula

Suppose you declare `int[] arr = {5, 9, 12, 3};` in Java.

The JVM allocates a **contiguous block** of $4 \times 4 = 16$ bytes in heap memory. Suppose the starting address (base address) of `arr[0]` is `0x1000`:

```
Index:          0        1        2        3
Value:        [ 5 ]    [ 9 ]    [ 12 ]   [ 3 ]
Address:      0x1000   0x1004   0x1008   0x100C
               ^        ^        ^        ^
               +0       +4       +8      +12  (bytes)
```

To read `arr[i]`, the CPU does **one multiplication and one addition**:

$$\text{address}(arr[i]) = \text{base\_address} + i \times \text{element\_size}$$

For `arr[3]`: `0x1000 + 3 * 4 = 0x100C`.

This single formula explains **two fundamental facts** in all of Computer Science:
1. **Why arrays are 0-indexed:** At index `0`, the offset is `0 * size = 0`, landing directly on `base_address`.
2. **Why `arr[i]` is $O(1)$:** Regardless of whether the array has 10 elements or 100 million elements, computing `base + i * 4` takes the exact same constant time.

### Stack vs. Heap in Java

Java abstracts away raw pointers, but understanding where data lives is essential for DSA:

```
   STACK (per thread, fast, LIFO)           HEAP (shared, dynamic allocation)
  +-------------------------------+        +------------------------------------+
  | main() frame:                 |        |                                    |
  |   int x = 42;                 |        |  0x1000: int[] { 5, 9, 12, 3 }     |
  |   int[] arr = 0x1000 ---------+------->|                                    |
  |   String s  = 0x2050 ---------+----+   |  0x2050: "hello"                   |
  +-------------------------------+    +-->|                                    |
                                           +------------------------------------+
```

- **Primitives (`int`, `long`, `char`, `double`)** declared as local variables live directly on the **Stack**.
- **Objects and Arrays (`int[]`, `ArrayList`, `Node`)** live on the **Heap**; local variables on the stack only store a **reference** (memory address) pointing to them.

### Java Code: Inspecting Sizes, Overflow, and References

```java
public class RamDemo {
    public static void main(String[] args) {
        // 1. Primitive sizes in bytes (built into wrapper classes)
        System.out.println("byte  bytes: " + Byte.BYTES);      // 1
        System.out.println("char  bytes: " + Character.BYTES); // 2
        System.out.println("int   bytes: " + Integer.BYTES);   // 4
        System.out.println("long  bytes: " + Long.BYTES);      // 8

        // 2. 32-bit Integer Overflow Gotcha!
        int max = Integer.MAX_VALUE; // 2,147,483,647 (0111...1111 in binary)
        System.out.println("MAX + 1 = " + (max + 1)); // -2,147,483,648 (wraps around!)

        // Safe arithmetic: promote to long when sums can exceed ~2 * 10^9
        long safeSum = (long) max + 1;
        System.out.println("Safe long sum = " + safeSum);

        // 3. Array Reference Semantics (Stack reference -> Heap array)
        int[] a = {1, 2, 3};
        int[] b = a; // Copies the REFERENCE, NOT the array contents!
        b[0] = 99;
        System.out.println("a[0] is now: " + a[0]); // Prints 99!
    }
}
```

### Time & Space Complexity

| Concept / Operation | Time Complexity | Space Complexity | Why |
| :--- | :---: | :---: | :--- |
| Access any RAM address directly | $O(1)$ | $O(1)$ | Hardware address decoder jumps straight to address |
| Array element lookup `arr[i]` | $O(1)$ | $O(1)$ | `base_address + i * element_size` |
| Allocate an `int[n]` array | $O(n)$ | $O(n)$ | JVM allocates $4n$ contiguous bytes and zero-initializes them |

### Closing Notes

- **Contiguous memory = cache-friendly & $O(1)$ indexing:** Because array elements sit side-by-side in RAM, the CPU pre-fetches nearby elements into L1/L2 cache, making arrays dramatically faster in practice than pointer-based structures like linked lists.
- **Watch for 32-bit `int` overflow:** Whenever a problem sums up to $10^5$ numbers of value $10^9$, the sum reaches $10^{14}$—always use `long` in Java!
- **References vs. Copies:** Assigning `int[] b = a` only copies the memory address. To actually clone an array, use `a.clone()` or `Arrays.copyOf(a, a.length)` ($O(n)$ time and space).
- **Zero-initialization in Java:** Unlike C/C++, Java guarantees that `new int[n]` initializes every element to `0` (and object arrays to `null`).

## Suggested Problems

These beginner problems reinforce how arrays map to contiguous memory, indexing, and basic numerical limits (`int` vs `long`).

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Concatenation of Array | Easy | [NeetCode](https://neetcode.io/problems/concatenation-of-array) | [LeetCode #1929](https://leetcode.com/problems/concatenation-of-array/) |
| [ ] | Running Sum of 1d Array | Easy | — | [LeetCode #1480](https://leetcode.com/problems/running-sum-of-1d-array/) |
| [ ] | Build Array from Permutation | Easy | — | [LeetCode #1920](https://leetcode.com/problems/build-array-from-permutation/) |
| [ ] | A Very Big Sum | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/a-very-big-sum/problem) |

### Hints

<details>
<summary>Hint: Concatenation of Array</summary>
Allocate a new array `ans` of length `2 * n`. In a single pass `i` from `0` to `n - 1`, set both `ans[i] = nums[i]` and `ans[i + n] = nums[i]`.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Running Sum of 1d Array</summary>
Each element `ans[i]` equals `ans[i - 1] + nums[i]`. You can either build a new array or update `nums` in-place starting from index `1`.  
**Target:** $O(n)$ Time, $O(1)$ auxiliary Space (in-place).
</details>

<details>
<summary>Hint: Build Array from Permutation</summary>
Direct $O(1)$ random access makes this a one-liner inside a loop: `ans[i] = nums[nums[i]]`. (Bonus challenge: can you pack two values into one `int` using modulo arithmetic for $O(1)$ space?)  
**Target:** $O(n)$ Time, $O(n)$ Space (or $O(1)$ with encoding).
</details>

<details>
<summary>Hint: A Very Big Sum</summary>
Each element can be up to $10^{10}$, which overflows a 32-bit `int`! Use `long` for both the accumulator and the return type.  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>
