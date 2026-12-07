# 06. Doubly Linked Lists

> **Course:** DSA for Beginners > **Section:** Linked Lists | **Prev:** [05. Singly Linked Lists](./05-singly-linked-lists.md) | **Next:** [07. Queues](./07-queues.md)

## Video Resource

- **Video:** [Doubly Linked Lists — Data Structures Easy to Advanced (William Fiset on YouTube)](https://www.youtube.com/results?search_query=William+Fiset+Doubly+Linked+List) — Visual explanation of `prev` and `next` pointers and $O(1)$ deletion from both ends.
- **Visualizer:** [VisuAlgo — Doubly Linked List](https://visualgo.net/en/list) — Select "DLL" at the top to animate bidirectional pointer rewiring.

## Detailed Explanation

### Why Doubly Linked Lists?

In a singly linked list, each node only points forward (`next`). That creates two annoyances:
1. You **cannot** delete the `tail` in $O(1)$ because you don't know which node comes *before* `tail`.
2. Given a direct reference to a node in the middle, you **cannot** delete it in $O(1)$ without also knowing its predecessor.

A **Doubly Linked List (DLL)** fixes both by giving every node **two pointers**: `prev` and `next`.

```
  null <--- [prev | 10 | next] <===> [prev | 20 | next] <===> [prev | 30 | next] ---> null
                   ^                                                 ^
                  head                                              tail
```

### The Pro Pattern: Dummy `head` and Dummy `tail` Sentinels

In real implementations (and classic interview problems like **LRU Cache** and **Design Browser History**), we allocate **two permanent dummy sentinel nodes**: `head` and `tail`, initially wired to each other (`head.next = tail`, `tail.prev = head`).

```
  head (dummy)                                        tail (dummy)
+------+------+      +------+------+      +------+------+      +------+------+
| null | next +----->| prev |  10  | next +----->| prev |  20  | next +----->| prev | null |
+------+------+<-----+------+------+<-----+------+------+<-----+------+------+
```

**Why is this so clean?**
Every real node is **always guaranteed** to have a non-null `prev` and a non-null `next`! You **never** need a single `if (head == null)` or `if (node == tail)` check when inserting or removing!

#### Removing Any Real `node` in $O(1)$ (just 2 lines!):
```java
node.prev.next = node.next;
node.next.prev = node.prev;
```

```
Before:   A <===> [ node ] <===> B

After:    A ===================> B
          A <=================== B
```

#### Inserting `newNode` Between `left` and `right` in $O(1)$ (4 lines):
```java
newNode.prev = left;
newNode.next = right;
left.next = newNode;
right.prev = newNode;
```

### Java Implementation (From Scratch with Sentinels)

```java
public class DoublyLinkedList {

    public static class Node {
        int val;
        Node prev;
        Node next;

        public Node(int val) {
            this.val = val;
        }
    }

    private final Node head; // Dummy sentinel
    private final Node tail; // Dummy sentinel
    private int size;

    public DoublyLinkedList() {
        head = new Node(0);
        tail = new Node(0);
        head.next = tail;
        tail.prev = head;
        size = 0;
    }

    // O(1) — Insert right after dummy head
    public void addFirst(int val) {
        insertBetween(new Node(val), head, head.next);
    }

    // O(1) — Insert right before dummy tail
    public void addLast(int val) {
        insertBetween(new Node(val), tail.prev, tail);
    }

    // O(1) — Remove first real node
    public int removeFirst() {
        if (size == 0) {
            throw new IllegalStateException("List is empty");
        }
        return removeNode(head.next);
    }

    // O(1) — Remove last real node (impossible in O(1) for singly linked list!)
    public int removeLast() {
        if (size == 0) {
            throw new IllegalStateException("List is empty");
        }
        return removeNode(tail.prev);
    }

    // O(1) helper — Inserts node between left and right
    private void insertBetween(Node node, Node left, Node right) {
        node.prev = left;
        node.next = right;
        left.next = node;
        right.prev = node;
        size++;
    }

    // O(1) helper — Unlinks any real node
    private int removeNode(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        size--;
        return node.val;
    }

    // O(n) — Get value at index (optimizable by starting from tail if index > size / 2)
    public int get(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index);
        }
        Node curr;
        if (index < size / 2) {
            curr = head.next;
            for (int i = 0; i < index; i++) curr = curr.next;
        } else {
            curr = tail.prev;
            for (int i = size - 1; i > index; i--) curr = curr.prev;
        }
        return curr.val;
    }

    public int size() {
        return size;
    }
}
```

### Java Collections API: `java.util.LinkedList<E>`

Java's built-in `LinkedList<E>` is internally implemented as a **Doubly Linked List** and implements both `List<E>` and `Deque<E>`.

```java
import java.util.LinkedList;

LinkedList<Integer> dll = new LinkedList<>();

dll.addFirst(10);      // O(1)
dll.addLast(20);       // O(1)
dll.addLast(30);       // O(1) -> [10, 20, 30]

int first = dll.getFirst(); // O(1) -> 10
int last = dll.getLast();   // O(1) -> 30

dll.removeFirst();     // O(1) -> removes 10
dll.removeLast();      // O(1) -> removes 30
```

> **Java Performance Gotcha:** Never write a `for (int i = 0; i < dll.size(); i++) { dll.get(i); }` loop on a `LinkedList`! Each `dll.get(i)` is $O(n)$, making the loop **$O(n^2)$**! Always iterate with an enhanced `for (int x : dll)` loop or `Iterator` ($O(n)$ total). Also note: for general stacks/queues, `ArrayDeque` is still faster than `LinkedList` due to CPU cache locality and lower memory overhead per element.

### Time & Space Complexity

| Operation | Singly Linked List | Doubly Linked List | Notes |
| :--- | :---: | :---: | :--- |
| Access / Search by index | $O(n)$ | $O(n)$ | DLL can traverse from closer end, still $O(n)$ |
| Insert / Remove at `head` | $O(1)$ | $O(1)$ | Direct pointer update |
| Insert at `tail` | $O(1)$ (with `tail`) | $O(1)$ | Direct pointer update |
| **Remove at `tail`** | **$O(n)$** | **$O(1)$** | DLL jumps via `tail.prev`! |
| **Remove given `Node` reference** | **$O(n)$** | **$O(1)$** | Crucial for LRU Cache! |
| Extra memory per node | 1 pointer (`next`) | 2 pointers (`prev`, `next`) | Slightly higher memory overhead |

### Closing Notes

- **Dummy `head` + Dummy `tail` is your superpower:** Whenever you implement a doubly linked list in an interview (like *Design Linked List* or *LRU Cache*), always start with two dummy sentinels to avoid 90% of `NullPointerException` bugs.
- **4 pointers to update on insert, 2 pointers on delete:** Draw a tiny 3-box diagram before writing pointer reassignments so you never lose a reference.
- **When to actually use a DLL:** When you need $O(1)$ removal of an arbitrary node you already hold a reference to (e.g., `HashMap<Key, Node>` + DLL = **LRU Cache**!).

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Design Linked List | Medium | — | [LeetCode #707](https://leetcode.com/problems/design-linked-list/) |
| [ ] | Design Browser History | Medium | — | [LeetCode #1472](https://leetcode.com/problems/design-browser-history/) |
| [ ] | LRU Cache | Medium | [NeetCode](https://neetcode.io/problems/lru-cache) | [LeetCode #146](https://leetcode.com/problems/lru-cache/) |
| [ ] | Reverse a Doubly Linked List | Easy | — | [HackerRank](https://www.hackerrank.com/challenges/reverse-a-doubly-linked-list/problem) |

### Hints

<details>
<summary>Hint: Design Linked List</summary>
Implement it as a Doubly Linked List with dummy `head` and `tail` sentinels and a `size` counter. Then `addAtHead`, `addAtTail`, `addAtIndex`, and `deleteAtIndex` all cleanly reuse a single `insertBetween` / `removeNode` helper!  
**Target:** $O(1)$ head/tail ops, $O(n)$ index ops, $O(n)$ Space.
</details>

<details>
<summary>Hint: Design Browser History</summary>
Maintain a `curr` pointer in a Doubly Linked List. `visit(url)` creates a new node after `curr` (automatically dropping forward history by setting `curr.next = newNode`), `back(steps)` walks `curr = curr.prev`, and `forward(steps)` walks `curr = curr.next`.  
**Target:** $O(1)$ `visit`, $O(\text{steps})$ `back`/`forward`, $O(n)$ Space.
</details>

<details>
<summary>Hint: LRU Cache</summary>
Combine a `HashMap<Integer, Node>` (for $O(1)$ key lookup) with a Doubly Linked List using dummy `head` (most recently used) and `tail` (least recently used). On `get`/`put`, unlink the node and re-insert it right after `head`. When capacity is exceeded, evict `tail.prev`!  
**Target:** $O(1)$ Time for both `get` and `put`, $O(\text{capacity})$ Space.
</details>

<details>
<summary>Hint: Reverse a Doubly Linked List (HackerRank)</summary>
Walk through each node and swap its `prev` and `next` pointers. Because you swapped them, advance to the original next node via `curr = curr.prev`! Track the last visited node as the new head.  
**Target:** $O(n)$ Time, $O(1)$ Space.
</details>
