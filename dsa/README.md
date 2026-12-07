# Data Structures & Algorithms (Java) — Complete Roadmap

A 100% free, self-paced DSA curriculum written in **Java**, mirroring the clean Topic → Subtopic progression of NeetCode's *Algorithms & Data Structures for Beginners* (**35 lessons**) and *Advanced Algorithms* (**22 lessons**).

- **Quick Reference**: [Java DSA Cheatsheet & Big-O Guide](./CHEATSHEET.md)
- **Progress**: `0 / 57` lessons completed *(update checkboxes below as you go)*

---

## Learning Path Map

```mermaid
flowchart TD
    subgraph P1["01 — DSA for Beginners (Lessons 00–34)"]
        A00["00 About & Big-O"] --> A01["01 Arrays & Stacks"]
        A01 --> A02["02 Linked Lists & Queues"]
        A01 --> A09["09 Hashing"]
        A01 --> A12["12 Bit Manipulation"]
        A02 --> A03["03 Recursion"]
        A03 --> A04["04 Sorting"]
        A04 --> A05["05 Binary Search"]
        A03 --> A06["06 Trees"]
        A06 --> A07["07 Backtracking"]
        A06 --> A08["08 Heap / Priority Queue"]
        A06 --> A10["10 Graphs"]
        A03 --> A11["11 Dynamic Programming"]
    end

    subgraph P2["02 — Advanced Algorithms (Lessons 01–22)"]
        B01["01 Advanced Arrays\n(Kadane, Sliding Window, Two Pointers, Prefix Sums)"]
        B02["02 Fast & Slow Pointers"]
        B03["03 Advanced Trees\n(Trie, Union-Find, Segment Tree, Iterative DFS)"]
        B04["04 Two Heaps"]
        B05["05 Advanced Backtracking\n(Subsets, Combinations, Permutations)"]
        B06["06 Advanced Graphs\n(Dijkstra, Prim, Kruskal, Topo Sort)"]
        B07["07 Advanced DP\n(Knapsack, LCS, Palindromes)"]
    end

    A01 --> B01
    A02 --> B02
    A06 --> B03
    A08 --> B04
    A07 --> B05
    A10 --> B06
    A11 --> B07
```

---

## Course 1: DSA for Beginners (`01-dsa-for-beginners/`)

### 00. About
- [ ] **00.** [Introduction & Big-O Complexity](./01-dsa-for-beginners/00-about/00-introduction.md)

### 01. Arrays
- [ ] **01.** [RAM](./01-dsa-for-beginners/01-arrays/01-ram.md)
- [ ] **02.** [Static Arrays](./01-dsa-for-beginners/01-arrays/02-static-arrays.md)
- [ ] **03.** [Dynamic Arrays](./01-dsa-for-beginners/01-arrays/03-dynamic-arrays.md)
- [ ] **04.** [Stacks](./01-dsa-for-beginners/01-arrays/04-stacks.md)

### 02. Linked Lists
- [ ] **05.** [Singly Linked Lists](./01-dsa-for-beginners/02-linked-lists/05-singly-linked-lists.md)
- [ ] **06.** [Doubly Linked Lists](./01-dsa-for-beginners/02-linked-lists/06-doubly-linked-lists.md)
- [ ] **07.** [Queues](./01-dsa-for-beginners/02-linked-lists/07-queues.md)

### 03. Recursion
- [ ] **08.** [Factorial (One-Branch Recursion)](./01-dsa-for-beginners/03-recursion/08-factorial.md)
- [ ] **09.** [Fibonacci Sequence (Two-Branch Recursion)](./01-dsa-for-beginners/03-recursion/09-fibonacci-sequence.md)

### 04. Sorting
- [ ] **10.** [Insertion Sort](./01-dsa-for-beginners/04-sorting/10-insertion-sort.md)
- [ ] **11.** [Merge Sort](./01-dsa-for-beginners/04-sorting/11-merge-sort.md)
- [ ] **12.** [Quick Sort](./01-dsa-for-beginners/04-sorting/12-quick-sort.md)
- [ ] **13.** [Bucket Sort](./01-dsa-for-beginners/04-sorting/13-bucket-sort.md)

### 05. Binary Search
- [ ] **14.** [Search Array](./01-dsa-for-beginners/05-binary-search/14-search-array.md)
- [ ] **15.** [Search Range](./01-dsa-for-beginners/05-binary-search/15-search-range.md)

### 06. Trees
- [ ] **16.** [Binary Tree](./01-dsa-for-beginners/06-trees/16-binary-tree.md)
- [ ] **17.** [Binary Search Tree](./01-dsa-for-beginners/06-trees/17-binary-search-tree.md)
- [ ] **18.** [BST Insert and Remove](./01-dsa-for-beginners/06-trees/18-bst-insert-and-remove.md)
- [ ] **19.** [Depth-First Search (DFS)](./01-dsa-for-beginners/06-trees/19-depth-first-search.md)
- [ ] **20.** [Breadth-First Search (BFS)](./01-dsa-for-beginners/06-trees/20-breadth-first-search.md)
- [ ] **21.** [BST Sets and Maps](./01-dsa-for-beginners/06-trees/21-bst-sets-and-maps.md)

### 07. Backtracking
- [ ] **22.** [Tree Maze](./01-dsa-for-beginners/07-backtracking/22-tree-maze.md)

### 08. Heap / Priority Queue
- [ ] **23.** [Heap Properties](./01-dsa-for-beginners/08-heap-priority-queue/23-heap-properties.md)
- [ ] **24.** [Push and Pop](./01-dsa-for-beginners/08-heap-priority-queue/24-push-and-pop.md)
- [ ] **25.** [Heapify](./01-dsa-for-beginners/08-heap-priority-queue/25-heapify.md)

### 09. Hashing
- [ ] **26.** [Hash Usage](./01-dsa-for-beginners/09-hashing/26-hash-usage.md)
- [ ] **27.** [Hash Implementation](./01-dsa-for-beginners/09-hashing/27-hash-implementation.md)

### 10. Graphs
- [ ] **28.** [Intro to Graphs](./01-dsa-for-beginners/10-graphs/28-intro-to-graphs.md)
- [ ] **29.** [Matrix DFS](./01-dsa-for-beginners/10-graphs/29-matrix-dfs.md)
- [ ] **30.** [Matrix BFS](./01-dsa-for-beginners/10-graphs/30-matrix-bfs.md)
- [ ] **31.** [Adjacency List](./01-dsa-for-beginners/10-graphs/31-adjacency-list.md)

### 11. Dynamic Programming
- [ ] **32.** [1-Dimension DP](./01-dsa-for-beginners/11-dynamic-programming/32-1d-dp.md)
- [ ] **33.** [2-Dimension DP](./01-dsa-for-beginners/11-dynamic-programming/33-2d-dp.md)

### 12. Bit Manipulation
- [ ] **34.** [Bit Operations](./01-dsa-for-beginners/12-bit-manipulation/34-bit-operations.md)

---

## Course 2: Advanced Algorithms (`02-advanced-algorithms/`)

### 01. Arrays
- [ ] **01.** [Kadane's Algorithm](./02-advanced-algorithms/01-arrays/01-kadanes-algorithm.md)
- [ ] **02.** [Sliding Window (Fixed Size)](./02-advanced-algorithms/01-arrays/02-sliding-window-fixed.md)
- [ ] **03.** [Sliding Window (Variable Size)](./02-advanced-algorithms/01-arrays/03-sliding-window-variable.md)
- [ ] **04.** [Two Pointers](./02-advanced-algorithms/01-arrays/04-two-pointers.md)
- [ ] **05.** [Prefix Sums](./02-advanced-algorithms/01-arrays/05-prefix-sums.md)

### 02. Linked Lists
- [ ] **06.** [Fast and Slow Pointers](./02-advanced-algorithms/02-linked-lists/06-fast-and-slow-pointers.md)

### 03. Trees & Advanced Data Structures
- [ ] **07.** [Trie (Prefix Tree)](./02-advanced-algorithms/03-trees/07-trie.md)
- [ ] **08.** [Union-Find (Disjoint Set)](./02-advanced-algorithms/03-trees/08-union-find.md)
- [ ] **09.** [Segment Tree](./02-advanced-algorithms/03-trees/09-segment-tree.md)
- [ ] **10.** [Iterative DFS](./02-advanced-algorithms/03-trees/10-iterative-dfs.md)

### 04. Heaps
- [ ] **11.** [Two Heaps](./02-advanced-algorithms/04-heaps/11-two-heaps.md)

### 05. Backtracking
- [ ] **12.** [Subsets](./02-advanced-algorithms/05-backtracking/12-subsets.md)
- [ ] **13.** [Combinations](./02-advanced-algorithms/05-backtracking/13-combinations.md)
- [ ] **14.** [Permutations](./02-advanced-algorithms/05-backtracking/14-permutations.md)

### 06. Graphs
- [ ] **15.** [Dijkstra's Algorithm](./02-advanced-algorithms/06-graphs/15-dijkstras.md)
- [ ] **16.** [Prim's Algorithm](./02-advanced-algorithms/06-graphs/16-prims.md)
- [ ] **17.** [Kruskal's Algorithm](./02-advanced-algorithms/06-graphs/17-kruskals.md)
- [ ] **18.** [Topological Sort](./02-advanced-algorithms/06-graphs/18-topological-sort.md)

### 07. Dynamic Programming
- [ ] **19.** [0/1 Knapsack](./02-advanced-algorithms/07-dynamic-programming/19-0-1-knapsack.md)
- [ ] **20.** [Unbounded Knapsack](./02-advanced-algorithms/07-dynamic-programming/20-unbounded-knapsack.md)
- [ ] **21.** [Longest Common Subsequence (LCS)](./02-advanced-algorithms/07-dynamic-programming/21-lcs.md)
- [ ] **22.** [Palindromes](./02-advanced-algorithms/07-dynamic-programming/22-palindromes.md)
