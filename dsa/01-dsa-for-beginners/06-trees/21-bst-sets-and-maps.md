# 21. BST Sets and Maps

> **Course:** DSA for Beginners > **Section:** Trees | **Prev:** [20. Breadth-First Search](./20-breadth-first-search.md) | **Next:** [22. Tree Maze](../07-backtracking/22-tree-maze.md)

## Video Resource

- **Video:** [Java TreeSet and TreeMap Explained — Bro Code / Amigoscode](https://www.youtube.com/results?search_query=java+treemap+treeset+explained+red+black+tree) (Practical walkthrough of sorted collections in Java)
- **Interactive Visualizer:** [USFCA — Red-Black Tree (Backing Java's TreeMap/TreeSet)](https://www.cs.usfca.edu/~galles/visualization/RedBlack.html)

## Detailed Explanation

### Intuition & Mental Model

So far, we built a raw BST from scratch. In real-world Java programming (and coding interviews), you almost never write a self-balancing BST by hand—Java gives you two battle-tested, **self-balancing Red-Black Tree** data structures right out of the box:

- **`TreeSet<E>`**: A sorted set of unique keys (no duplicates).
- **`TreeMap<K, V>`**: A sorted map of unique keys to values, ordered by key.

Because both are backed by a **Red-Black Tree** (a self-balancing BST), the tree height is *always* guaranteed to stay $O(\log n)$—even if you insert elements in sorted order!

#### Why use a `TreeMap` / `TreeSet` instead of a `HashMap` / `HashSet`?

A `HashMap` gives $O(1)$ average lookup, which is faster than a `TreeMap`'s $O(\log n)$. **However**, a `HashMap` stores keys in **random hash order**. It cannot answer questions like:
- *"What is the smallest key $\ge x$?"* (`ceilingKey(x)`)
- *"What is the largest key $\le x$?"* (`floorKey(x)`)
- *"Give me all keys between `low` and `high` in sorted order."* (`subMap(low, high)`)
- *"What is the current minimum or maximum element?"* (`firstKey()` / `lastKey()`)

Whenever a problem needs **dynamic insertions/deletions PLUS sorted order or neighbor queries**, `TreeSet` and `TreeMap` are your secret weapons.

### Visualization: `TreeMap` Navigation Methods

Suppose a `TreeSet` holds `{10, 20, 30, 40, 50}`:

```
   Keys (Inorder):   10       20       30       40       50
                                  ^
                             query x = 25

   lower(25)   = 20   (strictly < 25)
   floor(25)   = 20   (<= 25)
   ceiling(25) = 30   (>= 25)
   higher(25)  = 30   (strictly > 25)

   If query x = 30:
   lower(30)   = 20   (strictly < 30)
   floor(30)   = 30   (<= 30)
   ceiling(30) = 30   (>= 30)
   higher(30)  = 40   (strictly > 30)
```

### Java Implementation

#### Using `TreeSet` and `TreeMap`

```java
import java.util.Map;
import java.util.TreeMap;
import java.util.TreeSet;

public class TreeSetAndMapDemo {
    public static void main(String[] args) {
        // 1. TreeSet: Sorted unique elements
        TreeSet<Integer> set = new TreeSet<>();
        set.add(30);
        set.add(10);
        set.add(50);
        set.add(20);

        System.out.println(set);              // [10, 20, 30, 50] (automatically sorted!)
        System.out.println(set.first());      // 10 (min)
        System.out.println(set.last());       // 50 (max)
        System.out.println(set.floor(25));    // 20 (largest <= 25)
        System.out.println(set.ceiling(25));  // 30 (smallest >= 25)
        System.out.println(set.lower(20));    // 10 (strictly < 20)
        System.out.println(set.higher(20));   // 30 (strictly > 20)

        // 2. TreeMap: Sorted key -> value pairs (also great as a MultiSet!)
        TreeMap<Integer, Integer> freq = new TreeMap<>();
        int[] nums = {5, 2, 5, 8, 2};
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }

        // Iterating a TreeMap always visits keys in sorted (Inorder) order
        for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
            System.out.println(entry.getKey() + " -> count " + entry.getValue());
        }

        // Custom descending order using a Comparator
        TreeSet<Integer> descSet = new TreeSet<>((a, b) -> Integer.compare(b, a));
        descSet.add(10);
        descSet.add(30);
        descSet.add(20);
        System.out.println(descSet); // [30, 20, 10]
    }
}
```

> **Java Gotchas:**
> 1. **No `null` keys:** Unlike `HashMap`, `TreeMap` and `TreeSet` throw `NullPointerException` if you insert a `null` key (because it needs to call `compareTo`!).
> 2. **Watch `null` returns:** `floor()`, `ceiling()`, `lower()`, and `higher()` return `null` when no matching element exists. Always store the result in a boxed `Integer` (not `int`) and check `!= null` before unboxing!
> 3. **Custom Comparators:** Always use `Integer.compare(a, b)` instead of `a - b` to prevent integer overflow bugs. Also, `TreeSet` treats two elements as *duplicates* if `comparator.compare(a, b) == 0`—even if `a.equals(b)` is `false`!
> 4. **Need a MultiSet (sorted bag with duplicates)?** Java doesn't have C++'s `std::multiset`, so use a `TreeMap<Integer, Integer>` mapping `value -> count`, removing the key when its count drops to `0`.

### Time & Space Complexity (`TreeMap`/`TreeSet` vs. `HashMap`/`HashSet`)

| Operation | `TreeSet` / `TreeMap` (Red-Black BST) | `HashSet` / `HashMap` (Hash Table) |
| :--- | :---: | :---: |
| Insert (`add` / `put`) | $O(\log n)$ guaranteed | $O(1)$ average, $O(n)$ worst |
| Delete (`remove`) | $O(\log n)$ guaranteed | $O(1)$ average, $O(n)$ worst |
| Lookup (`contains` / `get`) | $O(\log n)$ guaranteed | $O(1)$ average, $O(n)$ worst |
| Min / Max (`first` / `last`) | $O(\log n)$ | $O(n)$ |
| `floor` / `ceiling` / `lower` / `higher` | $O(\log n)$ | Not supported ($O(n)$) |
| In-order sorted iteration | $O(n)$ | $O(n \log n)$ (must sort first) |
| Space Complexity | $O(n)$ | $O(n)$ |

### Closing Notes

- **Default to `HashMap`/`HashSet` when order doesn't matter:** $O(1)$ beats $O(\log n)$. Reach for `TreeMap`/`TreeSet` specifically when you need **sorted order**, **min/max**, **range queries**, or **`floor`/`ceiling`**.
- **Calendar & Interval problems love `TreeMap`:** Mapping `start -> end` in a `TreeMap` lets you check the immediately preceding interval (`floorEntry`) and immediately following interval (`ceilingEntry`) in $O(\log n)$!
- **Boxed types prevent NPEs:** `Integer prev = set.floor(x); if (prev != null) { ... }` is the idiomatic safe pattern.
- **`TreeMap` is your Java MultiSet:** Whenever a problem needs a sorted collection with duplicate values (like Sliding Window Median or Hand of Straights), reach for `TreeMap<Integer, Integer>`.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | My Calendar I | Medium | — | [LeetCode 729](https://leetcode.com/problems/my-calendar-i/) |
| [ ] | Hand of Straights | Medium | [NeetCode](https://neetcode.io/problems/hand-of-straights) | [LeetCode 846](https://leetcode.com/problems/hand-of-straights/) |
| [ ] | Contains Duplicate III | Hard | — | [LeetCode 220](https://leetcode.com/problems/contains-duplicate-iii/) |
| [ ] | Concert Tickets | Medium | — | [CSES 1091](https://cses.fi/problemset/task/1091) |

### Hints

<details>
<summary>Hint: My Calendar I</summary>

Store booked intervals in a `TreeMap<Integer, Integer>` (`start -> end`). To book `[start, end)`, check `floorEntry(start)` (does the previous event end after `start`?) and `ceilingEntry(start)` (does the next event start before `end`?).
- **Target Complexity:** Time $O(\log n)$ per booking, Space $O(n)$.

</details>

<details>
<summary>Hint: Hand of Straights</summary>

Count card frequencies in a `TreeMap<Integer, Integer>`. While the map isn't empty, grab `firstKey()` (the smallest remaining card) and try to form a consecutive group of size `groupSize`, decrementing counts (and removing keys that hit `0`).
- **Target Complexity:** Time $O(n \log n)$, Space $O(n)$.

</details>

<details>
<summary>Hint: Contains Duplicate III</summary>

Maintain a sliding window of size `indexDiff` inside a `TreeSet<Long>`. For each `num`, query `ceiling((long) num - valueDiff)`: if it exists and is `<= (long) num + valueDiff`, return `true`! Remove `nums[i - indexDiff]` as the window slides.
- **Target Complexity:** Time $O(n \log k)$, Space $O(k)$ where $k = \text{indexDiff}$.

</details>

<details>
<summary>Hint: Concert Tickets (CSES)</summary>

Store ticket prices in a `TreeMap<Integer, Integer>` (multiset). For each customer's max price `t`, find `floorKey(t)`: if it exists, print it and decrement its count in the map; otherwise print `-1`.
- **Target Complexity:** Time $O((n + m) \log n)$, Space $O(n)$.

</details>
