# 09. Segment Tree

> **Course:** Advanced Algorithms > **Section:** Trees | **Prev:** [08. Union-Find](./08-union-find.md) | **Next:** [10. Iterative DFS](./10-iterative-dfs.md)

## Video Resource

- **Video:** [William Fiset / Striver — Segment Tree Data Structure Explained](https://www.youtube.com/results?search_query=Striver+Segment+Tree+Explained) (Free on YouTube)
- **Visualizer:** [VisuAlgo — Segment Tree](https://visualgo.net/en/segmenttree)

---

## Detailed Explanation

### The Intuition & Mental Model

Earlier we saw that **Prefix Sums** answer range sum queries in $O(1)$, **but** updating a single element forces rebuilding the prefix array in $O(n)$ time. On the other hand, a plain array updates in $O(1)$, **but** range queries take $O(n)$.

What if an array is **mutable** — meaning you have interleaved **point updates** (`nums[i] = val`) AND **range queries** (`sum(L, R)`, `min(L, R)`, `max(L, R)`)?

A **Segment Tree** gives you the best of both worlds: **$O(\log n)$ updates AND $O(\log n)$ range queries!**

The idea is **divide and conquer stored as a binary tree**:
- Each **leaf node** represents a single element `nums[i]` (range `[i, i]`).
- Each **internal node** represents the merged result (sum, min, max, GCD, etc.) of a contiguous range `[L, R]`, split at `mid = L + (R - L) / 2` into:
  - Left child: `[L, mid]`
  - Right child: `[mid + 1, R]`
- **Updating `nums[idx]`** only modifies the $O(\log n)$ ancestors along the single path from that leaf up to the root.
- **Querying `[qL, qR]`** combines at most $O(\log n)$ disjoint tree nodes whose ranges partition `[qL, qR]`.

#### Array Representation (`4 * n`)

Just like a Binary Heap, we can store a Segment Tree in a flat array `int[] tree = new int[4 * n]` (1-indexed root at `node = 1`):
- Left child of `node` is `2 * node`
- Right child of `node` is `2 * node + 1`
- Why `4 * n`? Because the next power of 2 above `n` is $< 2n$, and a complete binary tree with $2n$ leaves has $2(2n) - 1 < 4n$ total nodes.

---

### Visualization Diagram

Segment Tree for `nums = [5, 3, 7, 1, 4, 2]` (Range Sum):

```text
                       [0..5] sum = 22
                      /               \
            [0..2] sum = 15         [3..5] sum = 7
            /             \         /            \
      [0..1] sum = 8    [2..2]   [3..4] sum = 5  [5..5]
      /          \        (7)     /         \      (2)
   [0..0]      [1..1]          [3..3]     [4..4]
    (5)         (3)             (1)        (4)
```

Query `rangeSum(1, 4)` visits only the highlighted nodes (total = `3 + 7 + 5 = 15`):

```mermaid
graph TD
    N1["[0..5] = 22<br/>(partial overlap)"] --> N2["[0..2] = 15<br/>(partial overlap)"]
    N1 --> N3["[3..5] = 7<br/>(partial overlap)"]
    N2 --> N4["[0..1] = 8<br/>(partial overlap)"]
    N2 --> N5["[2..2] = 7<br/>(FULL COVER: +7)"]
    N4 --> N8["[0..0] = 5<br/>(disjoint: 0)"]
    N4 --> N9["[1..1] = 3<br/>(FULL COVER: +3)"]
    N3 --> N6["[3..4] = 5<br/>(FULL COVER: +5)"]
    N3 --> N7["[5..5] = 2<br/>(disjoint: 0)"]

    style N5 fill:#2e7d32,color:#fff
    style N9 fill:#2e7d32,color:#fff
    style N6 fill:#2e7d32,color:#fff
```

---

### Java Pattern Template

Below is the clean, reusable **Array-Backed Segment Tree** for range sum (swap `+` with `Math.min` or `Math.max` and adjust the identity `0` to `Integer.MAX_VALUE` / `Integer.MIN_VALUE` for range min/max!).

```java
public class SegmentTree {
    private final int[] tree;
    private final int n;

    public SegmentTree(int[] nums) {
        this.n = nums.length;
        this.tree = new int[4 * n];
        if (n > 0) {
            build(nums, 1, 0, n - 1);
        }
    }

    // Build tree in O(n)
    private void build(int[] nums, int node, int start, int end) {
        if (start == end) {
            tree[node] = nums[start];
            return;
        }
        int mid = start + (end - start) / 2;
        build(nums, 2 * node, start, mid);
        build(nums, 2 * node + 1, mid + 1, end);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    // Point update: set nums[idx] = val in O(log n)
    public void update(int idx, int val) {
        update(1, 0, n - 1, idx, val);
    }

    private void update(int node, int start, int end, int idx, int val) {
        if (start == end) {
            tree[node] = val;
            return;
        }
        int mid = start + (end - start) / 2;
        if (idx <= mid) {
            update(2 * node, start, mid, idx, val);
        } else {
            update(2 * node + 1, mid + 1, end, idx, val);
        }
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    // Range query: sum of nums[qL..qR] inclusive in O(log n)
    public int query(int qL, int qR) {
        return query(1, 0, n - 1, qL, qR);
    }

    private int query(int node, int start, int end, int qL, int qR) {
        // 1. Completely outside [qL, qR]
        if (qR < start || end < qL) {
            return 0; // Identity for sum
        }
        // 2. Completely inside [qL, qR]
        if (qL <= start && end <= qR) {
            return tree[node];
        }
        // 3. Partial overlap -> recurse on both halves
        int mid = start + (end - start) / 2;
        int leftSum = query(2 * node, start, mid, qL, qR);
        int rightSum = query(2 * node + 1, mid + 1, end, qL, qR);
        return leftSum + rightSum;
    }
}
```

#### Step-by-Step Trace (`update(idx = 1, val = 10)` on `[5, 3, 7, 1, 4, 2]`)

1. Start at root `node=1 [0..5]`, `mid=2`. `1 <= 2` → recurse left to `node=2 [0..2]`.
2. At `node=2 [0..2]`, `mid=1`. `1 <= 1` → recurse left to `node=4 [0..1]`.
3. At `node=4 [0..1]`, `mid=0`. `1 > 0` → recurse right to `node=9 [1..1]`.
4. Leaf `start == end == 1`: set `tree[9] = 10`.
5. Unwind and recompute parents:
   - `tree[4] = 5 + 10 = 15` (was 8)
   - `tree[2] = 15 + 7 = 22` (was 15)
   - `tree[1] = 22 + 7 = 29` (was 22)

---

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Explanation |
| :--- | :---: | :---: | :--- |
| **`build(nums)`** | $O(n)$ | $O(n)$ | Visits each of the $< 4n$ tree nodes once. |
| **`update(idx, val)`** | $O(\log n)$ | $O(\log n)$ stack | Descends one root-to-leaf path of height $\lceil \log_2 n \rceil$. |
| **`query(qL, qR)`** | $O(\log n)$ | $O(\log n)$ stack | At most 4 nodes are visited per tree level. |
| **Total Space** | — | $O(n)$ | Flat `int[4 * n]` array. |

---

### Closing Notes

1. **Any associative operation works:** Sum (`+`, identity `0`), Min (`Math.min`, identity `Integer.MAX_VALUE`), Max (`Math.max`, identity `Integer.MIN_VALUE`), Product (`*`, identity `1`), XOR (`^`, identity `0`), and GCD (`gcd`, identity `0`) all plug directly into this exact template.
2. **Always guard empty arrays (`n == 0`):** Allocating `4 * 0` and calling `build(..., 0, -1)` would cause infinite recursion.
3. **Use `long[]` for large sums:** Just like Prefix Sums, if `nums[i]` can reach $10^9$ and `n` reaches $2 \cdot 10^5$ (e.g., CSES 1648), make `tree` a `long[]`.
4. **Range Updates (Lazy Propagation):** Need to add `+val` to an *entire range* `[L, R]` in $O(\log n)$? Extend this template with a `lazy[]` array that defers pushing updates down to children until those children are actually queried.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Range Sum Query - Mutable | Medium | [NeetCode](https://neetcode.io/problems/range-sum-query-mutable) | [LeetCode 307](https://leetcode.com/problems/range-sum-query-mutable/) |
| [ ] | My Calendar I | Medium | — | [LeetCode 729](https://leetcode.com/problems/my-calendar-i/) |
| [ ] | Queue Reconstruction by Height | Medium | — | [LeetCode 406](https://leetcode.com/problems/queue-reconstruction-by-height/) |
| [ ] | Count of Smaller Numbers After Self | Hard | — | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) |
| [ ] | Dynamic Range Sum Queries | Medium | — | [CSES 1648](https://cses.fi/problemset/task/1648) |

### Hints

<details>
<summary>Hint: Range Sum Query - Mutable</summary>
Apply the exact Segment Tree template above: build in the constructor, call `update(index, val)`, and return `query(left, right)`.
<br><b>Target:</b> Build $O(n)$, Update $O(\log n)$, Query $O(\log n)$, Space $O(n)$.
</details>

<details>
<summary>Hint: My Calendar I</summary>
Can be solved with a `TreeMap<Integer, Integer>` (floor/ceiling interval check in $O(\log n)$) or a **Dynamic (Node-Based) Segment Tree** over `[0, 10^9]` that lazily allocates children only when needed.
<br><b>Target:</b> Time $O(\log n)$ per `book`, Space $O(n)$.
</details>

<details>
<summary>Hint: Queue Reconstruction by Height</summary>
Sort people by height ascending (and `k` descending on ties). Use a Segment Tree initialized to all `1`s (representing empty slots) to find the `(k + 1)`-th empty slot in $O(\log n)$ by walking down the tree (`if (tree[2*node] >= k+1) go left else go right`), then mark that slot `0`.
<br><b>Target:</b> Time $O(n \log n)$, Space $O(n)$.
</details>

<details>
<summary>Hint: Count of Smaller Numbers After Self</summary>
Coordinate-compress values (or offset by `+10000` since `-10^4 <= nums[i] <= 10^4`). Scan `nums` from right to left: query the Segment Tree for the frequency sum in `[0, val - 1]` (how many smaller numbers have been seen to the right), then point-update `val` by `+1`.
<br><b>Target:</b> Time $O(n \log V)$, Space $O(V)$.
</details>

<details>
<summary>Hint: Dynamic Range Sum Queries (CSES 1648)</summary>
Direct application of a `long[]` Segment Tree with 1-indexed input queries. Use `BufferedReader` and `StringBuilder` in Java to easily pass the time limit.
<br><b>Target:</b> Build $O(n)$, Update/Query $O(\log n)$, Space $O(n)$.
</details>
