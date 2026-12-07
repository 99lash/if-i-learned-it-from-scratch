# 03. Dynamic Arrays

> **Course:** DSA for Beginners > **Section:** Arrays | **Prev:** [02. Static Arrays](./02-static-arrays.md) | **Next:** [04. Stacks](./04-stacks.md)

## Video Resource

- **Video:** [Dynamic Arrays & Amortized Analysis (NeetCode / MIT 6.006 on YouTube)](https://www.youtube.com/results?search_query=Dynamic+Array+Amortized+Analysis+O(1)) — Explains how doubling capacity gives amortized $O(1)$ append time.
- **Visualizer:** [VisuAlgo — Dynamic Array / Vector](https://visualgo.net/en/list) — Visualize dynamic resizing and element copying.

## Detailed Explanation

### The Problem with Static Arrays

Static arrays are fast and cache-friendly, but you rarely know ahead of time how many elements you will need. If you allocate too little, your program crashes; if you allocate too much, you waste memory.

A **Dynamic Array** (Java's `ArrayList`, C++'s `std::vector`, Python's `list`) solves this by wrapping a **static array** underneath and **automatically resizing** it whenever it runs out of capacity.

### How Resizing Works (The Doubling Strategy)

When `size == capacity` and we want to `pushBack(val)`:
1. Allocate a **new static array** with **double the capacity** (`newCapacity = capacity * 2`).
2. Copy all `size` existing elements from the old array into the new array ($O(n)$).
3. Replace the internal reference with the new array (the old array is garbage-collected in Java).
4. Insert `val` at `data[size++]`.

```
Start: capacity = 2, size = 2
  Old Array: [ 10 | 20 ]   <-- FULL! Need to pushBack(30)

Step 1 & 2: Allocate capacity = 4 and copy elements
  New Array: [ 10 | 20 |  _  |  _  ]

Step 3 & 4: Insert 30 at index 2
  New Array: [ 10 | 20 | 30 |  _  ]   size = 3, capacity = 4

Next pushBack(40) needs NO resize! (O(1))
  New Array: [ 10 | 20 | 30 | 40 ]    size = 4, capacity = 4
```

### Why Is `pushBack` Amortized $O(1)$?

At first glance, copying the entire array on a resize looks like $O(n)$. Why do we say dynamic array insertion at the end is **amortized $O(1)$**?

Suppose we insert $n = 8$ elements starting from capacity $1$:
- Insert #1: 1 write (cap 1)
- Insert #2: **resize** (copy 1) + 1 write (cap 2)
- Insert #3: **resize** (copy 2) + 1 write (cap 4)
- Insert #4: 1 write
- Insert #5: **resize** (copy 4) + 1 write (cap 8)
- Inserts #6, #7, #8: 1 write each

Total copy work for $n$ insertions (where $n$ is a power of 2):

$$1 + 2 + 4 + \dots + \frac{n}{2} = n - 1$$

Total work = $n$ normal writes + $(n - 1)$ copies = $2n - 1$ operations for $n$ insertions!

$$\text{Average cost per insertion} = \frac{2n - 1}{n} < 2 = O(1) \text{ amortized}$$

> **Why double instead of adding +10 slots each time?** If you only grew by a constant $+C$, resizing would happen every $C$ insertions, costing $C + 2C + 3C + \dots + n = O(n^2)$ total $\implies O(n)$ amortized per push! Multiplying by a constant factor (e.g., $2\times$, or $1.5\times$ as Java's `ArrayList` actually does) guarantees amortized $O(1)$.

### Java Implementation (From Scratch)

```java
public class DynamicArray {
    private int[] data;
    private int size;
    private int capacity;

    public DynamicArray(int initialCapacity) {
        if (initialCapacity <= 0) {
            throw new IllegalArgumentException("Capacity must be positive");
        }
        this.capacity = initialCapacity;
        this.data = new int[capacity];
        this.size = 0;
    }

    // O(1)
    public int get(int index) {
        checkIndex(index);
        return data[index];
    }

    // O(1)
    public void set(int index, int value) {
        checkIndex(index);
        data[index] = value;
    }

    // Amortized O(1), Worst-case O(n) on resize
    public void pushBack(int value) {
        if (size == capacity) {
            resize();
        }
        data[size++] = value;
    }

    // O(1)
    public int popBack() {
        if (size == 0) {
            throw new IllegalStateException("Array is empty");
        }
        return data[--size];
    }

    // O(n) — Doubles internal capacity
    private void resize() {
        capacity *= 2;
        int[] newData = new int[capacity];
        for (int i = 0; i < size; i++) {
            newData[i] = data[i];
        }
        data = newData;
    }

    public int getSize() {
        return size;
    }

    public int getCapacity() {
        return capacity;
    }

    private void checkIndex(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
    }
}
```

### Java Collections API: `ArrayList<E>`

In real Java code and interviews, you will almost always use `java.util.ArrayList` (which grows by **1.5x**: `newCapacity = oldCapacity + (oldCapacity >> 1)`).

```java
import java.util.ArrayList;
import java.util.List;

List<Integer> list = new ArrayList<>(); // Default initial capacity = 10 on first add
list.add(10);          // Amortized O(1) — pushBack
list.add(20);
list.add(1, 15);       // O(n) — insert at index 1 (shifts elements right)
int x = list.get(1);   // O(1) — returns 15
list.set(1, 99);       // O(1) — overwrite index 1
list.remove(list.size() - 1); // O(1) — popBack
list.remove(0);        // O(n) — remove from front (shifts all elements left!)
int n = list.size();   // O(1)
```

### Java Gotchas with `ArrayList`

1. **No primitives in generics:** You cannot write `ArrayList<int>`. You must use `ArrayList<Integer>`, which boxes each `int` into an `Integer` object (higher memory overhead). For performance-critical primitive arrays of known size, stick to `int[]`.
2. **`list.remove(int index)` vs `list.remove(Object o)`:** Calling `list.remove(1)` removes **index 1**, NOT the integer value `1`! To remove the value `1`, call `list.remove(Integer.valueOf(1))`.
3. **Pre-sizing avoids unnecessary copies:** If you already know you'll add `n` items, write `new ArrayList<>(n)` to eliminate resizing overhead completely.

### Time & Space Complexity

| Operation | Average / Amortized | Worst Case | Space |
| :--- | :---: | :---: | :---: |
| `get(i)` / `set(i, val)` | $O(1)$ | $O(1)$ | $O(1)$ |
| `add(val)` (append to end) | **$O(1)$ amortized** | $O(n)$ (resize) | $O(1)$ amortized |
| `remove(size - 1)` (pop end) | $O(1)$ | $O(1)$ | $O(1)$ |
| `add(i, val)` / `remove(i)` | $O(n)$ | $O(n)$ | $O(1)$ |
| `contains(val)` / `indexOf(val)` | $O(n)$ | $O(n)$ | $O(1)$ |
| Storage for $n$ elements | — | — | $O(n)$ (at most $2n$ capacity) |

### Closing Notes

- **Amortized $O(1)$ $\neq$ worst-case $O(1)$:** A single `add()` can occasionally take $O(n)$ time during a resize, which matters in hard real-time systems—but across a sequence of $n$ adds, total time is guaranteed $O(n)$.
- **Avoid `list.remove(0)` in a loop!** Removing from the front of an `ArrayList` shifts every remaining element, turning a loop into $O(n^2)$. Use a `Queue`/`ArrayDeque` instead.
- **`StringBuilder` is just a dynamic `char[]`/`byte[]`:** That's why appending $n$ characters to a `StringBuilder` takes $O(n)$ total time instead of $O(n^2)$!

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Design Dynamic Array (Resizable Array) | Easy | [NeetCode](https://neetcode.io/problems/dynamicArray) | — |
| [ ] | Concatenation of Array | Easy | [NeetCode](https://neetcode.io/problems/concatenation-of-array) | [LeetCode #1929](https://leetcode.com/problems/concatenation-of-array/) |
| [ ] | Pascal's Triangle | Easy | [NeetCode](https://neetcode.io/problems/pascals-triangle) | [LeetCode #118](https://leetcode.com/problems/pascals-triangle/) |
| [ ] | Dynamic Array | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/dynamic-array/problem) |

### Hints

<details>
<summary>Hint: Design Dynamic Array (Resizable Array)</summary>
Implement the class directly using a private `int[]` array, `size`, and `capacity`. On `pushback`, double `capacity` whenever `size == capacity` by allocating `new int[capacity * 2]` and copying elements over.  
**Target:** $O(1)$ amortized `pushback`, $O(1)$ `get`/`set`/`popback`, $O(n)$ `resize`.
</details>

<details>
<summary>Hint: Concatenation of Array</summary>
Notice how using an `ArrayList` and calling `add` twice for each element builds the $2n$-length array in $O(n)$ amortized time, or pre-allocate `new int[2 * n]` directly to avoid resizing.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Pascal's Triangle</summary>
Build a `List<List<Integer>>` row by row. Each row `r` starts and ends with `1`, and every interior element `row[j]` equals `prevRow[j - 1] + prevRow[j]`.  
**Target:** $O(numRows^2)$ Time, $O(numRows^2)$ Space.
</details>

<details>
<summary>Hint: Dynamic Array (HackerRank)</summary>
Maintain a `List<List<Integer>> arr` of `n` empty `ArrayList`s and an integer `lastAnswer = 0`. For each query, compute `idx = (x ^ lastAnswer) % n` and either append `y` or update `lastAnswer`.  
**Target:** $O(n + q)$ Time, $O(n + q)$ Space.
</details>
