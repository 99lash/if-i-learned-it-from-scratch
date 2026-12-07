# 08. Union-Find (Disjoint Set Union)

> **Course:** Advanced Algorithms > **Section:** Trees | **Prev:** [07. Trie](./07-trie.md) | **Next:** [09. Segment Tree](./09-segment-tree.md)

## Video Resource

- **Video:** [William Fiset — Union Find / Disjoint Set Data Structure](https://www.youtube.com/results?search_query=William+Fiset+Union+Find+Disjoint+Set) (Free on YouTube)
- **Visualizer:** [VisuAlgo — Union-Find Disjoint Sets (UFDS)](https://visualgo.net/en/ufds) | [USFCA — Disjoint Sets](https://www.cs.usfca.edu/~galles/visualization/DisjointSets.html)

---

## Detailed Explanation

### The Intuition & Mental Model

**Union-Find** (also called **Disjoint Set Union** or **DSU**) maintains a collection of non-overlapping (disjoint) sets and supports two blazingly fast operations:
1. **`find(x)`**: Which set (representative / root) does element `x` belong to?
2. **`union(x, y)`**: Merge the sets containing `x` and `y` into a single set.

If you ever need to answer **dynamic connectivity** questions as edges are added one by one—*"Are nodes `u` and `v` connected?"*, *"Does adding edge `(u, v)` create a cycle?"*, *"How many connected components remain?"*—Union-Find is the cleanest, fastest tool in your toolbox.

#### Representing Sets as a Forest of Up-Trees

We represent each set as a tree stored in a flat `int[] parent` array where `parent[i]` points to `i`'s parent, and a **root** points to itself (`parent[root] == root`). Initially, every node is its own component: `parent[i] = i`.

#### Two Essential Optimizations (Achieving Near-$O(1)$ Time!)

Without optimizations, a chain of unions can create a tall, skewed tree of height $O(n)$. Adding two 2-line optimizations makes every operation effectively constant time:

1. **Path Compression (in `find`):**
   Whenever we walk up to the root of `x`, we rewire every node along the path to point **directly to the root** (`parent[x] = find(parent[x])`). Future lookups become $O(1)$!
2. **Union by Rank / Size (in `union`):**
   Always attach the **shorter** (or **smaller**) tree under the root of the **taller** (or **larger**) tree. This guarantees tree height never exceeds $O(\log n)$ even before path compression.

Combined, $m$ operations on $n$ elements run in **$O(m \cdot \alpha(n))$**, where $\alpha(n)$ is the **inverse Ackermann function**—for all practical values of $n$ (even $n = 10^{80}$, the number of atoms in the universe), $\alpha(n) \le 4$!

---

### Visualization Diagram

```text
Initial (5 disjoint components):
  (0)   (1)   (2)   (3)   (4)
parent = [0, 1, 2, 3, 4],  rank = [0, 0, 0, 0, 0]

union(0, 1) and union(2, 3):
   0         2        (4)
   |         |
   1         3
parent = [0, 0, 2, 2, 4],  rank = [1, 0, 1, 0, 0]

union(1, 3) -> find(1)=0, find(3)=2 -> attach 2 under 0 (rank[0]++):
       0            (4)
      / \
     1   2
         |
         3

find(3) WITH Path Compression -> rewires 3 directly to root 0:
       0            (4)
     / | \
    1  2  3
```

```mermaid
flowchart LR
    A["union(x, y)"] --> B["rx = find(x)<br/>ry = find(y)"]
    B --> C{"rx == ry ?"}
    C -- "Yes" --> D["Already connected!<br/>(Adding edge forms a cycle)<br/>return false"]
    C -- "No" --> E["Attach smaller rank/size root<br/>under larger root"]
    E --> F["components--<br/>return true"]
```

---

### Java Pattern Template

Below is the reusable, production-ready **Union-Find with Path Compression + Union by Size** (tracking `size[]` is often even more useful than `rank[]` because many problems ask for the size of the largest component!).

```java
public class UnionFind {
    private final int[] parent;
    private final int[] size;
    private int components;

    public UnionFind(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    // Find root with path compression
    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    // Union by size; returns false if x and y are already in the same set
    public boolean union(int x, int y) {
        int rx = find(x);
        int ry = find(y);
        if (rx == ry) {
            return false; // Already connected (cycle detected)
        }
        // Attach smaller tree under larger tree
        if (size[rx] < size[ry]) {
            parent[rx] = ry;
            size[ry] += size[rx];
        } else {
            parent[ry] = rx;
            size[rx] += size[ry];
        }
        components--;
        return true;
    }

    public boolean connected(int x, int y) {
        return find(x) == find(y);
    }

    public int getComponentSize(int x) {
        return size[find(x)];
    }

    public int getComponents() {
        return components;
    }
}
```

---

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Initialize (`n` elements)** | $O(n)$ | $O(n)$ | Allocates `parent[]` and `size[]` arrays. |
| **`find(x)`** | $O(\alpha(n)) \approx O(1)$ amortized | $O(1)$ auxiliary | With path compression + union by size/rank. |
| **`union(x, y)`** | $O(\alpha(n)) \approx O(1)$ amortized | $O(1)$ | Two `find` calls + $O(1)$ pointer update. |
| **`connected(x, y)`** | $O(\alpha(n)) \approx O(1)$ amortized | $O(1)$ | Compares `find(x) == find(y)`. |

---

### Closing Notes

1. **Undirected graphs only:** Union-Find tracks equivalence classes (symmetric, transitive). It detects cycles in **undirected** graphs, NOT directed graphs (for directed cycles, use 3-color DFS or Kahn's Topological Sort).
2. **Return `boolean` from `union(x, y)`:** Returning `false` when `rx == ry` makes cycle detection (e.g., *Redundant Connection*) and Kruskal's Minimum Spanning Tree a clean 1-line `if (!uf.union(u, v))`.
3. **Always compare `find(x) == find(y)`, never `parent[x] == parent[y]`:** `parent[x]` is only guaranteed to equal the true root *after* `find(x)` has been called on it.
4. **1-indexed nodes:** Many graph problems label vertices `1..n` instead of `0..n-1`. Allocate `new UnionFind(n + 1)` (or subtract `1` from each node) to avoid off-by-one errors.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Redundant Connection | Medium | [NeetCode](https://neetcode.io/problems/redundant-connection) | [LeetCode 684](https://leetcode.com/problems/redundant-connection/) |
| [ ] | Accounts Merge | Medium | [NeetCode](https://neetcode.io/problems/accounts-merge) | [LeetCode 721](https://leetcode.com/problems/accounts-merge/) |
| [ ] | Number of Provinces | Medium | — | [LeetCode 547](https://leetcode.com/problems/number-of-provinces/) |
| [ ] | Satisfiability of Equality Equations | Medium | — | [LeetCode 990](https://leetcode.com/problems/satisfiability-of-equality-equations/) |
| [ ] | Road Construction | Medium | — | [CSES 1676](https://cses.fi/problemset/task/1676) |

### Hints

<details>
<summary>Hint: Redundant Connection</summary>
Initialize `UnionFind(n + 1)` and process each edge `[u, v]` in order. The first edge for which `uf.union(u, v)` returns `false` is the exact edge that completes the cycle—return it immediately.
<br><b>Target:</b> Time $O(n \cdot \alpha(n))$, Space $O(n)$.
</details>

<details>
<summary>Hint: Accounts Merge</summary>
Create a `UnionFind(accounts.size())`. Maintain a `HashMap<String, Integer>` mapping `email -> firstAccountIndex`. When an email is seen again in account `i`, call `uf.union(i, emailToAcc.get(email))`. Finally, group all emails by `uf.find(accountIdx)`, sort each group, and prepend the owner's name.
<br><b>Target:</b> Time $O(N \log N)$ (dominated by sorting emails), Space $O(N)$.
</details>

<details>
<summary>Hint: Number of Provinces</summary>
Initialize `UnionFind(n)`. Iterate over the upper triangle of the adjacency matrix (`for i` and `for j = i + 1`): whenever `isConnected[i][j] == 1`, call `uf.union(i, j)`. Return `uf.getComponents()`.
<br><b>Target:</b> Time $O(n^2 \cdot \alpha(n))$, Space $O(n)$.
</details>

<details>
<summary>Hint: Satisfiability of Equality Equations</summary>
Two-pass Union-Find on 26 lowercase letters (`UnionFind(26)`). Pass 1: for every `"a==b"` equation, call `uf.union(a - 'a', b - 'a')`. Pass 2: for every `"a!=b"` equation, if `uf.connected(a - 'a', b - 'a')` is true, return `false`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$ (26 letters).
</details>

<details>
<summary>Hint: Road Construction (CSES 1676)</summary>
Maintain `UnionFind(n + 1)` plus a `maxSize` variable initialized to `1`. After each road `(u, v)`, if `uf.union(u, v)` succeeds, update `maxSize = Math.max(maxSize, uf.getComponentSize(u))`. Output `uf.getComponents() - 1` (ignoring unused index 0) and `maxSize`.
<br><b>Target:</b> Time $O((n + m) \cdot \alpha(n))$, Space $O(n)$.
</details>
