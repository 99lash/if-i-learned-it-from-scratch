# 05. Singly Linked Lists

> **Course:** DSA for Beginners > **Section:** Linked Lists | **Prev:** [04. Stacks](../01-arrays/04-stacks.md) | **Next:** [06. Doubly Linked Lists](./06-doubly-linked-lists.md)

## Video Resource

- **Video:** [Linked Lists — Introduction & Implementation (MyCodeSchool / NeetCode on YouTube)](https://www.youtube.com/results?search_query=NeetCode+Linked+List+Data+Structure+Reverse) — Intuitive pointer-by-pointer visualization of nodes, references, and reversal.
- **Visualizer:** [VisuAlgo — Singly Linked List](https://visualgo.net/en/list) — Watch head/tail insertions, removals, and pointer updates step by step.

## Detailed Explanation

### Why Linked Lists?

Arrays require a **contiguous** block of RAM. That gives $O(1)$ random access, but it means:
- Inserting or deleting at the beginning/middle forces **$O(n)$ shifting**.
- Resizing requires allocating a brand-new block and copying everything over.

A **Singly Linked List** trades away contiguous memory and $O(1)$ indexing in exchange for **$O(1)$ insertion and deletion anywhere you already hold a node reference**—no shifting, no resizing!

### Memory Model: Scattered Nodes Connected by References

Each element is wrapped in a **`ListNode`** object allocated independently on the Java heap:
- **`val`**: the data stored in the node.
- **`next`**: a reference (memory address) pointing to the next `ListNode`, or `null` at the end of the list.

```
  head                                            tail
   |                                               |
   v                                               v
+------+------+     +------+------+     +------+------+
|  10  |  *---+---->|  20  |  *---+---->|  30  | null |
+------+------+     +------+------+     +------+------+
 (0x1A00)            (0x4F20)            (0x0B80)
```

Notice the memory addresses (`0x1A00`, `0x4F20`, `0x0B80`) are **not contiguous**. To reach the 3rd node, you **must** start at `head` and follow `.next` references one by one ($O(n)$).

### Pointer Manipulation: Insertion, Deletion, and Reversal

#### 1. Inserting a Node After `curr` — $O(1)$
To insert `newNode` between `curr` and `curr.next`, **order matters**:
1. First wire `newNode.next = curr.next` (so you don't lose the rest of the list!).
2. Then wire `curr.next = newNode`.

```
Before:  [ 10 ] ----------> [ 30 ]
                curr

Step 1:  [ 10 ] ----------> [ 30 ]
                            ^
                   [ 20 ] --+
                   newNode

Step 2:  [ 10 ] -> [ 20 ] -> [ 30 ]
```

#### 2. Deleting `curr.next` — $O(1)$
Simply bypass the node: `curr.next = curr.next.next;`. Java's garbage collector automatically reclaims the unreferenced node.

#### 3. Reversing a Singly Linked List (Iterative 3-Pointer Pattern) — $O(n)$ Time, $O(1)$ Space
One of the most famous interview patterns! Maintain `prev`, `curr`, and `nextTemp`:

```
Initial:
  prev = null    curr
                  |
                  v
                [ 1 ] -> [ 2 ] -> [ 3 ] -> null

Iteration 1: Save next (2), flip curr.next to prev (null), advance prev & curr
  null <- [ 1 ]    [ 2 ] -> [ 3 ] -> null
           ^        ^
          prev     curr

After all iterations:
  null <- [ 1 ] <- [ 2 ] <- [ 3 ]    null
                             ^        ^
                            prev     curr  (return prev as new head!)
```

### Java Implementation (From Scratch)

```java
public class SinglyLinkedList {

    // Standard LeetCode-style node definition
    public static class ListNode {
        int val;
        ListNode next;

        public ListNode(int val) {
            this.val = val;
        }

        public ListNode(int val, ListNode next) {
            this.val = val;
            this.next = next;
        }
    }

    private ListNode head;
    private ListNode tail;
    private int size;

    // O(1) — Insert at head
    public void insertHead(int val) {
        ListNode node = new ListNode(val, head);
        head = node;
        if (tail == null) {
            tail = node;
        }
        size++;
    }

    // O(1) — Insert at tail (because we maintain a tail pointer!)
    public void insertTail(int val) {
        ListNode node = new ListNode(val);
        if (tail == null) {
            head = node;
            tail = node;
        } else {
            tail.next = node;
            tail = node;
        }
        size++;
    }

    // O(n) — Get value at 0-based index
    public int get(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index);
        }
        ListNode curr = head;
        for (int i = 0; i < index; i++) {
            curr = curr.next;
        }
        return curr.val;
    }

    // O(n) — Remove node at 0-based index
    public boolean remove(int index) {
        if (index < 0 || index >= size) {
            return false;
        }
        if (index == 0) {
            head = head.next;
            if (head == null) {
                tail = null;
            }
        } else {
            ListNode prev = head;
            for (int i = 0; i < index - 1; i++) {
                prev = prev.next;
            }
            prev.next = prev.next.next;
            if (prev.next == null) {
                tail = prev; // Removed the last node; update tail!
            }
        }
        size--;
        return true;
    }

    // O(n) Time | O(1) Space — Reverse in-place
    public static ListNode reverse(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode nextTemp = curr.next; // 1. Save next before breaking link
            curr.next = prev;              // 2. Reverse pointer
            prev = curr;                   // 3. Advance prev
            curr = nextTemp;               // 4. Advance curr
        }
        return prev;
    }
}
```

### The Dummy (Sentinel) Node Trick

Whenever a problem may modify or delete the `head` node (like *Merge Two Sorted Lists* or *Remove Linked List Elements*), create a temporary `ListNode dummy = new ListNode(0, head);`. Now `head` is just a regular node after `dummy`—eliminating special-case `if (head == null)` edge bugs! Return `dummy.next` at the end.

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| Access / Search by index or value | $O(n)$ | $O(1)$ | Must traverse from `head` |
| Insert / Delete at `head` | $O(1)$ | $O(1)$ | Direct pointer update |
| Insert at `tail` (with `tail` pointer) | $O(1)$ | $O(1)$ | $O(n)$ if no `tail` pointer |
| Delete at `tail` | $O(n)$ | $O(1)$ | Must find node *before* `tail` |
| Insert / Delete after known node | $O(1)$ | $O(1)$ | No shifting needed |
| Reverse list (iterative) | $O(n)$ | $O(1)$ | Single pass, 3 pointers |

### Closing Notes

- **Always save `curr.next` before overwriting it**—forgetting to store `nextTemp` immediately drops the rest of the list into garbage collection.
- **Check `curr != null` before reading `curr.next`** to avoid `NullPointerException` (and when advancing by 2 steps in fast/slow pointers, check `fast != null && fast.next != null`).
- **Use a Dummy Node** whenever the head of the output list might change.
- **Singly linked lists cannot walk backward**—that's why deleting `tail` takes $O(n)$ even with a `tail` pointer, which leads directly to [06. Doubly Linked Lists](./06-doubly-linked-lists.md).

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Design Singly Linked List | Easy | [NeetCode](https://neetcode.io/problems/singlyLinkedList) | — |
| [ ] | Reverse Linked List | Easy | [NeetCode](https://neetcode.io/problems/reverse-a-linked-list) | [LeetCode #206](https://leetcode.com/problems/reverse-linked-list/) |
| [ ] | Merge Two Sorted Lists | Easy | [NeetCode](https://neetcode.io/problems/merge-two-sorted-linked-lists) | [LeetCode #21](https://leetcode.com/problems/merge-two-sorted-lists/) |
| [ ] | Linked List Cycle | Easy | [NeetCode](https://neetcode.io/problems/linked-list-cycle-detection) | [LeetCode #141](https://leetcode.com/problems/linked-list-cycle/) |
| [ ] | Print the Elements of a Linked List | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/print-the-elements-of-a-linked-list/problem) |

### Hints

<details>
<summary>Hint: Design Singly Linked List</summary>
Use a dummy `head` node (with `tail = head`) so inserting at index `0` and deleting at index `0` use the exact same code path as any other index. Don't forget to update `tail` when removing the last node!  
**Target:** $O(1)$ `insertHead`/`insertTail`, $O(n)$ `get`/`remove`.
</details>

<details>
<summary>Hint: Reverse Linked List</summary>
Maintain three pointers: `prev = null`, `curr = head`, and `nextTemp = curr.next`. Flip `curr.next = prev`, advance `prev = curr`, and `curr = nextTemp` until `curr == null`. Return `prev`.  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>

<details>
<summary>Hint: Merge Two Sorted Lists</summary>
Create a `ListNode dummy = new ListNode(0)` and `ListNode tail = dummy`. While both `l1` and `l2` are non-null, attach the smaller node to `tail.next` and advance it. Finally attach whichever list remains non-null, and return `dummy.next`.  
**Target:** $O(n + m)$ Time, $O(1)$ Space.
</details>

<details>
<summary>Hint: Linked List Cycle</summary>
Use Floyd's Tortoise and Hare (two pointers): `slow` moves 1 step (`slow = slow.next`) and `fast` moves 2 steps (`fast = fast.next.next`). If there is a cycle, `fast` will eventually lap and meet `slow` (`slow == fast`).  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>

<details>
<summary>Hint: Print the Elements of a Linked List (HackerRank)</summary>
Loop `while (head != null)` printing `head.data` and advancing `head = head.next`.  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>
