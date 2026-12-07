# Java DSA Cheatsheet & Big-O Quick Reference

A practical desk reference for solving DSA problems in **Java** — covering Collections, time complexities, and the most common Java pitfalls on LeetCode / NeetCode.

---

## 1. Big-O Complexity Cheatsheet

| Complexity | Name | Typical Input Size ($n$) for 1s Limit | Classic Examples |
| :--- | :--- | :--- | :--- |
| $O(1)$ | Constant | Any | Array index access, HashMap lookup (avg), Stack push/pop |
| $O(\log n)$ | Logarithmic | $n \le 10^{18}$ | Binary Search, Balanced BST lookup, Heap push/pop |
| $O(n)$ | Linear | $n \le 10^7$ | Single pass, Two Pointers, Sliding Window, BFS/DFS |
| $O(n \log n)$ | Linearithmic | $n \le 10^5$ | Merge Sort, Quick Sort (avg), Heap Sort, `Arrays.sort()` |
| $O(n^2)$ | Quadratic | $n \le 5{,}000$ | Nested loops, Insertion Sort, 2D DP ($n \times n$) |
| $O(2^n)$ | Exponential | $n \le 20$ | Subsets, naive Fibonacci, 0/1 Backtracking |
| $O(n!)$ | Factorial | $n \le 10$ | Permutations, Traveling Salesman brute force |

---

## 2. Java Collections for DSA

| Data Structure | Java Class | Key Methods | Time Complexity |
| :--- | :--- | :--- | :--- |
| **Dynamic Array** | `ArrayList<E>` | `add(x)`, `get(i)`, `set(i, x)`, `remove(size - 1)` | `get/set/add(end)`: $O(1)$ amort.<br>`add/remove(mid)`: $O(n)$ |
| **Stack (LIFO)** | `ArrayDeque<E>` | `push(x)`, `pop()`, `peek()`, `isEmpty()` | All $O(1)$ *(avoid legacy `Stack<E>`)* |
| **Queue (FIFO)** | `ArrayDeque<E>` | `offer(x)`, `poll()`, `peek()`, `isEmpty()` | All $O(1)$ |
| **Deque** | `ArrayDeque<E>` | `offerFirst`, `offerLast`, `pollFirst`, `pollLast` | All $O(1)$ |
| **Hash Map** | `HashMap<K, V>` | `put`, `get`, `getOrDefault`, `computeIfAbsent`, `containsKey` | Avg $O(1)$, Worst $O(n)$ |
| **Hash Set** | `HashSet<E>` | `add`, `remove`, `contains` | Avg $O(1)$ |
| **Balanced BST Map** | `TreeMap<K, V>` | `put`, `get`, `floorKey`, `ceilingKey`, `firstKey`, `lastKey` | All $O(\log n)$ |
| **Balanced BST Set** | `TreeSet<E>` | `add`, `remove`, `floor`, `ceiling`, `first`, `last` | All $O(\log n)$ |
| **Min-Heap** | `PriorityQueue<E>` | `offer(x)`, `poll()`, `peek()` | `offer/poll`: $O(\log n)$, `peek`: $O(1)$ |
| **Max-Heap** | `PriorityQueue<E>` | `new PriorityQueue<>(Collections.reverseOrder())` | `offer/poll`: $O(\log n)$, `peek`: $O(1)$ |
| **Mutable String** | `StringBuilder` | `append`, `deleteCharAt`, `reverse`, `toString` | `append`: $O(1)$ amort. |

---

## 3. Essential Java Snippets for LeetCode

### Sorting Arrays & Custom Comparators
```java
// Primitive array (Dual-Pivot Quicksort — O(n log n) avg, O(n^2) worst)
Arrays.sort(nums);

// 2D array (e.g., intervals) — ALWAYS use Integer.compare to avoid overflow!
Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

// Sort by a[0] ascending, then a[1] descending
Arrays.sort(pairs, (a, b) -> a[0] != b[0]
    ? Integer.compare(a[0], b[0])
    : Integer.compare(b[1], a[1]));

// List<Integer> descending
list.sort(Collections.reverseOrder());
```

### Frequency Maps & Adjacency Lists
```java
// Frequency counter
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) {
    freq.put(c, freq.getOrDefault(c, 0) + 1);
}

// Graph adjacency list
Map<Integer, List<Integer>> graph = new HashMap<>();
graph.computeIfAbsent(u, k -> new ArrayList<>()).add(v);
```

### Min-Heap & Max-Heap with Custom Objects
```java
// Min-heap by distance: int[] = {node, dist}
PriorityQueue<int[]> minHeap = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));

// Max-heap of integers (safe against Integer.MIN_VALUE overflow)
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
```

### Character-to-Index Mapping (Lowercase `'a'`–`'z'`)
```java
int[] count = new int[26];
for (char c : s.toCharArray()) {
    count[c - 'a']++;
}
```

---

## 4. Top Java DSA Pitfalls (Avoid These!)

1. **`Integer` comparison with `==`**:
   - Java caches `Integer` values only in `[-128, 127]`. Comparing `map.get(a) == map.get(b)` fails for values `>= 128`!
   - **Fix**: Always use `.equals()` (e.g., `Objects.equals(a, b)` or `a.equals(b)`).
2. **Subtraction overflow in comparators**:
   - `(a, b) -> a - b` overflows when `a = -2_000_000_000` and `b = 2_000_000_000`.
   - **Fix**: Always use `Integer.compare(a, b)`.
3. **Binary Search `mid` overflow**:
   - `(left + right) / 2` can overflow `int` when `left + right > Integer.MAX_VALUE`.
   - **Fix**: `int mid = left + (right - left) / 2;` (or `(left + right) >>> 1`).
4. **String concatenation inside loops**:
   - `res += c;` inside a loop is $O(n^2)$ because Java `String` is immutable.
   - **Fix**: Use `StringBuilder` ($O(n)$ total).
5. **Using legacy `Stack<E>`**:
   - `java.util.Stack` extends `Vector` (synchronized, slow).
   - **Fix**: Use `Deque<Integer> stack = new ArrayDeque<>();`.
6. **Negative modulo in Java**:
   - `-1 % 5` evaluates to `-1` in Java (unlike Python's `4`).
   - **Fix**: `((x % mod) + mod) % mod`.
7. **2D array `Arrays.fill`**:
   - `Arrays.fill(grid, 0)` does not work on `int[][]`.
   - **Fix**: Loop through each row: `for (int[] row : dp) Arrays.fill(row, -1);`.
