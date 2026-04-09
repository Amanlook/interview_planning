# Complete DSA + System Design Mastery Roadmap
**Target: FAANG-level interviews | Backend focus (Python/Django)**
**Duration: 3–6 months | 2–4 hours/day**

---

## Table of Contents
1. [DSA Roadmap (Standalone)](#1-dsa-roadmap-standalone)
2. [Pattern Recognition Quick Reference](#2-pattern-recognition-quick-reference)
3. [System Design Roadmap (Standalone)](#3-system-design-roadmap-standalone)
4. [Weekly Study Plan](#4-weekly-study-plan)
5. [Hands-on Projects](#5-hands-on-projects)
6. [Interview Preparation Strategy](#6-interview-preparation-strategy)
7. [Resources](#7-resources)
8. [Complexity Cheat Sheet](#quick-reference-complexity-cheat-sheet)
9. [Revision Checklist](#revision-checklist)
10. [Milestone Checkpoints](#milestone-checkpoints)

---

## How To Use This Guide

Choose one of the following modes:

- **DSA-Only Track**: Focus on [1. DSA Roadmap](#1-dsa-roadmap), [2. Pattern Recognition Quick Reference](#2-pattern-recognition-quick-reference), and the DSA-only plan in [4. Weekly Study Plan](#4-weekly-study-plan).
- **System Design-Only Track**: Focus on [3. System Design Roadmap](#3-system-design-roadmap) and the SD-only plan in [4. Weekly Study Plan](#4-weekly-study-plan).
- **Combined Interview Track**: Follow the integrated 24-week plan in [4. Weekly Study Plan](#4-weekly-study-plan).

---

## 1. DSA Roadmap (Standalone)

### Phase 1 — Foundations (Weeks 1–4)

---

#### 1.1 Arrays & Strings

**Key Concepts**
- Contiguous memory, O(1) access, O(n) insert/delete
- In-place mutation vs new allocation
- ASCII/Unicode, string immutability in Python

**Patterns**
- Two Pointers (opposite ends, same direction)
- Sliding Window (fixed and variable size)
- Prefix Sum
- Kadane's Algorithm

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Two Sum | Easy | Hashing | 1 |
| Best Time to Buy & Sell Stock | Easy | Kadane / greedy | 121 |
| Contains Duplicate | Easy | HashSet | 217 |
| Maximum Subarray | Easy | Kadane | 53 |
| Longest Substring Without Repeating Characters | Medium | Sliding Window | 3 |
| Minimum Window Substring | Hard | Sliding Window | 76 |
| Product of Array Except Self | Medium | Prefix/Suffix | 238 |
| Trapping Rain Water | Hard | Two Pointers / Stack | 42 |
| Sliding Window Maximum | Hard | Monotonic Deque | 239 |

**Common Mistakes**
- Off-by-one in window boundaries — test with window size 1 and 2 manually
- Modifying a list while iterating it
- Forgetting to handle empty input
- Using `s[l:r]` substring in inner loop — O(n) hidden cost; use indices instead
- In sliding window: not shrinking window correctly when constraint is violated

**Interview Insights**
- Always clarify: sorted? duplicates allowed? in-place required?
- Prefix sum is the go-to for range queries — recognize it fast
- Sliding window problems often disguise themselves as "find max/min in subarray"

---

#### 1.2 Hashing & HashMaps

**Key Concepts**
- O(1) average insert/lookup/delete
- Hash collisions, load factor
- Python `dict`, `defaultdict`, `Counter`, `set`

**Patterns**
- Frequency counting
- Complement lookup (Two Sum style)
- Grouping by key (anagram grouping)

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Group Anagrams | Medium | HashMap + sorting | 49 |
| Top K Frequent Elements | Medium | Heap + Counter | 347 |
| Longest Consecutive Sequence | Medium | HashSet | 128 |
| Valid Anagram | Easy | Counter | 242 |
| Subarray Sum Equals K | Medium | Prefix sum + HashMap | 560 |
| LRU Cache | Medium | OrderedDict / DLL + Map | 146 |

**Common Mistakes**
- Using a list for O(1) lookup (use `set` or `dict`)
- Forgetting that Python `dict` preserves insertion order (3.7+) — useful in LRU
- Confusing `defaultdict(list)` with `defaultdict(int)` — declare the right default type
- Not handling hash collisions in custom implementations

**Interview Insights**
- When you need O(1) lookup + O(1) ordering → combine HashMap + Doubly Linked List (LRU)
- `Counter` in Python is your best friend for frequency problems
- `collections.defaultdict` and `collections.OrderedDict` are interview utilities — know when to reach for each
- For "first unique" problems: maintain insertion-order with `OrderedDict` and mark as non-unique

---

#### 1.3 Sorting & Binary Search

**Key Concepts**
- Comparison sorts: O(n log n) — merge sort, quicksort, heapsort
- Non-comparison: counting sort, radix sort
- Binary search prerequisite: sorted (or monotonic) structure

**Patterns**
- Binary search on answer (not just on array)
- Rotated sorted array
- Search in 2D matrix

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Binary Search | Easy | Classic | 704 |
| Find Minimum in Rotated Sorted Array | Medium | Modified BS | 153 |
| Search in Rotated Sorted Array | Medium | Modified BS | 33 |
| Koko Eating Bananas | Medium | BS on answer | 875 |
| Median of Two Sorted Arrays | Hard | BS | 4 |
| Merge Intervals | Medium | Sort + greedy | 56 |
| Merge k Sorted Lists | Hard | Heap | 23 |

**Common Mistakes**
- `mid = (lo + hi) // 2` not `(lo + hi + 1)` — understand ceiling vs floor mid
- Loop condition: `while lo < hi` vs `while lo <= hi` — be deliberate
- Forgetting `lo = mid + 1` vs `lo = mid` based on monotonic direction
- Not identifying that the problem has a monotonic search space ("BS on answer" problems look like brute-force searches)

**Interview Insights**
- Key signal for BS on answer: binary search works when the function `f(x)` transitions cleanly from False to True (or vice versa) over a range
- Template for BS on answer:
  ```python
  lo, hi = min_possible, max_possible
  while lo < hi:
      mid = (lo + hi) // 2
      if feasible(mid): hi = mid
      else: lo = mid + 1
  return lo
  ```
- Always verify your `feasible()` function correctly handles the boundary

---

#### 1.4 Linked Lists

**Key Concepts**
- Singly vs doubly linked
- Pointer manipulation — draw it out before coding
- Sentinel/dummy nodes simplify edge cases

**Patterns**
- Fast & slow pointers (Floyd's cycle detection)
- Reverse in-place
- Merge two lists
- Find Nth from end

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Reverse Linked List | Easy | Iterative + recursive | 206 |
| Merge Two Sorted Lists | Easy | Merge | 21 |
| Linked List Cycle | Easy | Fast/slow | 141 |
| Remove Nth Node from End | Medium | Two pointers | 19 |
| Reorder List | Medium | Fast/slow + reverse | 143 |
| LRU Cache | Medium | DLL + HashMap | 146 |
| Merge k Sorted Lists | Hard | Heap | 23 |

**Common Mistakes**
- Losing reference to next before cutting pointer
- Not handling single-node or empty list edge cases
- In cycle detection: starting both pointers from `head` but checking `slow == fast` before advancing (causes false positive at start)
- For reverse: forgetting to set `head.next = None` — the new tail must point to null

**Interview Insights**
- Dummy/sentinel node at head: `dummy = ListNode(0); dummy.next = head` — removes edge case handling for head deletion
- For "find middle": fast/slow where `while fast and fast.next` gives the left-middle of even-length lists
- Virtually all linked list problems can be solved by drawing the pointer state before and after the operation on paper first

---

#### 1.5 Stacks & Queues

**Key Concepts**
- Stack: LIFO — DFS, expression evaluation, monotonic sequences
- Queue: FIFO — BFS, scheduling
- Monotonic stack: maintains increasing or decreasing order

**Patterns**
- Monotonic Stack (next greater element, histogram area)
- BFS with queue
- Min/Max stack with O(1) getMin

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Valid Parentheses | Easy | Stack | 20 |
| Min Stack | Medium | Stack with aux | 155 |
| Daily Temperatures | Medium | Monotonic Stack | 739 |
| Largest Rectangle in Histogram | Hard | Monotonic Stack | 84 |
| Decode String | Medium | Stack | 394 |
| Sliding Window Maximum | Hard | Monotonic Deque | 239 |

**Common Mistakes**
- Popping from empty stack — always check before pop
- Using a stack when a deque is needed (for sliding window max, need both ends)
- Monotonic stack direction: use increasing stack for "next smaller", decreasing for "next greater"

**Interview Insights**
- Monotonic stack pattern signal: "find next/previous greater/smaller element" or "area of histogram"
- For bracket problems: push opening brackets, pop on closing — check match
- Deque (`collections.deque`) in Python supports O(1) append/pop from both ends
- Min Stack: maintain a separate stack of `(value, current_min)` tuples — O(1) getMin without extra computation

---

### Phase 2 — Core Data Structures (Weeks 5–9)

---

#### 2.1 Trees

**Key Concepts**
- Binary tree, BST, balanced BST (AVL, Red-Black)
- Height, depth, diameter, level
- Traversals: preorder, inorder, postorder, level-order (BFS)

**Patterns**
- DFS (recursive + iterative with stack)
- BFS (level-order with queue)
- Divide and conquer on subtrees
- Path problems (root-to-leaf, any-to-any)

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Invert Binary Tree | Easy | DFS | 226 |
| Maximum Depth of Binary Tree | Easy | DFS | 104 |
| Same Tree | Easy | DFS | 100 |
| Level Order Traversal | Medium | BFS | 102 |
| Binary Tree Right Side View | Medium | BFS | 199 |
| Lowest Common Ancestor (BST) | Medium | BST property | 235 |
| Lowest Common Ancestor (BT) | Medium | DFS | 236 |
| Binary Tree Maximum Path Sum | Hard | DFS + global max | 124 |
| Serialize and Deserialize BT | Hard | BFS/DFS | 297 |
| Kth Smallest in BST | Medium | Inorder | 230 |
| Validate BST | Medium | Inorder / range | 98 |
| Construct BT from Preorder+Inorder | Medium | Divide & Conquer | 105 |

**Common Mistakes**
- Confusing BST and BT problems — BST has ordering property, BT is general
- For path sum problems: not resetting state when backtracking
- LCA: checking only left/right independently instead of considering node as ancestor
- Iterative inorder: forgetting to handle the case where `node` goes `None` before popping stack

**Interview Insights**
- "Global variable" pattern: use `self.result` to track answer across recursive calls
- Most tree problems are solved by thinking about what each node needs to return to its parent
- Ask yourself: does this need the return value going UP (post-order) or the passed value going DOWN (pre-order)?
- DFS on tree: O(n) time, O(h) space where h = height. In worst case (skewed), O(n) space.

---

#### 2.2 Heaps / Priority Queues

**Key Concepts**
- Min-heap, max-heap
- `heapq` in Python is a min-heap; negate for max-heap
- Binary heap: O(log n) insert/extract, O(1) peek

**Patterns**
- Top K elements
- K-way merge
- Median of a data stream (two heaps)
- Task scheduling

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Kth Largest Element | Medium | Min-heap of size K | 215 |
| Top K Frequent Elements | Medium | Heap + Counter | 347 |
| Find Median from Data Stream | Hard | Two heaps | 295 |
| Task Scheduler | Medium | Greedy + Counter | 621 |
| Merge k Sorted Lists | Hard | Heap | 23 |

**Common Mistakes**
- Python's `heapq` is a min-heap; for max-heap, negate values: `heapq.heappush(h, -val)`
- Pushing tuples: `(priority, item)` — Python compares tuples lexicographically, so priority must come first
- Forgetting that `heappop` returns the smallest element (not largest)
- Using heap where you don't need sorted order — for "just top K" problems, `heapq.nlargest(k, arr)` is simpler

**Interview Insights**
- Two-heap pattern: maintain `max_heap` (left half) and `min_heap` (right half). Balance so sizes differ by at most 1. Median = top of max_heap or average of both tops.
- For Top K: maintain a min-heap of size K. Push each element; if heap size > K, pop. Result is the heap.
- Heap gives O(log n) insert, O(1) peek — distinguish from sorted structure which gives O(log n) both

---

#### 2.3 Graphs

**Key Concepts**
- Representations: adjacency list (most common), adjacency matrix, edge list
- Directed/undirected, weighted/unweighted
- Key algorithms: BFS, DFS, Dijkstra, Bellman-Ford, Union-Find, Topological Sort

**Patterns**
- BFS for shortest path (unweighted)
- DFS for connectivity, cycle detection, path finding
- Union-Find for connected components
- Topological sort for dependency ordering
- Dijkstra for shortest path (weighted, non-negative)

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Number of Islands | Medium | DFS/BFS grid | 200 |
| Clone Graph | Medium | DFS + HashMap | 133 |
| Course Schedule | Medium | Topo sort / cycle | 207 |
| Course Schedule II | Medium | Topo sort (Kahn's) | 210 |
| Pacific Atlantic Water Flow | Medium | BFS from coast | 417 |
| Rotting Oranges | Medium | Multi-source BFS | 994 |
| Cheapest Flights within K Stops | Medium | Bellman-Ford / BFS | 787 |
| Network Delay Time | Medium | Dijkstra | 743 |
| Alien Dictionary | Hard | Topo sort | 269 |
| Word Ladder | Hard | BFS | 127 |

**Common Mistakes**
- Forgetting to mark visited before pushing to queue (leads to infinite loops)
- Using DFS for "minimum steps" problems (use BFS)
- Not handling disconnected graphs (need to visit all nodes, not just from node 0)
- Topological sort: not detecting cycles (if `len(result) != num_nodes`, there's a cycle)
- Dijkstra: using it with negative edge weights (use Bellman-Ford instead)

**Interview Insights**
- BFS = shortest path in unweighted graphs. DFS = connectivity, paths, cycles.
- Union-Find is faster than BFS/DFS for connected components problems: O(α(n)) ≈ O(1)
- Kahn's algorithm for topological sort: track in-degree, process nodes with in-degree 0 first
- Multi-source BFS: push ALL starting nodes into queue at the start (not just one) — used for "Rotting Oranges" pattern
- Graph on grid: 4-directional BFS/DFS using `dx, dy = [0,0,1,-1], [1,-1,0,0]`

---

#### 2.4 Tries

**Key Concepts**
- Prefix tree: O(m) insert/search where m = word length
- Each node has up to 26 children (for lowercase letters) + `is_end` flag
- Use for autocomplete, spell check, prefix matching, IP routing

**Patterns**
- Store `is_end` flag at terminal nodes
- DFS through trie for wildcard search (`.` matches any char)
- Backtracking through trie for word search in a grid

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Implement Trie | Medium | Classic | 208 |
| Add and Search Word | Medium | DFS + wildcard | 211 |
| Word Search II | Hard | Trie + DFS grid | 212 |

**Common Mistakes**
- Not initializing children as `{}` or `[None]*26` per node
- Forgetting `is_end` flag — "app" and "apple" both exist but "app" needs its own marker
- For Word Search II: pruning the trie during DFS (remove words after finding them) is critical for performance

**Interview Insights**
- Implement `TrieNode` class with `children = {}` and `is_end = False`
- Trie insert/search is O(m) regardless of how many words are stored — always better than O(m * n) brute force
- Space: O(m * n * 26) worst case for n words of length m
- Real-world use: DNS, IP prefix routing, autocomplete (with frequency ranking)

---

### Phase 3 — Algorithm Paradigms (Weeks 10–15)

---

#### 3.1 Recursion & Backtracking

**Key Concepts**
- Base case + recursive case
- State space tree — backtrack when constraint violated
- `path` (current choices) + `result` (valid paths)

**Patterns**
- Subsets, permutations, combinations
- Constraint satisfaction (Sudoku, N-Queens)
- Pruning — skip invalid branches early

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Subsets | Medium | Backtrack | 78 |
| Subsets II (with duplicates) | Medium | Sort + skip | 90 |
| Permutations | Medium | Backtrack | 46 |
| Combination Sum | Medium | Backtrack | 39 |
| Word Search | Medium | DFS + visited | 79 |
| N-Queens | Hard | Backtrack | 51 |
| Sudoku Solver | Hard | Backtrack | 37 |
| Palindrome Partitioning | Medium | Backtrack + DP | 131 |

**Common Mistakes**
- Not making a copy on append: `result.append(path)` appends reference; use `result.append(path[:])`
- For permutations: not using a `used` boolean array or set to track in-use elements
- For duplicates: forgetting to sort input first before skipping `if i > start and nums[i] == nums[i-1]`
- Over-pruning: cutting branches that are still valid

**Interview Insights**
- Template: `def backtrack(start, path): if done: result.append(path[:]); return; for choice in choices: path.append(choice); backtrack(next, path); path.pop()`
- Always sort input if you need to skip duplicates
- Time complexity: O(2^n) for subsets, O(n!) for permutations — state this upfront
- Backtracking problems are essentially DFS on a decision tree — draw the tree before coding

---

#### 3.2 Dynamic Programming

**Key Concepts**
- Optimal substructure + overlapping subproblems
- Top-down (memoization) vs bottom-up (tabulation)
- State definition is the hardest part — get it right first

**Patterns by Category**

| Category | Examples |
|---|---|
| 1D DP | Climbing Stairs, House Robber, Fibonacci |
| 2D DP | Grid paths, Edit Distance |
| Knapsack | 0/1 Knapsack, Subset Sum, Partition Equal Subset |
| Unbounded Knapsack | Coin Change, Rod Cutting |
| LCS/LIS | Longest Common Subsequence, LIS |
| Interval DP | Burst Balloons, Matrix Chain |
| String DP | Palindrome DP, Regex matching |

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Climbing Stairs | Easy | 1D DP | 70 |
| House Robber | Medium | 1D DP | 198 |
| Coin Change | Medium | Unbounded knapsack | 322 |
| Longest Common Subsequence | Medium | 2D DP | 1143 |
| Edit Distance | Medium | 2D DP | 72 |
| Longest Increasing Subsequence | Medium | 1D DP / binary search | 300 |
| Partition Equal Subset Sum | Medium | 0/1 Knapsack | 416 |
| Decode Ways | Medium | 1D DP | 91 |
| Word Break | Medium | 1D DP | 139 |
| Unique Paths | Medium | 2D DP (grid) | 62 |
| Regular Expression Matching | Hard | 2D DP | 10 |
| Burst Balloons | Hard | Interval DP | 312 |
| Interleaving String | Hard | 2D DP | 97 |

**Common Mistakes**
- Defining state incorrectly — ask "what info do I need to make each decision?"
- Memoizing before understanding the recurrence
- Wrong base case initialization

**Interview Insights**
- Start with brute force recursive, then memoize, then convert to bottom-up
- Draw the DP table for small examples before coding

---

#### 3.3 Greedy Algorithms

**Key Concepts**
- Make locally optimal choice at each step hoping it leads to globally optimal solution
- Prove correctness with exchange argument: "swapping any two adjacent choices doesn't improve the result"
- Often combined with sorting on a key property

**Patterns**
- Sort by start/end time (intervals)
- Always pick the cheapest/smallest current option
- Greedy + priority queue (task scheduling)

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Jump Game | Medium | Greedy max reach | 55 |
| Jump Game II | Medium | Greedy min jumps | 45 |
| Gas Station | Medium | Prefix sum / greedy | 134 |
| Task Scheduler | Medium | Greedy + Counter | 621 |
| Meeting Rooms II | Medium | Sort + min-heap | 253 |
| Minimum Number of Arrows to Burst Balloons | Medium | Sort + greedy | 452 |
| Non-overlapping Intervals | Medium | Sort by end + greedy | 435 |

**Common Mistakes**
- Choosing greedy when DP is required — test: can a local choice lead to a globally wrong answer?
- Wrong sorting key: for interval problems, sort by end time (not start) when minimizing count
- Not handling edge cases: empty array, all same value

**Interview Insights**
- When asked for minimum/maximum of a globally optimal solution, try greedy first, then DP
- Meeting Rooms II: sort start/end times separately (two-pointer technique) for cleaner O(n log n) solution
- Gas Station: if total gas >= total cost, a solution always exists; the starting point is where the running sum last went negative

---

#### 3.4 Bit Manipulation

**Key Concepts**
- AND `&`, OR `|`, XOR `^`, NOT `~`, left shift `<<`, right shift `>>`
- XOR properties: `a ^ a = 0`, `a ^ 0 = a`, XOR is commutative and associative
- Check bit i: `(n >> i) & 1`
- Set bit i: `n | (1 << i)`
- Clear bit i: `n & ~(1 << i)`
- Count set bits: `bin(n).count('1')` or Brian Kernighan: `n & (n-1)` clears lowest set bit

**Patterns**
- XOR to find unique/missing element (pairs cancel out)
- Bit masking for subset enumeration
- Power of 2 check: `n & (n-1) == 0`
- Swap without temp: `a ^= b; b ^= a; a ^= b`

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Single Number | Easy | XOR | 136 |
| Number of 1 Bits | Easy | Brian Kernighan | 191 |
| Reverse Bits | Easy | Bit shifting | 190 |
| Missing Number | Easy | XOR / Math | 268 |
| Sum of Two Integers | Medium | Bit addition | 371 |
| Counting Bits | Medium | DP + bits | 338 |

**Common Mistakes**
- In Python, integers are arbitrary precision — right shift doesn't produce negative for negative numbers the same way C does
- `~n` in Python gives `-(n+1)` due to two's complement in arbitrary precision — use masking: `n & 0xFFFFFFFF` for 32-bit problems
- XOR approach requires the duplicates appear exactly twice — won't work for 3x duplicates

**Interview Insights**
- Bit manipulation is often the "clever" O(1) space solution when the problem has pairs/duplicates
- Know that `n & (n-1)` removes the lowest set bit — used for counting bits and power-of-2 checks
- For 32-bit constraint problems in Python, always mask with `& 0xFFFFFFFF` and handle sign separately

---

#### 3.5 Advanced: Segment Tree, Fenwick Tree, Monotonic Stack/Queue

> Required for top-tier FAANG companies. Cover only after mastering Phases 1–3.

**Key Concepts**
- **Segment Tree**: range queries (sum, min, max) + point updates in O(log n). Build: O(n).
- **Fenwick Tree (BIT)**: prefix sum queries + point updates in O(log n). Simpler to implement than segment tree.
- **Monotonic Stack**: stack maintaining strictly increasing or decreasing order — used for next greater/smaller element.
- **Monotonic Deque**: double-ended queue variant for sliding window min/max.

**Patterns**
- Segment tree: when you need O(log n) range query AND updates (not just static prefix sum)
- Fenwick tree: simpler alternative for prefix sum with updates
- Monotonic structures: "next greater element", "previous smaller element", sliding window extremes

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Range Sum Query — Mutable | Medium | Fenwick / Segment Tree | 307 |
| Count of Range Sum | Hard | Segment Tree / Merge Sort | 327 |
| Sliding Window Maximum | Hard | Monotonic Deque | 239 |
| Largest Rectangle in Histogram | Hard | Monotonic Stack | 84 |

**Interview Insights**
- If you see "range query with updates" — think Segment Tree or Fenwick Tree
- Fenwick Tree Python template:
  ```python
  class BIT:
      def __init__(self, n): self.tree = [0] * (n + 1)
      def update(self, i, delta):
          while i < len(self.tree): self.tree[i] += delta; i += i & (-i)
      def query(self, i):
          s = 0
          while i > 0: s += self.tree[i]; i -= i & (-i)
          return s
  ```

---

## 2. Pattern Recognition Quick Reference

> Read this before every practice session. Recognizing the pattern = solving the problem.

### Signal → Pattern Map

| If the problem asks for... | Think... |
|---|---|
| Subarray with max/min sum or length | Sliding Window or Kadane |
| Pair with target sum in sorted array | Two Pointers |
| Range sum query (static array) | Prefix Sum |
| Range sum query (with updates) | Fenwick Tree / Segment Tree |
| Shortest path (unweighted graph) | BFS |
| Shortest path (weighted, no negatives) | Dijkstra |
| Shortest path (with negative weights) | Bellman-Ford |
| Topological ordering / cycle detection | Kahn's BFS or DFS coloring |
| Connected components | Union-Find or BFS/DFS |
| Top K elements | Min-Heap of size K |
| Median of a stream | Two Heaps (max + min) |
| Prefix matching / autocomplete | Trie |
| All combinations / permutations / subsets | Backtracking |
| Optimal substructure + overlapping subproblems | Dynamic Programming |
| Locally optimal → globally optimal | Greedy (verify exchangeability) |
| Unique element in pairs | XOR |
| Next greater element / histogram area | Monotonic Stack |
| Sliding window max/min | Monotonic Deque |
| Find element in sorted/rotated array | Binary Search |
| "Is there a feasible X?" with monotonic feasibility | Binary Search on Answer |
| LCA in a tree | DFS post-order |
| Serialize/reconstruct a tree | BFS level-order or DFS pre-order |

---

### Complexity Decision Guide

| When you need | Use | Complexity |
|---|---|---|
| O(1) lookup | HashMap / HashSet | O(1) avg |
| Ordered + fast access | TreeMap (`sortedcontainers.SortedList` in Python) | O(log n) |
| Min/max repeatedly | Heap | O(log n) push/pop |
| Sorted with updates | Balanced BST / SortedList | O(log n) |
| Range min/max | Sparse Table (static) | O(1) query, O(n log n) build |
| Frequent prefix sums with updates | Fenwick Tree | O(log n) |

---

## 3. System Design Roadmap (Standalone)

### A. Low-Level Design (LLD)

---

#### Core Principles

**SOLID**

| Principle | Meaning | Violation | Fix |
|---|---|---|---|
| **Single Responsibility** | One class = one reason to change | `UserService` does auth + email + DB write | Split into `AuthService`, `NotificationService`, `UserRepository` |
| **Open/Closed** | Open for extension, closed for modification | `if type == "visa": ... elif type == "paypal":` chains | Define `PaymentStrategy` interface; add new class per method |
| **Liskov Substitution** | Subtypes must be substitutable for base type | `Square.set_width()` also sets height — breaks `Rectangle` callers | Don't extend `Rectangle`; use separate `Shape` interface |
| **Interface Segregation** | Don't force classes to implement unused methods | `IWorker` has `eat()` + `work()` — robots must implement `eat()` | Split into `IWorkable` and `IFeedable` |
| **Dependency Inversion** | Depend on abstractions, not concretions | `OrderService` creates `MySQLDB()` internally | Inject `Database` interface; `OrderService` depends on abstraction |

**Key Design Patterns**

| Category | Pattern | Use Case |
|---|---|---|
| Creational | Singleton | DB connection pool, config |
| Creational | Factory | Create objects without specifying class |
| Creational | Builder | Complex object construction (Query builder) |
| Structural | Adapter | Wrap incompatible interface |
| Structural | Decorator | Add behavior without subclassing |
| Structural | Facade | Simplify complex subsystem |
| Behavioral | Strategy | Swap algorithms at runtime |
| Behavioral | Observer | Event-driven systems, pub/sub |
| Behavioral | Command | Undo/redo, task queues |
| Behavioral | State | State machines (order lifecycle) |

---

#### LLD Case Studies

**Parking Lot System**

---

**Parking Lot System**

*Requirements:* Multiple floors, multiple slot types (motorcycle/car/truck), issue/release tickets, calculate fee based on duration.

```
Class Diagram:
  ParkingLot
    ├── floors: List[Floor]
    └── find_slot(vehicle) → Slot

  Floor
    ├── slots: List[Slot]
    └── get_available_slot(slot_type) → Slot

  Slot
    ├── slot_type: SlotType (SMALL | MEDIUM | LARGE)
    ├── is_occupied: bool
    └── vehicle: Vehicle

  Vehicle (abstract)
    ├── Motorcycle → SMALL slot
    ├── Car        → MEDIUM slot
    └── Truck      → LARGE slot

  Ticket
    ├── slot, vehicle, entry_time, exit_time
    └── calculate_fee() → uses PricingStrategy

  PricingStrategy (interface)
    ├── HourlyPricing
    └── FlatRatePricing
```

*Key Decisions:*
- Strategy pattern for pricing (swap without touching `Ticket` class)
- Observer pattern: `SpotAvailabilityNotifier` notifies dashboard on slot change
- Thread-safety: lock per slot for concurrent check-in (use `threading.Lock`)

---

**Elevator System**

*Requirements:* N elevators, M floors, handle external (up/down button) and internal (floor button) requests, optimize travel time.

```
Class Diagram:
  ElevatorSystem
    ├── elevators: List[Elevator]
    └── assign_request(request) → Elevator  # uses Scheduler

  Elevator
    ├── state: ElevatorState (IDLE | MOVING_UP | MOVING_DOWN | DOOR_OPEN)
    ├── current_floor: int
    ├── direction: Direction
    ├── pending_floors: SortedSet
    └── step() → moves one floor, opens door if needed

  Request
    ├── ExternalRequest(floor, direction)
    └── InternalRequest(floor)

  Scheduler (interface)
    ├── FCFSScheduler
    ├── SSTFScheduler (nearest elevator)
    └── SCANScheduler (elevator SCAN/LOOK algorithm)
```

*Key Decisions:*
- SCAN algorithm: elevator sweeps in one direction, picks up everyone going that way, then reverses
- State machine handles door logic and safety (no movement with open door)
- Multiple elevators: dispatch to nearest idle or same-direction elevator

---

**Library Management System**

*Requirements:* Search books, checkout/return, manage members, calculate fines for late returns.

```
Class Diagram:
  Library
    ├── catalog: BookCatalog
    ├── members: Dict[id, Member]
    └── loan_service: LoanService

  Book                        BookItem (physical copy)
    ├── isbn                    ├── book: Book
    ├── title                   ├── copy_id
    └── author                  ├── is_available: bool
                                └── location: str

  Member
    ├── active_loans: List[Loan]
    └── can_checkout() → bool  # max 5 books

  Loan
    ├── member, book_item, due_date
    └── calculate_fine() → uses FineStrategy

  SearchService (Strategy)
    ├── search_by_title(query)
    ├── search_by_author(query)
    └── search_by_isbn(isbn)
```

*Key Decisions:*
- `Book` vs `BookItem`: Book = metadata, BookItem = physical copy (multiple copies per book)
- Fine strategy: daily rate, configurable per membership tier
- Search: build inverted index on title/author for fast lookup in production

---

**Food Delivery System (Swiggy/DoorDash)**

*Requirements:* Browse restaurants, place orders, track delivery, process payment.

```
Class Diagram:
  Customer
    └── place_order(cart, address, payment) → Order

  Restaurant
    ├── menu: List[MenuItem]
    └── confirm_order(order)

  Order
    ├── state: OrderState
    │   PLACED → CONFIRMED → PREPARING → PICKED_UP → DELIVERED
    ├── items: List[OrderItem]
    ├── delivery_agent: DeliveryAgent
    └── payment: Payment

  DeliveryAgent
    ├── location: GeoPoint
    └── status: AgentStatus (AVAILABLE | ON_DELIVERY)

  PaymentStrategy (interface)
    ├── CreditCardPayment
    ├── WalletPayment
    └── CashOnDelivery
```

*Key Decisions:*
- State machine for Order with valid transitions enforced (no DELIVERED → PREPARING)
- Observer pattern: on each state change, notify customer via `NotificationService`
- Strategy for payment and for agent routing (nearest agent, rating-based)

### B. High-Level Design (HLD)

#### Core Building Blocks

**Load Balancing**
- Round Robin: equal distribution, no server state awareness
- Least Connections: route to least busy server
- IP Hash: consistent routing for same client (session affinity)
- Layer 4 (TCP) vs Layer 7 (HTTP) load balancing
- Health checks: active (ping) vs passive (circuit breaker)

**Caching**
- Where to cache: CDN → Reverse Proxy → App → DB
- Patterns:
  - Cache-aside (lazy loading): app checks cache first, loads from DB on miss
  - Write-through: write to cache + DB simultaneously
  - Write-behind: write to cache, async flush to DB
  - Read-through: cache sits in front of DB transparently
- Eviction: LRU (most common), LFU, TTL-based
- Redis: in-memory, strings/hashes/lists/sorted sets, pub/sub, Lua scripting
- Cache invalidation strategies: TTL, event-driven, versioning

**Databases**

| Dimension | SQL | NoSQL |
|---|---|---|
| Schema | Fixed | Flexible |
| ACID | Full | Varies (eventual) |
| Scaling | Vertical + read replicas | Horizontal sharding |
| Joins | Efficient | Typically avoided |
| Use when | Relational data, strong consistency | Flexible schema, high write throughput |

- Sharding strategies: range-based, hash-based, directory-based
- Read replicas for read-heavy workloads
- DB indexing: B-tree (range queries), Hash (equality), Composite index
- Connection pooling: PgBouncer for Postgres

**CAP Theorem**
- Consistency: all nodes see same data at same time
- Availability: every request gets a response
- Partition Tolerance: system works despite network partitions
- **In distributed systems, P is always required**
  - CP: Zookeeper, HBase (sacrifice availability)
  - AP: DynamoDB, Cassandra (sacrifice consistency — eventual consistency)
  - CA: Only possible in single-node systems

**Messaging Queues**

| | Kafka | RabbitMQ | SQS |
|---|---|---|---|
| Model | Log-based pub/sub | Message broker | Managed queue |
| Retention | Configurable (default 7 days) | Until consumed | Up to 14 days |
| Ordering | Per-partition | Per-queue | FIFO queues |
| Throughput | Very high | Moderate | High |
| Replay | Yes (offsets) | No | No |
| Use for | Event streaming, audit logs | Task queues, RPC | Serverless, AWS native |

**API Design**
- REST: resource-based, stateless, HTTP verbs
- Design principles: idempotent PUT/DELETE, proper status codes, versioning (`/v1/`)
- Pagination: cursor-based > offset-based for large datasets
- Rate limiting: token bucket, leaky bucket, sliding window counter
- Authentication: JWT (stateless) vs sessions (stateful), OAuth2, API keys

**Content Delivery Network (CDN)**
- Edge servers geographically close to users
- Static assets (images, CSS, JS) → always CDN
- Cache-control headers determine CDN TTL
- Push (upload to CDN proactively) vs Pull (CDN fetches on first miss)

**Consistent Hashing**
- Problem: when adding/removing servers in a hash ring, standard `hash(key) % N` remaps almost all keys
- Solution: place both servers and keys on a ring (0–2³²); each key maps to the next clockwise server
- Adding a server: only keys between the new server and its predecessor shift — O(K/N) remapping
- Virtual nodes: each server gets V positions on the ring (typically 150–200) for more even distribution
- Used by: DynamoDB, Cassandra, Memcached, CDN edge routing

**Rate Limiting Algorithms**

| Algorithm | How it Works | Pros | Cons |
|---|---|---|---|
| Token Bucket | Tokens added at fixed rate; each request consumes one token | Allows bursts up to bucket size | Complex to distribute |
| Leaky Bucket | Requests enter bucket, processed at fixed rate; overflow dropped | Smooth output rate | Drops bursts even if capacity exists |
| Fixed Window Counter | Count requests per fixed window (e.g., per minute) | Simple | Boundary spike: 2x rate at window edge |
| Sliding Window Log | Store timestamps of each request; count within rolling window | Accurate | High memory for high-volume users |
| Sliding Window Counter | Weighted interpolation of fixed windows | Accurate + memory-efficient | Slightly approximate |

---

#### Step-by-Step System Design Approach

Use this framework in every interview and design session:

```
1. CLARIFY REQUIREMENTS (5 min)
   - Functional: what does the system do?
   - Non-functional: scale, latency, availability, durability?
   - Out of scope: what are we NOT building?

2. ESTIMATE SCALE (3 min)
   - DAU, read:write ratio
   - Storage per day/year
   - Network bandwidth
   - QPS (queries per second)

3. HIGH-LEVEL ARCHITECTURE (5 min)
   - Draw core components: client → LB → app servers → DB
   - Identify read-heavy vs write-heavy paths

4. DEEP DIVE KEY COMPONENTS (15 min)
   - Data model (schema, types)
   - API design (endpoints, payloads)
   - Critical paths (write flow, read flow)
   - Bottlenecks and how you'd address them

5. HANDLE SCALE (5 min)
   - Caching strategy
   - DB sharding/replication
   - Async processing (queues)
   - CDN for static content

6. FAILURE MODES (2 min)
   - Single points of failure
   - What happens when DB goes down? Cache goes down?
   - Circuit breakers, retries, idempotency
```

---

#### HLD Case Studies

---

**URL Shortener (like bit.ly)**

*Requirements:* Shorten long URL, redirect on access, optional expiry, optional analytics.
*Scale:* 100M URLs total, 10:1 read:write ratio, 10K QPS reads, 1K QPS writes.

**APIs**
```
POST /api/v1/shorten
  Body: { "long_url": "...", "custom_alias": "..." (opt), "expires_at": "..." (opt) }
  Response: { "short_url": "https://sho.rt/abc123" }

GET /{short_code}
  Response: 302 redirect to original URL

GET /api/v1/stats/{short_code}
  Response: { "clicks": 10234, "created_at": "...", "last_accessed": "..." }
```

**Data Model**
```sql
CREATE TABLE urls (
  id           BIGSERIAL PRIMARY KEY,
  short_code   VARCHAR(10) UNIQUE NOT NULL,  -- indexed
  original_url TEXT NOT NULL,
  user_id      BIGINT REFERENCES users(id),
  created_at   TIMESTAMPTZ DEFAULT NOW(),
  expires_at   TIMESTAMPTZ,
  click_count  BIGINT DEFAULT 0
);
```

**Architecture**
```
Write: Client → LB → API Server → generate short_code
                                 → INSERT into PostgreSQL
                                 → SET in Redis (short_code → url, TTL 24h)

Read:  Client → CDN (301 cached) → LB → API Server
              → GET from Redis → 302 redirect
              → on cache miss: GET from DB → SET in Redis → redirect
              → async: publish click event to Kafka → analytics consumer
```

**Scaling Strategies**
- Redis as primary cache — ~99% reads served from cache
- ID generation: use base62 encoding of Snowflake ID (avoids hash collision, no DB lookup needed)
- Horizontal scaling of API servers behind load balancer (stateless)
- DB: single Postgres with read replicas for analytics queries
- CDN for 301 redirects (browser caches, zero server hits on repeat access)

**Bottlenecks & Tradeoffs**
- Hash collision: MD5 prefix approach needs collision retry; Snowflake + base62 is collision-free
- 301 (permanent) = faster, browser caches, no click tracking. 302 (temporary) = trackable, more server hits
- Analytics counter: increment in Redis + async flush to DB vs direct DB increment (latter creates hot row)
- Custom aliases: reserve a namespace prefix; store separately or add `is_custom` flag

---

**Instagram Feed**

*Requirements:* Upload photos/videos, follow users, view personalized feed (chronological or ranked).
*Scale:* 500M DAU, 1M media uploads/day, feed reads >> writes (100:1 read:write ratio).

**APIs**
```
POST /api/v1/posts
  Body: { "media_url": "...", "caption": "...", "location": "..." }
  Response: { "post_id": "..." }

POST /api/v1/follow
  Body: { "followee_id": "..." }

GET /api/v1/feed?cursor=<timestamp>&limit=20
  Response: { "posts": [...], "next_cursor": "..." }
```

**Data Model**
```sql
-- Core tables (PostgreSQL for metadata)
users:   id, username, follower_count, following_count
posts:   id, user_id, s3_url, caption, created_at
follows: follower_id, followee_id, created_at

-- Redis (feed cache)
feed:{user_id} → Sorted Set: score=unix_timestamp, member=post_id
                 → Keep top 200 posts per user
```

**Architecture**
```
Upload: Client → Upload Service → S3 (raw media)
                               → CDN origin
               → Post Service → Postgres (metadata)
               → Fanout Service ← Kafka (post_created event)

Fanout: For each follower → ZADD feed:{follower_id} timestamp post_id
        (push model for regular users, skip for celebrity followers)

Feed read: Client → Feed Service → Redis ZREVRANGE feed:{user_id}
                  → Enrich: fetch post details from Post Service
                  → Merge celebrity posts inline (pull for them only)
```

**Fan-out Strategy**
| Approach | Mechanism | Best For |
|---|---|---|
| Push (fan-out on write) | Write to all followers on post | Regular users (<10K followers) |
| Pull (fan-out on read) | Merge followees' posts at read time | Celebrities (>1M followers) |
| Hybrid | Push for regular, pull for celebrities, merge at read | Production recommendation |

**Scaling Strategies**
- S3 + CloudFront CDN for all media — never serve media from app server
- Feed stored as Redis Sorted Set (score=timestamp, member=post_id)
- Kafka fan-out workers: partitioned by `user_id` for ordering; consumer groups per region
- Read replicas for Postgres; posts table partitioned by `created_at`
- Inactive users: skip fan-out; generate feed lazily on first login after 30 days

**Bottlenecks & Tradeoffs**
- Celebrity fan-out: 10M followers = 10M writes per post → use pull strategy for accounts > 1M followers
- Feed staleness: push model feeds can be slightly stale (Kafka lag) — acceptable for social feeds
- Feed storage: 500M users × 200 post_ids × 8 bytes = ~800GB in Redis — use cluster + eviction for inactive users

---

**Chat System (like WhatsApp)**

*Requirements:* 1:1 messaging, group chat (max 256 members), delivery receipts, online presence, media sharing.
*Scale:* 50M DAU, 100M messages/day, <500ms message delivery p99.

**APIs**
```
WebSocket: wss://chat.example.com/ws  (persistent connection per user)
  → Client sends: { "type": "message", "to": user_id, "content": "...", "msg_id": uuid }
  → Server pushes: { "type": "message", "from": user_id, "content": "...", "timestamp": ... }

REST (history + media):
GET  /api/v1/chats/{chat_id}/messages?before=<msg_id>&limit=50
POST /api/v1/chats/{chat_id}/media   → returns S3 pre-signed URL
```

**Data Model**
```sql
-- Cassandra (messages — write-heavy, time-ordered reads)
CREATE TABLE messages (
  chat_id    UUID,
  message_id TIMEUUID,      -- encodes timestamp
  sender_id  UUID,
  content    TEXT,
  media_url  TEXT,
  status     TEXT,          -- sent/delivered/read
  PRIMARY KEY (chat_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);

-- PostgreSQL (chats, memberships, users)
chats:       id, type (1:1 | group), name, created_at
memberships: chat_id, user_id, joined_at, last_read_msg_id
users:       id, username, phone_hash, public_key
```

**Architecture**
```
Client A → WebSocket Server 1
                │
                ├→ Message Service → Kafka (msg.created)
                │                  → Message Consumer → Cassandra
                │
                └→ lookup: WHERE is User B?
                   Redis: user:{B}:ws_server = server2
                   → push to WebSocket Server 2 → Client B
                   → if B offline: push to Notification Service → FCM/APNs

Presence:
  connect  → SET user:{id}:server = ws1 EX 60  (Redis)
  heartbeat every 30s → EXPIRE refresh
  disconnect → DEL key → status = offline
```

**Scaling Strategies**
- WebSocket servers are stateless w.r.t. messages; state is only which server a user is on (stored in Redis)
- Kafka fan-out for group messages: one produce, N consumers (one per group member)
- Cassandra: partition by `chat_id` gives even distribution; TIMEUUID for message ordering
- Horizontal scale WS servers behind a TCP load balancer (not HTTP — needs persistent connections)
- End-to-end encryption: store only ciphertext in Cassandra; keys exchanged via Signal Protocol

**Bottlenecks & Tradeoffs**
- Group chat fan-out for large groups (256 members): 1 message = 256 Kafka pushes → cap group size or use server-side fan-out with member list
- Connection state: if WS server crashes, clients reconnect and receive missed messages via message history API
- Message ordering: TIMEUUID is mostly ordered but clock skew can cause issues → use sequence numbers per chat for strict ordering

---

**Notification System**

*Requirements:* Send push/email/SMS notifications reliably, respect user preferences, support priority tiers, retry on failure.
*Scale:* 10M notifications/day (transactional + marketing), <1s delivery for push, <5s for email.

**APIs**
```
POST /api/v1/notifications/send
  Body: {
    "user_ids": [...],
    "type": "order_confirmed | marketing | alert",
    "template_id": "...",
    "data": { "order_id": "..." },
    "priority": "high | low"
  }

GET /api/v1/notifications/history?user_id=&limit=20
PATCH /api/v1/users/{id}/preferences  → opt-out per channel
```

**Data Model**
```sql
notifications:
  id, user_id, type, channel (push|email|sms),
  template_id, payload_json, status (pending|sent|failed|skipped),
  created_at, sent_at, retry_count

user_preferences:
  user_id, channel, enabled (bool),
  quiet_hours_start, quiet_hours_end, timezone

templates:
  id, channel, subject_template, body_template  -- Jinja2 style

device_tokens:
  user_id, platform (ios|android|web), token, updated_at
```

**Architecture**
```
Trigger Sources (Order Service, Auth Service, CRM)
    │
    └→ Notification API → validate + enrich
                        → check user preferences (Redis cache)
                        → filter opted-out users
                        → publish to Kafka:
                            topic: notifications.push.high
                            topic: notifications.push.low
                            topic: notifications.email
                            topic: notifications.sms

Consumers (per topic, per channel):
  push-consumer  → FCM (Android) / APNs (iOS) / Web Push
  email-consumer → SendGrid / AWS SES
  sms-consumer   → Twilio / AWS SNS

Each consumer:
  1. Deduplicate: Redis SETNX notification:{id}:sent EX 86400
  2. Send via provider SDK
  3. On success: UPDATE status=sent
  4. On failure: retry with exponential backoff (attempt 1: 1s, 2: 4s, 3: 16s)
  5. After 3 failures: publish to DLQ (dead letter queue)
```

**Scaling Strategies**
- Separate Kafka topics by priority → high priority consumer group processes first
- User preferences cached in Redis; invalidate on update (cache-aside, TTL 10 min)
- Batch email sending: group by template, render in batches of 1000 for SendGrid batch API
- Rate limiting per user: Redis counter `notif:{user_id}:{date}` — max 10 marketing/day
- Device token refresh: always update token on app open; remove stale tokens on FCM `InvalidRegistration` error

**Bottlenecks & Tradeoffs**
- Fanout to 10M users for a marketing blast: use Kafka consumer group + worker pool, expect 10–30 min for full delivery
- DLQ monitoring: set up alerting when DLQ message count exceeds threshold
- Cold path reliability: email delivery is eventually consistent (SendGrid may take minutes) — set user expectation

---

## 4. Weekly Study Plan

### Overview

| Phase | Duration | Focus |
|---|---|---|
| Phase 1: DSA Foundations | Weeks 1–4 | Arrays, Strings, Hashing, Sorting, BS, Linked List, Stack/Queue |
| Phase 2: Core DSA | Weeks 5–9 | Trees, Graphs, Heaps, Tries |
| Phase 3: Advanced DSA | Weeks 10–15 | Recursion, Backtracking, DP, Greedy |
| Phase 4: System Design | Weeks 10–18 | LLD + HLD (parallel with Phase 3) |
| Phase 5: Mock Interviews | Weeks 16–24 | Full mocks, revision, grinding |

> System Design study starts in Week 10, runs in parallel with advanced DSA.

---

### Option A: DSA-Only Plan (12 Weeks)

| Week | Focus | Outcome |
|---|---|---|
| 1 | Arrays + Two Pointers + Sliding Window | Solve 12–15 core problems |
| 2 | Prefix Sum + Kadane + String Basics | Build speed on medium patterns |
| 3 | Hashing + Frequency + Subarray Sum | Master HashMap-based reductions |
| 4 | Sorting + Binary Search + BS on Answer | Solve 8+ BS mediums |
| 5 | Linked Lists + Fast/Slow + Dummy Node | Clean pointer manipulation |
| 6 | Stack/Queue + Monotonic Stack/Deque | Identify monotonic signals quickly |
| 7 | Trees DFS/BFS + Traversals | Solve 10+ tree medium problems |
| 8 | BST + Heap + Top K | Master tree/heap interview staples |
| 9 | Graph BFS/DFS + Union-Find + Topo Sort | Handle dependency and connectivity problems |
| 10 | Backtracking + Recursion | Solve subsets/permutations/N-Queens style |
| 11 | DP (1D/2D/Knapsack) | State + transition confidence |
| 12 | DP advanced + Greedy + Bit + Revision | Full mixed timed mocks |

**DSA-Only Daily Split (2–4 hrs/day)**
- 60–90 min: one new pattern + notes
- 60–90 min: 2 timed problems (target 35 min each)
- 30–45 min: review/editorial + re-implementation
- 15 min: error log update (mistakes + fixes)

---

### Option B: System Design-Only Plan (12 Weeks)

| Week | Focus | Outcome |
|---|---|---|
| 1 | LLD foundations: OOP + SOLID | Explain each SOLID principle with violation/fix |
| 2 | LLD patterns: Strategy/Observer/Factory/State | Apply patterns in mini design exercises |
| 3 | LLD case study: Parking Lot | End-to-end class design + tradeoffs |
| 4 | LLD case study: Elevator + Library | State machine + domain modeling clarity |
| 5 | HLD fundamentals: scaling, latency, availability | Confident NFR-driven architecture choices |
| 6 | Caching + CDN + rate limiting | Pick correct cache and limiter strategies |
| 7 | SQL/NoSQL + indexing + sharding + CAP | Correct data-store decisions under constraints |
| 8 | Messaging + async processing + idempotency | Reliable event-driven design reasoning |
| 9 | Case study: URL Shortener | API + schema + scale + bottlenecks |
| 10 | Case study: Instagram Feed | Fan-out push/pull/hybrid tradeoffs |
| 11 | Case study: Chat System | WebSocket + presence + message storage |
| 12 | Case study: Notification System + mocks | Full 40-min design rounds |

**SD-Only Daily Split (2–4 hrs/day)**
- 45–60 min: concept deep dive (one building block)
- 60–90 min: one case-study drill (whiteboard/writeup)
- 30–45 min: API + data model writing practice
- 15–30 min: tradeoff recap (what to choose, when, why)

---

### Daily Schedule (2–4 Hours)

**Weekday (2.5 hrs)**
```
30 min  — Review previous day's problems (spaced repetition)
60 min  — New topic study + 1–2 problems
45 min  — Solve 1 new LeetCode problem (timed: 35 min)
15 min  — Review solution, note pattern, update notes
```

**Weekend (4 hrs)**
```
Sat: 90 min — System Design (HLD or LLD deep dive)
     90 min — Solve 3–4 medium problems (timed)
     60 min — Mock interview (peer or self-timed)

Sun: 120 min — Revision sprint (review week's problems)
     60 min  — Weak area drill
     60 min  — Reading (DDIA, HLD article, blog)
```

---

### Week-by-Week Breakdown

| Week | DSA Topic | System Design | Daily Problems |
|---|---|---|---|
| 1 | Arrays: Two Pointer, Sliding Window | — | 2/day |
| 2 | Arrays: Prefix Sum, Kadane | — | 2/day |
| 3 | Hashing, Strings | — | 2/day |
| 4 | Sorting, Binary Search | — | 2/day |
| 5 | Linked Lists | — | 2/day |
| 6 | Stacks, Queues, Monotonic Stack | — | 2/day |
| 7 | Binary Trees (DFS, BFS) | — | 2/day |
| 8 | BST, Heaps | — | 2/day |
| 9 | Graphs: BFS/DFS, Union-Find | — | 2/day |
| 10 | Backtracking | SOLID + Design Patterns | 1 DSA + 1 LLD |
| 11 | Dynamic Programming (1D) | LLD: Parking Lot, Elevator | 1 DSA + 1 LLD |
| 12 | Dynamic Programming (2D, Knapsack) | HLD: Core concepts | 1 DSA + 1 HLD |
| 13 | Dynamic Programming (LCS, Interval) | HLD: URL Shortener | 1 DSA + 1 HLD |
| 14 | Greedy | HLD: Instagram Feed | 1 DSA + 1 HLD |
| 15 | Advanced (Trie, Segment Tree) | HLD: Chat System | 1 DSA + 1 HLD |
| 16 | Revision sprint (all topics) | HLD: Notification System | 3/day mixed |
| 17 | Mock interviews (2x/week) | Mock design interviews | Mocks |
| 18–24 | Weekly mocks + weak areas | Company-specific designs | 2–3/day |

---

## 5. Hands-on Projects

### Project 1: Scalable REST API Service

**What to build:** URL shortener with analytics

**Tech stack:** Python, FastAPI, PostgreSQL, Redis, Docker, Nginx

**Features to implement:**
- Shorten URL (POST /shorten)
- Redirect (GET /{short_code})
- Analytics: click count, last accessed (GET /stats/{code})
- Rate limiting on shortener endpoint
- JWT auth for authenticated users (custom domain aliases)

**Architecture to implement:**
```
Nginx (rate limit) → FastAPI → Redis (cache) → PostgreSQL
                            ↘ Background task → analytics update
```

**What you'll learn:**
- Connection pooling (asyncpg + SQLAlchemy 2.0)
- Redis caching with TTL
- Background tasks (FastAPI BackgroundTasks or Celery)
- Docker Compose for local dev
- Nginx as reverse proxy + rate limiter

**Scaling Considerations:**
- Cache hit rate target: >95% for redirects; add Redis Cluster when memory exceeds 75%
- Read replicas: add one Postgres read replica once write QPS > 500
- Analytics: move to async Kafka pipeline once click tracking becomes a bottleneck
- ID generation: move from DB auto-increment to Snowflake ID service if multi-region needed

**Repo structure:**
```
url-shortener/
├── app/
│   ├── api/          # FastAPI routes
│   ├── core/         # Config, security
│   ├── db/           # SQLAlchemy models, migrations (Alembic)
│   ├── cache/        # Redis client
│   └── services/     # Business logic
├── tests/
├── docker-compose.yml
├── nginx.conf
└── Dockerfile
```

---

### Project 2: Event-Driven Notification System

**What to build:** Multi-channel notification service (email + push)

**Tech stack:** Python, FastAPI, Kafka (via Docker), Celery, Redis, PostgreSQL, SendGrid

**Features to implement:**
- REST API to trigger notifications
- Kafka producer to publish events
- Kafka consumers per channel (email, SMS stub)
- Retry with exponential backoff
- Dead letter queue for failed notifications
- User preferences (opt-out per channel)
- Notification history + status tracking

**Architecture:**
```
API → Kafka (notification events)
    → email-consumer → SendGrid
    → push-consumer → FCM (stubbed)
    → Both persist status to PostgreSQL
```

**What you'll learn:**
- Kafka setup and consumer groups
- Idempotent processing with Redis SET NX
- Celery beat for scheduled notifications
- Circuit breaker pattern (using `tenacity` or `pybreaker`)

**Scaling Considerations:**
- Separate Kafka topics by priority (high/low) to ensure transactional notifications aren't delayed by marketing blasts
- Add DLQ consumer with alerting (Slack webhook or PagerDuty) for failed notification monitoring
- User preference cache: Redis hash per user, invalidated on update (cache-aside pattern)
- For 1M+ recipients: pre-generate personalized payloads in batches, publish in segments

---

### Project 3: Real-time Chat Backend

**What to build:** WebSocket-based 1:1 + group chat

**Tech stack:** Python, FastAPI + WebSockets, Redis Pub/Sub, PostgreSQL, Docker

**Features to implement:**
- WebSocket connection per user
- 1:1 messaging
- Group chat rooms
- Message persistence
- Online presence (Redis TTL + heartbeat)
- Message history (REST endpoint)
- Read receipts

**Architecture:**
```
Client → WebSocket Server (FastAPI)
       ↔ Redis Pub/Sub (fan-out to other servers)
       → PostgreSQL (message persistence)
       → Redis (presence, session)
```

**What you'll learn:**
- WebSocket lifecycle management
- Redis Pub/Sub for horizontal scaling
- Handling reconnections and message replay
- Multi-server coordination without sticky sessions

**Scaling Considerations:**
- Multiple WS server instances: Redis Pub/Sub as message bus between servers
- Message replay on reconnect: client sends last known message_id, server streams missed messages
- Postgres → Cassandra migration path when message volume exceeds millions/day
- Presence service can be extracted to a separate microservice with its own Redis cluster

---

### Common Infrastructure for All Projects

```yaml
# docker-compose.yml template
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret

  redis:
    image: redis:7-alpine

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
```

---

## 6. Interview Preparation Strategy

### Coding Interview Framework

**During the interview:**

```
1. UNDERSTAND (2–3 min)
   - Restate the problem in your own words
   - Ask clarifying questions: input/output types? edge cases? constraints?
   - Don't skip this — interviewers notice

2. APPROACH (3–5 min)
   - Talk through brute force first ("obvious O(n²) approach is...")
   - Then optimize ("we can do better because...")
   - State your approach before writing code

3. CODE (15–20 min)
   - Write clean, readable code — variable names matter
   - Think out loud as you code
   - Place comments at complex steps

4. TEST (3–5 min)
   - Trace through example inputs manually
   - Test edge cases: empty, single element, all same, negative
   - Don't wait for interviewer to point out bugs

5. OPTIMIZE (if time allows)
   - Analyze time/space complexity
   - Suggest improvements even if not coding them
```

**What interviewers evaluate (in order):**
1. Problem understanding — did you ask the right questions?
2. Approach quality — did you think before coding?
3. Code quality — clean, modular, correct?
4. Testing — did you catch your own bugs?
5. Communication — could you explain your thinking?

---

### How to Explain Solutions Clearly

**Template for explaining a solution:**
```
"The key insight here is [observation].
 Given that, my approach is [strategy].
 The time complexity is O(?) because [reason].
 The space complexity is O(?) because [reason].
 One edge case to consider is [X], which I handle by [Y]."
```

**During coding:**
- "I'm using a HashMap here to trade space for time"
- "I'm using a sliding window because we need a contiguous subarray"
- "I'm doing DFS here because we need to explore all paths"

---

### Resume & Portfolio Tips

**Resume (1 page, ATS-friendly)**
- Impact-first bullets: "Reduced API latency by 40% by implementing Redis caching layer serving 10K RPS"
- Quantify everything: users, RPS, latency, reduction %, scale
- Projects section: link to GitHub with README that explains design decisions
- Skills: list specific tech (PostgreSQL, Redis, Kafka) not just "databases"

**GitHub Portfolio**
- Each project needs: clear README, architecture diagram, setup instructions
- Show design decisions in README: "I chose X because Y, considered Z but rejected because W"
- Consistent commit history — don't push everything in one commit
- Add docker-compose so reviewers can run it locally in 2 commands

**Online Presence**
- LeetCode profile: aim for 200+ solved (100 easy, 80 medium, 20+ hard)
- Write 2–3 technical blog posts on design decisions from your projects
- Contribute to an open-source project (even docs/tests count)

---

### Mock Interview Strategy

**Types of mocks (do all three):**

| Type | Platform | Frequency |
|---|---|---|
| Peer mocks | Pramp, interviewing.io | 2x/week from week 16 |
| Solo timed sessions | LeetCode, HackerRank | Daily from week 1 |
| Paid mocks | interviewing.io (paid), Exponent | 2x/month |

**Rules for mock interviews:**
- No looking at hints or solutions during the 35-minute window
- Record yourself — watch it back to catch filler words and unclear explanations
- Review suboptimal solutions: can you do it in one pass? without extra space?
- After each mock: write down 1 pattern you missed and 1 communication improvement

**Company-specific prep (last 4 weeks):**
- Google: focus on graphs, DP, string processing; code style matters most
- Meta: arrays, strings, trees, graphs; emphasis on working code fast
- Amazon: behavioral (LP principles) matters as much as coding; system design at senior+
- Microsoft: balanced DSA + OOP; ask about trade-offs
- Startups: system design depth, practical reasoning over algorithmic cleverness

---

### Behavioral Interview Prep

Use **STAR** format: Situation → Task → Action → Result

Prepare stories for:
- A time you handled a conflict with a teammate
- A time you failed and what you learned
- A technical decision you made with incomplete information
- A time you delivered under tight deadline
- A time you improved a process or system

---

### Common Mistakes in Coding Interviews

| Mistake | Why It Hurts | Fix |
|---|---|---|
| Jumping into code without clarifying | Solving the wrong problem | Always spend 2–3 min on requirements |
| Not talking while coding | Interviewer can't follow your logic | Narrate every decision as you make it |
| Ignoring edge cases | Solution fails obvious test cases | Always test: empty, single, negative, overflow |
| Stating wrong complexity | Shows shallow understanding | Trace through your code and count operations |
| Perfect solution silently | Loses collaboration signal | Say "I'm thinking about X, let me try Y" |
| Giving up on Hard problems | Shows weak problem-solving | Decompose, try brute force, then optimize |
| Sloppy variable names | Hard to review | Use `left`, `right`, `max_sum`, not `a`, `b`, `x` |
| Not testing your code | Bugs go unnoticed | Dry-run with a simple example before declaring done |
| Over-engineering | Wastes time | Build the simplest correct solution first |
| Failing to recover from hints | Appears rigid | Treat hints as gifts — integrate them immediately |

---

## 7. Resources

### DSA Practice Platforms

| Platform | Best For |
|---|---|
| LeetCode | Primary practice, company-tagged problems |
| NeetCode.io | Curated 150 problems with video solutions |
| Codeforces | Competitive programming (if targeting algorithmic roles) |
| HackerRank | Some company's take-home assessments |
| Pramp | Free peer mock interviews |
| interviewing.io | Anonymous mocks with FAANG engineers |

**LeetCode strategy:** Do NeetCode 150 in order. Then grind company-tagged problems for your target companies.

---

### Books

| Book | What You'll Learn |
|---|---|
| *Cracking the Coding Interview* — Gayle McDowell | DSA interview patterns, behavioral prep |
| *Designing Data-Intensive Applications* — Martin Kleppmann | The best HLD reference, period. Read this. |
| *Clean Code* — Robert Martin | Code quality, naming, refactoring |
| *System Design Interview* Vol 1 & 2 — Alex Xu | Structured HLD case studies |
| *Introduction to Algorithms* (CLRS) | Deep algorithmic theory (optional, reference only) |

---

### YouTube / Video Resources

| Channel | What to Watch |
|---|---|
| NeetCode | Problem explanations (use alongside LeetCode) |
| ByteByteGo | System design shorts and case studies |
| Tech Dummies Narendra L | Detailed HLD walkthroughs |
| Gaurav Sen | System design (DB internals, Kafka, etc.) |
| Abdul Bari | Algorithm theory and visualizations |
| Hussein Nasser | Networking + backend systems (Postgres, Kafka) |

---

### Courses

| Course | Platform | What It Covers |
|---|---|---|
| Grokking the Coding Interview | DesignGurus.io | Pattern-based DSA grouping |
| Grokking System Design | DesignGurus.io | Structured HLD case studies |
| System Design (Exponent) | Exponent.com | Mock interviews + content |
| FastAPI + Python backend | Udemy | Practical backend development |

---

### GitHub Repos & References

| Repo | Purpose |
|---|---|
| [neetcode-io/roadmap](https://neetcode.io/roadmap) | Visual DSA roadmap |
| [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | Comprehensive HLD reference |
| [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | Visual system design concepts |
| [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) | Curated HLD resources |
| [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) | Pattern-based algorithm explanations |

---

### Engineering Blogs (bookmark these)

- engineering.fb.com (Meta)
- engineering.atspotify.com
- netflixtechblog.com
- aws.amazon.com/blogs/architecture
- blog.cloudflare.com
- discord.com/blog (engineering category)

---

## Quick Reference: Complexity Cheat Sheet

| Data Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| LinkedList | O(n) | O(n) | O(1) | O(1) |
| HashMap | — | O(1) avg | O(1) avg | O(1) avg |
| Binary Search Tree | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap (min/max) | O(1) peek | O(n) | O(log n) | O(log n) |
| Stack/Queue | O(n) | O(n) | O(1) | O(1) |

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Mergesort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) |
| BFS/DFS | — | O(V+E) | O(V+E) | O(V) |
| Dijkstra | — | O((V+E) log V) | O((V+E) log V) | O(V) |

---

## Milestone Checkpoints

| Milestone | Target Week | How to Verify |
|---|---|---|
| Solve 50 LeetCode problems | Week 4 | Can solve Easy in <15 min |
| Solve 150 LeetCode problems | Week 10 | Can solve Medium in <35 min |
| Design URL shortener confidently | Week 13 | Whiteboard it in 30 min without notes |
| Complete Project 1 (URL shortener) | Week 14 | Running on Docker, README complete |
| First passing peer mock interview | Week 17 | Positive feedback on approach + communication |
| Solve 250+ LeetCode problems | Week 20 | Solving Hard with hints |
| 5 full mock interviews completed | Week 22 | Consistent positive feedback |
| All 3 projects on GitHub | Week 22 | Documented, dockerized, live demo |
| Start applying | Week 18–20 | Don't wait until perfect |

> **Start applying by Week 18**, even if you feel unready. Real interviews are the best practice. You'll learn more from one real interview than 10 mock sessions.

---

## Revision Checklist

Use this before each week starts and before every mock interview.

### DSA Checklist

**Phase 1 — Foundations**
- [ ] Arrays: Two Pointers, Sliding Window (fixed + variable), Prefix Sum, Kadane
- [ ] Hashing: Frequency count, complement lookup, grouping by key
- [ ] Binary Search: classic, rotated array, BS on answer
- [ ] Linked Lists: reverse, fast/slow pointer, dummy node, merge
- [ ] Stacks/Queues: monotonic stack, deque, bracket matching

**Phase 2 — Core Data Structures**
- [ ] Trees: DFS (pre/in/post-order), BFS (level-order), path problems
- [ ] BST: inorder = sorted, validate, LCA
- [ ] Heaps: top K, two-heap median, K-way merge
- [ ] Graphs: BFS, DFS, Union-Find, Dijkstra, Topological Sort
- [ ] Tries: insert, search, wildcard DFS

**Phase 3 — Algorithm Paradigms**
- [ ] Backtracking: subsets, permutations, constraint satisfaction, pruning
- [ ] Dynamic Programming: identify state, recurrence, base case, build table
- [ ] Greedy: prove by exchange argument, verify sorting key
- [ ] Bit Manipulation: XOR patterns, bit masking, Brian Kernighan

### System Design Checklist

**LLD**
- [ ] Can explain all 5 SOLID principles with a violation + fix example
- [ ] Know when to use: Strategy, Observer, Factory, Singleton, Decorator, State
- [ ] Can design Parking Lot, Elevator, Library, Food Delivery from scratch in 30 min

**HLD**
- [ ] Know load balancing strategies and when to use each
- [ ] Know all 4 caching patterns (cache-aside, write-through, write-behind, read-through)
- [ ] Can explain CAP theorem with real database examples
- [ ] Know Kafka vs RabbitMQ vs SQS tradeoffs
- [ ] Know consistent hashing and why it matters for distributed systems
- [ ] Know all 5 rate limiting algorithms
- [ ] Can walk through 6-step HLD framework in < 40 min for any case study
- [ ] URL Shortener: write flow, read flow, ID generation, analytics, scaling
- [ ] Instagram Feed: hybrid fan-out, Redis sorted set, media serving
- [ ] Chat System: WebSocket, presence, message storage (Cassandra), delivery receipts
- [ ] Notification System: multi-channel, idempotency, rate limiting, retry/DLQ

### Interview Readiness Checklist
- [ ] Solved 150+ LeetCode problems (70 Easy, 60 Medium, 20+ Hard)
- [ ] Completed 5+ timed mock interviews (peer or platform)
- [ ] At least 1 project on GitHub with Docker + README
- [ ] Can explain any solution's time and space complexity clearly
- [ ] Prepared 5 STAR behavioral stories
- [ ] Resume reviewed and quantified
- [ ] Can design a system end-to-end in 35–40 minutes
