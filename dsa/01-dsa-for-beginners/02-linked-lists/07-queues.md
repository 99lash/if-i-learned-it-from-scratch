# 07. Queues

> **Course:** DSA for Beginners > **Section:** Linked Lists | **Prev:** [06. Doubly Linked Lists](./06-doubly-linked-lists.md) | **Next:** [08. Factorial](../03-recursion/08-factorial.md)

## Video Resource

- **Video:** [Queues — Data Structures Easy to Advanced (William Fiset on YouTube)](https://www.youtube.com/results?search_query=William+Fiset+Queue+Data+Structure) — Clear visual walkthrough of FIFO queues, linked-list queues, and circular array queues.
- **Visualizer:** [USFCA — Queue (Linked List Implementation)](https://www.cs.usfca.edu/~galles/visualization/QueueLL.html) — Interactive enqueue and dequeue visualization.

## Detailed Explanation

### What Is a Queue?

A **Queue** is a linear data structure that enforces **FIFO (First-In, First-Out)** ordering—just like a line at a coffee shop. The first person to join the back of the line is the first person served at the front.

Core operations, all **$O(1)$**:
1. **`enqueue(val)`** (`offer` in Java) — Add an element to the **back (tail)** of the queue.
2. **`dequeue()`** (`poll` in Java) — Remove and return the element from the **front (head)** of the queue.
3. **`peek()`** — Inspect the front element without removing it.

```
   dequeue() (front)                              enqueue(40) (back)
        ^                                                 |
        |                                                 v
     +------+     +------+     +------+               +------+
     |  10  | --> |  20  | --> |  30  |               |  40  |
     +------+     +------+     +------+               +------+
        ^                         ^
      front (head)              back (tail)
```

### Why NOT Use an `ArrayList` for a Queue?

If you used an `ArrayList`:
- Adding to the back (`list.add(x)`) is $O(1)$ amortized.
- Removing from the front (`list.remove(0)`) shifts every single element left $\implies$ **$O(n)$**!

Instead, a queue is implemented using either:
1. A **Singly Linked List** with `head` and `tail` pointers: `enqueue` appends at `tail` ($O(1)$), `dequeue` removes at `head` ($O(1)$).
2. A **Circular Array** (which is how Java's `ArrayDeque` works under the hood!): two indices `head` and `tail` wrap around modulo capacity, giving $O(1)$ amortized operations at both ends with superior CPU cache locality.

### What Is a Deque (Double-Ended Queue)?

A **Deque** (pronounced *"deck"*) generalizes both a **Stack** and a **Queue** by allowing $O(1)$ insertion and removal at **both** the front and the back:

```
  offerFirst / pollFirst  <===>  [ 10 | 20 | 30 ]  <===>  offerLast / pollLast
```

### Where Are Queues Used?

- **Breadth-First Search (BFS)** on trees (level-order traversal) and shortest paths in unweighted graphs.
- **Task / Job Scheduling:** Print queues, OS CPU thread scheduling, asynchronous message brokers (Kafka, RabbitMQ).
- **Rate Limiting & Sliding Window Streams:** Keeping track of recent timestamps within the last $K$ milliseconds.

### Java Implementation (From Scratch with Linked List)

```java
import java.util.NoSuchElementException;

public class LinkedQueue<T> {

    private static class Node<T> {
        T val;
        Node<T> next;

        Node(T val) {
            this.val = val;
        }
    }

    private Node<T> head; // Front of the queue (dequeue here)
    private Node<T> tail; // Back of the queue (enqueue here)
    private int size;

    // O(1) — Enqueue at tail
    public void enqueue(T val) {
        Node<T> node = new Node<>(val);
        if (tail == null) {
            head = node;
            tail = node;
        } else {
            tail.next = node;
            tail = node;
        }
        size++;
    }

    // O(1) — Dequeue from head
    public T dequeue() {
        if (head == null) {
            throw new NoSuchElementException("Queue is empty");
        }
        T removed = head.val;
        head = head.next;
        if (head == null) {
            tail = null; // Critical: don't leave dangling tail when queue becomes empty!
        }
        size--;
        return removed;
    }

    // O(1)
    public T peek() {
        if (head == null) {
            throw new NoSuchElementException("Queue is empty");
        }
        return head.val;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public int size() {
        return size;
    }
}
```

### Java Collections API: `Queue<E>` & `Deque<E>` with `ArrayDeque`

In Java, `Queue` and `Deque` are **interfaces**, and **`ArrayDeque`** is the go-to implementation (faster and lighter than `LinkedList`).

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Queue;

// Standard FIFO Queue
Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10);          // O(1) amortized — enqueue at back
queue.offer(20);
queue.offer(30);

int front = queue.peek(); // O(1) -> 10 (returns null if empty)
int val = queue.poll();   // O(1) -> 10 (returns null if empty)

// Double-Ended Queue (Deque)
Deque<Integer> deque = new ArrayDeque<>();
deque.offerFirst(1);      // [1]
deque.offerLast(2);       // [1, 2]
deque.offerFirst(0);      // [0, 1, 2]
deque.pollFirst();        // returns 0 -> [1, 2]
deque.pollLast();         // returns 2 -> [1]
```

> **Java Method Cheat Sheet (`offer`/`poll`/`peek` vs `add`/`remove`/`element`):**
> Prefer **`offer()`**, **`poll()`**, and **`peek()`** over `add()`, `remove()`, and `element()`. They return `false` or `null` gracefully instead of throwing exceptions on empty/bounded queues.
> *(Note: if you ever need to store `null` inside a queue—for example, representing missing children in a binary tree BFS—use `new LinkedList<>()` because `ArrayDeque` forbids `null`.)*

### Time & Space Complexity

| Operation | Linked List Queue | `ArrayDeque` (Circular Array) | Space |
| :--- | :---: | :---: | :---: |
| `offer` (enqueue) | $O(1)$ | $O(1)$ amortized | $O(1)$ |
| `poll` (dequeue) | $O(1)$ | $O(1)$ | $O(1)$ |
| `peek` (front) | $O(1)$ | $O(1)$ | $O(1)$ |
| `isEmpty` / `size` | $O(1)$ | $O(1)$ | $O(1)$ |
| Storing $n$ elements | — | — | $O(n)$ |

### Closing Notes

- **Don't forget `if (head == null) tail = null;`** when writing a linked-list queue from scratch—otherwise `tail` stays pointing to a removed node after the queue empties!
- **Use `Queue<T> q = new ArrayDeque<>();`** as your default Java queue for BFS and simulations (unless you explicitly need `null` elements, in which case use `LinkedList`).
- **Know the difference between `push()` and `offer()` on an `ArrayDeque`:** `push()` adds to the **front** (Stack/LIFO), whereas `offer()` adds to the **back** (Queue/FIFO). Mixing them up reverses your order!
- **Next up:** Now that we've mastered linear structures (Arrays, Stacks, Linked Lists, Queues), we move into **Recursion**—starting with [08. Factorial](../03-recursion/08-factorial.md).

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Number of Students Unable to Eat Lunch | Easy | — | [LeetCode #1700](https://leetcode.com/problems/number-of-students-unable-to-eat-lunch/) |
| [ ] | Implement Stack using Queues | Easy | [NeetCode](https://neetcode.io/problems/implement-stack-using-queues) | [LeetCode #225](https://leetcode.com/problems/implement-stack-using-queues/) |
| [ ] | Implement Queue using Stacks | Easy | [NeetCode](https://neetcode.io/problems/implement-queue-using-stacks) | [LeetCode #232](https://leetcode.com/problems/implement-queue-using-stacks/) |
| [ ] | Number of Recent Calls | Easy | — | [LeetCode #933](https://leetcode.com/problems/number-of-recent-calls/) |
| [ ] | Queue using Two Stacks | Medium | — | [HackerRank](https://www.hackerrank.com/challenges/queue-using-two-stacks/problem) |

### Hints

<details>
<summary>Hint: Number of Students Unable to Eat Lunch</summary>
You can simulate the queue directly (counting consecutive rotations without a match), OR notice something even cleaner: the order of students doesn't matter! Count how many students want `0` vs `1`, then walk through `sandwiches`—the first time a sandwich type has `0` remaining students who want it, everyone left is stuck.  
**Target:** $O(n)$ Time, $O(1)$ Space (counting) or $O(n^2)$ simulation.
</details>

<details>
<summary>Hint: Implement Stack using Queues</summary>
With a single queue: on `push(x)`, enqueue `x` at the back, then rotate the previous `size - 1` elements from the front to the back (`q.offer(q.poll())`). Now `x` sits at the front, so `pop()` and `top()` are $O(1)$!  
**Target:** $O(n)$ `push`, $O(1)$ `pop`/`top`, $O(n)$ Space.
</details>

<details>
<summary>Hint: Implement Queue using Stacks</summary>
Use two stacks: `inStack` for `push` and `outStack` for `pop`/`peek`. Whenever `outStack` is empty during a `pop`/`peek`, pour every element from `inStack` into `outStack` (reversing their order into FIFO!). Each element is moved at most once, giving **amortized $O(1)$** per operation.  
**Target:** Amortized $O(1)$ per operation, $O(n)$ Space.
</details>

<details>
<summary>Hint: Number of Recent Calls</summary>
Because `ping(t)` is called with strictly increasing timestamps `t`, push `t` into a `Queue<Integer>` and `while (q.peek() < t - 3000) q.poll();`. Return `q.size()`.  
**Target:** Amortized $O(1)$ per `ping`, $O(W)$ Space ($W \le 3001$).
</details>

<details>
<summary>Hint: Queue using Two Stacks (HackerRank)</summary>
Same two-stack amortized $O(1)$ trick as LeetCode #232: push to `inStack`, and lazily transfer to `outStack` only when `outStack` is empty and a dequeue/peek is requested.  
**Target:** Amortized $O(1)$ per query, $O(n)$ Space.
</details>
