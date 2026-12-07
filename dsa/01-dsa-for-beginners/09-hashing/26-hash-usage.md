# 26. Hash Usage

> **Course:** DSA for Beginners > **Section:** Hashing | **Prev:** [25. Heapify](../08-heap-priority-queue/25-heapify.md) | **Next:** [27. Hash Implementation](./27-hash-implementation.md)

## Video Resource

- **Video:** [Hash Tables and Hash Functions — CS50 / NeetCode](https://www.youtube.com/results?search_query=neetcode+hash+map+hash+set+java) (Free on YouTube)
- **Interactive Visualizer:** [VisuAlgo — Hash Table](https://visualgo.net/en/hashtable)

## Detailed Explanation

### Intuition & Mental Model

Imagine you are looking for a specific book in a library:
- If the books are piled randomly (an **unsorted array**), you check them one by one: $O(n)$.
- If the books are sorted alphabetically (a **sorted array** or **BST**), you can binary search: $O(\log n)$.
- What if you have a **magic index card** that immediately tells you the exact shelf and slot number for any book title? You walk straight there in **$O(1)$ average time**.

That magic index card is a **Hash Table**. In Java, the two workhorse hash-based data structures are:
1. **`HashSet<E>`**: Stores unique elements (keys only). Answers *"Have I seen this before?"* in $O(1)$ average time.
2. **`HashMap<K, V>`**: Stores unique keys mapped to values. Answers *"What value is associated with this key?"* in $O(1)$ average time.

The trade-off is classic in Computer Science: **we trade $O(n)$ extra space to buy $O(1)$ lookup time**, often turning brute-force $O(n^2)$ nested loops into clean $O(n)$ single-pass solutions.

### Visualization

```
Array of names: ["alice", "bob", "alice", "charlie", "bob", "alice"]

Frequency Map (HashMap<String, Integer>):
+-----------+-------+
|    Key    | Value |
+-----------+-------+
|  "alice"  |   3   |  <-- map.get("alice") -> O(1)
|   "bob"   |   2   |  <-- map.get("bob")   -> O(1)
| "charlie" |   1   |  <-- map.get("charlie") -> O(1)
+-----------+-------+

Complement Lookup (Two Sum: nums = [2, 7, 11, 15], target = 9):
  i = 0, num = 2  -> need (9 - 2) = 7. In map? No.  Store {2 -> 0}
  i = 1, num = 7  -> need (9 - 7) = 2. In map? YES! Return [map.get(2), 1] = [0, 1]
```

### The Three Core Hashing Patterns

1. **Existence / Deduplication (`HashSet`)**: Track visited items or check for duplicates in $O(1)$ per element.
2. **Frequency Counting (`HashMap<T, Integer>`)**: Count occurrences of characters, words, or numbers.
3. **Complement / Index Lookup (`HashMap<Value, Index>`)**: While iterating, check if the "missing piece" (`target - current`) was already seen earlier.

### Java Implementation

```java
import java.util.*;

public class HashUsageExamples {

    // Pattern 1: Existence Check with HashSet
    // Time: O(n), Space: O(n)
    public static boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        for (int num : nums) {
            // seen.add(num) returns false if num is already present
            if (!seen.add(num)) {
                return true;
            }
        }
        return false;
    }

    // Pattern 2: Frequency Counting with HashMap
    // Time: O(n), Space: O(k) where k is number of unique elements
    public static Map<String, Integer> countFrequencies(String[] words) {
        Map<String, Integer> freq = new HashMap<>();
        for (String word : words) {
            // Idiomatic Java 8+ way to increment counts:
            freq.put(word, freq.getOrDefault(word, 0) + 1);
            // Alternative: freq.merge(word, 1, Integer::sum);
        }
        return freq;
    }

    // Pattern 3: Complement Lookup (Two Sum)
    // Time: O(n), Space: O(n)
    public static int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> valueToIndex = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (valueToIndex.containsKey(complement)) {
                return new int[]{valueToIndex.get(complement), i};
            }
            valueToIndex.put(nums[i], i);
        }
        return new int[]{-1, -1};
    }

    // Pattern 4: Grouping with computeIfAbsent
    // Example: Group words by their length
    public static Map<Integer, List<String>> groupByLength(String[] words) {
        Map<Integer, List<String>> groups = new HashMap<>();
        for (String word : words) {
            groups.computeIfAbsent(word.length(), k -> new ArrayList<>()).add(word);
        }
        return groups;
    }
}
```

### Important Java `HashMap` / `HashSet` Gotchas

- **No primitives in generics**: You must use `HashMap<Integer, Integer>`, not `HashMap<int, int>`. Boxing/unboxing has slight overhead; if keys are strictly lowercase English letters `'a'..'z'`, an `int[26]` array is faster and uses less memory than a `HashMap<Character, Integer>`.
- **Unordered iteration**: `HashMap` and `HashSet` do **not** guarantee insertion order or sorted order. Use `LinkedHashMap` for insertion order, or `TreeMap` ($O(\log n)$) for sorted keys.
- **Mutable keys break hashing**: Never mutate an object (like a `List` or custom class) after inserting it as a key in a `HashMap`/`HashSet`. Its `hashCode()` changes, making it impossible to retrieve.
- **`equals()` and `hashCode()` contract**: If you use a custom class as a key, you must override **both** `equals()` and `hashCode()` (or use a Java `record`, which generates both automatically).

### Time & Space Complexity

| Operation (`HashMap` / `HashSet`) | Average Time | Worst-Case Time | Notes |
| :--- | :---: | :---: | :--- |
| `put(k, v)` / `add(e)` | $O(1)$ | $O(n)$ (Java 8+: $O(\log n)$)* | Amortized $O(1)$ including resizing |
| `get(k)` / `contains(e)` | $O(1)$ | $O(n)$ (Java 8+: $O(\log n)$)* | Worst case only under severe hash collisions |
| `remove(k)` | $O(1)$ | $O(n)$ (Java 8+: $O(\log n)$)* | Removes entry in place |
| Iteration over all entries | $O(n + \text{capacity})$ | $O(n + \text{capacity})$ | Visits all buckets |
| **Space Complexity** | $O(n)$ | $O(n)$ | Proportional to stored elements |

*\*In Java 8+, when a single hash bucket grows beyond 8 colliding entries (and table capacity $\ge 64$), `HashMap` converts that bucket from a linked list into a Red-Black Tree, improving worst-case lookup from $O(n)$ to $O(\log n)$.*

### Closing Notes

- Whenever your brute-force solution has a nested loop checking *"does another element satisfy condition X?"*, immediately ask: *"Can I store what I've seen in a `HashMap` or `HashSet` to do this in one pass?"*
- Prefer `map.getOrDefault(key, 0) + 1` and `map.computeIfAbsent(key, k -> new ArrayList<>())` to keep Java code clean and bug-free.
- For fixed, small alphabets (ASCII `int[128]` or lowercase letters `int[26]`), a plain array acts as a zero-overhead hash table.
- Remember that `HashSet` is literally backed by a `HashMap` internally in Java (every set element is stored as a key mapped to a dummy `PRESENT` object).

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :--- | :--- |
| [ ] | Contains Duplicate | Easy | [NeetCode](https://neetcode.io/problems/duplicate-integer) | [LeetCode 217](https://leetcode.com/problems/contains-duplicate/) |
| [ ] | Two Sum | Easy | [NeetCode](https://neetcode.io/problems/two-integer-sum) | [LeetCode 1](https://leetcode.com/problems/two-sum/) |
| [ ] | Valid Anagram | Easy | [NeetCode](https://neetcode.io/problems/is-anagram) | [LeetCode 242](https://leetcode.com/problems/valid-anagram/) |
| [ ] | Group Anagrams | Medium | [NeetCode](https://neetcode.io/problems/anagram-groups) | [LeetCode 49](https://leetcode.com/problems/group-anagrams/) |
| [ ] | Distinct Numbers | Easy | — | [CSES 1621](https://cses.fi/problemset/task/1621) |

### Hints

<details>
<summary>Hint: Contains Duplicate</summary>

Insert each number into a `HashSet<Integer>`. If `set.add(num)` returns `false`, you found a duplicate immediately.
- **Target Complexity:** $O(n)$ time, $O(n)$ space.
</details>

<details>
<summary>Hint: Two Sum</summary>

Use a `HashMap<Integer, Integer>` mapping `value -> index`. For each element `nums[i]`, check if `target - nums[i]` is already in the map before inserting `nums[i]`. Checking before inserting ensures you never reuse the same index twice.
- **Target Complexity:** $O(n)$ time, $O(n)$ space.
</details>

<details>
<summary>Hint: Valid Anagram</summary>

Two strings are anagrams if they have the exact same character frequencies. First check if `s.length() != t.length()`. Then use an `int[26]` array (increment for `s`, decrement for `t`) and verify all 26 counts are `0`.
- **Target Complexity:** $O(n)$ time, $O(1)$ space (fixed 26-element array).
</details>

<details>
<summary>Hint: Group Anagrams</summary>

Two strings belong in the same group if they produce the same **canonical key**. You can either sort each string's characters ($O(k \log k)$ per string) or build a frequency signature string of the 26 letter counts ($O(k)$ per string), and use it as the key in `Map<String, List<String>>`.
- **Target Complexity:** $O(n \cdot k)$ time with frequency key (or $O(n \cdot k \log k)$ with sorting), $O(n \cdot k)$ space.
</details>

<details>
<summary>Hint: Distinct Numbers (CSES)</summary>

Read all $n$ integers into a `HashSet<Integer>` and print `set.size()`. (Note: in competitive programming with adversarial tests, sorting and counting adjacent differences avoids hash-collision hacks, though `HashSet` is the standard hash-table approach.)
- **Target Complexity:** $O(n)$ average time, $O(n)$ space.
</details>
