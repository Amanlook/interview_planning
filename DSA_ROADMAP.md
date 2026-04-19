# DSA Roadmap
**Focused Track: Data Structures & Algorithms**

---

## Table of Contents
1. [DSA Core Roadmap](#1-dsa-core-roadmap)
2. [Pattern Recognition Quick Reference](#2-pattern-recognition-quick-reference)
3. [DSA-Only 12-Week Plan](#3-dsa-only-12-week-plan)
4. [DSA Resources](#4-dsa-resources)
5. [Complexity Cheat Sheet](#5-complexity-cheat-sheet)
6. [DSA Revision Checklist](#6-dsa-revision-checklist)
7. [2026 Additions (High-Impact)](#7-2026-additions-high-impact)

---

## 1. DSA Core Roadmap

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
| Maximum Subarray | Medium | Kadane | 53 |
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

#### 3.6 String Algorithms (Interview-Frequent in 2026)

**Key Concepts**
- Prefix function (KMP), Z-function, rolling hash
- Palindrome-centric techniques: center expansion, Manacher awareness
- String preprocessing for repeated query speedups

**Patterns**
- Pattern matching in linear time (KMP/Z)
- Substring equality checks with rolling hash
- Prefix/suffix overlap and border logic

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Implement strStr() | Easy | KMP / Two pointers | 28 |
| Repeated Substring Pattern | Easy | KMP idea | 459 |
| Longest Happy Prefix | Hard | Prefix function (KMP) | 1392 |
| Longest Duplicate Substring | Hard | Rolling hash + BS | 1044 |

**Interview Insights**
- If naive substring checks are repeated many times, preprocess (KMP/Z/hash).
- For "longest repeated/duplicate substring", binary search + rolling hash is a common pattern.

---

#### 3.7 Advanced Graph Patterns

**Key Concepts**
- 0-1 BFS for graphs with edge weights in {0, 1}
- Strongly connected components (Kosaraju/Tarjan awareness)
- Bridges and articulation points (Tarjan low-link idea)

**Patterns**
- Deque-based shortest path (0-1 BFS)
- Condensation graph after SCC
- Critical connection detection with discovery/low arrays

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Minimum Cost to Make at Least One Valid Path in a Grid | Hard | 0-1 BFS | 1368 |
| Critical Connections in a Network | Hard | Tarjan bridges | 1192 |
| Reconstruct Itinerary | Hard | Hierholzer / graph traversal | 332 |

**Interview Insights**
- If weights are only 0 and 1, 0-1 BFS beats Dijkstra in constant factors.
- For "critical edges" wording, think bridges/articulation points.

---

#### 3.8 Advanced DP + Search Patterns

**Key Concepts**
- Bitmask DP for subset-state transitions
- Digit DP for counting numbers under constraints
- Meet-in-the-middle for subset sum style explosion

**Patterns**
- State compression with masks
- DP over digits (tight/started/leading-zero states)
- Split array into two halves and combine smartly

**Must-Do Problems**

| Problem | Difficulty | Pattern | LC # |
|---|---|---|---|
| Partition to K Equal Sum Subsets | Medium | Bitmask DP + backtrack | 698 |
| Number of Digit One | Hard | Digit DP idea | 233 |
| Closest Subsequence Sum | Hard | Meet-in-the-middle | 1755 |

**Interview Insights**
- If n is around 40, meet-in-the-middle is often the intended optimization.
- If constraints mention digits/ranges/counting in [0, N], think digit DP.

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
| Pattern matching / prefix overlap in strings | KMP / Z-function |
| Shortest path with 0/1 edge weights | 0-1 BFS (deque) |
| Find critical edges in network | Tarjan bridges |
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


---

## 3. DSA-Only 12-Week Plan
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


---

## 4. DSA Resources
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


---

## 5. Complexity Cheat Sheet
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


---

## 6. DSA Revision Checklist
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

**Phase 4 — High-Impact Additions (2026)**
- [ ] String algorithms: KMP, Z-function, rolling hash basics
- [ ] Graph advanced: 0-1 BFS, SCC awareness, bridges/articulation points
- [ ] Advanced DP/search: bitmask DP, digit DP awareness, meet-in-the-middle

---

## 7. 2026 Additions (High-Impact)

If you are already comfortable with the original roadmap, prioritize these additions in this exact order:

1. 0-1 BFS + Tarjan bridges (high interview hit rate)
2. KMP/Z + rolling hash (string-heavy rounds)
3. Bitmask DP + meet-in-the-middle (hard optimization rounds)
4. Digit DP awareness (select advanced interviews)

These topics are often the differentiator between solving medium-level rounds and clearing hard follow-ups confidently.

