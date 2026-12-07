# 07. Trie (Prefix Tree)

> **Course:** Advanced Algorithms > **Section:** Trees | **Prev:** [06. Fast and Slow Pointers](../02-linked-lists/06-fast-and-slow-pointers.md) | **Next:** [08. Union-Find](./08-union-find.md)

## Video Resource

- **Video:** [NeetCode — Implement Trie (Prefix Tree)](https://www.youtube.com/results?search_query=NeetCode+Implement+Trie+Prefix+Tree) (Free on YouTube)
- **Visualizer:** [USFCA — Trie Visualization](https://www.cs.usfca.edu/~galles/visualization/Trie.html)

---

## Detailed Explanation

### The Intuition & Mental Model

A `HashSet<String>` can check whether an exact word exists in $O(L)$ time (where $L$ is the word length), **but it cannot efficiently answer prefix queries** like:
- *"Does ANY word in our dictionary start with `"app"`?"* (Autocomplete / Spellcheck)
- *"Prune a DFS search on a letter grid as soon as the current path isn't a valid prefix of any target word."* (Word Search II)

A **Trie** (pronounced *"try"*, short for *re**trie**val* tree, also called a **Prefix Tree**) is an $N$-ary tree where:
- Each **edge** represents a single character.
- The **root** represents the empty string `""`.
- Words that share a common prefix share the exact same path from the root.
- Each node has a boolean flag `isWord` (or `isEnd`) marking whether a complete inserted word ends at that node.

#### Node Design in Java: `TrieNode[26]` vs. `Map<Character, TrieNode>`

| Representation | Pros | Cons | When to Use |
| :--- | :--- | :--- | :--- |
| `TrieNode[] children = new TrieNode[26]` | Blazing fast $O(1)$ array indexing (`c - 'a'`), zero autoboxing | Fixed 26 slots per node (even if sparse) | Lowercase `'a'..'z'` interview problems (95% of cases) |
| `Map<Character, TrieNode> children = new HashMap<>()` | Supports full ASCII / Unicode; saves memory when sparse | Hashing & `Character` boxing overhead | Arbitrary characters, digits, symbols, or huge alphabets |

---

### Visualization Diagram

Inserting `"apple"`, `"app"`, `"ape"`, and `"bat"` into a Trie (`*` denotes `isWord = true`):

```text
          (root)
         /      \
       'a'      'b'
       /          \
     (a)          (b)
      |            |
     'p'          'a'
      |            |
     (p)          (a)
     / \           |
   'p' 'e'        't'
   /     \         |
 (p)*    (e)*    (t)*   <-- "app", "ape", "bat"
  |
 'l'
  |
 (l)
  |
 'e'
  |
 (e)*                   <-- "apple"
```

```mermaid
graph TD
    R((root)) -->|a| A((a))
    R -->|b| B((b))
    A -->|p| P1((p))
    P1 -->|p| P2(("p *"))
    P1 -->|e| E1(("e *"))
    P2 -->|l| L((l))
    L -->|e| E2(("e *"))
    B -->|a| A2((a))
    A2 -->|t| T(("t *"))
```

- `search("app")` → walks `root -> a -> p -> p`, sees `isWord == true` → **`true`**
- `search("ap")` → walks `root -> a -> p`, sees `isWord == false` → **`false`**
- `startsWith("ap")` → walks `root -> a -> p`, node exists → **`true`**

---

### Java Pattern Template

```java
public class Trie {

    private static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isWord = false;
    }

    private final TrieNode root;

    public Trie() {
        this.root = new TrieNode();
    }

    // Insert a word into the trie in O(L)
    public void insert(String word) {
        TrieNode cur = root;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) {
                cur.children[idx] = new TrieNode();
            }
            cur = cur.children[idx];
        }
        cur.isWord = true;
    }

    // Returns true if the exact word is in the trie in O(L)
    public boolean search(String word) {
        TrieNode node = findNode(word);
        return node != null && node.isWord;
    }

    // Returns true if any inserted word starts with prefix in O(L)
    public boolean startsWith(String prefix) {
        return findNode(prefix) != null;
    }

    private TrieNode findNode(String str) {
        TrieNode cur = root;
        for (int i = 0; i < str.length(); i++) {
            int idx = str.charAt(i) - 'a';
            if (cur.children[idx] == null) {
                return null;
            }
            cur = cur.children[idx];
        }
        return cur;
    }
}
```

#### Step-by-Step Trace (`insert("app")` followed by `search("ap")` and `startsWith("ap")`)

1. `insert("app")`:
   - `i = 0 ('a')`: `root.children[0]` is `null` → create node `A`; `cur = A`.
   - `i = 1 ('p')`: `A.children[15]` is `null` → create node `P1`; `cur = P1`.
   - `i = 2 ('p')`: `P1.children[15]` is `null` → create node `P2`; `cur = P2`.
   - Loop ends → `P2.isWord = true`.
2. `search("ap")`:
   - `findNode("ap")` walks `root -> A -> P1` and returns `P1`.
   - `P1.isWord` is `false` → returns `false`.
3. `startsWith("ap")`:
   - `findNode("ap")` returns `P1 != null` → returns `true`.

---

### Time & Space Complexity

Let $L$ be the length of the word/prefix, $N$ be the number of inserted words, and $|\Sigma|$ be the alphabet size (26 for lowercase English).

| Operation | Time Complexity | Space Complexity | Explanation |
| :--- | :---: | :---: | :--- |
| **`insert(word)`** | $O(L)$ | $O(L)$ worst-case | Creates at most $L$ new `TrieNode`s (shared prefixes reuse existing nodes). |
| **`search(word)`** | $O(L)$ | $O(1)$ | Follows at most $L$ pointers, independent of how many words $N$ are stored! |
| **`startsWith(prefix)`** | $O(L)$ | $O(1)$ | Same traversal without checking `isWord`. |
| **Total Space** | — | $O(\text{nodes} \cdot |\Sigma|)$ | Bounded by $O(N \cdot L \cdot |\Sigma|)$, typically much smaller due to prefix sharing. |

---

### Closing Notes

1. **Extract a `findNode` helper:** `search` and `startsWith` share 95% identical logic—only the final check (`node != null && node.isWord` vs. `node != null`) differs.
2. **Storing metadata at nodes:** Tries are super extensible! Add `int prefixCount` to count how many words share a prefix (great for HackerRank *Contacts*), or store `String word` at terminal nodes (great for *Word Search II* so you don't need a `StringBuilder`).
3. **Wildcard matching (`.`):** When a search supports wildcards like `"b.t"`, run a recursive DFS helper `dfs(node, index)` that loops over all non-null children whenever `word.charAt(index) == '.'`.
4. **Bitwise Trie (Advanced Trick):** You can insert 32-bit integers bit-by-bit (MSB to LSB) into a binary Trie (`TrieNode[2]`) to find the **Maximum XOR of Two Numbers in an Array** in $O(n)$ time!

---

## Suggested Problems

| Done | Problem | Difficulty | NeetCode | LeetCode / Platform |
| :---: | :--- | :---: | :---: | :---: |
| [ ] | Implement Trie (Prefix Tree) | Medium | [NeetCode](https://neetcode.io/problems/implement-prefix-tree) | [LeetCode 208](https://leetcode.com/problems/implement-trie-prefix-tree/) |
| [ ] | Design Add and Search Words Data Structure | Medium | [NeetCode](https://neetcode.io/problems/design-word-search-data-structure) | [LeetCode 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) |
| [ ] | Word Search II | Hard | [NeetCode](https://neetcode.io/problems/search-for-word-ii) | [LeetCode 212](https://leetcode.com/problems/word-search-ii/) |
| [ ] | Prefix and Suffix Search | Hard | — | [LeetCode 745](https://leetcode.com/problems/prefix-and-suffix-search/) |
| [ ] | Contacts | Medium | — | [HackerRank](https://www.hackerrank.com/challenges/contacts/problem) |

### Hints

<details>
<summary>Hint: Implement Trie (Prefix Tree)</summary>
Implement the standard `TrieNode[26]` + `boolean isWord` template directly with `insert`, `search`, and `startsWith`.
<br><b>Target:</b> Time $O(L)$ per operation, Space $O(\text{total chars})$.
</details>

<details>
<summary>Hint: Design Add and Search Words Data Structure</summary>
`addWord` is identical to `Trie.insert`. For `search`, use recursive DFS: if the current char is a letter, follow that single child; if it is `'.'`, try all 26 non-null children and return `true` if any recursive call succeeds.
<br><b>Target:</b> `addWord` $O(L)$, `search` $O(L)$ without wildcards (worst-case $O(26^L)$ with all dots).
</details>

<details>
<summary>Hint: Word Search II</summary>
Insert all dictionary words into a Trie, storing the complete `word` string at each terminal node. Then run backtracking DFS from every cell `(r, c)` on the board while simultaneously stepping through the Trie. Immediately prune any branch where the next character has no child in the Trie. Clear `node.word = null` once found to avoid duplicates.
<br><b>Target:</b> Time $O(M \cdot N \cdot 4 \cdot 3^{L-1})$ heavily pruned by Trie, Space $O(\text{total dictionary chars})$.
</details>

<details>
<summary>Hint: Prefix and Suffix Search</summary>
Clever trick: for every word (e.g., `"apple"`), insert all `"suffix#word"` combinations (`"e#apple"`, `"le#apple"`, ..., `"apple#apple"`) into a single Trie (with alphabet size 27 including `'#'`), updating `node.maxIndex = weight` along the path. Then query `suff + "#" + pref` in $O(|pref| + |suff|)$!
<br><b>Target:</b> Query Time $O(P + S)$, Space $O(N \cdot L^2)$.
</details>

<details>
<summary>Hint: Contacts (HackerRank)</summary>
Add an `int count` field to `TrieNode`. During `add(name)`, increment `cur.count++` at every node along the path. During `find(partial)`, walk to `findNode(partial)` and return `node == null ? 0 : node.count` in $O(L)$!
<br><b>Target:</b> Time $O(L)$ per operation, Space $O(\text{total chars})$.
</details>
