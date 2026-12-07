# 06. Fast and Slow Pointers

> **Course:** Advanced Algorithms > **Section:** Linked Lists | **Prev:** [05. Prefix Sums](../01-arrays/05-prefix-sums.md) | **Next:** [07. Trie](../03-trees/07-trie.md)

## Video Resource

- **Video:** [NeetCode — Linked List Cycle & Find the Duplicate Number (Floyd's Algorithm)](https://www.youtube.com/results?search_query=NeetCode+Find+the+Duplicate+Number+Floyds+Algorithm) (Free on YouTube)
- **Visualizer:** [VisuAlgo — Linked List](https://visualgo.net/en/list)

---

## Detailed Explanation

### The Intuition & Mental Model

The **Fast and Slow Pointers** technique (also called **Floyd's Tortoise and Hare Algorithm**) uses two pointers traversing a linked list (or implicit functional graph) at different speeds:
- `slow` moves **1 step** at a time (`slow = slow.next`).
- `fast` moves **2 steps** at a time (`fast = fast.next.next`).

This unlocks three classic $O(n)$ time, $O(1)$ space superpowers:

1. **Finding the Middle Node in One Pass:**
   When `fast` reaches the end of the list, `slow` has traveled half the distance—landing squarely on the middle node.
2. **Detecting a Cycle:**
   Think of two runners on a circular track where one runs twice as fast as the other. If there is **no cycle**, `fast` reaches `null`. If there **is a cycle**, `fast` closes the distance to `slow` by **1 node per iteration**, so they are mathematically guaranteed to land on the exact same node without ever skipping over each other!
3. **Finding the Exact Entry Node of the Cycle (Floyd's Phase 2):**
   Once `slow` and `fast` meet inside the cycle, reset a new pointer `slow2 = head` and advance **both `slow` and `slow2` by 1 step at a time**. They are guaranteed to meet at the **exact start of the cycle**!

#### Proof of Floyd's Phase 2 (Why `P = k·C - X`)

Let:
- $P$ = distance from `head` to the cycle entry node.
- $C$ = length of the cycle.
- $X$ = distance from the cycle entry node to the meeting point.

When `slow` and `fast` first meet:
- Distance traveled by `slow`: $d_{\text{slow}} = P + X$
- Distance traveled by `fast`: $d_{\text{fast}} = P + X + k \cdot C$ (for some integer $k \ge 1$ full laps)

Since `fast` moves at twice the speed of `slow`:
$$2(P + X) = P + X + k \cdot C \implies P + X = k \cdot C \implies P = k \cdot C - X = (k - 1) \cdot C + (C - X)$$

Notice what $(C - X)$ is: it's the **remaining distance from the meeting point forward to the cycle entry**!
So if `slow2` walks $P$ steps from `head`, and `slow` walks $P$ steps from the meeting point, `slow` completes $(k - 1)$ full loops plus the remaining $(C - X)$ steps—landing at the **cycle entry** at the exact same instant as `slow2`.

---

### Visualization Diagram

```text
         P steps                 X steps
head -----> ... -----> [ENTRY] ----------> [MEET]
                          ^                   |
                          |                   |
                          +--- (C - X) steps -+

Phase 1 (Detect): slow (+1), fast (+2) -> meet at [MEET]
Phase 2 (Entry):  slow2 = head (+1), slow = [MEET] (+1) -> meet at [ENTRY]!
```

```mermaid
flowchart TD
    A["slow = head, fast = head"] --> B{"fast != null && fast.next != null ?"}
    B -- "No" --> C["No cycle (return null / false)"]
    B -- "Yes" --> D["slow = slow.next<br/>fast = fast.next.next"]
    D --> E{"slow == fast ?"}
    E -- "No" --> B
    E -- "Yes" --> F["Cycle detected!"]
    F --> G["slow2 = head"]
    G --> H{"slow == slow2 ?"}
    H -- "No" --> I["slow = slow.next<br/>slow2 = slow2.next"]
    I --> H
    H -- "Yes" --> J["Return slow (Cycle Entry Node)"]
```

---

### Java Pattern Templates

```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}
```

#### 1. Find the Middle of a Linked List

```java
public class MiddleOfLinkedList {

    // For even length (e.g., 1->2->3->4), returns the SECOND middle (3).
    // (To get the FIRST middle (2), initialize fast = head.next.)
    public static ListNode middleNode(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }
}
```

#### 2. Detect Cycle & Return Cycle Entry Node (Floyd's Algorithm)

```java
public class FloydCycleDetection {

    public static ListNode detectCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        // Phase 1: Determine if a cycle exists
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                // Phase 2: Find the cycle entrance
                ListNode slow2 = head;
                while (slow != slow2) {
                    slow = slow.next;
                    slow2 = slow2.next;
                }
                return slow;
            }
        }
        return null; // No cycle
    }
}
```

#### Step-by-Step Trace (Middle Node on `1 -> 2 -> 3 -> 4 -> 5`)

| Iteration | `slow` | `fast` | `fast != null && fast.next != null` |
| :-: | :-: | :-: | :-: |
| Init | `1` | `1` | `true` |
| 1 | `2` | `3` | `true` |
| 2 | `3` | `5` | `false` (`5.next == null`) |
| Result | **`3`** | — | Returns node `3` |

---

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Explanation |
| :--- | :---: | :---: | :--- |
| **Find Middle** | $O(n)$ | $O(1)$ | `fast` traverses at most $n$ nodes; only two pointer references. |
| **Detect Cycle** | $O(n)$ | $O(1)$ | Once `slow` enters the cycle of length $C$, `fast` catches it within $\le C$ steps. |
| **Find Cycle Entry** | $O(n)$ | $O(1)$ | Phase 2 takes $P \le n$ steps. |

---

### Closing Notes

1. **Always guard both `fast != null && fast.next != null`:** Checking only `fast != null` will throw a `NullPointerException` when evaluating `fast.next.next` on an odd-length list.
2. **First middle vs. Second middle on even-length lists:**
   - `slow = head, fast = head` → returns the **second** middle (needed for LeetCode 876).
   - `slow = head, fast = head.next` → returns the **first** middle (ideal when splitting a list in half for Merge Sort or Palindrome Linked List so you can cleanly set `slow.next = null`).
3. **Compare references (`==`), not values (`slow.val == fast.val`):** Two distinct nodes in a linked list can hold the same integer value without forming a cycle.
4. **Implicit Linked Lists:** Floyd's algorithm also works on arrays! In *Find the Duplicate Number*, treating `i -> nums[i]` as a `next` pointer turns the array into a linked list where the duplicate value is the cycle entry.

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Middle of the Linked List | Easy | — | [LeetCode 876](https://leetcode.com/problems/middle-of-the-linked-list/) |
| [ ] | Linked List Cycle | Easy | [NeetCode](https://neetcode.io/problems/linked-list-cycle-detection) | [LeetCode 141](https://leetcode.com/problems/linked-list-cycle/) |
| [ ] | Linked List Cycle II | Medium | — | [LeetCode 142](https://leetcode.com/problems/linked-list-cycle-ii/) |
| [ ] | Find the Duplicate Number | Medium | [NeetCode](https://neetcode.io/problems/find-duplicate-integer) | [LeetCode 287](https://leetcode.com/problems/find-the-duplicate-number/) |
| [ ] | Maximum Twin Sum of a Linked List | Medium | — | [LeetCode 2130](https://leetcode.com/problems/maximum-twin-sum-of-a-linked-list/) |

### Hints

<details>
<summary>Hint: Middle of the Linked List</summary>
Start `slow = head` and `fast = head`. While `fast != null && fast.next != null`, advance `slow = slow.next` and `fast = fast.next.next`. Return `slow`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Linked List Cycle</summary>
Run Phase 1 of Floyd's algorithm. If `slow == fast` at any point, return `true`. If the loop exits (`fast == null || fast.next == null`), return `false`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Linked List Cycle II</summary>
Run both Phase 1 (detect meeting point) and Phase 2 (start `slow2 = head` and step both `slow` and `slow2` by 1 until `slow == slow2`). Return `slow`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>

<details>
<summary>Hint: Find the Duplicate Number</summary>
Treat the array as an implicit linked list where node `i` points to `nums[i]` (since values are in `[1, n]` and index `0` is never pointed to, `0` is the head outside the cycle). Run Floyd's Phase 1 with `slow = nums[slow]` and `fast = nums[nums[fast]]`, then Phase 2 starting `slow2 = 0` to find the duplicate (cycle entry).
<br><b>Target:</b> Time $O(n)$, Space $O(1)$ without modifying `nums`.
</details>

<details>
<summary>Hint: Maximum Twin Sum of a Linked List</summary>
Use fast/slow pointers to find the middle of the list. Reverse the second half (or reverse the first half on-the-fly while advancing `slow`), then walk both halves in tandem to compute `max(p1.val + p2.val)`.
<br><b>Target:</b> Time $O(n)$, Space $O(1)$.
</details>
