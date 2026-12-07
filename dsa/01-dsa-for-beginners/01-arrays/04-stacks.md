# 04. Stacks

> **Course:** DSA for Beginners > **Section:** Arrays | **Prev:** [03. Dynamic Arrays](./03-dynamic-arrays.md) | **Next:** [05. Singly Linked Lists](../02-linked-lists/05-singly-linked-lists.md)

## Video Resource

- **Video:** [Stacks — Data Structures Easy to Advanced (William Fiset on YouTube)](https://www.youtube.com/results?search_query=William+Fiset+Stack+Data+Structure) — Visualizes LIFO behavior, call stacks, and bracket matching.
- **Visualizer:** [USFCA — Stack (Array Implementation)](https://www.cs.usfca.edu/~galles/visualization/StackArray.html) — Interactive push and pop animation.

## Detailed Explanation

### What Is a Stack?

A **Stack** is a linear data structure that enforces **LIFO (Last-In, First-Out)** ordering—just like a stack of cafeteria plates. You can only add a plate to the **top** and only remove a plate from the **top**.

A stack supports just three core operations, all in **$O(1)$**:
1. **`push(val)`** — Place an element onto the top of the stack.
2. **`pop()`** — Remove and return the top element.
3. **`peek()`** (or `top()`) — Inspect the top element without removing it.

```
     push(30)           pop() -> 30
        |                   ^
        v                   |
     +------+            +------+
top->|  30  |            |      |
     +------+     ==>    +------+
     |  20  |      top-> |  20  |
     +------+            +------+
     |  10  |            |  10  |
     +------+            +------+
```

### Why Are Stacks Everywhere in Computer Science?

- **The Call Stack:** Every time a function calls another function (or recurses), the JVM pushes a stack frame onto the call stack and pops it when the function returns.
- **Undo / Redo:** Text editors push every edit onto a stack so `Ctrl+Z` pops the most recent change.
- **Parsing & Matching:** Validating nested parentheses `({[]})`, HTML tags, and evaluating postfix expressions (Reverse Polish Notation).
- **Depth-First Search (DFS):** Iterative DFS on trees and graphs uses an explicit stack.

### Implementing a Stack Using a Dynamic Array

Because a dynamic array supports amortized $O(1)$ insertion and $O(1)$ deletion **at the end**, the end of a dynamic array naturally serves as the **top** of a stack!

```
Array backing a Stack:
Index:   0     1     2     3
       [ 10 | 20 | 30 |  _ ]
                    ^
                   top (index = size - 1)
```

### Java Implementation (From Scratch)

```java
import java.util.ArrayList;
import java.util.EmptyStackException;
import java.util.List;

public class ArrayStack<T> {
    private final List<T> data = new ArrayList<>();

    // Amortized O(1)
    public void push(T value) {
        data.add(value);
    }

    // O(1)
    public T pop() {
        if (data.isEmpty()) {
            throw new EmptyStackException();
        }
        return data.remove(data.size() - 1);
    }

    // O(1)
    public T peek() {
        if (data.isEmpty()) {
            throw new EmptyStackException();
        }
        return data.get(data.size() - 1);
    }

    // O(1)
    public boolean isEmpty() {
        return data.isEmpty();
    }

    // O(1)
    public int size() {
        return data.size();
    }
}
```

### Java Collections API: Always Use `ArrayDeque`, NOT `Stack`!

> **Java Best Practice:** Avoid the legacy `java.util.Stack` class! It extends `Vector`, which synchronizes every single method (unnecessary locking overhead in single-threaded code) and breaks LIFO encapsulation by exposing random-access `Vector` methods.
>
> The official Java documentation explicitly recommends **`ArrayDeque`** (backed by a resizable circular array).

```java
import java.util.ArrayDeque;
import java.util.Deque;

Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);          // Amortized O(1) — adds to top
stack.push(20);
stack.push(30);

int top = stack.peek();  // O(1) -> 30 (returns null if empty)
int val = stack.pop();   // O(1) -> 30 (throws NoSuchElementException if empty)
boolean empty = stack.isEmpty(); // O(1) -> false
int count = stack.size();        // O(1) -> 2
```

> **Gotcha with `ArrayDeque`:** `ArrayDeque` does **not** allow `null` elements (calling `stack.push(null)` throws `NullPointerException`), because `poll()`/`peek()` use `null` to signal an empty deque.

### Classic Stack Pattern: Valid Parentheses

```java
import java.util.ArrayDeque;
import java.util.Deque;

public static boolean isValidParentheses(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '[') stack.push(']');
        else if (c == '{') stack.push('}');
        else {
            // Closing bracket: must match the most recent unclosed opening bracket
            if (stack.isEmpty() || stack.pop() != c) {
                return false;
            }
        }
    }
    return stack.isEmpty();
}
```

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| `push(x)` | $O(1)$ amortized | $O(1)$ amortized | Occasional $O(n)$ array resize |
| `pop()` | $O(1)$ | $O(1)$ | Removes top element |
| `peek()` | $O(1)$ | $O(1)$ | Reads top element |
| `isEmpty()` / `size()` | $O(1)$ | $O(1)$ | Checks counter |
| Storing $n$ elements | — | $O(n)$ | Linear memory |

### Closing Notes

- **Always check `!stack.isEmpty()` before calling `pop()` or `peek()`**—an empty-stack exception on a closing bracket like `"]"` is one of the most common interview bugs.
- **Use `Deque<T> stack = new ArrayDeque<>();`** in Java instead of `Stack<T>`.
- **Pattern recognition:** Whenever a problem involves *"most recent unmatched item"*, *"nested structure"*, *"undo/backspace"*, or *"next greater/smaller element"*, think **Stack** immediately.
- **Don't forget the final check:** After processing the input (like parentheses), make sure `stack.isEmpty()` is true—otherwise unclosed openers like `"((("` would falsely pass!

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Valid Parentheses | Easy | [NeetCode](https://neetcode.io/problems/validate-parentheses) | [LeetCode #20](https://leetcode.com/problems/valid-parentheses/) |
| [ ] | Baseball Game | Easy | — | [LeetCode #682](https://leetcode.com/problems/baseball-game/) |
| [ ] | Min Stack | Medium | [NeetCode](https://neetcode.io/problems/minimum-stack) | [LeetCode #155](https://leetcode.com/problems/min-stack/) |
| [ ] | Evaluate Reverse Polish Notation | Medium | [NeetCode](https://neetcode.io/problems/evaluate-reverse-polish-notation) | [LeetCode #150](https://leetcode.com/problems/evaluate-reverse-polish-notation/) |
| [ ] | Balanced Brackets | Medium | — | [HackerRank](https://www.hackerrank.com/challenges/balanced-brackets/problem) |

### Hints

<details>
<summary>Hint: Valid Parentheses</summary>
Push opening brackets (or their expected closing brackets) onto an `ArrayDeque<Character>`. On a closing bracket, ensure the stack is non-empty and the popped character matches. At the end, verify `stack.isEmpty()`.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Baseball Game</summary>
Simulate each operation directly with a stack of scores: `"C"` pops, `"D"` pushes `2 * peek()`, `"+"` pops the top, peeks the second, pushes the top back, and pushes their sum. Finally sum everything left in the stack.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Min Stack</summary>
Maintain **two** stacks in parallel: `mainStack` for actual values and `minStack` storing the minimum value seen *up to that height* (`Math.min(val, minStack.peek())`). Then `getMin()` is simply `minStack.peek()` in $O(1)$!  
**Target:** $O(1)$ Time per operation, $O(n)$ Space.
</details>

<details>
<summary>Hint: Evaluate Reverse Polish Notation</summary>
Push numbers onto the stack. When you encounter an operator (`+`, `-`, `*`, `/`), pop the **right** operand first (`b = stack.pop()`), then the **left** operand (`a = stack.pop()`), and push `a op b`. Order matters for `-` and `/`!  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>

<details>
<summary>Hint: Balanced Brackets (HackerRank)</summary>
Same LIFO matching logic as Valid Parentheses—return `"YES"` if valid and stack is empty at the end, otherwise `"NO"`.  
**Target:** $O(n)$ Time, $O(n)$ Space.
</details>
