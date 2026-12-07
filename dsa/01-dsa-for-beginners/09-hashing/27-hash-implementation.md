# 27. Hash Implementation

> **Course:** DSA for Beginners > **Section:** Hashing | **Prev:** [26. Hash Usage](./26-hash-usage.md) | **Next:** [28. Intro to Graphs](../10-graphs/28-intro-to-graphs.md)

## Video Resource

- **Video:** [Hash Tables — How They Work Under the Hood (CS50 / William Fiset)](https://www.youtube.com/results?search_query=william+fiset+hash+table+separate+chaining+open+addressing) (Free on YouTube)
- **Interactive Visualizer:** [USFCA — Open & Closed Hashing](https://www.cs.usfca.edu/~galles/visualization/OpenHash.html)

## Detailed Explanation

### Intuition & Mental Model

How does a `HashMap` actually achieve $O(1)$ lookup under the hood? It's not magic—it is built on top of a **plain dynamic array**!

Arrays already give us $O(1)$ access if we know the integer index. The problem is that our keys might be strings (`"alice"`), huge integers (`999_999_999`), or objects. A **hash table** solves this in three steps:

1. **Hash Function**: Converts any key into an integer (`hashCode`), then maps it into a valid array index using modulo:
   $$\text{index} = (\text{hash(key)} \ \& \ \text{0x7fffffff}) \bmod \text{capacity}$$
   *(Using `& 0x7fffffff` clears the sign bit so negative `hashCode()` values don't produce negative array indices!)*
2. **Collision Resolution**: Because infinitely many keys map to a finite array of size `capacity`, two different keys will eventually land on the same index (a **collision**). We need a strategy to handle them.
3. **Load Factor & Rehashing**: As the array fills up, collisions increase and performance degrades toward $O(n)$. Once the **load factor** ($\lambda = \frac{\text{size}}{\text{capacity}}$) crosses a threshold (e.g., `0.5` or `0.75`), we allocate a **2x larger array** and re-insert every existing key using the new capacity.

### Collision Resolution Strategies

#### 1. Separate Chaining (Used by Java's `HashMap`)
Each array slot (bucket) holds a **linked list** (or balanced tree in Java 8+) of all key-value pairs that hashed to that index.

```
Buckets (capacity = 4)
  [0] -> ("dog", 5) -> null
  [1] -> ("cat", 2) -> ("bat", 9) -> null   <-- collision resolved by chaining
  [2] -> null
  [3] -> ("ant", 1) -> null
```

#### 2. Open Addressing (Linear Probing)
All entries live **directly inside the array**. If index `i` is occupied, probe `(i + 1) % capacity`, `(i + 2) % capacity`, etc., until an empty slot is found.

```
Array (capacity = 4)
  Index 0: ("dog", 5)
  Index 1: ("cat", 2)   <-- hash("cat") = 1
  Index 2: ("bat", 9)   <-- hash("bat") = 1 collided! Probed to index 2
  Index 3: null
```

| Strategy | Pros | Cons |
| :--- | :--- | :--- |
| **Separate Chaining** | Simple deletion; handles high load factors gracefully (Java uses `0.75`) | Extra pointer/node memory overhead; slightly worse CPU cache locality |
| **Open Addressing** | Great CPU cache locality; no extra `Node` objects | Sensitive to load factor (typically resize at `0.5`); deletion requires tombstones or shifting |

### Java Implementation (From-Scratch HashMap with Separate Chaining)

```java
public class MyHashMap<K, V> {

    private static class Node<K, V> {
        final K key;
        V value;
        Node<K, V> next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private static final int INITIAL_CAPACITY = 4;
    private static final double LOAD_FACTOR_THRESHOLD = 0.75;

    private Node<K, V>[] buckets;
    private int size;

    @SuppressWarnings("unchecked")
    public MyHashMap() {
        this.buckets = (Node<K, V>[]) new Node[INITIAL_CAPACITY];
        this.size = 0;
    }

    private int getBucketIndex(K key, int capacity) {
        if (key == null) return 0;
        // Clear the sign bit to prevent negative indices from Integer.MIN_VALUE
        int hash = key.hashCode() & 0x7fffffff;
        return hash % capacity;
    }

    public void put(K key, V value) {
        int index = getBucketIndex(key, buckets.length);
        Node<K, V> curr = buckets[index];

        // 1. Update existing key if found
        while (curr != null) {
            if (java.util.Objects.equals(curr.key, key)) {
                curr.value = value;
                return;
            }
            curr = curr.next;
        }

        // 2. Otherwise prepend new node to the bucket's linked list
        Node<K, V> newNode = new Node<>(key, value);
        newNode.next = buckets[index];
        buckets[index] = newNode;
        size++;

        // 3. Rehash if load factor exceeded
        if ((double) size / buckets.length >= LOAD_FACTOR_THRESHOLD) {
            rehash();
        }
    }

    public V get(K key) {
        int index = getBucketIndex(key, buckets.length);
        Node<K, V> curr = buckets[index];
        while (curr != null) {
            if (java.util.Objects.equals(curr.key, key)) {
                return curr.value;
            }
            curr = curr.next;
        }
        return null;
    }

    public V remove(K key) {
        int index = getBucketIndex(key, buckets.length);
        Node<K, V> curr = buckets[index];
        Node<K, V> prev = null;

        while (curr != null) {
            if (java.util.Objects.equals(curr.key, key)) {
                if (prev == null) {
                    buckets[index] = curr.next;
                } else {
                    prev.next = curr.next;
                }
                size--;
                return curr.value;
            }
            prev = curr;
            curr = curr.next;
        }
        return null;
    }

    @SuppressWarnings("unchecked")
    private void rehash() {
        Node<K, V>[] oldBuckets = buckets;
        int newCapacity = oldBuckets.length * 2;
        buckets = (Node<K, V>[]) new Node[newCapacity];

        for (Node<K, V> head : oldBuckets) {
            Node<K, V> curr = head;
            while (curr != null) {
                Node<K, V> next = curr.next; // save next before re-linking
                int newIndex = getBucketIndex(curr.key, newCapacity);
                curr.next = buckets[newIndex];
                buckets[newIndex] = curr;
                curr = next;
            }
        }
    }

    public int size() {
        return size;
    }
}
```

### Time & Space Complexity

| Operation | Average Time | Worst-Case Time | Why? |
| :--- | :---: | :---: | :--- |
| `get(key)` | $O(1)$ | $O(n)$ | Expected chain length is $\lambda \le 0.75$; worst case all keys collide in 1 bucket |
| `put(key, val)` | $O(1)$ amortized | $O(n)$ | Resizing takes $O(n)$, but doubling capacity spreads cost to $O(1)$ amortized |
| `remove(key)` | $O(1)$ | $O(n)$ | Same as `get`, plus $O(1)$ linked-list pointer update |
| `rehash()` | $O(n)$ | $O(n)$ | Must re-compute bucket index for every stored node |
| **Space Complexity** | $O(n)$ | $O(n)$ | Array capacity is kept within a constant factor of `size` |

### Closing Notes

- **Never use `Math.abs(key.hashCode()) % capacity`** in Java: `Math.abs(Integer.MIN_VALUE)` overflows and stays negative! Always use `(key.hashCode() & 0x7fffffff) % capacity`.
- **Rehashing is mandatory** to keep operations $O(1)$: without resizing, a fixed-size array of 100 buckets storing 100,000 keys has average chain length 1,000.
- In Java's real `HashMap`, capacities are always powers of 2 so `hash % capacity` can be computed with a single fast bitwise AND: `hash & (capacity - 1)`.
- **LRU Cache** is the classic interview problem that tests hash table + doubly linked list design together.

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Design HashMap | Easy | [NeetCode](https://neetcode.io/problems/design-hashmap) | [LeetCode 706](https://leetcode.com/problems/design-hashmap/) |
| [ ] | Design HashSet | Easy | [NeetCode](https://neetcode.io/problems/design-hashset) | [LeetCode 705](https://leetcode.com/problems/design-hashset/) |
| [ ] | LRU Cache | Medium | [NeetCode](https://neetcode.io/problems/lru-cache) | [LeetCode 146](https://leetcode.com/problems/lru-cache/) |
| [ ] | Insert Delete GetRandom O(1) | Medium | [NeetCode](https://neetcode.io/problems/insert-delete-getrandom-o1) | [LeetCode 380](https://leetcode.com/problems/insert-delete-getrandom-o1/) |

### Hints

<details>
<summary>Hint: Design HashMap</summary>

Use an array of linked lists (separate chaining) with a prime or power-of-2 bucket count (e.g., `10007` or dynamic resizing). Use a dummy head node per bucket to simplify `put` and `remove` edge cases.
- **Target Complexity:** $O(1)$ average time per operation, $O(n)$ space.
</details>

<details>
<summary>Hint: Design HashSet</summary>

Same separate-chaining structure as `Design HashMap`, except each node only stores a `key` (no `value`). Make sure `add(key)` does not insert duplicates.
- **Target Complexity:** $O(1)$ average time per operation, $O(n)$ space.
</details>

<details>
<summary>Hint: LRU Cache</summary>

Combine a `HashMap<Integer, Node>` (for $O(1)$ key lookup) with a **Doubly Linked List** (for $O(1)$ removal and moving nodes to the most-recently-used end). Use sentinel `head` and `tail` dummy nodes so you never deal with `null` pointer checks.
- **Target Complexity:** $O(1)$ time for `get` and `put`, $O(\text{capacity})$ space.
</details>

<details>
<summary>Hint: Insert Delete GetRandom O(1)</summary>

A `HashMap` alone cannot pick a random element in $O(1)$, and an `ArrayList` alone cannot delete an arbitrary element in $O(1)$. Combine them: store elements in an `ArrayList` and map `value -> index` in a `HashMap`. On `remove(val)`, swap `val` with the **last** element of the `ArrayList`, update the last element's index in the map, and pop the back in $O(1)$.
- **Target Complexity:** $O(1)$ average time for all operations, $O(n)$ space.
</details>
