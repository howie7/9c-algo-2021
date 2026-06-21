- [0. The master trigger: deduce the algorithm from the required complexity](#0-the-master-trigger-deduce-the-algorithm-from-the-required-complexity)
- [Your `Algo.html` ↔ this sheet (use them together)](#your-algohtml--this-sheet-use-them-together)
- [Ch2 — BFS (宽度优先搜索)](#ch2--bfs-宽度优先搜索)
  - [List \& tree templates (C++ — from `Algo.html`)](#list--tree-templates-c--from-algohtml)
  - [Merge 2 sorted lists](#merge-2-sorted-lists)
  - [Find middle (left) of list](#find-middle-left-of-list)
  - [Tree traversal](#tree-traversal)
- [Ch3 — Binary Search (二分法)](#ch3--binary-search-二分法)
- [Ch4 — Binary Tree: Divide \& Conquer vs Traversal](#ch4--binary-tree-divide--conquer-vs-traversal)
- [Ch5 — Two Pointers (两根指针)](#ch5--two-pointers-两根指针)
  - [Two Pointers — detailed templates (from `Algo.html`)](#two-pointers--detailed-templates-from-algohtml)
  - [Remove zero](#remove-zero)
  - [Median (left/right index; same formula for nth)](#median-leftright-index-same-formula-for-nth)
  - [Binary search (lower\_bound / insert\_pos)](#binary-search-lower_bound--insert_pos)
  - [Upper bound (searchRange = lower\_bound … upper\_bound)](#upper-bound-searchrange--lower_bound--upper_bound)
  - [2 Sum — difference equals target *(finished TODO)*](#2-sum--difference-equals-target-finished-todo)
  - [Sort (quicksort)](#sort-quicksort)
  - [Partition array](#partition-array)
  - [Search in Rotated Sorted Array](#search-in-rotated-sorted-array)
  - [Search in Rotated Sorted Array II](#search-in-rotated-sorted-array-ii)
  - [3Sum](#3sum)
- [Ch6 — DFS: Combination \& Permutation (隐式图深度优先搜索)](#ch6--dfs-combination--permutation-隐式图深度优先搜索)
  - [DFS detail — subset / combination / permutation (from `Algo.html`)](#dfs-detail--subset--combination--permutation-from-algohtml)
  - [Subset \& combination](#subset--combination)
  - [Permutation](#permutation)
- [Ch7 — Hash \& Heap (哈希表与堆)](#ch7--hash--heap-哈希表与堆)
  - [Hash \& Heap detail (from `Algo.html`)](#hash--heap-detail-from-algohtml)
  - [Robin-Karp (rolling hash)](#robin-karp-rolling-hash)
  - [Merge K sorted lists](#merge-k-sorted-lists)
- [Ch8 — Memoization Search → DP (记忆化搜索入门动态规划)](#ch8--memoization-search--dp-记忆化搜索入门动态规划)
- [Ch9 — Coordinate DP \& the 4 Elements (动规四要素与坐标型DP)](#ch9--coordinate-dp--the-4-elements-动规四要素与坐标型dp)
  - [2-week cram cadence (interview in 2–4 weeks)](#2-week-cram-cadence-interview-in-24-weeks)
  - [Pre-interview review ritual (do the night before / morning of)](#pre-interview-review-ritual-do-the-night-before--morning-of)
- [🎬 视频课程逐题复习 (Video Course — Questions Taught, chronological)](#-视频课程逐题复习-video-course--questions-taught-chronological)
    - [第1章 · 如何一个月攻破算法面试 — Video 1](#第1章--如何一个月攻破算法面试--video-1)
    - [第2章 · 宽度优先搜索 BFS — Video 2](#第2章--宽度优先搜索-bfs--video-2)
    - [第3章 · 二分法 Binary Search — Video 3](#第3章--二分法-binary-search--video-3)
    - [第4章 · 二叉树：分治法与遍历法 — Video 4](#第4章--二叉树分治法与遍历法--video-4)
    - [第5章 · 两根指针 Two Pointers — Video 5](#第5章--两根指针-two-pointers--video-5)
    - [第6章 · 隐式图DFS：组合与排列 — Video 6](#第6章--隐式图dfs组合与排列--video-6)
    - [第7章 · 哈希表与堆 Hash & Heap — Video 7](#第7章--哈希表与堆-hash--heap--video-7)
    - [第8章 · 记忆化搜索入门动态规划 — Video 8](#第8章--记忆化搜索入门动态规划--video-8)
    - [第9章 · 动规四要素与坐标型DP — Video 9](#第9章--动规四要素与坐标型dp--video-9)

---

## 0. The master trigger: deduce the algorithm from the required complexity

The signature JiuZhang move — the interviewer's complexity hint *tells you the technique*:

*(This is your own `Algo.html` "0. Notes" table — keep using it; it's the right instinct.)*

| Required time | Reach for | Chapter |
|---|---|---|
| `O(log n)` | **Binary Search** | 3 |
| `O(√n)` | **分解质因数 / factorization** (from your notes) | — |
| `O(n)`, can't sort | **Two Pointers** / hash / single pass | 5, 7 |
| `O(n log n)` | **Sort**, **Heap**, or **Divide & Conquer** | 4, 7 |
| `O(n²)` / `O(n³)` on a sequence/grid | **DP** / 数组 / 枚举 | 8, 9 |
| `O(2ⁿ)` | **Combination DFS** (subsets) | 6 |
| `O(n!)` | **Permutation DFS** | 6 |
| shortest path / level-order / topo | **BFS** | 2 |

**Pattern triggers (when you see X → use Y):**
- "shortest / fewest steps" in an unweighted graph/grid, or "level by level" → **BFS**
- sorted array, or answer is monotonic ("smallest X that works") → **Binary Search (on answer)**
- anything on a **binary tree** → **Divide & Conquer** (90% of tree problems)
- sorted array + pair/triplet, in-place partition, palindrome, sliding window → **Two Pointers**
- "find all subsets / combinations / permutations / partitions" → **DFS**
- top-K, merge-K, running median, "k-th largest" → **Heap**
- O(1) lookup, dedup, design (LRU) → **Hash**
- "max/min value", "number of ways", "is it possible" — and order can't be swapped → **DP**

---

## Your `Algo.html` ↔ this sheet (use them together)

For each chapter, drill the **C++** template from `Algo.html`; if there's a gap, fall back to this sheet + the chapter PDF.

| Chapter | This sheet | `Algo.html` section (your C++) | Coverage |
|---|---|---|---|
| 2 BFS | ✅ template | "4. Btree BFS" (tree-level only) | ⚠️ graph BFS / topo-sort **not** in your notes → use this sheet |
| 3 Binary Search | ✅ template | "binary search, lower_bound, insert_pos" + "Upper bound" | ✅ strong (under your 2-pointers section) |
| 4 Tree D&C | ✅ template | traversals (pre/in/post), merge-2-lists, find-middle | ✅ strong |
| 5 Two Pointers | ✅ template | "5. 2 pointers" (Reverse/TwoSum/Partition), 3sum, 4sum, median | ✅ **richest** part of your notes |
| 6 DFS | ✅ template | subset/combination + permutation (with dedup, toggle on/off) | ✅ strong (has both C++ & Python) |
| 7 Hash & Heap | ✅ template | "7 Hash": Rabin-Karp, merge-k-lists (3 ways), `priority_queue` | ✅ strong |
| 8 Memo→DP | ✅ template | — | 🚩 **GAP — no DP in your notes** |
| 9 Coordinate DP | ✅ template | — | 🚩 **GAP — no DP in your notes** |


**Data-structure complexity reference (from `Algo.html`):**

| 数据结构 | 各操作时间复杂度 | 能解决哪些问题 | 频率 | 学习难度 | 在哪里学 |
|---|---|---|---|---|---|
| Heap 堆 | O(logn) push, pop; O(1) top | 全局动态找最大 / 找最小 | 高 | 低 (掌握应用) | 九章算法班 |
| Hash Map 哈希表 | O(1) insert, find, delete | 查询元素是否存在, key-value 查询 | 高 | 低 (掌握应用) | 九章算法班 |
| Trie 前缀树 | O(L) insert, find, delete | 和哈希表类似: 查询是否存在, key-value | 中 | 低 | 九章算法强化班 |
| UnionFind 并查集 | O(1) union, find | 动态合并集合 + 判断是否同集合, MST | 中 | 中 | 九章算法班 |
| Balanced BST 平衡二叉搜索树 (红黑树) | O(logn) insert, find, delete, max, min, lower, upper | 动态增删查改 + 找全局最小/最大/最接近值 | 低 | 高 | Google |
| Skip List 跳表 | O(logn) insert, find, delete, max, min, lower, upper | 和 Balanced BST 一样, 并维护有序链表 | 低 | 高 | 系统设计课 |
| Binary Indexed Tree 树状数组 | O(logn) insert, delete, range sum | 增删改 + 区间求和 | 低 | 中 | 九章微调班 |
| Segment Tree 线段树 | O(logn) insert, delete, find, range max/min/sum, lower, upper; O(1) global max/min | 增删改 + 区间最值/求和, 可完全替代 BIT | 低 | 高 | 九章微调班 |


**🚩 Priority signal:** DP (Ch8/9) is the one area your personal notes don't cover *and* the most decay-prone. **Spend disproportionate cram time here** — this sheet's DP templates + the JiuZhang DP chapters/PDFs + the `九章算法系列（#4 Dynamic Programming）-课堂笔记.pdf` you have.

**Bonus topics in `Algo.html` (beyond the 9 chapters — extra interview surface):**
bit manipulation (lowest bit, fast power), stack, math (find factors / primes), **trie**, **binary indexed tree / segment tree**, **reservoir sampling**, string (operator→function mapping). Skim these once mid-cram — they're easy points if an interviewer reaches for them, and you've already written them once.

---

## Ch2 — BFS (宽度优先搜索)
**Use when:** shortest path in simple graph, level-order, connected components, topological sort.
**Key:** Queue + `visited` set. Add to `visited` **when you enqueue**, not when you dequeue (avoids dupes).

```python
from collections import deque

def bfs(start):
    queue = deque([start])
    visited = {start}
    steps = 0
    while queue:
        for _ in range(len(queue)):        # <-- snapshot size = the LEVEL loop (omit if no levels needed)
            node = queue.popleft()
            if node == target: return steps
            for nxt in neighbors(node):
                if nxt in visited: continue
                visited.add(nxt)           # mark on ENQUEUE
                queue.append(nxt)
        steps += 1
```
**Topological sort** = BFS with in-degree: enqueue all `indegree==0`, on pop decrement neighbors, enqueue when their indegree hits 0. Cycle if output count &lt; node count.
*Gotcha:* snapshot `len(queue)` before the inner loop (Java: `size = queue.size()`).
*Complexity:* `O(V + E)`.

### List & tree templates (C++ — from `Algo.html`)

### Merge 2 sorted lists
The `ListNode*&` reference lets you advance the chosen list without branchy reassignment:
```cpp
ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
    ListNode dummy, *sortedTail = &dummy;
    while (list1 && list2) {
        ListNode*& node = (list1->val < list2->val) ? list1 : list2;
        sortedTail->next = node;
        sortedTail = node;
        node = node->next;
    }
    ListNode*& node = (list1 ? list1 : list2);   // attach the remaining tail
    sortedTail->next = node;
    return dummy.next;
}
```

### Find middle (left) of list
Fast/slow; starting `f = h->next` returns the *left* middle on even length:
```cpp
auto FindMiddleLeft = [&](ListNode* h) -> ListNode* {
    ListNode *s = h, *f = h->next;
    while (f && f->next) {
        f = f->next->next;
        s = s->next;
    }
    return s;
};
// before calling: if (!h || !h->next) return h;
```

### Tree traversal
One tree, three orders:
```
           (1)
          /    \
        (2)     (3)
       /   \       \
     (4)   (5)     (8)
           / \     /
         (6) (7) (9)
```
| Order | Visit | Result |
|---|---|---|
| Preorder  | root → L → R | `1,2,4,5,6,7,3,8,9` |
| Inorder   | L → root → R | `4,2,6,5,7,1,3,9,8` |
| Postorder | L → R → root | `4,6,7,5,2,9,8,3,1` |

Small tree (inorder `1,3,2`):
```
(1)
   \
   (2)
   /
 (3)
```


---

## Ch3 — Binary Search (二分法)
**Use when:** sorted data, OR "smallest/largest value satisfying a monotonic condition" (binary search on answer).
**The template** — memorize these 4 lines, they kill every off-by-one and infinite loop:

```python
def binary_search(nums, target):
    if not nums: return -1
    start, end = 0, len(nums) - 1
    while start + 1 < end:                 # (1) start + 1 < end  -> never infinite loop
        mid = start + (end - start) // 2   # (2) avoid overflow
        if nums[mid] == target:
            end = mid                       # (3) first position -> end=mid; last position -> start=mid
        elif nums[mid] < target:
            start = mid                     #     always mid (NOT mid±1) — template handles it
        else:
            end = mid
    if nums[start] == target: return start  # (4) check start THEN end after loop
    if nums[end] == target:   return end
    return -1
```
*The 3 pain points the chapter calls out:* loop condition (`start+1<end` ✅, `start<end` deadlocks),
pointer update (`= mid`, never `mid±1` in this template), post-loop check (always test both `start` and `end`).
*Complexity:* `O(log n)`.

---

## Ch4 — Binary Tree: Divide & Conquer vs Traversal
**Use when:** any binary-tree problem. Default to **Divide & Conquer** (returns info up from subtrees).

```python
# DIVIDE & CONQUER — get answer from children, merge. (preferred)
def divide_conquer(root):
    if root is None:
        return BASE                        # e.g. 0, None, or a result object
    left  = divide_conquer(root.left)
    right = divide_conquer(root.right)
    return merge(left, right, root)        # combine children + current node

# TRAVERSAL — carry state DOWN via parameter, no return.
def traverse(root, state, result):
    if root is None: return
    # visit root here (pre-order)
    traverse(root.left, state, result)
    traverse(root.right, state, result)
```
*Decision:* need a value computed from the whole subtree → Divide & Conquer. Just visiting/collecting along a path → Traversal.
*BST in-order traversal is sorted* — exploit it for k-th smallest, validate-BST, closest-value.
*Complexity:* `O(n)` nodes; balanced recursion depth `O(log n)`.

---

## Ch5 — Two Pointers (两根指针)
**Use when:** sorted array + pair/sum, in-place partition, palindrome, sliding window, fast/slow cycle.

```python
# OPPOSITE direction: two-sum-sorted, reverse, partition, valid-palindrome
left, right = 0, len(nums) - 1
while left < right:
    if   nums[left] + nums[right] == target: ...; left += 1; right -= 1
    elif nums[left] + nums[right] <  target: left  += 1
    else:                                    right -= 1

# SAME direction: sliding window / longest-substring / remove-duplicates
j = 0
for i in range(len(nums)):
    while j < len(nums) and window_ok(i, j):
        j += 1                              # j only moves forward -> overall O(n)
    # record answer for window [i, j)
```
**Quick-select** (k-th largest in `O(n)` avg): partition around a pivot, recurse into the side containing k.
*Complexity:* `O(n)` for window/scan; quick-select `O(n)` average.


### Two Pointers — detailed templates (from `Algo.html`)

**相向双指针 (opposite-direction) 三类:** ① Reverse（较少） ② Two Sum（最多） ③ Partition（较多）

*Related:* Nth smallest subarray (unsorted) · 2 sum (sorted) · 4sum = hash of 2 pairs (best `O(n²)`, worst `O(n³)`)

### Remove zero
```cpp
      //find zero
int iNonZero = 0, lZero = 0;
           while(lZero<nums.size()&&nums[lZero]!=0){
               ++lZero;
           }
           iNonZero=lZero+1;
       while(iNonZero<nums.size()&&lZero<nums.size()){
           //iNonZero=lZero;
           while(iNonZero<nums.size()&&nums[iNonZero]==0){
               ++iNonZero;
           }
        //process
           if(lZero<nums.size()&&iNonZero<nums.size()){
               //DBG(endl<<lZero<<','<<iNonZero<<','<<nums[lZero]<<','<<nums[iNonZero]);
               //swap(nums[lZero], nums[iNonZero]);
               nums[lZero]=nums[iNonZero];
               ++lZero;
               ++iNonZero;

           }

       }
       for(int i = lZero; i < nums.size();++i){
           nums[i]=0;
       }
```

### Median (left/right index; same formula for nth)
```text
# Median l is left index and r is right index, and formula is same for nth
left = (l + r + 0) // 2
right = (l + r + 1) // 2
//0 1 2 3 left=(0+3)/2=1 right=(0+3+1)/2=2
//0 1 2 3 4 left=(0+4)/2=2 right=(0+4+1)/2=2
//nth
//1 2 3 4 left=(1+4)/2=2th right=(1+4+1)/2=3rd
//1 2 3 4 5 left=(1+5)/2=3rd right=(1+5+1)/2=3rd
```

### Binary search (lower_bound / insert_pos)
```cpp
int search(vector<int>& nums, int target) {
    uint64_t l = 0, r =nums.size()-1, m=0;
    while(l<r){
        m = l+(r-l)/2;//don’t use (r+l)/2 to avoid overflow
        if(target>nums[m]){
            l=m+1;//important as m is left median
        }else{
            r = m;
        }
    }

    return nums[l]==target? l : -1;
}
```
*Problem:* [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/description/)

### Upper bound (searchRange = lower_bound … upper_bound)
```python
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def lower_bound(nums, target):
            l = 0
            r = len(nums)
            while l < r:
                m = (l + r) // 2

                if nums[m] < target:
                    l = m + 1
                else:
                    r = m

            return l

        def upper_bound(nums, target):
            l = 0
            r = len(nums)
            while l < r:
                m = (l + r) // 2
                if nums[m] <= target:
                    l = m + 1
                else:
                    r = m
            return l

        l = lower_bound(nums, target)
        r = upper_bound(nums, target)

        if l == len(nums) or nums[l] != target:
            return [-1, -1]

        return [l, r - 1]
```

### 2 Sum — difference equals target *(finished TODO)*
Same-direction two pointers on a sorted copy; widen the gap by advancing `j`, shrink by advancing `i`:
```python
def two_sum_diff(nums, target):   # find a pair with nums[j] - nums[i] == target (target >= 0)
    nums.sort()
    i, j, n = 0, 0, len(nums)
    while i < n and j < n:
        if i == j:
            j += 1
            continue
        diff = nums[j] - nums[i]
        if diff == target:
            return [nums[i], nums[j]]
        elif diff < target:   # gap too small -> bigger nums[j]
            j += 1
        else:                 # gap too big  -> bigger nums[i]
            i += 1
    return []
```

### Sort (quicksort)
*Key:* compare with `left <= right`; this `qsort` (`[right] > [middle]`) is **not stable**.
```python
class Solution:
    # @param {int[]} A an integer array
    # @return nothing
    def sortIntegers(self, A):
        # Write your code here
        self.quickSort(A, 0, len(A) - 1)

    def quickSort(self, A, start, end):
        if start >= end:
            return

        left, right = start, end
        # key point 1: pivot is the value, not the index
        pivot = A[(start + end) // 2]

        # key point 2: every time you compare left & right, it should be
        # left <= right not left < right
        while left <= right:
            while left <= right and A[left] < pivot:
                left += 1
            while left <= right and A[right] > pivot:
                right -= 1
            if left <= right:
                A[left], A[right] = A[right], A[left]
                left += 1
                right -= 1

        self.quickSort(A, start, right)
        self.quickSort(A, left, end)
```
*Note:* `nums[left] < nums[pivot_index]` is wrong — `nums` changes during partition.

### Partition array
给出整数数组 `nums` 和整数 `k`，移动元素使 **所有 `< k` 在左、`>= k` 在右**，返回划分位置 `i`（第一个 `nums[i] >= k`）。
*Note:* 对 `1,2,3,4,5,5,5,9,8,7` 这种，**无法把 pivot 都聚到中间** —— even quicksort 也做不到。
```python
class Solution:
    """
    @param nums: The integer array you should partition
    @param k: As description
    @return: The index after partition
    """
    def partitionArray(self, nums, k):
        left, right = 0, len(nums) - 1
        while left <= right:
            while left <= right and nums[left] < k:
                left += 1
            while left <= right and nums[right] >= k:
                right -= 1
            if left <= right:
                nums[left], nums[right] = nums[right], nums[left]
                left += 1
                right -= 1
        return left
```

**Partition walkthrough (pseudocode):**
```text
while left <= right:
    while left <= right and nums[left] < pivot:     // skip left < p; find left >= p
        left += 1
    while left <= right and nums[right] >= pivot:    // skip right >= p; find right < p
        right -= 1
    if left <= right:
        swap(nums[left], nums[right]); left += 1; right -= 1
// goal: [left] < [middle] and [right] > [middle]
```

**Trace** (partition on `3 1 2 2`):
```text
—------------

<      >

3 1 2 2

L p    r

3 1 2 2

L  r

1 3 2 2

R l

1 3 2 2

   L p  r

1 2  2 3

       L

       R

1 2  2 3

   R     l

—------------

<      >=

3 1 2 2

L p    r

3 1 2 2

L

R



     



```

*Related:* [Wiggle Sort II](https://leetcode.com/problems/wiggle-sort-ii/)



### Search in Rotated Sorted Array
Compare `nums[mid]` against `nums[0]` to decide which half is sorted, then pick the side that can contain `target`.
```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int n = nums.size();
        int left = 0, right = n - 1;
        while (left < right) {
            int mid = (left + right) >> 1;
            if (nums[0] <= nums[mid]) {
                if (nums[0] <= target && target <= nums[mid])
                    right = mid;
                else
                    left = mid + 1;
            } else {
                if (nums[mid] < target && target <= nums[n - 1])
                    left = mid + 1;
                else
                    right = mid;
            }
        }
        return nums[left] == target ? left : -1;
    }
};
```


### Search in Rotated Sorted Array II
*Duplicates allowed* → when `nums[mid] == nums[r]` you can't tell which half is sorted, so shrink with `--r`.
```cpp
class Solution {
public:
    bool search(vector<int>& nums, int target) {
        int l = 0, r = nums.size() - 1;
        while (l < r) {
            int mid = (l + r) >> 1;
            if (nums[mid] > nums[r]) {
                if (nums[l] <= target && target <= nums[mid]) {
                    r = mid;
                } else {
                    l = mid + 1;
                }
            } else if (nums[mid] < nums[r]) {
                if (nums[mid] < target && target <= nums[r]) {
                    l = mid + 1;
                } else {
                    r = mid;
                }
            } else {
                --r;
            }
        }
        return nums[l] == target;
    }
};
```



### 3Sum
All unique triplets summing to 0 — sort, fix `i`, two-pointer the rest. (Your notes: *check `nums[i] > 0` first → break*; *3-way branch — can't blindly `j+1 / k-1`*.)
```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> res;
    int n = nums.size();
    for (int i = 0; i + 2 < n; ++i) {
        if (nums[i] > 0) break;                        // first > 0 -> no zero-sum triple left
        if (i > 0 && nums[i] == nums[i-1]) continue;   // dedup i
        int l = i + 1, r = n - 1;
        while (l < r) {
            int x = nums[i] + nums[l] + nums[r];
            if (x == 0) {
                res.push_back({nums[i], nums[l], nums[r]});
                ++l; --r;
                while (l < r && nums[l] == nums[l-1]) ++l;   // dedup l
                while (l < r && nums[r] == nums[r+1]) --r;   // dedup r
            } else if (x < 0) {                              // 3-way branch
                ++l;
            } else {
                --r;
            }
        }
    }
    return res;
}
```



---

## Ch6 — DFS: Combination & Permutation (隐式图深度优先搜索)
**The chapter's rule:** *outside of binary trees, 90% of DFS problems are either a Combination or a Permutation.*
**递归三要素:** ① definition (what does `dfs` do) ② split into smaller subproblems ③ exit/base case.

```python
# COMBINATION (subsets, combination-sum) — order DOESN'T matter -> use a START index
def dfs(start, path, results):
    results.append(list(path))             # every node is a valid subset
    for i in range(start, len(nums)):
        if i > start and nums[i] == nums[i-1]: continue   # dedup (sorted input)
        path.append(nums[i])
        dfs(i + 1, path, results)          # i+1; use i if an element may repeat
        path.pop()

# PERMUTATION — order MATTERS -> use a `visited` array
def dfs(path, visited, results):
    if len(path) == len(nums):
        results.append(list(path)); return
    for i in range(len(nums)):
        if visited[i]: continue
        if i > 0 and nums[i] == nums[i-1] and not visited[i-1]: continue  # dedup
        visited[i] = True; path.append(nums[i])
        dfs(path, visited, results)
        path.pop(); visited[i] = False
```
*Combination:* elements order-irrelevant, time `~O(2ⁿ)`. *Permutation:* order matters, time `~O(n!)`.
*Path = scheme = an arrangement of nodes in the implicit graph.*

### DFS detail — subset / combination / permutation (from `Algo.html`)

**Middle point:** for a balanced binary tree of height *h*, the minimum number of nodes is greater than `2^(h/2 - 1)`.

### Subset & combination
```text
案例一: 找出一个集合的所有子集 (all subsets)
  点 = 集合中的元素
  边 = 小的点指向大的点 (i -> j for i < j; 避免 {1,2}/{2,1} 这种重复)
  路径 = 子集 (a path = a subset)

  nodes: 1   2   3   4
  edges (all i->j with i<j):  1->2  1->3  1->4  2->3  2->4  3->4

  example paths (highlighted in the original):
    1 -> 2 -> 4        =>  {1, 2, 4}
    2 -> 3             =>  {2, 3}
    1 -> 2 -> 3 -> 4   =>  {1, 2, 3, 4}
```

**组合型 DFS 递归树** (start-index, 每次只添加更大的元素):
```text

                 ( )                      <- start (empty set)
        +---------+---------+
       (1)       (2)       (3)
       / \         \
   (1,2)(1,3)     (2,3)
     |
  (1,2,3)
```
每个节点都是一个合法子集 → 对应 `subsets()` 里 `ans.append(t)`
```python
class Solution: # dfs
    def subsets(self, nums: List[int]) -> List[List[int]]:
        def dfs(u, t):
            ans.append(t[:]) # or, t.copy()
            for i in range(u, len(nums)):
                t.append(nums[i])
                dfs(i + 1, t)
                t.pop()

        ans = []
        nums.sort() # sort() not necessary if no duplicates
        dfs(0, [])
        return ans
```

**C++ variant (with debug print):**
```cpp
#define DBG(x) #x<<' '<<x
       string prefix;
       function<void(int index)> dq=[&](int index){
           prefix+=" ";
           cout<<(prefix)<<DBG(index)<<" - ";for(auto n : ret){ cout<<n<<' ';} cout<<endl;
           rets.push_back(ret);

           for(int i = index; i < n; ++i){
               if(i>index&&nums[i]==nums[i-1]){
                   continue;
               }
               ret.push_back(nums[i]);
               dq(i+1);
               ret.pop_back();
           }
           prefix.resize(prefix.size()-1);
       };
```

**Recursion trace:**
```text
All uniq [1,2,3]
index 0 -

  index 1 - 1

   index 2 - 1 2

    index 3 - 1 2 3

   index 3 - 1 3

  index 2 - 2

   index 3 - 2 3

  index 3 - 3

Removed dup [1,2,2,2]

index 0 -

  index 1 - 1

   index 2 - 1 2

    index 3 - 1 2 2

     index 4 - 1 2 2 2

  index 2 - 2

   index 3 - 2 2

    index 4 - 2 2 2
```

**or toggle on/off** — 每层决定 选/不选 当前元素 (二叉递归树):
```text

                          ( )
              +------------+------------+
            ( )                        (1)          <- elem 1: skip / take
         +---+---+                  +---+---+
       ( )      (2)               (1)      (1,2)    <- elem 2
      +-+-+    +-+-+             +--+--+   +--+--+
    ( ) (3)  (2)(2,3)         (1)(1,3) (1,2)(1,2,3) <- elem 3

8 个叶子 = {} {3} {2} {2,3} {1} {1,3} {1,2} {1,2,3}
```

**toggle on/off — include/exclude each element:**
```cpp
       function<void(int index)> dq=[&](int index){
           if(index >= n){
               rets.push_back(ret);
               return;
           }
           dq(index+1);
           ret.push_back(nums[index]);
           dq(index+1);
           ret.pop_back();
       };
```

**If there is duplicate item:**
```python
def subsetsWithDup(self, nums: List[int]) -> List[List[int]]:
    nums.sort()
    rets = []
    l = len(nums)
    ret = []
    visited = set()
    def dfs(i):
        if i >= l:
            rets.append(list(ret))
            return
        dfs(i + 1)
        dup = i > 0 and nums[i-1] == nums[i] and not i-1 in visited
        if not dup:
            visited.add(i)
            ret.append(nums[i])
            dfs(i + 1)
            visited.remove(i)
            ret.pop()

    dfs(0)

    return rets
```

### Permutation
```text

n! ~= (n/e)^n * sqrt(2*pi*n)        (Stirling's approximation)

```

```cpp
void backtrack(std::vector<int>& nums, std::vector<int>& current, std::vector<bool>& used, std::set<std::vector<int>>& uniquePerms) {
   if (current.size() == nums.size()) {
       uniquePerms.insert(current);
       return;
   }

   for (int i = 0; i < nums.size(); ++i) {
       // Skip used elements or duplicates
       if (used[i] || (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])) {
           continue;
       }

       used[i] = true;
       current.push_back(nums[i]);
       backtrack(nums, current, used, uniquePerms);
       current.pop_back();
       used[i] = false;
   }
}
```

**Iterative (insert each num into every gap):**
```python
class Solution: # iterative
    def permute(self, nums: List[int]) -> List[List[int]]:
        res = [[]]

        if nums is None or len(nums) == 0:
            return ans

        for num in nums:
            new_res = []
            for perm in res:
                for i in range(len(perm) + 1):
                    new_perm = perm[:i] + [num] + perm[i:]
                    new_res.append(new_perm)

            res = new_res

        return res
```







**案例二: 全排列 = 完全图 K4 的 Hamiltonian path:**
```text
案例二: 求出 N 个数组成的全排列 (all permutations)
  点 = 每个数
  边 = 任意两点之间都有连边 (无向, 完全图 K4)
  路径 = 排列 = 经过每个点一次且仅一次的路径 (Hamiltonian path)

  nodes: 1   2   3   4   (every pair connected)

  example Hamiltonian paths (= permutations):
    1 - 2 - 3 - 4   =>  1234
    1 - 4 - 3 - 2   =>  1432
    3 - 1 - 2 - 4   =>  3124
    2 - 3 - 4 - 1   =>  2341
```

*Related:* [Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) 

---

## Ch7 — Hash & Heap (哈希表与堆)
**Hash** — `O(1)` average insert/lookup/delete. Use for dedup, counting, two-sum, and **design** (LRU = hash map + doubly-linked list).
**Heap** — `O(log n)` push/pop, `O(1)` peek min/max. Use for top-K, merge-K, streaming median, scheduling.

```python
import heapq
# K-th largest / top-K with a size-K MIN-heap  ->  O(n log k)
heap = []
for x in nums:
    heapq.heappush(heap, x)
    if len(heap) > k:
        heapq.heappop(heap)                # evict smallest; heap[0] = k-th largest

# Streaming median: max-heap (lower half, negate) + min-heap (upper half), keep sizes balanced.
```
*Trigger words:* "top K", "K closest", "merge K sorted", "median of stream", "least recently used".
### Hash & Heap detail (from `Algo.html`)

### Robin-Karp (rolling hash)
```cpp
const int d = 4;  // Number of characters in the input alphabet (A, C, G, T)
const int q = 1e9 + 7;  // A large prime number

// Function to map DNA characters to integers
int charToInt(char c) {
   switch (c) {
       case 'A': return 0;
       case 'C': return 1;
       case 'G': return 2;
       case 'T': return 3;
       default: return -1;
   }
}

// Function to calculate the initial hash value
unsigned long long initialHash(const string &S, int m, int d, int q) {
   unsigned long long H = 0;
   for (int i = 0; i < m; ++i) {
       H = (H * d + charToInt(S[i])) % q;
   }
   return H;
}
highestPow = d^(m-1) % q
// Function to update the hash value when the window slides
unsigned long long updateHash(unsigned long long H, char oldChar, char newChar, unsigned long long highestPow, int d, int q) {
   H = (d * (H - charToInt(oldChar) * highestPow) + charToInt(newChar)) % q;
   // Make sure the hash is positive
   if (H < 0) {
       H += q;
   }
   return H;
}
```
妙 — *Related:* [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)

### Merge K sorted lists

**方法一：PriorityQueue (最小堆)** — 每个链表头入堆；每次取最小接到结果，再把它的 next 放回堆。复杂度 `O(N log K)`，空间 `O(K)`。
```python
import heapq

class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []
        for i, node in enumerate(lists):
            if node:
                heapq.heappush(heap, (node.val, i, node))

        dummy = ListNode(0)
        tail = dummy

        while heap:
            val, i, node = heapq.heappop(heap)
            tail.next = node
            tail = tail.next

            if node.next:
                heapq.heappush(heap, (node.next.val, i, node.next))

        return dummy.next
```

**方法二：分治法 (归并排序)** — 把 k 个链表拆成左右两半分别合并，再合并两个有序链表。每层合并 `O(N)`，共 `logK` 层 → `O(N log K)`。
```python
class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:

        def mergeTwo(l1, l2):
            dummy = ListNode(0)
            tail = dummy
            while l1 and l2:
                if l1.val <= l2.val:
                    tail.next = l1
                    l1 = l1.next
                else:
                    tail.next = l2
                    l2 = l2.next
                tail = tail.next
            tail.next = l1 if l1 else l2
            return dummy.next

        def divide(l, r):
            if l > r:
                return None
            if l == r:
                return lists[l]
            m = (l + r) // 2
            left = divide(l, m)
            right = divide(m+1, r)
            return mergeTwo(left, right)

        return divide(0, len(lists)-1)
```

**方法三：自底向上两两归并 (迭代)** — 先两两合并 (步长 1)，再四四 (步长 2)，步长翻倍直到只剩一个；与方法二同 `O(N log K)`，但无递归栈。
```python
class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:

        def mergeTwo(l1, l2):
            dummy = ListNode(0)
            tail = dummy
            while l1 and l2:
                if l1.val <= l2.val:
                    tail.next = l1
                    l1 = l1.next
                else:
                    tail.next = l2
                    l2 = l2.next
                tail = tail.next
            tail.next = l1 if l1 else l2
            return dummy.next

        n = len(lists)
        step = 1
        while step < n:
            for i in range(0, n - step, step * 2):
                lists[i] = mergeTwo(lists[i], lists[i + step])
            step *= 2

        return lists[0] if lists else None
```

**三种方法对比:**

| 方法 | 主要思想 | 时间 | 额外空间 | 特点 |
|---|---|---|---|---|
| PriorityQueue | k 路归并堆 | O(N log K) | O(K) | 最常见、直观 |
| 分治递归 | 归并排序 | O(N log K) | O(log K) | 代码简洁 |
| 自底向上 | 迭代归并 | O(N log K) | O(1) | 工程最稳 |



---

## Ch8 — Memoization Search → DP (记忆化搜索入门动态规划)
**记忆化搜索 = 动态规划.** It just implements DP via recursion + a cache; turns exponential into polynomial.

**Use DP (三种适用场景):** ①求最值 max/min  ② 求方案总数 count of ways  ③ 求可行性 yes/no.
**Don't use DP (三种不适用):** ① asked to list **all concrete** schemes → use plain DFS  ② input is a **set** whose order can be freely swapped  ③ brute force is already polynomial.
*(Note: knapsack-type DP is an exception to rule ②.)*

```python
from functools import lru_cache
@lru_cache(maxsize=None)
def dfs(state):                            # state = the subproblem parameters
    if is_base(state): return base_value   # recursion exit = DP initialization
    return best(dfs(smaller) for smaller in transitions(state))  # max/min/sum/or
```
*Why DP is fast:* overlapping subproblems are computed once (vs. divide & conquer = independent subproblems).

---

## Ch9 — Coordinate DP & the 4 Elements (动规四要素与坐标型DP)
**动规四要素 (each maps 1:1 to a recursion element):**

| DP element | Meaning | = Recursion |
|---|---|---|
| **状态 State** | `f[i]` / `f[i][j]` = answer to a smaller sub-problem | the definition |
| **方程 Function** | derive `f[i][j]` from smaller states via max/min/sum/or | the split |
| **初始化 Initialize** | values of the smallest unbreakable states | the exit |
| **答案 Answer** | what the question finally asks for | the top call |

**Coordinate DP:** State = a coordinate, Function = the move rule, Init = row 0 / col 0, Answer = target cell.

```python
# e.g. min path sum / unique paths
f = [[0]*n for _ in range(m)]
f[0][0] = grid[0][0]
for i in range(m):
    for j in range(n):
        if i == 0 and j == 0: continue
        f[i][j] = grid[i][j] + min(
            f[i-1][j] if i > 0 else INF,    # from above
            f[i][j-1] if j > 0 else INF)    # from left
return f[m-1][n-1]
```
*Complexity:* states × transition = grid `O(m·n)`. Often space-optimizable to one row.

---

### 2-week cram cadence (interview in 2–4 weeks)
- **Daily warm-up (15 min):** blank-file re-write the 9 templates **in C++** (from memory; check against `Algo.html`). Track which ones are slow.
- **Main block (60–90 min):** interleave the **`ladder/ladder-required`** problems — mix topics, don't grind one chapter. Re-solve from scratch even "remembered" problems; speed is what decayed.
- **DP focus (extra block):** since `Algo.html` has no DP, give Ch8/9 its own daily slot — templates here + the DP课堂笔记 PDF + ladder DP problems.
- **Patch (as needed):** a problem exposes a gap → grep the chapter `.txt` transcript, watch only that segment.
- **Week 2:** shift to timed mock problems (45 min, talk out loud). Use `solutions/` only *after* you've attempted.

### Pre-interview review ritual (do the night before / morning of)
Read your own `Algo.html` two sections — they're your personal failure modes, worth more than any new problem:
- **"10 mistakes":** misread conditions (`str[r]!='.'` vs `r!='.'`), reference misuse (`auto& s = lhs; s = rhs`), variable-name slips (`nx` vs `x`), loop-scope misplacement, **re-read the problem after coding** (you missed requirements on Design Twitter). Turn each into a checklist item.
- **STD section:** the C++ STL gotchas you noted (`substr` ranges, `erase` overloads, `priority_queue<int,vector<int>,greater<int>>` for a min-heap, `iota`, `optional/nullopt`). These are the silent bugs that cost you in a timed setting.

---

## 🎬 视频课程逐题复习 (Video Course — Questions Taught, chronological)

> 按**视频讲解顺序**整理每节课讲到的题目：每题给出 **题目 / 思路 / 代码 / 复杂度 / 要点·坑**，另有 🎯 概念讲解 与 📌 核心要点 区块。与上方各章 `Template:` 模板及 `Algo.html` 交叉引用（标注「→ 见 Algo.html 已有模板」）以避免重复。**看完本附录即可复盘整门课，无需重看视频。**

### 第1章 · 如何一个月攻破算法面试 — Video 1

*方法论开场课：面试官如何评价你的代码、如何与面试官沟通、复杂度即提示、刷题三维度与划重点 —— 一道开场题（最长回文子串）串起全部考点。*


#### 🎯 学习心态与时间规划

- 课程目标只有一个：帮你节约时间——别人 3 个月准备的内容，跟着课用 1 个月准备好。
- 每天保证 ≥3 小时刷题即可，不需要全天。课均讲 10 道题，课后练习每章 10~20 道，一周约 20 道 = 每天 3 道，平均每道 1 小时。
- 真正面试要求：一道 medium 题（读题→写出代码→通过测试）应在半小时内完成。练到后期要提速。
- 建议提前半年开始准备最稳妥；提前 3 个月偏紧张。提前半年 ≈ 一天 3 题 × 3 个月 = 300 题。
- 有真实工程经验的人 100 道题就够；无项目经验（只有学校 course project）的需 300 道。
- 用 Python 3 授课（人工智能时代语言）。但算法与语言无关，学的是核心思想和步骤流程；Java/C++/Python 均可跟上。Python 在 45 分钟面试中相对 Java 约省 10 分钟 coding 时间（≈20%），建议学一点。
- 这不是"基础"算法班：至少要会做 LintCode Easy 难度题；需先会递归、链表、二叉树、排序、reference / 深浅拷贝等基础。基础弱者先上《九章基础算法班》（一周可学完）。三部曲：基础班 → 算法班 → 强化班。


#### 🎯 与面试官的"有效"沟通（夹心饼模式）

- 正确顺序：先解释思路 → 得到面试官首肯 → 快速写完代码 → 再解释（"夹心饼"）。先沟通就像工作中老板派活，应先讲打算怎么做、得到认可再动手，免得一开始就跑偏。
- 两种极端都错：① 写完再解释——中国同学常见，以为是原题直接写，但面试官常把题做了变形，不沟通就做错；② 一边写一边解释——老美常见，花太多时间解释 for 循环 / if-else 等显而易见的东西，导致没时间写完。
- 写代码前得到面试官首肯很重要：若想错了，面试官在你动笔前指出基本不扣分（只要后面能想出来）；若写完才发现错，必然扣分。
- 观察面试官表情：他愉快地让你写 = 算法没错；面露难色 = 算法可能有问题，再想想。
- 代码必须写完整：写不完几乎不可能 hire。写完但没时间解释，面试官事后还能看你代码，仍可能过；没写完就结束，没法看。
- 面试中你可以问面试官任何问题——开场就被告知"我现在是你的面试官，你可以问我任何问题"。


#### 🎯 Coding Style 即职业素养（"大家来找茬"点评）

- 二元运算符两边加空格，单元运算符不加。例：a + b、>=、&lt;= 两边加；负号 -1、Java 的 !、C++ 的 ++ 不加。Python 中 : 左不加右加；, 左不加右加。
- 函数间空行只能恰好一行（不能没有，也不能多行）。
- 空格/缩进看似鸡毛蒜皮，却体现职业素养：大厂提交代码要过 coding style 自动检查（lint）；你是否"正规军"出身，面试官一眼能看出。
- 变量命名要有意义：用 left/right 而非 L/R；切忌 A/B/helper 这种。曾有 CS 前四名校毕业生写了 10 重循环用 a,b,c…命名，代码正确但风格太烂，不会给过。
- 不要用全局变量：易造成 bug（人人可改、无私密性），且暴露你缺乏工程经验。应把结果作为子函数返回值 return 回来，再与局部变量比较。（先无脑记住这条结论。）
- 不提倡 inner function（内部函数）：把 helper 定义写在另一函数里，且要回头找参数定义，不利阅读。应独立成有意义命名的子函数。
- 空判断用 if not s 而非 if len(s) == 0：前者等价于 s is None or s == ""，同时处理 None 和空串。
- 用 XRange 暴露还在用 Python2、不够与时俱进，小扣分。typo（拼写错误）关系不大，编译一下就知道。
- _（下划线）可作循环变量名，用于"用不到的循环变量"（如 for _ in range(n)），更优雅、显水平。
- 取 len()：C 的 char 数组是 O(n)，但 C++ string / Java String / Python str 取长度都是 O(1)（有变量缓存）。
- Python 建二维数组不能用 [[False] * n] * n：乘法是浅拷贝（复制 reference），改一行会全变；要用循环 [[False] * n for _ in range(n)]。


#### 🎯 好代码质量（Coding Quality）的 5 个标准

- ① Bug Free（有 bug 一定不行）。
- ② 好的 Coding Style：变量命名规范有意义、合理使用空格、善用空行。
- ③ 容易读懂的逻辑：把复杂的事用简单方式写，别把简单的事写复杂。一句话能说清就别写十句。
- ④ 没有冗余/重复代码：1~2 行重复可接受，5~6 行重复不可接受。
- ⑤ 有边界检测与异常处理：进来先检测 s 是 None 还是空串等极端情况。
- 独孤九剑·总诀式：想做到 Bug Free，最重要是优化 Coding Style；技巧 = 子函数 + 好的命名风格（+ 不用全局变量）。
- Google Coding Style（Java）文档为附录推荐必读。


#### Q · 最长回文子串 Longest Palindromic Substring (LintCode 200, Medium)

**题目**: 给定字符串 s，求其中最长的回文**子串**（substring，必须连续）。回文 = 正读反读相同。

**先厘清概念**: **子串 substring**（连续，N 个字母共 O(N²) 个，属 P 问题）vs **子序列 subsequence**（可跳着取，共 2ⁿ 个，属 NP/指数问题）。概念搞错算法就完全不同——面试拿到 substring/subsequence 题先问清楚是哪个。

**思路（枚举中心点 / 背向双指针）**: 枚举每个"中心轴"，从中心向两边扩。回文串有奇数长（中心在某字母上，`l=i,r=i`）和偶数长（中心在两字母缝隙，`l=i,r=i+1`）两种，故需两段调用。**背向双指针** = 两指针从中间分别往左/往右走（区别于相向、同向双指针）。

```python
class Solution:
    def longestPalindrome(self, s):
        if not s:                      # 边界检测：None 或空串
            return ""
        longest = ""
        for i in range(len(s)):
            # 奇数长度，中心在 i
            palindrome = self.get_palindrome_from(s, i, i)
            if len(palindrome) > len(longest):
                longest = palindrome
            # 偶数长度，中心在 i 与 i+1 之间
            palindrome = self.get_palindrome_from(s, i, i + 1)
            if len(palindrome) > len(longest):
                longest = palindrome
        return longest

    # 子函数：从 (left, right) 向两边扩，返回回文子串（return value，不用全局变量）
    def get_palindrome_from(self, s, left, right):
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return s[left + 1:right]       # 多退一步，故 +1 .. right
```

**复杂度**: 时间 O(n²)（外层枚举 n 个中心 × 内层扩 O(n)） / 空间 O(1)。

- 要点：把"向两边扩判回文"抽成子函数 get_palindrome_from，主函数不易写错、目标明确。is.../has.../should.../can.../contains... 开头约定返回 bool。
- 坑：偶/奇两种中心都要枚举（缝隙 = i,i+1），漏掉就错；扩到不等时多退了一步，返回切片要 +1。
- 面试只要求 O(n²)，不要上 Manacher's Algorithm O(n)：带人名的算法靠背诵，面试官自己也不会，考它没筛选力度。


#### Q · 最长回文子串 —— 动态规划解法（区间型 DP） (同题，O(n²))

**题目**: 同上，用 DP 实现。

**思路**: `dp[start][end]` = 子串 s[start..end] 是否回文。递推：**s[start..end] 回文 ⟺ s[start]==s[end] 且 s[start+1..end-1] 也回文**（ABBA 回文 ⟹ 中间 BB 也回文；两端再加相同字母可构成更大回文）。这是**区间型动态规划**：大区间结果依赖小区间结果。

```python
class Solution:
    def longestPalindrome(self, s):
        if not s:
            return ""
        n = len(s)
        dp = [[False] * n for _ in range(n)]   # 别用 [[False]*n]*n（浅拷贝坑）
        start, longest = 0, 1
        # 按区间长度从小到大枚举，保证依赖的小区间已算好
        for length in range(1, n + 1):
            for i in range(n - length + 1):
                j = i + length - 1
                if length == 1:
                    dp[i][j] = True
                elif length == 2:
                    dp[i][j] = (s[i] == s[j])
                else:
                    dp[i][j] = (s[i] == s[j]) and dp[i + 1][j - 1]
                if dp[i][j] and length > longest:
                    start, longest = i, length
        return s[start:start + longest]
```

**复杂度**: 时间 O(n²) / 空间 O(n²)。

- 要点：循环顺序必须保证依赖先算好——可"长度从小到大"，或"start 倒序 + end 正序"。最后一次更新即最长回文。
- 枚举法与 DP 都必须掌握（O(n²)）；后缀数组 O(n) 完全不用学；Manacher O(n) 学有余力再读。


#### 🎯 复杂度即提示：算法不是越难越牛

- 带人名的算法（Manacher、KMP、Dijkstra、Floyd、SPFA、Kruskal、Prim…）基本不考——那是 1950~60 年代大牛发明的，普通人推不出，考它=考背诵，无筛选力度，且面试官自己也不会。
- 越大的公司，考题难度越中等。只有 medium 题筛人力度最好；太难全挂筛不出人，公司也招不到人。
- 面经里出现很偏很难的题，说明公司在 hiring freeze（不招人）/ 提高门槛，而非题真的变难了。
- strStr 真问比 O(n²) 更优算法的概率仅约 1%；可学比 KMP 简单的 Rabin-Karp（见随课教程）。
- 当两个算法都能解时，用更短、不易出错的那个。例：拓扑排序用 BFS 而非 DFS——DFS 递归易 stack overflow（爆栈），非递归 DFS 要手写栈很难写；BFS 又好写又安全。


#### Q · Implement strStr (LintCode 13, Easy)

**题目**: 在一个字符串（source）中查询另一个字符串（target）第一次出现的位置。

**思路**: 面试期望的是 O(n·m) 的朴素双层遍历即可，**不必**写 KMP（KMP 纯靠背，三个人名 K-M-P 拼成）。若想更优，学 **Rabin-Karp**：用 hash 函数滚动哈希，O(n+m)，还能找到所有出现位置——重点学的是 **hash 函数怎么写**（哈希表 dict/HashMap/unordered_map 的底层原理）。

```python
class Solution:
    def strStr(self, source, target):
        if source is None or target is None:   # 边界检测
            return -1
        n, m = len(source), len(target)
        for i in range(n - m + 1):
            j = 0
            while j < m and source[i + j] == target[j]:
                j += 1
            if j == m:
                return i
        return -1
```

**复杂度**: 朴素 O(n·m) / 空间 O(1)。Rabin-Karp 平均 O(n+m)。

- 要点：与最长回文子串"同套路"——最优算法（KMP）带人名，非面试官想要；O(n²) 朴素解 + 良好代码质量即可拿 Hire。


#### 🎯 面试评分四档（以最长回文子串为例）

- Strong Hire：用 O(n) / O(nlogn)（Manacher 或后缀数组）实现且代码质量合格，无 bug 或小 bug 能自查解决、无需太多提示。
- Hire：枚举法和 DP 两种 O(n²) 都能实现，代码质量优秀、无 bug、无重复代码、无需提示。
- Weak Hire：只用其中一种 O(n²) 实现，质量还不错，可有小 bug、面试官给点小提示。（= 弃权票，需别的面试官发挥好。）
- No Hire：只想出一种 O(n²) 但 bug 太多 / 需很多提示。
- Strong No Hire：连一种 O(n²) 都想不到。
- 关键：不一定要最优解才能 Hire，次优（O(n²)）+ 好代码质量即可。只刷 LeetCode/OJ 易产生"必须最优解"的误区。


#### 🎯 评分与 Offer 的关系

- ≥1 个 Strong No Hire ⟹ No Offer。
- ≥2 个 No Hire ⟹ No Offer。
- 1 个 No Hire + 1 个 Weak Hire ⟹ No Offer（Weak Hire 像麻将"百搭/听用"，可被当作 No Hire）。
- 1 个 No Hire + 其余全 Hire ⟹ Offer 或加面（取决于公司招人多少、门槛高低）。
- 1 个 Weak Hire（其余 Hire）⟹ Offer 或加面。
- 特殊：1 Strong Hire + 1 Strong No Hire ⟹ 开会讨论，通常加面或 No Offer（讲师面 200+ 人没遇到过这组合）。


#### 🎯 刷题三维度：营养均衡，别只比题量

- 三维度：① 算法能力 ② Bug Free 能力 ③ 题量。很多人只关心题量，但它是最弱的维度——题量只是侧面反映/强化前两者，不是终极目标。
- 评估算法能力 → LintCode CAT（Coding Ability Test，升级打怪：青铜→白银→黄金→白金→钻石→大师）。每级约 20 题。刷到白金（约 60~80 题）即可面 Google/FB 大厂；钻石面 pre-IPO 难进公司。CAT 用最少题量覆盖最广算法面。
- 评估 Bug Free → 每题平均提交次数（submissions per problem），应 ≤3（最好约 2 次过：第一次跑、改一改、再交即过）。超过 3 要继续练 Bug Free。


#### 🎯 划考点：面试算法 ≠ 算法

- 别看《算法导论》（太理论、伪代码）、别看普林斯顿算法公开课（很多不考）。基础弱可看《Cracking the Coding Interview》。
- 判断口诀：带人名的算法都不考。灰色不考（出现概率 &lt; 千分之一）：Manacher、Morris、KMP、红黑树/平衡 BST、KD-Tree、B/B+ 树、希尔排序、跳跃表、网络流、最短路（Dijkstra/Floyd/SPFA）、最小生成树（Kruskal/Prim）。
- 红色考得多（颜色越深越高频）：拓扑排序（可用 BFS，超高性价比）、二分法（不止排序数组找 target，"二分答案"很难，整节课讲）、哈希表、Two Sum/双指针、分治、堆/优先队列、DFS、BFS、二叉树/链表。
- 难度演进：2013~14 看书即可 → 2015~16 刷 100~200 题 → 2017~18 刷 200~300 题（DFS/DP 越来越难）→ 2019+ 建议 250~300 题。
- 题量结构：约 70~80% medium + 10% hard + 10% easy；核心精力放 medium，别花太多时间刷 hard / easy。
- 性价比：BFS / 拓扑排序刷 5~10 题就熟（"恨不得脸上写着我是 BFS"），优先学；DP 性价比低（要 40+ 题入门、100 题熟练），建议后学。
- DP 地域差异：回国面试约 60% 题是 DP（国内必学）；北美只有 Google 基本考 DP，Facebook 基本不考。本班只带 DP 入门（判断何时用 DP + 四步骤：状态/方程/初始化/答案 + 背包型 & 坐标型），其余类型在强化班/DP 专题班。
- 设计题：new grad 多考 OOD（面向对象设计）；有经验工程师多考系统设计。前端考前端知识（React 等）。


#### 🎯 对这门课的正确期望

- 9 节课 18 课时，每节只能"精讲 2 题 + 粗讲 7~8 题"，做不到 300 题逐题精讲。
- 不是押题班（押题可自己买 LC 高级账号 / 搜面经；另有"北美算法高频题班"是押题班）。本班以算法知识点带题，押题班以题带知识点。
- 不保 Offer：面试 5 分实力 + 5 分运气（竞争者、公司招不招人、临场发挥）。
- 本班只讲最高频、性价比最高的知识点，不讲 1% 低频偏题。《算法班》+《强化班》覆盖 99% 高频算法与数据结构。
- 核心价值 = 节约时间：跟课刷约 80~90 题 ≈ 自己刷 300 题效果；巩固到 150 题 ≈ 别人 300~400 题。


#### 📌 第1章 核心要点 (must-remember)

- 沟通用"夹心饼"：先讲思路→获面试官首肯→快速写完→再解释；写代码前被纠正几乎不扣分，写完才发现错必扣分；代码必须写完整才可能 hire。
- 面试拿到 substring/subsequence 题先问清楚是子串(连续,O(n²))还是子序列(可跳,2ⁿ)——概念错算法全错。
- 代码质量 5 标准：Bug Free、好 Coding Style、易读逻辑、无冗余、有边界/异常处理。独孤九剑总诀：子函数 + 好命名 + 不用全局变量。
- Coding Style 细节（二元运算符两边空格、命名 left/right 不用单字母、函数间恰一行空行）= 职业素养，大厂 lint 会查。
- 带人名的算法基本不考（Manacher/KMP/Dijkstra…）；面试要的是 medium 难度、O(n²) 够用的解 + 高代码质量，不是最优最难解。
- 两算法都能解时选更短不易错的（如拓扑排序/最短路用 BFS，避免 DFS 递归爆栈）。
- 评分四/五档：Hire 不需最优解；≥1 Strong No Hire 或 ≥2 No Hire ⟹ No Offer；Weak Hire = 弃权票/百搭。
- 刷题三维度：算法能力（LintCode CAT 刷到白金≈60~80题）、Bug Free（平均提交≤3）、题量（250~300，70~80% medium）；题量最弱，只为强化前两者。
- DP：回国必学（~60% 题）、北美仅 Google 常考；性价比低建议后学。BFS/拓扑排序性价比超高，优先学。
- 复杂度本身就是提示：见 Algo.html 已有 0.Notes 复杂度表（如需复杂度对照查那里，不在此重复）。


---

### 第2章 · 宽度优先搜索 BFS — Video 2

*性价比之王 BFS：用队列一层层往外扩，解决「图的遍历(层级/连通块/拓扑排序)」与「简单图最短路径」两大类问题——好写、不易错、面试高频。*


#### 🎯 什么时候用 BFS（两大使用条件）

- 性价比之王：学习门槛低、刷5~6道就熟、面试出现频率高。准备时间短（如一周）就先把时间花在 BFS 上。对比 DP——DP 性价比最低（数学要求高、刷50~60道才入门），所以课程把 DP 放最后。
- 条件一：图的遍历 Traversal，含三种：①层级遍历 Level Order（按与起点距离一层层访问）②由点及面 Connected Component（从一个点找到所有连通的点／连通块）③拓扑排序 Topological Sorting。后两者也都能用 DFS 做，但优先 BFS。
- 条件二：简单图最短路径 Shortest Path in Simple Graph。简单图＝每条边长度都为1（或边长全相等）。简单图最短路本质就是「从A到B的层级遍历，第几层访问到B就是答案」。有向无向都可以。
- 条件三：非递归方式找所有方案（iteration solution for all results）——放到后面 DFS 课讲。non-recursion 与 iteration 在算法里基本是同义词。


#### 🎯 题型 → 算法对应（最短/最长路径）

- 最短路径：简单图 → BFS；复杂图(边权不等) → Dijkstra / SPFA / Floyd（一般面试不考）。
- 最长路径：BFS 做不了。图可分层(有方向性，如棋盘格子图：走到第i层一定经过i-1层) → DP；不可分层(可以上下左右乱走) → 只能 DFS。
- 同一题若 BFS 和 DP 都能做（如最短路），面试官一般不强制，但 BFS 通常时间最优且不易写错；优先 BFS。
- 层级遍历 vs 拓扑排序的区别：层级遍历严格按层（第3层一定排在第2层之后输出）；拓扑排序只按依赖关系，可能先走到第3层的点再回到第2层的点。


#### Q · Binary Tree Level Order Traversal (LintCode 69, Easy)

**题目**: 二叉树层序遍历，按层返回 list of list，如 [1,[2,3],...]。注：树是图的一种特殊形态。

**思路**: 用**队列**，root 入队作为第一层。**分层 BFS**：外层 while 队列非空；内层 `for _ in range(len(q))` 把当前整层所有点弹出、把它们的左右孩子加入队列，扩展出下一层。每层收集成一个 list。

```python
from collections import deque
def levelOrder(root):
    if not root: return []
    result = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):   # 一次循环 = 当前一层
            node = queue.popleft()
            level.append(node.val)
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

**复杂度**: 时间 O(N) 每个节点访问一次 / 空间 O(N) 队列最多装一层。

- 为什么用队列(Queue)而不是栈(Stack)? 栈是后进先出，模拟一遍会发现访问顺序变成「竖着走」(1→3→8…)，那是 DFS 不是 BFS。BFS 必须横着一层层来，所以要 Queue。
- Python deque vs Queue：用 collections.deque（普通双向链表，可当队列）。大写 Queue 有加锁，效率低。Java 用普通 Queue(底层 LinkedList)；C++ 用 queue。
- 分层与否的区别就是中间这层 for 循环：去掉它就是不分层的 BFS（每次只 pop 一个点），访问顺序仍是 BFS。「由点及面/连通块」不需要分层，可省这层循环。
- Java/C++ 坑：必须先 size = queue.size() 再 for，不能写 for(i=0;i&lt;queue.size();i++)——size 在循环中会变。
- 为什么 Python 可直接 for i in range(len(queue))? range 在循环开始时就一次性确定了迭代次数（len(queue) 只调用一次），不像 C++ 每次都重新求值结束条件。
- 本题无需 visited：二叉树是父子单向关系（可看作有向图），儿子的儿子不可能变回自己，不存在环。


#### Q · Binary Tree Serialization 序列化/反序列化 (LintCode 7, Medium；Meta/Yahoo)

**题目**: 实现二叉树 `serialize`(树→字符串) 和 `deserialize`(字符串→树)。LintCode 用 BFS 方式序列化，空节点用 `#` 表示。

**概念·序列化**: 把内存中的结构化数据变成字符串。**序列化**=object→string，**反序列化**=string→object。两个用途：①数据持久化存硬盘 ②网络传输。常用手段：XML / JSON / Thrift(FB) / ProtoBuf(Google)。设计考量：**压缩率**(Thrift/ProtoBuf，不可读但省空间) vs **可读性**(JSON、LintCode 输入数据)。例：数组→`[1,2,3]`，链表→`1->2->3`，HashMap→`{"key":"value"}`。

**思路**: **正向和反向都是 BFS**。序列化：BFS 层序遍历，把空节点补成 `#`（这样才能区分「1左子为2」`1,2,#,#` 与「1右子为2」`1,#,2`）。末尾连续的 `#` 可省略（反序列化时缺的补 None 即可），但中间的 # 不能省。反序列化：第一个值是根；用队列，每次取一个父节点，从数据流中取它的左右孩子填上。

```python
def serialize(root):                # BFS，极简：无内层 for
    if not root: return "{}"
    q = [root]; i = 0
    while i < len(q):               # 用 list+index 当队列
        node = q[i]; i += 1
        if node:                    # 把左右孩子(含 None)都入队
            q.append(node.left)
            q.append(node.right)
    while q and q[-1] is None:      # 去掉末尾的空(可选优化)
        q.pop()
    vals = [str(n.val) if n else '#' for n in q]
    return '{' + ','.join(vals) + '}'

def deserialize(data):
    data = data.strip('{}')
    if not data: return None
    vals = data.split(',')
    root = TreeNode(int(vals[0]))
    q = [root]; index = 0; isLeft = True
    for val in vals[1:]:
        if val != '#':
            node = TreeNode(int(val))
            if isLeft: q[index].left = node
            else:      q[index].right = node
            q.append(node)
        if not isLeft: index += 1   # 右孩子处理完，父指针后移
        isLeft = not isLeft         # 左右左右切换
    return root
```

**复杂度**: 时间 O(N) / 空间 O(N)。

- 序列化的 BFS 是「最极简版」：一个外层 while，每次取队头、把左右(含 None)扔到队尾，没有分层那层 for。
- 用 isLeft = not isLeft 在左/右孩子间 1010 切换；处理完右孩子才让父指针 index 前移。
- 本题可用任何方法（BFS/DFS 都行），只要 serialize 的结果能被自己的 deserialize 正确解析回来即可——评测只比较 deserialize(serialize(root)) 是否与原树相等，不检查中间字符串长什么样。理论上甚至 return "hello world" 配套解析也能过。
- LintCode 输入会先由平台自己 deserialize 成树传给你，再调你的 serialize；你只管两个函数自洽。


#### Q · Clone Graph 复制图 (LintCode 137, Medium；Meta)

**题目**: 给一个无向图（只给你一个节点 node，通过 `node.neighbors` 访问邻居），返回它的**深拷贝**(deep copy)。

**概念·深浅拷贝**: 浅拷贝(soft copy)：`B=A` 只复制引用 reference，改 A 影响 B（鲁迅与周树人是同一人）。深拷贝(deep/hard copy / clone)：复制出独立的新对象，互不影响（克隆羊：一只烤了另一只还活着）。基本类型(int/float/bool)存的是值；对象(包括 str)存的是内存地址。`copy` 只复制一层，`deepcopy` 一直往里复制。

**思路**: 图 G=(V,E)，克隆图＝克隆所有点+所有边。**分三步（劝分不劝合）**：①BFS 找到所有点；②复制所有点，用 **HashMap 存「旧点→新点」映射**；③复制所有边（遍历每个旧点的每个邻居，在对应新点间连边）。

```cpp
def cloneGraph(node):
    if not node: return None
    # ① BFS 找所有点（连通块，不需分层）
    root = node
    nodes = []
    visited = set([node])           # set([x]) 是把 x 作为初始元素喂进去
    queue = deque([node])
    while queue:
        cur = queue.popleft()
        nodes.append(cur)
        for nb in cur.neighbors:
            if nb not in visited:   # 必须先判 visited 再入队！
                visited.add(nb)     # 入队和标记 visited 要一起做
                queue.append(nb)
    # ② 复制所有点，存映射
    mapping = {}                    # old -> new
    for n in nodes:
        mapping[n] = Node(n.label)
    # ③ 复制所有边
    for n in nodes:
        new_node = mapping[n]
        for nb in n.neighbors:
            new_node.neighbors.append(mapping[nb])
    return mapping[root]
```

**复杂度**: 时间 **O(N+M)**（N点数 M边数，BFS 与复制边各 O(N+M)）/ 空间 O(N)。

- 图 vs 树：图有环。图是「邻居关系」(你是我邻居⇒我也是你邻居)，存在环 → 同一节点可能重复进队。必须用 visited (HashSet) 去重。Java HashMap/HashSet，C++ unordered_map/set，Python dict/set。
- 为什么 visited 用 set 不用 list? x in set 是 O(1)(哈希表)，x in list 是 O(N)；且 set 自动去重。
- 关键坑·visited 标记时机：必须在入队时标记，不能在出队时标记！否则同一节点会被多个邻居重复加入队列，重复呈指数级累积，最终超时(TLE)。约定是「有没有被丢进队列」而非「有没有从队列出来」。
- 劝分不劝合：能分开做的事别合在一起做（一边找点一边复制点一边连边）——同时做多件事出错率大增，能避免约80%的 bug。
- 复杂度别用最坏相乘：复制边是二重循环，但不是 O(N²)。时间复杂度由最内层循环体被执行的总次数决定。每条边在双向图中被访问2次，故 O(2M)=O(M)，加上至少遍历所有点 → O(N+M)。
- 映射用 HashMap 是因为 mapping 本质就是「键值对」；连边时需要知道旧邻居对应哪个新点。


#### Q · Word Ladder 单词接龙 (LintCode 120, Medium/Hard) — 最典型 BFS

**题目**: 给 start、end 两个单词和词典 dict，每次只能改一个字母变成新单词（且新单词须在 dict 中），求从 start 到 end 最少变换几次（返回路径上单词个数）。

**思路**: 这是**隐式图(Implicit Graph) 简单图最短路径**——没明说是图，但两单词差一个字母就连一条边(长度1)，本质是状态变化图。最短变换 = 最短路径 = BFS。从 start 出发分层 BFS，第几层到 end 就是答案。

```python
def ladderLength(start, end, dict):
    dict.add(end)
    queue = deque([start])
    distance = {start: 1}           # 用 hashmap 存层级，省掉分层那层 for
    while queue:
        word = queue.popleft()
        if word == end:
            return distance[word]
        for next_word in get_next_words(word, dict):
            if next_word in distance:      # 访问过 → 跳过
                continue
            queue.append(next_word)
            distance[next_word] = distance[word] + 1
    return 0

def get_next_words(word, dict):     # 关键优化：枚举每位×25字母
    words = []
    for i in range(len(word)):
        left, right = word[:i], word[i+1:]
        for c in 'abcdefghijklmnopqrstuvwxyz':
            if word[i] == c:        # 跳过自己 → 25 不是 26
                continue
            new_word = left + c + right
            if new_word in dict:
                words.append(new_word)
    return words
```

**复杂度**: get_next_words 为 **O(25 · L²)**(L=单词长度：枚举 L 个位置 × 25 字母 × 每次拼新串 O(L))。整体 BFS 是 O(N · 25L²) 级别(N=词典大小)。

- 三层循环 → 两层：把 distance 做成 HashMap(单词→到起点距离)存层级信息，就能省掉「当前层」那层 for。结论：不管要不要分层，只要用 hashmap 存层级，BFS 都可只用两重循环（while q + for 邻居）。
- get_next_words 两种写法对比：朴素法「遍历词典每个词检查是否差一个字母」是 O(N·L)，N 很大(英文单词4万+)时太慢；优化法「枚举当前词每位换成25个字母」是 O(25L²)，L=10 时仅 22500，远小于40万。时间复杂度看最内层循环体执行次数，造一个新串本身就要 O(L)，不可能 O(1)。
- 为什么 ×25 不 ×26：把字母换成它自己没意义，continue 跳过，那一支不会执行造串的 O(L)。
- 代码风格·if not valid → continue：先做异常检测(if 不在dict或已访问: continue)再处理正常逻辑，避免把主逻辑嵌进 if 里多一层缩进。缩进越少越好(fail first / 避免过深嵌套)，能显著减少 bug。等同于写函数时的 if corner_case: return 开头。


#### Q · Number of Islands 岛屿个数 (LintCode 433, Easy) — 矩阵 BFS / 连通块

**题目**: 0/1 矩阵，相邻(上下左右)的 1 组成一个岛屿，求不同岛屿(连通块)的个数。

**思路**: 矩阵就是「每个点上下左右4条边」的图。扫描每个格子，遇到没访问过的 1 就 BFS 把整个连通块标记掉(由点及面，不分层)，BFS 触发次数 = 岛屿数。

```python
DX = [1, 0, 0, -1]              # 坐标变换数组（下右左上）
DY = [0, 1, -1, 0]

def numIslands(grid):
    if not grid or not grid[0]: return 0
    n, m = len(grid), len(grid[0])
    visited = set()
    islands = 0
    for i in range(n):
        for j in range(m):
            if grid[i][j] and (i, j) not in visited:
                bfs(grid, i, j, visited, n, m)
                islands += 1
    return islands

def bfs(grid, x, y, visited, n, m):
    queue = deque([(x, y)])         # 用 tuple(圆括号)，传的是 copy
    visited.add((x, y))
    while queue:
        cx, cy = queue.popleft()
        for k in range(4):
            nx, ny = cx + DX[k], cy + DY[k]
            if not is_valid(grid, nx, ny, visited, n, m):
                continue            # if not valid → continue
            queue.append((nx, ny))
            visited.add((nx, ny))

def is_valid(grid, x, y, visited, n, m):   # 子函数化，逻辑清晰
    if not (0 <= x < n and 0 <= y < m):     # Python 连续比较
        return False
    if (x, y) in visited:
        return False
    return grid[x][y] == 1          # 是陆地
```

**复杂度**: 矩阵 R 行 C 列，点数 R·C，边数约 R·C·2（每点4边、每边被2点共享）。**BFS 时间 O(R·C)** ≈ 把所有点访问一次，比一般图(O(N+M)，M 可达 N²)更可控，可放心用 BFS。

- 坐标变换数组 deltaX/deltaY：把上下左右4个方向写成数组，循环里 nx=x+dx[k]。八方向就写8组(用于 Knight)。
- 不要修改输入数据：别把 grid 里的 1 改成 0/false 来标记访问——输入可能被调用方在别处复用。应新建 visited 自己标记。（同理面试题：merge 两个数组不要用 list1.extend 改原数组，bad coding style。这考察对 reference 的理解。）
- 子函数化：把复杂的合法性判断丢给 is_valid，主逻辑只关心 valid/not valid，代码更清晰。
- Python tuple 用圆括号 (x,y) 传的是 copy(值拷贝)；方括号 list 传的是 reference，会出错。
- LintCode 上 grid 可能是字符 '0'/'1'，要判 == '1'——字符串 '0' 在 if 中也是 True，整数 0 才是 False，注意区别。
- 本题也可用 Union Find(并查集)，但放在《强化班》讲，本课不展开。


#### Q · Knight Shortest Path 骑士最短路径 (LintCode 611, Medium) — 简单图最短路 + 双向BFS

**题目**: 棋盘上骑士(马)有8个走法(走日字)，1 是障碍不能走。给 source 和 destination，求最短步数，到不了返回 -1。

**思路**: 简单图最短路径 → 分层 BFS。八方向坐标变换数组 + visited + is_valid(在界内、非障碍、未访问)。第几层到终点即步数。

```python
DX = [1, 1, -1, -1, 2, 2, -2, -2]   # 骑士 8 个走法
DY = [2, -2, 2, -2, 1, -1, 1, -1]

def shortestPath(grid, source, destination):
    queue = deque([(source.x, source.y)])
    distance = {(source.x, source.y): 0}
    while queue:
        x, y = queue.popleft()
        if (x, y) == (destination.x, destination.y):
            return distance[(x, y)]
        for k in range(8):
            nx, ny = x + DX[k], y + DY[k]
            if (nx, ny) in distance: continue
            if not in_bound(grid, nx, ny): continue
            if grid[nx][ny] == 1: continue          # 障碍
            queue.append((nx, ny))
            distance[(nx, ny)] = distance[(x, y)] + 1
    return -1
```

**复杂度**: O(R·C)。

- Follow up·加速 → 双向 BFS (Bidirectional BFS)：起点终点都给定时，从两端同时 BFS，在中间相遇。
- 不是除以2的提速，是开根号级别！ 设每层分叉 k，单向走 x 层访问 ~k^x 个点；双向各走到 x/2 层相遇，访问 ~2·k^(x/2)。k^x 与 k^(x/2) 的关系是开根号，不是除2。所以双向 BFS 快得多。
- 双向 BFS 走出的是「菱形」区域，两个角落的点不会被访问。


#### Q · Topological Sorting 拓扑排序 (LintCode 127, Medium) — 几乎每家公司必考

**题目**: 给一个有向图，求任意一个拓扑序(Topological Order)。本题保证至少存在一个拓扑序。

**概念**: 拓扑排序＝在有向图中，一个点当且仅当**入度(in-degree)为0**(没有其他点指向它)时可被「抠出」。入度＝有向图中指向该点的边数。意义：表达**依赖关系**（如先学 Java 才能学 Spring，课程/知识点的学习顺序）。它不是传统排序：一张图可能有多个拓扑序，也可能不存在(有环时)。

**算法描述**: ①统计每个点入度；②所有入度为0的点入队作为起点；③不断从队列取一点，去掉它指向其他点的所有边，被指向点入度-1；④一旦某点入度变0就入队。本质就是 BFS。

```cpp
def topSort(graph):
    node_to_indegree = get_indegree(graph)   # 劝分不劝合：单独统计入度
    order = []
    start_nodes = [n for n in graph if node_to_indegree[n] == 0]
    queue = deque(start_nodes)
    while queue:
        node = queue.popleft()               # 不需分层，一个个拿
        order.append(node)
        for neighbor in node.neighbors:
            node_to_indegree[neighbor] -= 1
            if node_to_indegree[neighbor] == 0:
                queue.append(neighbor)
    return order

def get_indegree(graph):
    node_to_indegree = {n: 0 for n in graph}
    for node in graph:
        for neighbor in node.neighbors:      # node -> neighbor
            node_to_indegree[neighbor] += 1
    return node_to_indegree
```

**复杂度**: 时间 O(N+M) / 空间 O(N)。

- 能用 BFS 就别用 DFS（独孤九剑·破剑式）：递归 DFS 可能 StackOverflow（如1万×1万矩阵，连通深度可达 N·M/2≈5000万，Python 默认递归深度上限约10万就被强制退出）。栈空间(stack memory)进程启动时静态分配，仅几兆；队列用堆空间(heap memory)动态分配≈整个内存。迭代版 DFS「一来你不会写，二来面试官看不懂」。
- 为什么拓扑排序不需要 visited? node_to_indegree 已起到去重作用：一个点的入度只可能被减到0一次，一旦减到0就入队，之后再也不会被减到0，不会重复进队。
- 判断是否存在拓扑序(检测环)：跑完后 if len(order) != len(graph) → 剩下的点构成环，无拓扑序。不能只在开头判 if not queue（如 1→2→3→4→2，1能先抠出，但234成环）。
- 拓扑排序四种问法：①求任意一个拓扑序 ②问是否存在拓扑序(能否被拓扑排序) ③求所有拓扑序 → 用 DFS(队列有多个点=产生分支) ④求是否存在且仅存在一个 → 队列中任何时刻最多只有1个点。
- 命名技巧：HashMap 用 node_to_indegree(key→value，一看就懂 key 是 node、value 是 indegree)；Java 用 node2indegree(2=to)。Python 用蛇形命名(snake_style)，类名/Java/JS 用驼峰(camel)。这些工程细节能给面试官加分。


#### Q · Course Schedule I & II (LintCode 615/616；Google/Amazon/Meta/Zenefits)

**题目**: 课程间有先修依赖(prerequisites)。I：能否修完所有课(是否存在拓扑序)；II：返回一个可行修课顺序(求一个拓扑序)。

**思路**: 就是拓扑排序「换了个皮」。先按 prerequisites 建图统计入度，跑 BFS 拓扑排序。**II** 直接返回 order；**I/II 判无解**：若拓扑序长度 ≠ 课程数 → 有环 → I 返回 false / II 返回空数组。

```cpp
def findOrder(numCourses, prerequisites):
    graph = [[] for _ in range(numCourses)]
    indegree = [0] * numCourses
    for course, pre in prerequisites:        # pre -> course
        graph[pre].append(course)
        indegree[course] += 1
    queue = deque([i for i in range(numCourses) if indegree[i] == 0])
    order = []
    while queue:
        c = queue.popleft()
        order.append(c)
        for nxt in graph[c]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)
    return order if len(order) == numCourses else []   # 有环→无解
```

**复杂度**: O(V+E)。

- Course Schedule I 只需判断 len(order) == numCourses 返回 bool。
- 关键仍是「跑一遍拓扑排序，看是否所有点都被抠出」来检测环。


#### Q · Alien Dictionary 火星词典 (LintCode 892, Hard；Google/Meta/TikTok/Snap/Airbnb/Pinterest)

**题目**: 给一个按某未知字母序排好的外星词典(单词列表)，推断该字母表顺序。若有多个合法答案，返回**字典序最小**的那个。

**思路**: 比较相邻两词，第一个不同的字符给出「谁在谁前面」的关系(如 WRT vs WRF ⇒ T 在 F 前)，据此**建有向图**，再做**拓扑排序**得字母顺序。要求字典序最小 → 把普通 Queue 换成**优先队列(最小堆)**，每次弹出当前入度为0的点中最小的那个。

```python
import heapq
def alienOrder(words):
    graph = {c: set() for w in words for c in w}     # 考点1/2：建图+存图
    indegree = {c: 0 for c in graph}
    for i in range(len(words) - 1):
        w1, w2 = words[i], words[i + 1]
        for c1, c2 in zip(w1, w2):
            if c1 != c2:
                if c2 not in graph[c1]:
                    graph[c1].add(c2)
                    indegree[c2] += 1
                break
    # 考点3：拓扑排序，用最小堆保证字典序最小
    heap = [c for c in indegree if indegree[c] == 0]
    heapq.heapify(heap)
    result = ''
    while heap:
        c = heapq.heappop(heap)        # pop 出值最小的，而非先进先出
        result += c
        for nxt in graph[c]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                heapq.heappush(heap, nxt)
    return result if len(result) == len(indegree) else ''
```

**复杂度**: O(N·L + V·E) 量级；堆操作带 log 因子。

- 三个考点：①如何构建图 ②如何存储图 ③如何拓扑排序。
- 核心改动只有一处：把 Queue 换成 Priority Queue（最小堆）。其余拓扑排序逻辑完全一样。Java/C++ 用 PriorityQueue / priority_queue；Python 用 heapq 的 heappush/heappop。priority queue 本身就是个 heap，按值大小弹出而非先进先出。
- 相似题：Sequence Reconstruction(判断是否只存在唯一拓扑序——队列/堆中任何时刻最多1个点)。


#### 📚 其他相关题（自行练习）

- 图上 BFS：Graph Valid Tree(判断图是否是一棵树)、Search Graph Nodes(找最近的 target 点)、Connected Component in Undirected Graph(无向图连通块)、Sequence Reconstruction(判唯一拓扑序)。
- 矩阵 BFS：Zombie in Matrix(僵尸几天吃掉所有人——多源分层BFS)、Build Post Office II(建邮局)。
- 二叉树 BFS 变体：Level Order Traversal II(自底向上)、Zigzag Order Traversal(锯齿形)、Convert Binary Tree to Linked Lists by Depth。
- 课后自学(随课教程)：另外两种 BFS 实现方式、双向 BFS(Bidirectional BFS) 的实现。


#### 📌 第2章 核心要点 (must-remember)

- 能用 BFS 就别用 DFS（除非面试官特别要求）——递归 DFS 易 StackOverflow，迭代 DFS 难写难懂。
- BFS 两个使用条件：① 图的遍历(由点及面 / 层级遍历 / 拓扑排序) ② 简单图最短路径(边长全为1或全相等)。
- 是否需要层级遍历：需要分层就多一层 for(size=queue.size() 后再 for)；或者用 distance HashMap 存层级，则不管分不分层都只需两重循环。
- 图有环 → 必须用 visited(set/dict) 去重；二叉树无环不需要。矩阵就是上下左右4连边的图。
- visited 在入队时标记，不能在出队时标记（否则重复入队、指数爆炸、TLE）；visited 操作要与入队一起做。
- 坐标变换数组 deltaX/deltaY + inBound；八方向写8组。
- 拓扑排序必须掌握：统计入度→入度0入队→减边→新入度0入队；四种问法(任意一个/是否存在/所有→DFS/唯一→堆中≤1点)；检测环用 len(order)!=len(graph)。
- 时间复杂度看最内层循环体的总执行次数，不要把各层循环最坏次数直接相乘。图 BFS 是 O(N+M)，矩阵 BFS 是 O(R·C)。
- 工程素养：劝分不劝合(分步骤做)、不修改输入数据、if-not-valid-continue 减少缩进、子函数化、to/2 命名、Python 用 deque 和 _ 占位变量、set vs list 的 O(1) vs O(N)。
- BFS 树/图模板与 Algo.html 已有的树遍历(Preorder/Inorder/Postorder)相关 → 见 Algo.html 已有相关模板。


---

### 第3章 · 二分法 Binary Search — Video 3

*一套「start+1&lt;end」通用模板打天下，从找位置到二分答案的四重境界 —— 二分不一定要排序数组。*


#### 🎯 THEME · 二分法的四重境界 (令狐冲 · 课程版本6.1)

- 核心判断信号：题面有 sorted array → 可能二分；但更可靠的是时间复杂度倒推。比 O(n) 更优、且题面没有 factor/prime（分解质因数 O(√n)）关键词 → 几乎100%是 O(logn) 二分法（“独孤九剑·破刀式”）。O(1) 面试几乎不考；O(logn)≈二分；O(√n)≈分解质因数；O(nlogn)≈排序或带 logn 操作的数据结构。→ 见 Algo.html 复杂度表（O(logn)≈二分）。
- 带 logn 操作的数据结构（被问到要秒答）：Heap/PriorityQueue（取最值 O(1)，但插入/删除/更新 O(logn)）、Segment Tree、Binary Indexed Tree（树状数组）、Balanced BST（Java TreeMap / C++ map = 红黑树）、SkipList（跳跃表，系统设计 SSTable 用到）。注意：普通 BST 最坏 O(n)，必须 balanced 才是 logn。
- 四重境界：① 通用模板（不纠结 +1/死循环）；② 圈圈叉叉 OOXX（找第一个/最后一个满足条件的位置）；③ 保留一半（无法形成 XXOO，但能去掉无解的一半，可不基于排序数组）；④ 二分答案（在输出/答案集合上二分 + 验证答案偏大偏小）。
- Recursion vs While Loop：能不用递归就不用。判断：面试官是否要求？不用递归是否变复杂（二分不会）？递归深度是否很深（二分只有 logn 深，绝不会 Stack Overflow）？考点是否就是递归？→ 不要自己下判断，跟面试官讨论。二分通常用 while loop。
- 分治 (Divide & Conquer) vs 二分 (Binary Search)：二分分两半后只走一边（所以能 O(logn)）；分治两边都要处理（通常 O(n) 或更高，做不到 logn）。与是否递归无关。


#### 🧩 第一境界 · 通用二分模板（4大要点）

- 要点1 — 循环条件 start + 1 &lt; end：不要写 start &lt;= end 或 start &lt; end。这两种在 Last Position of Target 会死循环（反例 nums=[1,1], target=1）。用 start+1&lt;end 退出时 start 与 end 一定相邻（start+1==end），永不死循环。
- 要点2 — 循环外补判断：退出后剩两个相邻数 nums[start]、nums[end]，再用两个 if 判断谁是答案。找 first 先判 start 再判 end；找 last 先判 end 再判 start。这步不可省。
- 要点3 — 防溢出 mid = start + (end - start) / 2：C++/Java 必须这么写，避免 start+end 整型溢出（如都接近 2^31-1）。Python 直接 (start+end)//2 即可（自带高精度，不会溢出；写成 Java 那种反显得不懂 Python）。
- 要点4 — mid 不加1不减1：三种情况 &lt;, ==, > 分开写（== 不一定往哪走：找 first 往左、找 last 往右）。start=mid / end=mid 即可，不写 mid±1。这叫“保守型编程”——少费脑细胞证明边界、避免手滑写错，多算一个 O(1) 不影响复杂度。


#### Q · Classical / First / Last Position of Target (LintCode #457/#14/#458, Easy)

**题目**: 排序数组中找 target 的任意位置 / 第一个出现位置 / 最后一个出现位置（无则返回 -1）。

**思路**: 通用模板。三处差异：(a) `==` 时往哪走；(b) 退出后先判 start 还是 end。→ 见 Algo.html 已有模板 "binary search, lower_bound, insert_pos" 与 "Upper bound"。

```python
# First Position of Target
def firstPosition(nums, target):
    if not nums: return -1
    start, end = 0, len(nums) - 1
    while start + 1 < end:                 # 要点1：相邻即停
        mid = (start + end) // 2          # 要点3：Python整除
        if nums[mid] < target:
            start = mid                   # 要点4：不写 mid+1
        elif nums[mid] == target:
            end = mid                     # 找first：== 往左收
        else:
            end = mid
    # 要点2：循环外补判，找first先看start
    if nums[start] == target: return start
    if nums[end]   == target: return end
    return -1

# Last Position：仅把 == 分支改成 start = mid（往右收），
# 且循环外先判 end 再判 start。
```

**复杂度**: 时间 O(logn) / 空间 O(1)。

- Last Position 是检验模板正确性的试金石：start&lt;end/start&lt;=end 在此死循环。
- == 分支决定方向：first→end=mid，last→start=mid。


#### Q · Search in a Big Sorted Array (LintCode #447, Medium)

**题目**: 给一个无限大（不知道末尾在哪）的升序数组接口 `reader.get(k)`（越界返回 2^31-1），找 target 第一次出现的下标 k，要求 **O(log k)**。

**思路**: 没有右边界没法二分。用**倍增法 (Exponential Backoff / 指数回退)**：从下标 0、1、2、4、8、16… 不停 ×2 探测，直到 `get(idx) >= target` 得到右边界（最坏到 2k-2，仍是 O(log k)），再在 [0, idx] 内套模板二分找 first position。**不能**把右界设成 INT_MAX：① 实际数可能超 int；② 区间太大就不是 O(log k) 了。倍增思想同源于动态数组扩容、TCP 重连退避。

```python
def searchBigSortedArray(reader, target):
    end = 1
    while reader.get(end) < target:        # 倍增找右边界
        end = end * 2
    start = 0                              # 保守写0（写 end//2 也行）
    while start + 1 < end:                 # 区间内套通用模板
        mid = (start + end) // 2
        if reader.get(mid) < target:
            start = mid
        else:
            end = mid                      # >= target 往左收，找first
    if reader.get(start) == target: return start
    if reader.get(end)   == target: return end
    return -1
```

**复杂度**: 时间 O(log k)（找边界 O(log k) + 二分 O(log k)）/ 空间 O(1)。

- 越界返回 2^31-1 → 可当作无穷大，不会 out of index。
- start 用 0 还是 end//2 无所谓：log(2×) 只差常数，不影响复杂度（讲师偏保守用 0）。
- 为什么 ×2 不是 ×3：log₂n、log₃n、log₄n 复杂度相同（换底只差常数），二进制更习惯、更省事。


#### Q · Find K Closest Elements (LintCode #460, Medium)

**题目**: 升序数组 A、target、k，返回离 target 最近的 k 个数（按距离升序，距离相同取较小者）。要求 **O(log n + k)**。

**思路**: 不能用 heap（建堆 O(n) 就超了）。两步：① 二分找分界线 —— right = 第一个 >= target 的位置（OOXX：左边 &lt;target 是 O，右边 >=target 是 X），left = right-1；② 从分界线向两侧用**双指针**，每次比较 left、right 谁更接近 target，更近的出列并移动指针，循环 k 次。这是“OOXX 模型”的典型应用（最后一个圈 + 第一个叉）。

```python
def kClosestNumbers(A, target, k):
    right = findUpperClosest(A, target)    # 第一个 >= target 的位置
    left = right - 1
    res = []
    for _ in range(k):
        if isLeftCloser(A, target, left, right):
            res.append(A[left]); left -= 1
        else:
            res.append(A[right]); right += 1
    return res

def findUpperClosest(A, target):           # first position >= target
    start, end = 0, len(A) - 1
    while start + 1 < end:
        mid = (start + end) // 2
        if A[mid] >= target: end = mid
        else: start = mid
    if A[start] >= target: return start
    if A[end]   >= target: return end
    return len(A)                          # 都比target小

def isLeftCloser(A, target, left, right):
    if left < 0:            return False    # 左边没值→必取右
    if right >= len(A):     return True     # 右边没值→必取左
    return target - A[left] <= A[right] - target   # 距离相同取左(小)
```

**复杂度**: 时间 O(log n + k) / 空间 O(1)（不含输出）。

- 关键写法心法：主函数先写完（像 BFS 一层层），子函数（二分细节）留到最后——避免钻进二分后忘了主线思路。“当下记得的事当下做。”
- 两侧不可能同时越界，因为 k &lt;= n。
- 提高可读性靠拆子函数：findUpperClosest / isLeftCloser 各司其职。


#### 🧩 第二境界 · 圈圈叉叉 OOXX（找满足条件的第一个/最后一个位置）

- 模型 OOOO...OOXX...XXXX：数组左半满足某条件(O)、右半不满足(X)，找分界线（最后一个 O 或第一个 X）。关键是想清楚什么是圈、什么是叉，剩下就是套模板。


#### Q · Maximum Number in Mountain Sequence (LintCode #585, Medium)

**题目**: 先增后减的山形序列（如 1,3,5,7,6,4），找最大值。

**思路**: 左半上升=O、右半下降=X。判断条件用 `nums[mid] > nums[mid+1]`（mid 在下降段 / 山顶）→ 峰在左半，`end=mid`；否则上升段 → 峰在右半，`start=mid`。找“右半第一个数”即峰。不要用 `max()`（O(n)，不满足要求——用任何函数都要知道其复杂度）。

```python
def mountainSequence(nums):
    start, end = 0, len(nums) - 1
    while start + 1 < end:
        mid = (start + end) // 2
        if nums[mid] < nums[mid + 1]:
            start = mid              # 上升段，峰在右
        else:
            end = mid                # 下降段/山顶，峰在左
    return max(nums[start], nums[end])
```

**复杂度**: 时间 O(logn) / 空间 O(1)。

- 复杂度速记测试（Python list）：x in a、max(a)、sum(a) 全是 O(n)，不是 O(1)！
- 删除：Java ArrayList / Python list pop(0) 是 O(n)（要前移），pop() 末尾是 O(1)。Python list 是数组不是链表。问这种会筛掉不靠谱候选人。
- Follow-up（slide 第20页）：三分法 Trinary Search —— 复杂度上不更优（log₃ vs log₂ 只差常数），实际运行也不会更快。


#### Q · Find Minimum in Rotated Sorted Array (LintCode #159, Medium)

**题目**: 升序数组循环移动若干位后（如 4,5,1,2,3），找最小值。

**思路**: 画出来是“两段上升”。最小值=右段第一个数。判断 mid 在左段还是右段：**跟最后一个数 nums[end] 比**（slide 明确标注：First position &lt;= Last Number；WRONG: 跟 First Number 比）。`nums[mid] > nums[end]` → mid 在左段，最小值在右，`start=mid`；否则 `nums[mid] <= nums[end]` → mid 在右段，`end=mid`。

```python
def findMin(nums):
    start, end = 0, len(nums) - 1
    target = nums[end]                     # 跟最后一个数比（不是第一个！）
    while start + 1 < end:
        mid = (start + end) // 2
        if nums[mid] <= target:
            end = mid                      # mid在右段，最小在左侧含mid
        else:
            start = mid                    # mid在左段，最小在右
    return min(nums[start], nums[end])
```

**复杂度**: 时间 O(logn) / 空间 O(1)。

- 为何不跟 First Number 比：反例 1,2,3,4,5（rotate 0 位也是合法 rotated sorted array，sorted⊂rotated），用 &lt; nums[0] 会找不到、返回 -1。必须用 &lt;= nums[end] 保证有解。
- Follow-up：有重复怎么办？（slide 第23页）反例 [1,1,1,...,1] 里藏一个 0 → 最坏必须看遍每个位置，无法保证 O(logn)。考点是能否想到这个最坏例子，不是写代码！（middle/left/right 全是1时不知往哪边，只能两边都走 = 退化成分治 O(n)。）


#### 🧩 第三境界 · 保留一半（回归二分本质：去掉无解的一半，可不依赖排序）

- 无法形成干净的 XXOO，但每次能保证去掉无解的一半 / 保留有解的一半，即可 O(logn)。二分的本质就是“每次只走一边”。


#### Q · Search in Rotated Sorted Array (LintCode #62, Medium)

**题目**: 旋转排序数组（无重复，如 4,5,6,7,0,1,2）中找 target 下标，无则 -1。要求 O(logn)。

**思路**: 套不出干净的 OOXX（找 5 在左上、找 2 在右下，判断条件无法统一）。回归本质——一次二分：先判 mid 落在**左上段还是右下段**（`nums[mid] >= nums[start]` → 左上段），再在对应段内判 target 在哪半、去掉无解一半。两半仍是 rotated sorted array，可继续二分。

```python
def search(A, target):
    if not A: return -1
    start, end = 0, len(A) - 1
    while start + 1 < end:
        mid = (start + end) // 2
        if A[mid] == target:
            return mid
        if A[mid] >= A[start]:             # mid 在左上段
            if A[start] <= target <= A[mid]:
                end = mid                  # target 在 [start, mid]
            else:
                start = mid
        else:                              # mid 在右下段
            if A[mid] <= target <= A[end]:
                start = mid                # target 在 [mid, end]
            else:
                end = mid
    if A[start] == target: return start
    if A[end]   == target: return end
    return -1
```

**复杂度**: 时间 O(logn) / 空间 O(1)。

- 另一种解法：先 Find Minimum 定位旋转点，再选一段做经典二分 —— 需写两次二分，代码更长。面试官会再追问能否用一次二分（本解最优）。
- 判断 mid 段位用 nums[mid] >= nums[start]（跟 start 比，讲师习惯从上往下）；跟 end 比也可以。


#### Q · Find Peak Element (LintCode #75, Medium)

**题目**: 数组相邻元素不等，假设两端为 -∞（首升尾降），返回**任意一个**峰值的下标（峰 = 比左右都大）。要求 O(logn)。**跟排序毫无关系**，完全乱序仍能二分。

**思路**: 暴力 O(n) 扫不满足。利用“首升尾降必有峰”：看 mid 处于上升段/下降段/谷/峰。`nums[mid]<nums[mid+1]`（上升段）→ 右边必有峰，去右；`nums[mid]<nums[mid-1]`（下降段）→ 左边必有峰，去左；都不满足 → mid 就是峰，直接返回。谷点任去一边都行。

```python
def findPeak(A):
    start, end = 1, len(A) - 2             # 题目保证两端非峰
    while start + 1 < end:
        mid = (start + end) // 2
        if A[mid] < A[mid - 1]:
            end = mid                      # 下降段，峰在左
        elif A[mid] < A[mid + 1]:
            start = mid                    # 上升段，峰在右
        else:
            return mid                     # A[mid] 比左右都大 = 峰
    return start if A[start] > A[end] else end
```

**复杂度**: 时间 O(logn) / 空间 O(1)。

- LintCode 要求输入保证首升尾降（给 1,2,3,4,5 不合法）；LeetCode 版假设两端 -∞，不要求你保证。测试时按题目要求构造输入。
- 找“任意峰”可 O(logn)；找“最大峰/所有峰”做不到（所有峰最坏 n/2 个，最大峰=找最值 O(n)）。
- 讲师提到：模板好处是“中间不 return 最后也对”，可直接 return 也可不 return 留到循环外判。Follow-up：Find Peak Element II（二维，算法强化班）。


#### 🧩 第四境界 · 二分答案 Binary Search on Answer Range（在输出集合上二分）

- 最难一重：二分的不是输入数组，而是答案集合。三步：① 确定答案范围（粗一点的上界没关系，反正取 log）；② 套二分模板；③ 写验证函数判断当前答案偏大还是偏小（形成圈圈叉叉）。
- 生活类比：《幸运52》猜商品价格 —— 价格是要找的答案，主持人“高了/低了”就是验证函数。


#### Q · Sqrt(x) (LintCode #141, Easy)

**题目**: 求 √x 的整数部分。

**思路**: 本质=找最大的 y 使 `y*y <= x`（Last Position）。答案范围 [1, x]（x=0 特判）。不必用牛顿迭代。

```python
def sqrt(x):
    if x == 0: return 0
    start, end = 1, x
    while start + 1 < end:
        mid = (start + end) // 2
        if mid * mid <= x:
            start = mid                    # 满足，往大调（找last）
        else:
            end = mid
    if end * end <= x: return end          # 先看大的end
    return start
```

**复杂度**: 时间 O(logx) / 空间 O(1)。

- 验证函数即 mid*mid &lt;= x：圈(可行/偏小)往右，叉(偏大)往左。


#### Q · Wood Cut (LintCode #183, Hard)

**题目**: 给一堆木头长度数组 L（如 232,124,456），完美切割（无浪费），要切出至少 k 段**等长**木头，求每段的**最大长度**（切不出返回 0）。

**思路**: 输入无序，靠时间复杂度想到二分答案。对“每段长度 len”而言：len 越大越难切够 k 段 → 形成圈圈叉叉（小 len 可行=O，大 len 不可行=X），找最后一个 O。① 答案范围 [1, min(max(L), sum(L)//k)]（粗用 [1,max(L)] 也行）；② 二分 len；③ 验证函数 = 用 len 去切每根累加段数，看是否 >= k（够→偏小往右，不够→偏大往左）。

```python
def woodCut(L, k):
    if not L: return 0
    start, end = 1, min(max(L), sum(L) // k)
    if end < 1: return 0                    # sum//k 可能为0
    while start + 1 < end:
        mid = (start + end) // 2
        if getPieces(L, mid) >= k:
            start = mid                    # 够→偏小，往大调（找last）
        else:
            end = mid                      # 不够→偏大，往小调
    if getPieces(L, end)   >= k: return end    # 先试大的
    if getPieces(L, start) >= k: return start
    return 0

def getPieces(L, length):                  # 验证函数
    return sum(w // length for w in L)
```

**复杂度**: 时间 O(n·log(maxL))（每次验证 O(n)）/ 空间 O(1)。

- 答案上界取 min(max(L), sum(L)//k) 两个约束的更严者；粗用 max(L) 不影响复杂度（log 内）。
- 验证 >= k 这条 ==/边界归到 start=mid 一侧；模板照旧不加1不减1。


#### 🧩 更多二分答案题（讲师点名，自学/强化班）

- 抄书问题 Copy Books（LintCode #437）：典型二分答案。
- Find the Smallest Divisor Given a Threshold（LeetCode #1283）：二分除数。
- 不用除法算 A÷B：二分 x，找最大 x 使 x*B &lt;= A → 即整除结果。高精度除法常用「高精度乘法 + 二分」实现（慢一点但可行）。


#### 🔗 相关练习（slide 第30页，多为常考但部分非二分）

- Search a 2D Matrix I/II（#28/#38）—— II 不是二分法但常考。
- Search for a Range / Total Occurrence of Target（first+last position 应用）。
- Smallest Rectangle Enclosing Black Pixels（#600，二分答案）。
- 课后自学：三步翻转法、二维矩阵找数、快速幂、辗转相除法。


#### 📌 第3章 核心要点 (must-remember)

- 一套模板打天下：start+1&lt;end + start+(end-start)/2 + 三分支() + 循环外补判 + 不加1不减1。Last Position 是验证模板的反例。
- 判二分靠复杂度倒推：比 O(n) 更优、无 factor/prime 关键词 → 几乎必是 O(logn) 二分（破刀式）。题面 sorted array 只是提示，要想清二分的是哪条分界线。
- 四重境界：① 通用模板 ② OOXX 找首/末位置 ③ 保留一半（可乱序，Search Rotated / Find Peak）④ 二分答案（在输出集合二分 + 验证偏大偏小，Sqrt/WoodCut）。
- 二分本质 = 每次去掉无解的一半、只走一边 → 才能 O(logn)；与分治（两边都走、O(n)）区别在此，与是否递归无关。二分递归深度仅 logn，绝不 Stack Overflow。
- Rotated 比 nums[end] 不比 nums[0]（sorted⊂rotated 的反例 1,2,3,4,5）；有重复时无法保证 O(logn)（[1,...,1] 藏 0），考点是想到反例不是写代码。
- Find Peak 颠覆认知：完全乱序也能二分（利用首升尾降必有峰，按上升/下降段决定走向）。
- 基本功：背熟带 logn 操作的数据结构（Heap 插入 logn 取值 O(1)、Segment Tree、BIT、Balanced BST/TreeMap、SkipList）；秒答常见操作复杂度（list 的 in/max/sum = O(n)，pop(0) = O(n)、pop() = O(1)）。用任何库函数都要知其复杂度。
- 编码习惯：保守型——不加1不减1、多加 O(1) 判断换 bug-free；主函数先写完(BFS式)、子函数细节留后，避免思路断；用子函数提升可读性。Python 整除无需防溢出，C++/Java 必须 start+(end-start)/2。


---

### 第4章 · 二叉树：分治法与遍历法 — Video 4

*二叉树问题 99% 都能用「深度优先搜索 / 分治法」解决 —— 整棵树的结果 = 左子树结果 + 右子树结果 + 根节点的处理；分治本质就是后序遍历。*


#### 🎯 THEME · 遍历法 vs 分治法 / 二叉树问题无脑用分治

- 本节定位：这是课程「搜索」三节课之一。DFS（深度优先 / 深搜）比 BFS 难，因为 BFS 不太费脑筋，DFS 需要动脑。BFS vs DFS 的本质区别：分完之后两边都去（DFS）还是只去一边（BFS）。
- 分治的前提：和二分一样，分完后剩下的东西必须保持原来的形态才能继续分。二叉树天然满足 —— 左子树 / 右子树本身还是二叉树，所以二叉树是「天然的分治结构」，分治法极其常用。
- 遍历法 (Traversal)：一个人按某种顺序（前序/中序/后序）把所有点一个一个访问过来，无法分身。
- 分治法 (Divide & Conquer)：一分为二、二分为四，分身去处理两边，再合并结果。
- 独孤九剑·破枪式（核心心法）：碰到二叉树问题，就想「整棵树在该问题上的结果」和「左右儿子在该问题上的结果」之间的联系是什么。
- 一张图搞清概念：搜索 = BFS + DFS；DFS = 回溯 (Backtracking)（严格等号，exactly equal —— 任何 DFS 都有回溯，去了就要回来）；DFS 往下拆 = 遍历法 + 分治法；两者都各有「递归 (recursion)」和「迭代 / 非递归 (iteration)」两种实现方式。递归/非递归是实现方式，不是算法。
- 易错澄清：DP 不是 DFS（DP 只能用递归实现，是完全不同的算法，只是「都用了递归」不代表相等，"我吃米猴子也吃米≠我=猴子"）；回溯 ⊆ DFS 这种说法错，二者是等号；"search" 一般指走遍所有点的宽搜/深搜，不含 binary search（二分我们叫"二分"不叫"搜索"）。
- ResultType 用途：当函数需要 return 多个值时，Python 直接 return a, b；Java 只能 return 一个打包好的类 —— 这就是 ResultType。后面所有「把全局变量丢进 return value」的写法都依赖它。


#### Q · 二叉树/BST 的高度是多少？(先修概念题, 60-70% 同学答错)

**题目**: 选项 A: O(n)  B: O(logn)  C: O(h)。问二叉树的高度。

**思路**: 时间复杂度不能用「最好情况」代表。二叉树可以极端到一条链（人字、甚至一字），高度是 O(n)。理想满二叉树才是 O(logn)。

- 正确答案：选 A (O(n)) 或 C (O(h)) 都对，千万不能选 B (O(logn)) —— 那是最好情况。
- 高度 = height = h（也可用 depth 深度）；不是 level，不是 degree（degree 是入度 in-degree / 出度 out-degree，表示邻居个数）。
- 最坏 O(n)，最好 O(logn)，搞不清就用 O(h) 最稳。
- 为什么重要：一旦把高度估成 O(logn)，你对二叉树上「增删查改」的复杂度估计就全错了。思考二叉树时一定要假设它是极端的一条链，不要默认它平衡（"谁告诉你二叉树要用平衡？"）。
- BST 的高度同理：最坏 O(n)（如 1→2→3→4→5 一条链），最好 O(logn)。只有 Balanced Binary Tree（平衡二叉树，任一节点左右子树高度差 ≤ 1）才保证 O(logn)。


#### 📂 第一类考察形态：二叉树上求值 / 求路径 (Max / Min / Average / Sum / Paths)


#### Q · Minimum Subtree 和最小的子树 (LintCode 596, Easy)

**题目**: 给一棵二叉树，求出「所有节点之和最小」的那棵子树，返回其根节点（或最小和）。

**先搞清 subtree**: n 个节点的二叉树有 **n 个不同的 subtree**（不是 2^n —— 取/不取每个点连都连不起来）。子树由其根唯一决定，且**必须一路走到所有叶子**（1→5→2 选三个点不算 subtree；单个节点也算 subtree）。

**思路**: 遍历所有子树，同时用分治在 O(1) 内得到每棵子树的和：**root_sum = left_subtree_sum + right_subtree_sum + root.val**。这要求先算左右子树、再处理根 —— 即**后序遍历 (post-order)**。分治法本质上就是后序遍历（先左右后根）。下面给两种写法。→ 见 Algo.html 已有「Postorder」遍历模板。

**写法一（打擂台 + 全局变量，不推荐）**:

```python
class Solution:
    def findSubtree(self, root):
        self.minimum_weight = float('inf')   # 打擂台初始化为无穷大
        self.minimum_subtree_root = None
        self.get_sum(root)
        return self.minimum_subtree_root

    def get_sum(self, root):                 # 返回以 root 为根的子树所有节点之和，顺便打擂台
        if root is None:
            return 0                         # 99% 的题只需考虑 root is None，不需考虑 root is leaf
        left_sum  = self.get_sum(root.left)  # 先递归左右（后序）
        right_sum = self.get_sum(root.right)
        root_sum  = left_sum + right_sum + root.val
        if root_sum < self.minimum_weight:   # 打擂台仅在非 None 时进行
            self.minimum_weight = root_sum
            self.minimum_subtree_root = root
        return root_sum
```

**写法二（纯分治，把全局信息塞进 return value，面试推荐）**:

```python
class Solution:
    def findSubtree(self, root):
        # 返回三元组: (最小子树和, 最小子树的根, 整棵树的和)
        minimum, subtree_root, _ = self.helper(root)
        return subtree_root

    def helper(self, root):
        if root is None:
            return float('inf'), None, 0     # 和None零

        left_min,  left_root,  left_sum  = self.helper(root.left)
        right_min, right_root, right_sum = self.helper(root.right)

        root_sum = left_sum + right_sum + root.val   # O(1) 算整棵树的和

        # 最小子树有三种可能：在左 / 在右 / 就是整棵树
        if left_min == min(left_min, right_min, root_sum):
            return left_min,  left_root,  root_sum
        if right_min == min(left_min, right_min, root_sum):
            return right_min, right_root, root_sum
        return root_sum, root, root_sum
```

**复杂度**: 时间 O(n)（每个节点访问一次）/ 空间 O(h) 递归栈。若每棵子树都现场 O(n) 求和 → 退化成 **O(n²)，太大**，故必须用分治在 O(1) 合并。

- 为什么 return value 要带「整棵树的和」：光有左右子树的最小值算不出整棵树的和，也就无法判断「整棵树本身是不是最小」这第三种情况，不能漏。
- 命名坑：别用 helper，取 findSubtree/get_sum 这种见名知意的名字；变量别叫 subtree，叫 minimum_subtree_root。Python 局部覆盖内置 sum 不扣分但易写错，尽量避免。
- 避免全局变量是关键：一边递归一边打擂台必然用全局；把它丢进 return value 即可消除。
- 正数也不会让结果变 0：return 0 那一行没有打擂台，只有进入「root 非 None」分支才打擂台。


#### Q · Binary Tree Paths 根到叶的所有路径 (LintCode 480, Easy)

**题目**: 求从根 root 到每个叶 leaf 的所有路径字符串（如 "1->2->5"、"1->3"）。本题用来对比**遍历法 vs 分治法**。

**思路一·遍历法（带回溯）**: 按任意顺序遍历，用参数 `path` 记录从根到当前节点的路径；走到叶子时把 path join 成字符串放进 result。下行前把子节点 append 进 path，递归返回后 **pop**（撤销）—— 这就是**回溯 (backtracking)**。

```cpp
class Solution:
    def binaryTreePaths(self, root):
        result = []
        if root:
            self.dfs(root, [str(root.val)], result)
        return result

    def dfs(self, node, path, result):
        if node.left is None and node.right is None:   # 叶子：记录一条路径
            result.append('->'.join(path))
            return
        if node.left:
            path.append(str(node.left.val))
            self.dfs(node.left, path, result)
            path.pop()                                 # 回溯 = 撤销
        if node.right:
            path.append(str(node.right.val))
            self.dfs(node.right, path, result)
            path.pop()                                 # 回溯 = 撤销
```

**回溯精髓**: 从 1→2→3 试完左边返回到 2 时，若不把 3 pop 掉，再走 node.right=4 就变成 1-2-3-4（错），应是 1-2-4。**回溯就是撤销刚才尝试的状态，回到原位再试别的方案**（"先分手回到单身，再找下一个，不能同时几个 = 渣男"）。左右两边访问后各回溯一次，整个 DFS 结束后 path 恢复原样。

**思路二·分治法（无回溯痕迹）**: 求左子树到叶的所有路径 + 右子树的所有路径，给每条前面拼上当前 root.val。无脑递归左右，再合并。

```cpp
class Solution:
    def binaryTreePaths(self, root):
        if root is None:                 # 空树：返回空列表
            return []
        if root.left is None and root.right is None:   # 叶子必须单独处理
            return [str(root.val)]

        paths = []
        left_paths  = self.binaryTreePaths(root.left)  # 无脑递归左右
        right_paths = self.binaryTreePaths(root.right)
        for path in left_paths + right_paths:          # 合并：前面拼 root.val
            paths.append(str(root.val) + '->' + path)
        return paths
```

**复杂度**: 两种都约 O(n·h)（每条路径长度 ~h，共 ~n 个叶子；字符串拼接成本计入）/ 空间 O(n·h)。

- 叶子为何要单独处理：空树返回 [] 无法构造出叶子那条单点路径（左右都空 → for 循环空 → 返回空，但叶子本身是一条路径）。这种「空的结果无法覆盖叶子结果」的情况很少，但每次仍要想一下。
- 分治法没有明显的回溯操作 —— 这是它和遍历法直观上的最大区别。
- 遍历法实现里的两处低效（面试非核心考点，了解即可）：① left_paths + right_paths 产生新数组复制引用（×2 系数，还好）；② 中间反复 '->'.join 生成字符串，链状树下 0 出现 4 次、1 出现 3 次…变成 O(n²)。优化：先用字符数组收集，拿到完整路径后再统一 join。


#### Q · Lowest Common Ancestor (LCA) 最近公共祖先 (LintCode 88 / 474 / 578, Medium)

**题目**: 给两个节点 A、B，求最近（最矮 lowest）的公共祖先。**自己也是自己的祖先**。换一种理解：LCA = 从哪个节点开始「劈腿」分叉成 A 和 B。本题有三个版本。

**版本 II · 有 parent 指针**（微软面试常见，最浅的入门做法）: 沿 parent 一路走到根，得 A 的祖先链、B 的祖先链，从根往下对比，**最后一个相同的节点**就是 LCA。Python 用 HashSet 更简：把 A 到根路径全存 set，B 往上走第一个在 set 里出现的就是答案。

```python
# 有 parent 指针的版本（HashSet 解法）
class Solution:
    def lowestCommonAncestorII(self, root, A, B):
        visited = set()
        curr = A
        while curr is not None:        # A 到根路径全存 set
            visited.add(curr)
            curr = curr.parent
        curr = B
        while curr is not None:        # B 往上第一个出现过的即答案
            if curr in visited:
                return curr
            curr = curr.parent
        return None
```

**版本 I · 无 parent 指针，只给 root（主流，分治法）**: 整棵树只能向下看。**扩展 return value 的定义**（关键最难点）：①A、B 都在 → 返回 LCA；②都不在 → 返回 None；③只有 A → 返回 A；④只有 B → 返回 B。理解为「碰到啥 return 啥，优先级 LCA > A/B > None」。

```python
class Solution:
    def lowestCommonAncestor(self, root, A, B):
        if root is None:               # 异常：空子树
            return None
        if root is A or root is B:     # 碰到 A 或 B 直接 return root
            return root                # （下面有没有另一个点都正确）

        left  = self.lowestCommonAncestor(root.left,  A, B)   # 无脑递归
        right = self.lowestCommonAncestor(root.right, A, B)

        if left is not None and right is not None:
            return root                # 左右各非空 → A、B 一边一个 → root 劈腿
        if left is not None:
            return left                # 碰到啥 return 啥
        if right is not None:
            return right
        return None                    # 两边都空，啥都没有
```

**为什么用 `is` 不用 `==`**: `is` 比的是**内存地址 / reference**，不是 value（label）。同一棵二叉树里不可能存在两个内存地址相同却不同的节点，故 A、B 不可能同时出现在左右两边（否则就成图/有环，不是树了）。所以 value 全是 1 也没问题。`root is A` 与 `root == A` 不同：`==` 比值且可被 `__eq__` 重载。

**版本 III · LCA III，不保证 A、B 都在树里**: 若 A、B 没同时出现要返回 None。在 return value 里再加 **has_a、has_b** 两个布尔（同样可分治：整棵树有没有 A = 左有 or 右有 or root 是 A），最后只有 has_a 且 has_b 才返回真正的 LCA，否则 None。其余逻辑不变。

```python
# LCA III 核心：return (node, has_a, has_b)，外层判断
class Solution:
    def lowestCommonAncestor3(self, root, A, B):
        a, b, lca = self.helper(root, A, B)
        return lca if (a and b) else None

    def helper(self, root, A, B):
        if root is None:
            return False, False, None
        la, lb, lnode = self.helper(root.left,  A, B)
        ra, rb, rnode = self.helper(root.right, A, B)
        a = la or ra or (root is A)
        b = lb or rb or (root is B)
        if root is A or root is B:
            return a, b, root
        if lnode is not None and rnode is not None:
            return a, b, root
        return a, b, (lnode if lnode is not None else rnode)
```

**复杂度**: 全部 O(n) 时间 / O(h) 空间。

- 遍历法解 LCA（塔扬算法的一步，了解即可）：做一次 DFS 遍历（既非纯先序也非纯后序），每次首访和每次回到该节点都记录一次，得到欧拉序列并标注每点深度。求 A、B 的 LCA = 在序列中 A 与 B 之间出现的「深度最浅 / 最高」的那个节点（绕过去必经的最高点）。很难想到，听懂最好，听不懂没关系。
- 实用技巧：若 ListNode 没定义比较函数又想丢进 heapq，可 ListNode.__lt__ = lambda x, y: x.val &lt; y.val 覆盖比较，后面 Merge K Sorted Lists 会用到。


#### 📂 第二类考察形态：二叉树结构变化


#### Q · Flatten Binary Tree to Linked List 拉平为链表 (LintCode 453, Easy)

**题目**: 把二叉树按**前序遍历 (pre-order)** 顺序，用 right 指针拉平成一个单链表（left 全置空）。要点：看似不能分治的题最后也能分治。

**错误写法（遍历法 + 全局变量，演示坑）**: 用全局 `last_node`，前序遍历时把 last_node.right 指向当前 root。问题：①调用 `flatten(root)` 时会改掉 `root.right`，但还没访问右子树，右子树信息丢失 → 超时/runtime error（需先把 right 存到局部变量）。②即使改对，**全局变量导致函数调两次就出错**（last_node 不重置，两棵树接到一起），写注释/构造函数都救不了（递归本身不 new 实例），还得套 inner 函数，代码丑。

**分治写法（无脑，无全局变量，推荐）**: 思维极度无脑 —— 先 flatten 左边、再 flatten 右边，然后把根连向左子树、左子树尾连向右子树。难点是「左子树最后一个节点」未知 → **用 return value 返回 last node**，函数命名 `flatten_and_return_last_node`（做两件事：拉平 + 返回最后节点）。

```python
class Solution:
    def flatten(self, root):
        self.flatten_and_return_last_node(root)

    # 拉平以 root 为根的树，并返回拉平后的最后一个节点
    def flatten_and_return_last_node(self, root):
        if root is None:
            return None

        left_last  = self.flatten_and_return_last_node(root.left)   # 无脑递归
        right_last = self.flatten_and_return_last_node(root.right)

        # 只有左子树非空时，才需把左子树「插入」到 root 和右子树之间
        if left_last is not None:
            left_last.right = root.right      # 左子树尾 接 原右子树
            root.right = root.left            # 根 接 左子树头
            root.left = None                  # left 置空

        # 整棵树的最后节点：右尾 > 左尾 > root，取第一个非空
        return right_last or left_last or root
```

**复杂度**: 时间 O(n) / 空间 O(h)。比错误的 while 循环找左子树尾巴（浪费时间）更优。

- return right_last or left_last or root：Python 中 or 返回第一个非空（None 视为 False）。整棵树 = 根 → 左子树 → 右子树，故最后节点优先是右子树尾 right_last，其次左尾，最后才是 root。如树 1..6，最后 return 6 = 右子树的 right_last。
- 核心教训：尽可能不用全局变量 —— 一用就一不小心出错，代码风格好 bug 就少。面试官看代码风格，不写好不加分，写好显得「solid、靠谱」。


#### 📂 第三类考察形态：二叉查找树 (Binary Search Tree, BST)

- 定义：左子树都比根小，右子树都不小于根（≥）。等于的情况放左还是放右各种资料定义不一，但你必须规定好统一放一边，不能一会左一会右。
- 效果性质：BST 的中序遍历 (in-order) 是「不下降」序列（如 1 2 3 4 5），口诀「左根右」。
- 逆否成立、逆命题不成立：中序不是不下降 → 一定不是 BST（逆否，真）；中序是不下降 → 未必是 BST（反例：根 1、左 1、右 1，中序 1 1 1 不下降，但等于的情况没严格放一边，不是 BST）。
- 高度：同前，最坏 O(n) 最好 O(logn)，用 O(h)；只有 Balanced BST 才 O(logn)。


#### Q · Binary Search Tree Iterator 非递归中序遍历 (LintCode 86, Hard · 阅读全文并背诵)

**题目**: 实现 BST 的迭代器，`hasNext()` + `next()` 按中序（从小到大）逐个返回。该算法即 **non-recursion 的 inorder traversal，对任何二叉树都适用，不限 BST**。这是所有 BST 类问题的「基准模板」，必背。

**思路**: 看到 iterate/iterator 就要想到用 **stack**（迭代/非递归的核心结构 —— 递归本质就是系统帮你用栈做回溯，不用递归就得自己实现这个栈）。**stack 定义：保存从根一路走到当前节点的所有节点；栈顶 = iterator 当前指向的节点。**

- 初始化：从 root 一路向左走到底（最左下角），沿途全部压栈。
- hasNext() = stack 非空。
- next() = 返回栈顶值，并把 iterator 挪到下一个点。挪到下一个点的算法：① 若当前点有右子树 → 走右子树里「一路向左」最左的点；② 若没有右子树 → 退回到路径中「第一个左拐的点」（即第一个「当前点是其左子树」的祖先）。

```python
class BSTIterator:
    def __init__(self, root):
        self.stack = []
        # 一路向左，把根到最左节点全部压栈
        while root is not None:
            self.stack.append(root)
            root = root.left

    def hasNext(self):
        return len(self.stack) > 0

    def next(self):
        node = self.stack[-1]          # 栈顶 = 当前节点
        if node.right is not None:
            # 情况①：有右子树 → 右子树里一路向左
            n = node.right
            while n is not None:
                self.stack.append(n)
                n = n.left
        else:
            # 情况②：无右子树 → 弹到第一个「左拐」的点
            n = self.stack.pop()
            # 当 栈顶.right == n 时说明 n 是右孩子，继续弹
            while self.stack and self.stack[-1].right is n:
                n = self.stack.pop()
        return node
```

**复杂度**: **遍历全部 n 个节点总共 O(n)**（均摊 O(1)/次）。分析法：每个节点**进栈一次、出栈一次**，共 2n 次，故 O(n) —— 不要被中间某次的 while 循环吓到，"蓄力一样，攒 10 的能量花 10 的时间，平均还是 O(1)"。空间 O(h)。

- 无右子树情形的直觉（用 A 是 B 的右孩子、B 是 C 的左孩子举例）：A→B 是右子关系（不是 B），B→C 是左子关系（就是 C），所以输出完 B、A 这条子树后中序下一个是 C。
- stack[-1] 即栈顶（peek），pop 即弹出。初始化后第一次 next() 才取出第一个节点。


#### Q · Kth Smallest Element in a BST (LintCode 902, Medium)

**题目**: 求 BST 中第 k 小的元素。学会 Iterator 模板后这题就是「调 k 次 next」。

```python
class Solution:
    def kthSmallest(self, root, k):
        it = BSTIterator(root)       # 复用上面的中序迭代器模板
        node = None
        for _ in range(k):           # 调 k 次 next 即第 k 小
            node = it.next()
        return node.val
```

**复杂度**: **不管 k 是几，最坏都是 O(n)**。k=n 时取出所有点 O(n)；k=1 时若是链 5→4→3→2→1，找最小要从根一路向左走 O(n)。空间 O(h)。

**Follow up · 二叉树经常被增删改，如何优化 kthSmallest？**

- 在 TreeNode 里加一个 counter 记录「以该节点为根的子树节点个数」（也可用 HashMap&lt;TreeNode,Integer>）；增删查改时不断更新受影响节点的 counter。
- kthSmallest 用类似 Quick Select：比如左子树有 10 个、右子树 20 个，要找第 15 小，由「左 &lt; 中 ≤ 右」知一定在右边，直接去右边、跳过左边。
- 时间复杂度 O(h)（从上到下最多走到叶子），平衡时 O(logn)，至少比 O(n) 好。
- 评分：Strong Hire = 答出 follow up 算法且写出 kthSmallest 核心代码 bug-free（不用写增删查改，45 分钟写不完）；No Hire = 答不出 follow up；Strong No = 连第一问 inorder 都不会写。


#### Q · Closest Binary Search Tree Value (LintCode 900, Easy)

**题目**: 在 BST 中找与 target 最接近的那个值。

**思路（lowerBound / upperBound，O(h)）**: 像在 BST 里「查找 target」一样从上往下走，沿途**同时更新 lower（≤target 中最大）和 upper（>target 中最小）两个边界**。比 target 大则往左走、同时该点更新 upper；比 target 小则往右走、更新 lower（类似 two-pointers 的 two sum closest：移动一端时顺便记下与之最接近的值）。最后比 `target-lower` 与 `upper-target` 取近者。

```python
class Solution:
    def closestValue(self, root, target):
        upper = lower = None
        node = root
        while node:                          # 从上往下走，更新上下界
            if node.val > target:
                upper = node
                node = node.left
            elif node.val < target:
                lower = node
                node = node.right
            else:
                return node.val              # 正好命中
        if upper is None: return lower.val
        if lower is None: return upper.val
        if target - lower.val < upper.val - target:
            return lower.val
        return upper.val
```

**复杂度**: lowerBound/upperBound 法 **O(h)**；若改用中序遍历找则 O(n)（浪费，只为找一个点不该花 O(n)）。


#### Q · Closest BST Value II — 找最接近的 k 个值 (LintCode 901, Hard · 本节最难)

**题目**: 在 BST 中找与 target 最接近的 k 个值。Follow up of 上一题。

**思路一（O(n)，朴素）**: 先中序遍历得到从小到大的所有值，问题就退化成**之前二分法学过的「在有序数组中找最接近 target 的 k 个整数」**（BST 和有序数组都有「有序性」，只是数据结构不同）。但最坏受限于 O(n) 的中序遍历。

**思路二（O(k + logn)，最优，镜像双迭代器）**: 用 lowerBound/upperBound 在 O(logn / O(h)) 内定位 target 的左右边界，得两个栈：一个指向 ≥target 的（move_upper，向右 iterate = 往大走，就是标准 BSTIterator）、一个指向 ≤target 的（move_lower，向左 iterate = 往小走）。然后像「在有序数组中用左右双指针向两侧扩展」一样取 k 个。

- 关键洞察：往左 iterate = 往右 iterate 的镜像。move_lower 的代码与标准 next() 完全一样，只是把所有 left 和 right 互换。所以构造两个栈（一个备份），一个用 right 方向、一个用 left 方向。
- 主循环：做 k 次，每次用 is_lower_closer（比较 lower/upper 哪个离 target 近，注意判空）决定 move_lower 还是 move_upper，取出该值。
- Dominos 简化版做法在本题用不上，只能用这个通用版（讲师早期讲过 Dominos 版，后发现不通用又回到通用版）。

```python
class Solution:
    def closestKValues(self, root, target, k):
        # lower_stack: 栈顶 <= target （向左/向小走）
        # upper_stack: 栈顶 >  target （向右/向大走）
        lower_stack = self.get_stack(root, target)
        upper_stack = list(lower_stack)
        if lower_stack and lower_stack[-1].val > target:
            self.move_lower(lower_stack)     # 调整使 lower 严格 <= target
        else:
            self.move_upper(upper_stack)     # 否则上界前移一格

        result = []
        for _ in range(k):
            if self.is_lower_closer(lower_stack, upper_stack, target):
                result.append(lower_stack[-1].val)
                self.move_lower(lower_stack)
            else:
                result.append(upper_stack[-1].val)
                self.move_upper(upper_stack)
        return result

    def get_stack(self, root, target):       # 找 target 位置的路径栈
        stack = []
        while root:
            stack.append(root)
            root = root.left if target < root.val else root.right
        return stack

    def move_upper(self, stack):             # 标准 next：向更大值挪
        if not stack: return
        node = stack[-1]
        if node.right:
            node = node.right
            while node:
                stack.append(node); node = node.left
        else:
            node = stack.pop()
            while stack and stack[-1].right is node:
                node = stack.pop()

    def move_lower(self, stack):             # 镜像：left/right 全互换
        if not stack: return
        node = stack[-1]
        if node.left:
            node = node.left
            while node:
                stack.append(node); node = node.right
        else:
            node = stack.pop()
            while stack and stack[-1].left is node:
                node = stack.pop()

    def is_lower_closer(self, lower, upper, target):
        if not lower: return False
        if not upper: return True
        return target - lower[-1].val < upper[-1].val - target
```

**复杂度**: **O(k + logn)**（定位 O(logn)，取 k 个各均摊 O(1)）。Strong Hire 标准就是找 1 个点和 k 个点都答出且 k 个点用 O(k+logn) 完成。

- 把这个写完后「iterator 再也不会有问题」，最难的做法，务必练熟。


#### 📌 第4章 核心要点 (must-remember)

- 无脑用分治：二叉树 99% 的题都能用 DFS / 分治解决。拿到任何二叉树题，先想「整棵树结果 = 左子树结果 + 右子树结果 + 根处理」三者的联系（破枪式）。
- 分治本质 = 后序遍历：先处理左右儿子、再处理根（先左右后根）。
- DFS = 回溯（严格等号）；回溯就是「撤销刚才的尝试、回到原状态再试别的」（path.append → 递归 → path.pop）。递归/非递归只是实现方式，不是算法。DP ≠ DFS。
- 高度恒用 O(h)：二叉树 / BST 最坏 O(n)、最好 O(logn)，只有 Balanced BST 保证 O(logn)。思考时一律假设它是极端的一条链。
- 消灭全局变量：把「打擂台 / last_node」等全局状态塞进 return value（ResultType / 多元组）。全局变量 → 函数调两次就出错、不可重入、面试扣印象分。
- LCA 心法：扩展 return value 含义为「碰到 LCA/A/B 就 return，优先级 LCA > A/B > None」；左右皆非空 ⇒ root 劈腿。用 is（比内存地址/reference），不用 ==（比值、可被 __eq__ 重载）。三个版本（有 parent / 无 parent / 不保证存在加 has_a has_b）都要练。
- BST 性质：中序遍历是「不下降」序列（左根右）。中序非不下降 ⇒ 一定不是 BST（逆否真）；中序不下降 ⇏ 是 BST（反例 1/1\1）。
- 非递归中序迭代器是 BST 题的基准模板（必背）：stack 存「根到当前点的路径」、栈顶=当前点；next 挪点 = 有右子树则右子树一路向左，无右子树则弹到第一个左拐的祖先。对任意二叉树都适用，n 次调用总 O(n)（每点进出栈各一次，均摊 O(1)）。
- 遍历/迭代分析法：和数据结构（stack）打交道时，看「每个节点进/出该结构各几次」来算总复杂度，别被单次的内层循环误导（蓄力均摊）。
- 镜像技巧：把中序迭代器所有 left/right 互换即得「往小走」的迭代器，用于 Closest BST Value II 双向扩展（O(k+logn)）。
- 代码风格 = 少 bug：bug 通常源于风格差。好命名（别用 helper）、避免全局变量、避免覆盖内置名（sum）、注意字符串拼接低效（链状树会退化 O(n²)）。
- online vs offline：online = 随问随答、查询不可预知（多为数据结构题）；offline = 一次性给全部查询统一处理（多数算法题、MapReduce 属此类，数据是死的）。LCA 多查询的高级解法（线段树/Tarjan「太监」离线算法）面试不考（带名字的都不考）。
- 自学补充：Morris 算法（O(1) 额外空间前序遍历）、非递归实现前/中/后序遍历、BST 增删查改（Search Range / Insert / Remove Node）、Java 的 TreeMap/TreeSet（即 Balanced BST = 红黑树 Red-Black Tree，面试可直接用、不用手写其 200+ 行实现，C++ 对应 map/set，Python 没有内置）。


---

### 第5章 · 两根指针 Two Pointers — Video 5

*双指针 = 用两个下标在数组/字符串上移动；相向(两头往中间)、同向(一前一后)、背向(中间往两头)三类，时间几乎都是 O(n)。本课重点：相向双指针的 Two Sum 大类 + Partition 大类，外加同向双指针的 Move Zeroes。*


#### 🎯 THEME · 三种双指针 + 适用场景

- 相向双指针 (opposite)：两根指针一头一尾，向中间靠拢直到相遇。一共 n 个位置、两头加起来走 n 步，故 O(n)。代表：Reverse 类、Two Sum 类、Partition 类。
- 同向双指针 (same direction)：一前一后，前指针走过头为止。子类：滑动窗口 Sliding Window、快慢指针 Fast & Slow (链表判环/相交)。时间 O(n)。
- 背向双指针 (back to back)：从中间往两边扩。前面课已讲过：Longest Palindromic Substring 的中心线枚举、Find K Closest Elements。
- 何时想到双指针：暴力是 O(n²)/O(n log n) 想优化到 O(n)，或面试官直接要求 O(n)，极大概率就是双指针。归并排序里的 merge two sorted arrays、二分法本质上也算双指针。
- 双重循环为何还是 O(n)：复杂度看最内层循环主体的执行次数，与有几重循环无关。内层的 start+=1 / end-=1 因为 start 只增不减、被 start&lt;end 限制，最多累计执行 n 次 → 整体 O(n)。(独孤九剑·破鞭式)
- 其他 O(n) 算法：HashSet/HashMap 单次操作、Quick Select(均摊 n + n/2 + n/4 + … ≈ 2n)、单调栈、单调队列。注意讨论数据结构要说"单次操作"复杂度而非"操作 n 次"。
- 四个复杂度维度：时间、空间、编程复杂度(写起来简不简单)、思维复杂度(想起来难不难)。
- 关键名词：in place / constant space / O(1) memory / no extra memory 都指"无额外空间耗费"。


#### Q · Valid Palindrome (LintCode 415, Easy — Reverse 类)

**题目**: 验证字符串是否为回文串，忽略大小写、只看字母和数字字符。

**思路**: 相向双指针。left=0, right=n-1，外层 `while left<right`；内层各用一个 while 跳过非字母数字字符(跳的时候也要 `left<right` 保护)；比较两端字符(转小写)，不等 return False，相等则双双内移。Python 一行写法 `s[::-1]==s` 时间 O(n) 但额外空间 O(n)；双指针是 in place、空间 O(1)。

```python
def isPalindrome(self, s):
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if left < right:
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1
    return True
```

**复杂度**: 时间 O(n) / 空间 O(1)。

- 三处 left&lt;right 判断都不能省——内层 while 跳字符时可能越过 right，比较前还要再判一次。链表题同理：每次访问节点前都要判空/越界。
- 双指针只读不改，无需新建字符串，故 in place。


#### Q · Valid Palindrome II (LintCode 891, Medium — Follow up)

**题目**: 最多删掉一个字符，问能否变成回文串。

**思路**: 抽出公共函数 `findDifference(s, left, right)`，从两端往中间走，返回第一对不相等的位置 (l, r)；若一路走到 l>=r 说明本身已是回文，return True。否则在不等处尝试两种删法：删左边(检查 s[l+1..r])或删右边(检查 s[l..r-1])，二者满足其一即可。复用同一双指针函数避免重复代码。

```python
def validPalindrome(self, s):
    left, right = self.findDifference(s, 0, len(s) - 1)
    if left >= right:
        return True
    return self.isPalindrome(s, left + 1, right) or \
           self.isPalindrome(s, left, right - 1)

def findDifference(self, s, left, right):
    while left < right:
        if s[left] != s[right]:
            return left, right
        left += 1
        right -= 1
    return left, right

def isPalindrome(self, s, left, right):
    l, r = self.findDifference(s, left, right)
    return l >= r
```

**复杂度**: 时间 O(n) / 空间 O(1)。

- 这本质是一道证明题(为何只需试删左/删右两种)，证明见随课教程 algorithm/390。
- 令狐冲提到可进一步把 isPalindrome 也省掉：让 findDifference 多返回一个 isPalindrome 布尔(第三返回值)，但可读性变差，取舍看个人。


#### Q · Two Sum — Data Structure Design (online algorithm) (LintCode 607, Easy)

**题目**: 设计数据结构，支持 `add(number)` 和 `find(value)`(是否存在两数之和等于 value)。这是 online algorithm：两个接口任意次调用、不知谁多谁少。

**思路**: 用 HashMap (counter, 即 dict 记每个数出现次数) 最优。add 是 O(1)；find 遍历所有 key，对每个 num 查 value-num 是否存在；若 num*2==value 需 counter[num]>1(所以用 HashMap 计数而非 HashSet，处理 2+2=4 这种)。对比双指针做法：要么 find 时排序(O(n log n))，要么维持有序数组但插入要 O(n)(整体后移)——链表插入 O(1) 但不支持 index access 无法二分。结论：online 且要最优 → HashMap 胜。

```python
class TwoSum:
    def __init__(self):
        self.counter = {}

    def add(self, number):          # O(1)
        self.counter[number] = self.counter.get(number, 0) + 1

    def find(self, value):          # O(n)
        for num in self.counter:
            target = value - num
            if target != num and target in self.counter:
                return True
            if target == num and self.counter[num] > 1:
                return True
        return False
```

**复杂度**: add O(1) / find O(n)，空间 O(n)。

- 大坑：把数插入有序数组保持有序不是 O(log n)！二分找位置后，后面元素整体后移仍是 O(n)。链表能 O(1) 插入但无法二分(不支持 index access)。所以双指针在 online 场景拼不过 HashMap。
- 普通(非 online)Two Sum：若数组已排序 → 双指针 O(n)；若未排序还要最优 → HashMap，一边放数一边查 target-a 是否已在表中，O(n)。


#### Q · Two Sum — Input array is sorted (LintCode 608, Medium)

**题目**: 数组已排序，找两个数之和等于 target，返回下标。

**思路**: 经典相向双指针。left/right 从两端，sum 小了 left++，sum 大了 right--，相等即得。建立在**已排序**基础上；若未排序得先 sort(n log n)。

```python
def twoSum(self, numbers, target):
    left, right = 0, len(numbers) - 1
    while left < right:
        s = numbers[left] + numbers[right]
        if s == target:
            return [left + 1, right + 1]
        elif s < target:
            left += 1
        else:
            right -= 1
    return [-1, -1]
```

**复杂度**: 排序好则 O(n) / O(1)；否则 O(n log n)。

- 这是双指针的"鼻祖题"。后续所有 Two Sum 变体都是它 + 小改动。


#### Q · Two Sum — Unique pairs (LintCode 587, Medium)

**题目**: 排序后求和为 target 的**不重复**配对数量。

**思路**: 双指针。找到一对后两端继续内移，并用两个 while 跳过所有与当前相同的数(去重)。另一种等价做法：每次和 last_pair 比，重复就不计。

```python
def twoSum6(self, nums, target):
    nums.sort()
    left, right = 0, len(nums) - 1
    count = 0
    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            count += 1
            left += 1
            right -= 1
            while left < right and nums[left] == nums[left - 1]:
                left += 1
            while left < right and nums[right] == nums[right + 1]:
                right -= 1
        elif s < target:
            left += 1
        else:
            right -= 1
    return count
```

**复杂度**: 排序 O(n log n) + 扫描 O(n) = O(n log n) / O(1)。

- 跳重的两个 while 一定要带 left&lt;right 保护，否则越界 bug。
- last_pair 写法代码更短(少两个 while)、更不易写错，但本质一样。
- 问：能否先去重再做？ 不行。比如 [1,2,2,3] target=4，有 2+2 和 1+3 两组；去重成 [1,2,3] 就丢了 2+2。除非先单独判断 target/2 是否出现≥2次。
- 用 set(nums) 一句话去重是 Python 便利之处(否则要手动循环进 HashSet 再取出)。


#### Q · 3Sum (LintCode 57, Medium) → 见 Algo.html 已有 3sum 注

**题目**: 找出所有和为 0 的不重复三元组。

**思路**: **降维打击**——三元组移项变两元组：A+B+C=0 ⟹ B+C=-A。先排序，外层 for 枚举较小的 A(numbers[i])，在 [i+1, n-1] 区间做 Two Sum 找 b+c=-a。**去重关键**：当 `i>0 and num[i]==num[i-1]` 时 continue(以同一开头的三元组前面已算全)；内层 Two Sum 用跳重 while 去重。

```python
def threeSum(self, numbers):
    numbers.sort()
    results = []
    n = len(numbers)
    for i in range(n):
        if i > 0 and numbers[i] == numbers[i - 1]:
            continue
        self.findTwoSum(numbers, i + 1, n - 1, -numbers[i], results)
    return results

def findTwoSum(self, nums, left, right, target, results):
    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            results.append([-target, nums[left], nums[right]])
            left += 1
            right -= 1
            while left < right and nums[left] == nums[left - 1]:
                left += 1
            while left < right and nums[right] == nums[right + 1]:
                right -= 1
        elif s < target:
            left += 1
        else:
            right -= 1
```

**复杂度**: 时间 O(n²)，外层 for + 内层 Two Sum；排序 O(n log n) 不再是瓶颈。空间 O(1)(不计输出)。

- 枚举 A(最小)就往右找，枚举 C(最大)就往左找；不要枚举中间的 B。
- 不 sort 就没法用双指针，也无法保证元素大小关系做去重。因为要 sort，HashMap 在此已无空间优势。
- coding style：把 results 作参数传入函数让其直接 append，不算全局变量(是责任链式参数传递)。比 return 新 list 再 extend 更省时省空间(避免合并循环)。全局只能有常量，绝不能有全局变量。


#### Q · Triangle Count (LintCode 382, Medium)

**题目**: 数组中选三个数组成三角形(任两边之和 > 第三边)，统计方案数。等价于：a≤b≤c 时只需 a+b>c。

**思路**: 排序后 for 枚举最大边 c=nums[i]，在 [0, i-1] 区间找两数之和 > nums[i]。当 nums[left]+nums[right] > target 时，[left, right-1] 内任何数配 right 都 > target，**一口气累加 right-left 个方案**，然后 right--；否则 left++。这是"批量累加"优化，避免一个个数(那样会是 n² log n)。

```python
def triangleCount(self, S):
    S.sort()
    ans = 0
    for i in range(2, len(S)):          # i 枚举最大边
        left, right = 0, i - 1
        while left < right:
            if S[left] + S[right] > S[i]:
                ans += right - left      # 一口气累加 right-left 个方案
                right -= 1
            else:
                left += 1
    return ans
```

**复杂度**: for O(n) × 双指针 O(n) = O(n²) / O(1)。

- 暴力 + 二分(找第一个 &lt; a+b 的位置)是 O(n² log n)，能过但面试官要 O(n²)。
- 核心优化策略：发现方案要一个个数很慢时，批量累加 (right-left)，别每次 +=1。
- 方案数到底 right-left 还是 +1：拿小例子下标数一遍即可确定(本课结论是 right-left)。
- 本题不要求去重(C(4,3) 各算各的)；若要算去重方案不好做(批量累加会引入重复)。


#### Q · Two Sum ≤ / ≥ target (计数) (LintCode 609 / 443, Medium)

**题目**: 统计和 ≤ target(或 ≥ target)的配对数。和 Triangle Count "其实是一道题"。

**思路**: 排序后双指针批量累加。求 ≤target：当 `nums[left]+nums[right]<=target` 时 [left+1, right] 配 left 都满足，累加 `right-left` 然后 left++，否则 right--。求 ≥target 对称：和 ≥target 时累加 right-left 后 right--，否则 left++。

```python
def twoSum5(self, nums, target):       # 和 <= target 的配对数
    nums.sort()
    left, right = 0, len(nums) - 1
    count = 0
    while left < right:
        if nums[left] + nums[right] <= target:
            count += right - left        # 批量累加
            left += 1
        else:
            right -= 1
    return count
```

**复杂度**: 排序 O(n log n) + 双指针 O(n)。

- Triangle Count / ≤target / ≥target 三题同一思想：做好一道，其余两道自然会。


#### Q · Two Sum — Closest to Target (LintCode 533, Medium) · Follow up: 3Sum Closest (LintCode 59)

**题目**: 找两数之和最接近 target，返回最小差值(的绝对值)。F家(FB)极高频，常一口气面好几个变体。

**思路**: 排序后双指针，每步都更新全局最小差 `min(diff, abs(sum-target))`；sum&lt;target 则 left++(往大调)，否则 right--。3Sum Closest 就再 for 枚举一个 A，对剩下做 Two Sum Closest(降维)。

```python
def twoSumClosest(self, nums, target):
    nums.sort()
    left, right = 0, len(nums) - 1
    diff = float('inf')
    while left < right:
        s = nums[left] + nums[right]
        diff = min(diff, abs(s - target))
        if s < target:
            left += 1
        else:
            right -= 1
    return diff
```

**复杂度**: Two Sum Closest O(n log n) / 3Sum Closest O(n²)。

- 核心心法：表面换汤不换药，只要抓住"O(n) + 两指针往中间挪，左挪一格或右挪一格"，整体方向就不会错。


#### Q · 4Sum / K Sum (LintCode 58 / 89) → 见 Algo.html 已有 4sum 注

**题目**: 4Sum 找所有和为 target 的四元组；K Sum 推广到 k 个数之和。

**思路**:
① **降维法**：for 枚举 A、B，剩下做 Two Sum 找 C+D=target-A-B，O(n³)。
② **折半法 (meet in the middle)**：枚举所有 A+B 的 pair 存入 HashMap(key=sum, value=list of pairs/下标)；再枚举 C+D，查 target-(C+D) 对应的 pairs，去掉下标重复且 C、D 下标更大的组合。当每个 sum 对应常数级 pair 时降到 **O(n²)**，最坏(同一 sum 有 n/2 个 pair)仍 O(n³)，但平均更好。
③ **K Sum 不在本课**：k 未知 → 退化成 DFS 深搜(相当于写不定层数的多重循环)，留到搜索章节。

```python
# 折半法核心思想 (4Sum)，假设 A<=B<C<D，存下标
sum_to_pairs = {}                       # key=a+b, value=[(i,j), ...]
for i in range(n):
    for j in range(i + 1, n):
        sum_to_pairs.setdefault(nums[i] + nums[j], []).append((i, j))
for k in range(n):
    for l in range(k + 1, n):
        need = target - nums[k] - nums[l]
        for (i, j) in sum_to_pairs.get(need, []):
            if j < k:                    # 下标不重叠，保证 i<j<k<l
                record(i, j, k, l)
```

**复杂度**: 降维法 O(n³)；折半法 平均 O(n²)、最坏 O(n³)。

- 折半法本质：把 for A,B 与 for C,D 从"嵌套"变成"平行"，靠 HashMap 的 sum 建立关系。同一 sum 的 pair 数是常数时才快。


#### Q · Partition Array (LintCode 31, Medium) → 见 Algo.html 已有 "Template: partition array"

**题目**: 给数组和 k，把 &lt;k 的放左边、≥k 的放右边，返回分界点(第一个 ≥k 的下标)。是快速排序的一个步骤。

**思路**: 相向双指针。left/right 从两端，`while left<=right`；左指针找到一个不该在左边的(≥k)停，右指针找到不该在右边的(&lt;k)停，swap，然后 left++、right--。结束时 left 指向右半部分第一个数。

```python
def partitionArray(self, nums, k):
    left, right = 0, len(nums) - 1
    while left <= right:                 # 注意是 <=
        while left <= right and nums[left] < k:
            left += 1
        while left <= right and nums[right] >= k:
            right -= 1
        if left <= right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
    return left
```

**复杂度**: 时间 O(n) / 空间 O(1)。

- 为什么 while left&lt;=right 而非 &lt;？ 用 &lt;= 时，相等位置也走一遍 swap+移动，使 left 最终能跨过中点、指向右半部分第一个数；用 &lt; 则 left==right 时不知该数属左属右，得在外面再加判断。partition 结果本身两种都对，差别在"分界点是否准确"。
- Python swap 一句话 a,b=b,a(底层有 temp 暂存)；C++/Java 要三句。
- in place 是这类题的硬约束——不许借新数组，所以必须 swap。


#### Q · Quick Sort 与 Quick Select (LintCode 5 Kth Largest, 461 Kth Smallest) → 见 Algo.html 已有 "Template: sort"

**题目**: 手写快排；Quick Select 求第 K 大/小(无序数组)。回国面试快排几乎必考。

**思路**: Quick Select = 简化版快排：partition 后只递归 K 所在的一侧。**与 Partition Array 唯一区别**：快排里 pivot 处比较用**严格 &lt; / >**(不带等号)，让等于 pivot 的数"既不属左也不属右"可来回丢，避免全相等数组退化(否则全是 1 时分不开 → O(n²))。

```python
def quickSort(self, nums, start, end):
    if start >= end:
        return
    left, right = start, end
    pivot = nums[(start + end) // 2]     # 取值，不取下标
    while left <= right:
        while left <= right and nums[left] < pivot:   # 严格 <，无等号
            left += 1
        while left <= right and nums[right] > pivot:  # 严格 >，无等号
            right -= 1
        if left <= right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
    self.quickSort(nums, start, right)
    self.quickSort(nums, left, end)
```

**复杂度**: 快排均摊 O(n log n)、最坏 O(n²)(极难构造)；Quick Select 均摊 O(n)(n+n/2+n/4+…≈2n)。空间 O(1) in place。

- 快排 vs Partition Array 比较符：partition 要求左&lt;k、右≥k(带等号)；快排 pivot 两侧都用严格不等，把"等于"留作机动可左可右，保证大致平分。
- 快排实测比归并快：因为 in place，归并要额外腾挪空间(开/关空间也耗时)。


#### Q · Partition 相关变体 (奇偶分 / 正负交替 / 大小写)

**题目**: ① Partition Array by Odd and Even(奇左偶右, LintCode 373)；② Interleaving Positive and Negative Numbers(正负交替, LintCode 144)；③ Sort Letters by Case(小写左大写右, LintCode 49)。

**思路**: 都是 partition 模板换判断条件。正负交替：先 partition 分出正/负，再按位置交替穿插。共同硬约束都是 **in place**——所以必须 swap，不能借新数组。

```text
# 模板复用：仅把"该在左侧的条件"替换即可
# 奇偶：nums[left] % 2 == 1 留左；偶数 swap 到右
# 大小写：s[left].islower() 留左；大写 swap 到右
```

**复杂度**: O(n) / O(1)。

- 记住一句：要在原数组上分区 → 必有 swap → partition 是天然的两头 swap 工具。


#### Q · Sort Colors (分成三个部分) (LintCode 148, Medium)

**题目**: 数组只含 0/1/2，in place 排序，不许用 counting sort。

**思路**: **三指针(荷兰国旗)一趟扫**。定义：left 左侧全是 0、right 右侧全是 2、中间是 1。用 i 遍历：`nums[i]==0` 与 left swap 并 left++,i++；`==2` 与 right swap 并 right--(i 不动，因换回来的数还要再判)；`==1` 则 i++。循环条件 `i<=right`。

```python
def sortColors(self, nums):
    left, i, right = 0, 0, len(nums) - 1
    while i <= right:
        if nums[i] == 0:
            nums[i], nums[left] = nums[left], nums[i]
            left += 1
            i += 1                       # 左边换来的只可能是 0 或 1，可安全 i++
        elif nums[i] == 2:
            nums[i], nums[right] = nums[right], nums[i]
            right -= 1                    # i 不动！换回来的数还没判
        else:
            i += 1
```

**复杂度**: 一趟扫 O(n) / O(1)，one pass。

- 关键陷阱：换 0 后 i++(因左边只会换来 0/1)；换 2 后 i 不动(右边换回的数可能是 0/1/2 还得重判)。循环用 i&lt;=right 不是 i&lt;n。
- 另两种做法：counting sort(数个数再重盖，被题目禁)；partition 两次(先分 0 与 12，再分 1 与 2)，也 O(n) 但两趟。
- 排序四维度：时间、空间(额外)、稳定性、是否基于比较。Quick/Heap sort 不稳定；插入/选择/冒泡稳定。基于比较的排序理论下界 O(n log n)；counting/bucket/radix sort 不基于比较可达 O(n)。


#### Q · Rainbow Sort / Sort Colors II (LintCode 143, Medium)

**题目**: 数组含 1..k 共 k 种颜色，in place 排序，不许 counting sort。

**思路**: **快排 + 归并思想结合**。先猜复杂度：k=1→O(1)、k=2→partition O(n)、k=3→O(n)、k=n→比较排序下界 O(n log n)，通项即 **O(n log k)**。做法：对颜色范围二分(不是对下标)，每次 partition 把 ≤mid 色放左、>mid 色放右(一趟 O(n))，再递归两侧 + 各自颜色子范围。颜色范围 k→k/2→k/4 共 log k 层，每层 O(n)。

```python
def sortColors2(self, colors, k):
    self.rainbowSort(colors, 0, len(colors) - 1, 1, k)

def rainbowSort(self, colors, index_l, index_r, color_l, color_r):
    if color_l == color_r or index_l >= index_r:
        return
    mid = (color_l + color_r) // 2       # 颜色中点(偏左)
    left, right = index_l, index_r
    while left <= right:                  # partition: <=mid 在左, >mid 在右
        while left <= right and colors[left] <= mid:
            left += 1
        while left <= right and colors[right] > mid:
            right -= 1
        if left <= right:
            colors[left], colors[right] = colors[right], colors[left]
            left += 1
            right -= 1
    # 下标范围像快排在变，颜色范围像归并在二分
    self.rainbowSort(colors, index_l, right, color_l, mid)
    self.rainbowSort(colors, left, index_r, mid + 1, color_r)
```

**复杂度**: 时间 O(n log k) / 空间 O(log k) 递归栈。

- 两个角度证 O(n log k)：① 每层加起来 O(n)，共 log k 层；② 每个数参与 log k 次 partition，每次 O(1) 贡献，n 个数共 n log k。
- 下标范围(index_l/index_r)的变化像快排；颜色范围(color_l/color_r)的二分像归并取中点。两者结合是本题精髓。
- 朴素做法"逐色 partition"(1 与其余分开,再 2 与其余…)是 O(k·n) 较慢。


#### Q · Move Zeroes (LintCode 539, Easy — 同向双指针) → 见 Algo.html 已有 "Template: remove zero"

**题目**: 把所有 0 移到数组末尾，**保持非零元素相对顺序不变**，要求**写操作(修改次数)最少**。

**思路**: 同向双指针。慢指针 left 指向"已放好的非零段末尾的下一位"，快指针遍历全部数；遇非零就**覆盖**(赋值)到 left 处而非 swap，left++。最后把 left..end 全填 0。覆盖而非交换 → 写次数最少。

```python
def moveZeroes(self, nums):
    left = 0
    for right in range(len(nums)):
        if nums[right] != 0:
            if left != right:           # 仅在不同位才写，进一步省写
                nums[left] = nums[right]  # 覆盖，不 swap
            left += 1
    while left < len(nums):              # 末尾补 0
        nums[left] = 0
        left += 1
```

**复杂度**: 时间 O(n) / 空间 O(1)。写次数最优。

- 核心坑(面试官真问的)：用 swap 在 [0,1,0,2,3] 上会写 6 次(每次交换写 2 个)；用覆盖 + 末尾补 0 只写 5 次。原因：swap 会把 0 换回前面又被后面覆盖，浪费修改。读快写慢(设想 numbers 是文件)时差别显著。
- 若不要求相对顺序，只求写最少 → 用 partition(0 与非 0 分开)，例中只需 4 次修改(换两对)，时空与交换次数都最优。
- 要求相对顺序 → 只能同向双指针，时空最优但交换次数非最优(覆盖法把它也降到最优)。


#### 📌 第5章 核心要点 (must-remember)

- 三类双指针：相向(两头→中间, Two Sum/Partition/Reverse)、同向(一前一后, 滑窗/快慢指针/Move Zeroes)、背向(中间→两头, 回文中心线/K Closest)。几乎都 O(n)。
- 复杂度心法(破鞭式)：时间复杂度 = 最内层循环主体执行次数，与循环重数无关。双重循环里 left/right 单向移动、被 left&lt;right 限制，累计 O(n)。
- Two Sum 全家桶：已排序→双指针 O(n)；未排序要最优→HashMap；online→HashMap(插入有序数组是 O(n) 不是 log n！)。会了 Two Sum + 3Sum，其余变体都是小改。
- 降维打击：3Sum/4Sum/3Sum Closest = for 枚举若干个，剩下做 Two Sum。K Sum 因 k 未知退化为 DFS(留搜索章)。
- 批量累加优化：Triangle Count / Two Sum ≤≥ 计数，满足条件时一口气累加 (right-left) 个方案，别 +=1。这三题本质同一道。
- 去重套路：排序后跳过相邻相同值(while 跳重 或 last_pair 比较)；外层 for 用 i>0 and nums[i]==nums[i-1]: continue。先去重再做会丢解(如 2+2)，慎用。
- Partition 模板：while left&lt;=right(用 &lt;= 让 left 落到右半第一个)；左找该右移的、右找该左移的、swap、双移。in place 题必用 swap。
- Partition Array vs 快排：前者带等号分界(左&lt;k,右≥k)；快排两侧严格不等(等于 pivot 的数可来回丢)防全相等退化。Quick Select 均摊 O(n)；快排均摊 n log n、最坏 n²。
- 三指针荷兰国旗(Sort Colors)：换 0 后 i++，换 2 后 i 不动，循环 i&lt;=right，一趟 O(n)。
- Rainbow Sort O(n log k)：对颜色范围二分(归并味)+ 每层 partition(快排味)，log k 层每层 O(n)。
- 排序四维度：时间/额外空间/稳定性/是否基于比较。基于比较下界 O(n log n)；counting/bucket/radix 不比较可 O(n)。快排/堆排不稳定，插入/选择/冒泡稳定。
- Move Zeroes 写最少：保序→同向双指针覆盖法(不 swap)+末尾补 0；不保序→partition。面试问的是"写操作次数"，不是时间复杂度。
- coding style：results 作参数传入直接改 ≠ 全局变量(责任链式)，比 return+extend 省时空；全局只能有常量，绝不能有全局变量。


---

### 第6章 · 隐式图DFS：组合与排列 — Video 6

*找「所有方案」基本就是 DFS：方案=路径=图中节点的排列组合；组合 O(2ⁿ)、排列 O(n!)，用递归三要素 + 回溯模板统一解。*


#### 🎯 THEME · 什么时候用DFS / 组合O(2ⁿ) vs 排列O(n!) / 递归三要素 / 回溯

- 隐式图 (Implicit Graph)：题目不直接告诉你「点/边/路径」，需要自己分析。二叉树也是图，但本章讲更一般的「走来走去可能绕回来」的图上 DFS。
- 独孤九剑·破索式：碰到让你「找所有方案」的题，基本可确定是 DFS。除二叉树外 90% 的 DFS 题，要么是排列，要么是组合。
- 方案 = 路径 = 图中节点的排列组合。「找所有满足条件的方案」= 找图中所有满足条件的路径，一条路径就是一个方案。
- 组合 (Combination)：元素顺序无关（{1,2,3}={3,2,1}）；个数 ~ 2ⁿ（子集数）。排列 (Permutation)：顺序相关（123≠321）；个数 ~ n!（阶乘）。这就是「指数级别，只能用 DFS 解决」的那类问题。
- 子集 ↔ 路径建图：点=集合中的元素；边=元素间的有向边，小指向大（1→2,1→3,1→4，2→3,2→4，3→4）。有向是为避免选出 12 与 21 这种重复集合（选了2不能回头选1）。路径=子集=任意点出发到任意点结束的一条路径。
- 全排列 ↔ 路径建图：点=每个数；边=任意两点间都有连边、且为无向边（2 后面也能选 1）。唯一限制是同一点不能经过两次。路径=排列=从任意点出发到任意点结束、经过每个点一次且仅一次的路径（类比 TSP / 哈密尔顿回路 — NP 问题；对比七桥/欧拉回路是走遍所有「边」、是 P 问题）。
- BFS vs DFS 找所有方案：把「找路径」转成「找点」（一条路径当作一个点）就能用 BFS。子集树有两种画法：(a) 空集出发逐个 append（多叉树/不规则）；(b) 逐层决定第 i 个数「取 / 不取」（规则二叉树，叶子=2ⁿ 个方案）。
- 时间复杂度：BFS 与 DFS 都要遍历整棵树所有节点，时间复杂度相同（子集树 1+2+4+8…=2ⁿ⁺¹=O(2ⁿ)）。差别在空间：DFS 只存一条根到叶的路径 = O(树高) = O(n)；BFS 要同时存相邻两层 = O(2ⁿ⁻¹+2ⁿ)=O(2ⁿ)。
- 选 DFS 的判据：DFS 空间取决于深度，BFS 空间取决于宽度。排列/组合类「深度浅、宽度宽」→ 时间一样、空间 DFS 更优 → 用 DFS。能用 BFS（最短路/分层/连通块）则优先 BFS。


#### 🎯 THEME · 递归三要素 & 回溯本质

- Recursion = 函数自己调用自己，是一种代码实现方式（不算严格意义的算法）。本质：当多重循环层数不确定时，一个更优雅地实现多重循环的方式（像「剥洋葱」，n 层每层剥一层，pass 长度==n 时记录方案）。
- 递归三要素：① 递归的定义（函数语义/参数含义）② 递归的拆解（当前层枚举选谁，递归处理子问题）③ 递归的出口（base case，记录/拷贝方案）。
- 回溯 (Backtracking)：走下去前 mark/append，子树搜完后撤销（unmark/pop），回到上一层再选别的路径。类比「先回到单身再找下一个」——不撤销会把 1 带进 2 的分支变成 12。
- 找点 vs 找路径，是否需要回溯的核心区别：找所有点（连通块，如 Number of Islands）一个点 mark 过就不再 unmark，无显式回溯；找所有路径（排列等）同一点会出现在不同路径中，mark 后必须 unmark 回来，必须回溯。口诀：找所有 path/排列的题都要回溯。
- 任何 DFS 其实都有回溯：即使没写 visit 回退，递归参数 (x,y) 也由操作系统的栈帮你压栈/弹栈自动还原 —— 不存在「不带参数」的 DFS，参数承载了「规模不断变小」。
- 通用 DFS 时间复杂度公式：O(答案个数 × 构造每个答案的时间)。组合：O(2ⁿ × n)；排列：O(n! × n)；答案个数算不准时（如 N 皇后）用变量 S → O(S × n)。
- Deep copy 必须做：递归出口处要把当前 combination/path 拷贝一份再 append 到 results。否则 results 里存的都是同一个 list 的内存地址，最后全被改空/相同。Python 用 list(combination) 即生成新 list。
- 递归会 StackOverflow 吗？ 排列组合类 n 很小（20~100），深度不深，不会爆栈，面试官允许用递归。嵌入式编程因芯片内存小才禁递归。


#### Q · Combination Sum (LintCode #135, Medium)

**题目**: 给一个候选数组 candidates 和目标 target，找出所有和为 target 的组合。**同一个数可被取多次**；数组可能有**重复元素**；结果不能有重复组合。

**思路**: 在 Subset 模板上加两处变化 → 见 Algo.html 已有 "Template: SubSet & combination" (dfs)。① **限制和**：加 target 参数，每选一个数就 target -= 该数，target==0 即一个解。② **一个数可重复取**：下一层递归仍从 `index`（i）开始而非 i+1。③ **去重**：先排序，重复数靠 `i>startIndex 且 nums[i]==nums[i-1]` 跳过。

```python
def combinationSum(self, candidates, target):
    candidates = sorted(set(candidates))   # 排序 + 去重，Python 一句搞定
    results = []
    self.dfs(candidates, target, 0, [], results)
    return results

def dfs(self, candidates, target, start, combination, results):
    if target == 0:                        # 递归出口：找到一个解
        results.append(list(combination))  # deep copy！
        return
    for i in range(start, len(candidates)):
        if candidates[i] > target:         # 剪枝：已排序，超了后面更超
            break
        # 拆解：选 candidates[i]
        combination.append(candidates[i])
        # 注意传 i 而非 i+1 —— 同一个数可再次选用
        self.dfs(candidates, target - candidates[i], i, combination, results)
        combination.pop()                  # 回溯：撤销刚加入的数
```

**复杂度**: time O(答案个数 × n)（与 2ⁿ 相关）；space O(n) 递归深度。

- 「减 target」比「累加 sum」好：少一个参数；累加需额外参数或每次 sum(combination)（O(n) 更慢）。
- 剪枝可写在循环里 (if candidates[i]&lt;=target) 或写在出口处 (if target&lt;0: return)，看个人习惯，作者爱写在出口。
- 对 list 用 append/pop（O(1)） 做回溯，别用「拼新 list」（O(n) 重新构造，不划算）。


#### Q · String Permutation II (LintCode #10, Medium)

**题目**: 给一个可能含**重复字符**的字符串（如 "abb"），求所有不重复的全排列。「字母换数字，换汤不换药」—— 就是带去重的 Permutation。

**思路**: 排列模板（用 visited 数组）→ 见 Algo.html 已有 "Permutation"。去重核心是「**选代表**」：相同字符 b1,b2 必须按下标顺序出列（先用 b1 再用 b2），从源头避免重复，而不是先生成再丢哈希表去重。**排列 vs 组合最大区别**：排列要用 `visited` 哈希集/布尔数组标记「点用过没」；组合用递增 index。

```python
def stringPermutation2(self, str):
    chars = sorted(list(str))              # 必须先排序，让相同字符挨在一起
    visited = [False] * len(chars)
    results = []
    self.dfs(chars, visited, [], results)
    return results

def dfs(self, chars, visited, permutation, results):
    if len(permutation) == len(chars):
        results.append(''.join(permutation))   # 拼成新字符串，自带 deep copy
        return
    for i in range(len(chars)):
        # 作者风格：if 不合法 continue（避免主体代码多缩进、且条件可并列）
        if visited[i]:
            continue
        # 去重：前一个相同字符没被用过 → 说明跳过它了，重复，跳过
        if i > 0 and chars[i] == chars[i - 1] and not visited[i - 1]:
            continue
        visited[i] = True
        permutation.append(chars[i])
        self.dfs(chars, visited, permutation, results)
        permutation.pop()                  # 回溯
        visited[i] = False                 # 找路径：必须把点标记回来
```

**复杂度**: time O(答案个数 × n)（与 n! 相关）；space O(n)。

- 去重判据 i>0 and chars[i]==chars[i-1] and not visited[i-1]：只看「前一个相同字符是否选过」，没选过就说明跳过它先选了后面的，是重复 → continue。
- Coding style：用 if 不合法: continue 串联多个非法条件而非层层嵌套 if，缩进少、可读性高、不易出 bug。作者强调 style 直接影响 bug 率。
- 排列必须有 visited；组合（子集）不需要，用 startIndex 即可。


#### Q · k Sum II (LintCode #90, Medium)

**题目**: 从 n 个数中找出所有「恰好 **k** 个数、且和 = target」的组合。数组无重复，每个数只能用一次。

**思路**: Combination Sum 的简化+加限制版。① 一个数只用一次 → 下一层 index 用 **i+1**。② 多一个「个数 k」限制 → 加参数 k，每选一个数 k-=1，像 target 一样递减。出口：**k==0 且 target==0** 同时满足才记录。

```python
def kSumII(self, A, k, target):
    A = sorted(A)
    results = []
    self.dfs(A, k, target, 0, [], results)
    return results

def dfs(self, A, k, target, start, subset, results):
    if k == 0 and target == 0:             # 个数够 & 和够
        results.append(list(subset))
        return
    if k == 0 or target <= 0:               # 剪枝：数选完了 或 和已不够
        return
    for i in range(start, len(A)):
        subset.append(A[i])
        self.dfs(A, k - 1, target - A[i], i + 1, subset, results)  # i+1：每数一次
        subset.pop()
```

**复杂度**: time O(C(n,k) × k)；space O(k) 递归深度。

- 「加参数 + 让参数随递归递减」是给 DFS 加约束的通用套路（target、k 都是）。
- 两种建树画法对比（重要概念）：(a) for 循环找下一个节点 = 多叉树；(b) 每层决定「第 index 个数取 / 不取」= 二叉树。二叉树写法：不取时 dfs(index+1, ...) 啥都不变；取时 k-1, target-A[index], index+1。k、target 利用递归栈自动回溯；one_list 仍需 append/pop（为效率，O(1) 而非拼新 list 的 O(n)）。两种写法效率相同（都遍历所有方案）。
- 把 subset 作为参数传下去是「可变参数/局部变量」，不是全局变量；要修改的东西就大大方方写进参数，别偷偷用全局变量（多处误改、难追踪）。


#### Q · N Queens (LintCode #33；计数版 N Queens II #34, Medium/Hard)

**题目**: n×n 棋盘放 n 个皇后，使彼此不能攻击（同行/同列/同对角线均不可）。求所有摆法（II 只求方案总数）。

**思路**: 本质是**全排列的拓展**。用排列 cols=[2,4,1,3] 记录「第 r 行皇后放第 cols[r] 列」：排列天然保证**无横向**（每行一个）+ **无纵向**（每个列号只用一次）攻击。只需额外检测**斜向**。**斜线判据**：两皇后 (r1,c1)(r2,c2) 在同一斜线 ⟺ **行列之差相等**（↖↘方向 r-c 恒定）**或 行列之和相等**（↙↗方向 r+c 恒定）。

```python
def solveNQueens(self, n):
    results = []
    self.search(n, [], results)            # cols: 已放好的列号列表
    return results

def search(self, n, cols, results):
    row = len(cols)
    if row == n:                           # 出口：摆满 n 行
        results.append(self.drawBoard(cols, n))   # 单独函数画棋盘
        return
    for col in range(n):                   # 当前行尝试每一列
        if not self.isValid(cols, row, col):
            continue                       # 逻辑判断单独抽成 isValid
        cols.append(col)
        self.search(n, cols, results)
        cols.pop()                         # 回溯

def isValid(self, cols, row, col):
    for r, c in enumerate(cols):           # 已放的每个皇后
        if c == col:                  return False   # 同列
        if r - c == row - col:        return False   # ↖↘ 同斜线（差相等）
        if r + c == row + col:        return False   # ↙↗ 同斜线（和相等）
    return True
```

**复杂度**: time O(S × n²)，S=答案个数（远小于 n!，难用公式精算 → 用 S 表示）；优化后 isValid 用三个 hash set 可降到 O(S × n)。space O(n)。

- 实现技巧：把复杂判断逻辑抽成 isValid()、把构造输出抽成 drawBoard()，主递归保持清爽。这是 DFS 类题的一大实现技巧。
- O(n²)→O(n) 优化但实测不一定更快：用 3 个 hash set（列、行列和、行列差）使 isValid 变 O(1)。但时间复杂度系数变高——每步 6 次 set 操作、且字符串/哈希计算各带常数 —— 实际运行可能更慢。面试两种都能过，写对最重要。
- enumerate(cols) 同时取下标(行号)与值(列号)；优先级提醒：先看会不会爆栈，再看时间复杂度，空间复杂度优先级最低。


#### Q · Letter Combinations of a Phone Number (LintCode #425, Medium)

**题目**: 手机九宫格，给数字串（如 "23"），2→abc、3→def…，输出所有字母组合（3×3=9 种）。这题需要自己**构图**。

**思路**: 第 1 层=数字 2 的所有字母(a/b/c)，连第 2 层=数字 3 的所有字母(d/e/f)…求一条从上走到下的路径。DFS（深度不深，~3ⁿ，n≤10）。键盘映射用**全局常量**（大写命名）存哈希表。

```python
KEYBOARD = {                               # 全局常量：大写、写在函数外（coding style 加分项）
    '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
    '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz',
}

def letterCombinations(self, digits):
    if not digits:
        return []
    results = []
    self.dfs(digits, 0, [], results)       # 传 chars 列表而非字符串拼接
    return results

def dfs(self, digits, index, chars, results):
    if index == len(digits):               # 出口
        results.append(''.join(chars))     # join 一次，自带 copy
        return
    for letter in KEYBOARD[digits[index]]:
        chars.append(letter)               # append/pop O(1)，比 string+letter 的 O(n) 快
        self.dfs(digits, index + 1, chars, results)
        chars.pop()                        # 回溯
```

**复杂度**: time O(4ⁿ × n)（每位最多 4 字母）；space O(n)。

- 字符串拼接慢：直接 string + letter 是 O(n)（生成新串）；改传 chars 列表用 append/pop（O(1)），最后 join，效率更高。Word/字符串 DFS 通用技巧。
- 全局常量 vs 全局变量：常量大写、写函数外，给面试官展示「你懂常量概念」是加分项；全局变量不能用（多处误改、隐蔽出 bug）。
- BFS 也能做此题（既可 BFS 又可 DFS 时一般选 BFS；但本题空间角度 DFS 更优，深度浅）。


#### Q · Phone Number — Follow up：限定单词在词典中 (面试常考；引出 Trie / 前缀哈希)

**题目**: 上题 Follow up —— 输入法不该把无意义组合都列出。若给一个词典 Dictionary，要求组成的单词都在词典里（如拼音里没有 "ad" 开头的），如何**剪枝优化**？

**思路**: 需要快速判断「有没有以某前缀 prefix 开头的单词」。两种数据结构：① **Trie（字典树/前缀树）**，提供 `startsWith` 和 `add`。② **前缀哈希集 Prefix Set**（更简单）：把每个单词的所有前缀都丢进 hash set，搜索时若当前前缀不在集合里 → return（剪枝）。

```python
def build_prefix_set(words):
    prefix_set = set()
    for word in words:
        for i in range(len(word)):
            prefix_set.add(word[:i + 1])   # "hello"→ h,he,hel,hell,hello 全部入集
    return prefix_set

# 搜索中剪枝：
#   if prefix not in prefix_set: return       # 没这个前缀，没必要往下走
```

**复杂度**: Prefix Set 判断 O(L)（L=串长，算 hash）；Trie 判断 O(L) 但常数更小、更省空间。

- 面试评分：两问 DFS 都能写出 + 第二问用 Trie/Hash 无需提示 = Strong Hire；写完第一问、第二问有正确思路但没写完 = Hire/Weak Hire。
- 哈希集能完全替代 Trie（不会 Trie 也能做），只是 Trie 在某些情况快一点、更省内存（一个长度 L 的单词在 prefix set 里要存 L 份前缀）。


#### Q · Word Search II (LintCode #132, Hard)

**题目**: 给字符矩阵 board 和词典 words，找出词典中所有能在矩阵里（上下左右相邻、同一格不重复用）拼出的单词。「矩阵也是图」。

**思路**: **循环矩阵每个格子**作起点（而非循环单词——循环单词后仍要遍历矩阵，不划算），四方向 DFS。用 prefix_set 做前缀剪枝、word_set 判完整单词。找到完整单词后**不能 return**（一个单词可能是另一个单词的前缀），要继续搜。

```python
DIRECTIONS = [(0, 1), (0, -1), (1, 0), (-1, 0)]   # 常量

def wordSearchII(self, board, words):
    if not board or not board[0]:
        return []
    word_set   = set(words)
    prefix_set = set()
    for w in words:
        for i in range(len(w)):
            prefix_set.add(w[:i + 1])
    result = set()
    visited = set()
    for i in range(len(board)):
        for j in range(len(board[0])):
            visited.add((i, j))
            self.dfs(board, i, j, board[i][j],
                     word_set, prefix_set, visited, result)
            visited.remove((i, j))
    return list(result)

def dfs(self, board, x, y, word, word_set, prefix_set, visited, result):
    if word not in prefix_set:             # 前缀剪枝：不是任何单词的前缀就停
        return
    if word in word_set:
        result.add(word)                   # 记录但不 return —— 可能是更长单词前缀
    for dx, dy in DIRECTIONS:
        nx, ny = x + dx, y + dy
        if not self.inside(board, nx, ny):  continue   # 越界
        if (nx, ny) in visited:             continue   # 走过
        visited.add((nx, ny))
        self.dfs(board, nx, ny, word + board[nx][ny],
                 word_set, prefix_set, visited, result)
        visited.remove((nx, ny))           # 回溯：找路径，G 还会被 again/dog 复用
```

**复杂度**: time O(矩阵格数 × 4^L)，L=最长单词长度（前缀剪枝大幅降低实际开销）；space O(L + 词典前缀数)。

- 这是「找路径」DFS：必须回溯 visited（同一字母如 G 会被 dog / again 等不同单词复用）。对比连通块（找点）不回溯。
- 各种异常（越界 / 已访问）一律 continue；本题正式版用 Trie 替代 prefix_set 可进一步优化（主流班讲 Trie 应用）。
- 建图直觉：先猜「循环单词」但其实「循环矩阵格子」更优，省掉一层无谓循环。


#### Q · Word Ladder II (LintCode #121, Hard)

**题目**: 给 start、end 和词典，每次只改一个字母变成词典中的词，求 start→end 的**所有最短变换路径**（不只长度，要全部路径本身）。

**思路**: **BFS + DFS 双管齐下**。① **先 BFS**：从 **end 倒过来**对全图做 BFS，算出**每个点到 end 的最短距离** distance（无向图）。② **再 DFS**：从 start 正向 DFS，靠 distance 做**最优性剪枝**——只走「邻居距离 == 当前距离-1」的点（越走离 end 越近），到达 end 即一条最短路径。

```python
def findLadders(self, start, end, dict):
    dict = set(dict); dict.add(start); dict.add(end)
    distance = {}
    self.bfs(end, distance, dict)          # ① 从 end 倒着 BFS，求各点到 end 的距离
    results = []
    self.dfs(start, end, distance, dict, [start], results)  # ② 正向 DFS 找所有最短路
    return results

def bfs(self, start, distance, dict):      # 精简版 BFS（用 distance 当 visited）
    distance[start] = 0
    queue = collections.deque([start])
    while queue:
        word = queue.popleft()
        for next_word in self.get_next_words(word, dict):
            if next_word not in distance:
                distance[next_word] = distance[word] + 1
                queue.append(next_word)

def dfs(self, word, end, distance, dict, path, results):
    if word == end:
        results.append(list(path))         # 一条完整最短路径
        return
    for next_word in self.get_next_words(word, dict):
        # 最优性剪枝：必须离 end 越来越近（距离恰好 -1）
        if distance[next_word] != distance[word] - 1:
            continue
        path.append(next_word)
        self.dfs(next_word, end, distance, dict, path, results)
        path.pop()                         # 回溯
```

**复杂度**: 远优于裸 DFS/BFS；time ~ O(图规模 + 最短路径条数×长度)；space O(节点数)。

- 裸 DFS 不行：等于把所有路径都搜一遍再「打擂台」，找到更优解就清空之前的，大量无效搜索。即便加可行性剪枝 if len(path) >= best: return 仍很慢。
- 裸 BFS 不行：把「路径」当 BFS 的点（队列里存一条条 path 而非一个个点），正确但约一半搜索浪费——从 start 出发只保证「离 start 最近」，无法保证「离 end 最近」，会往远离 end 的方向乱走。
- 剪枝两类：可行性剪枝（剪掉不可能合法的分支）、最优性剪枝 / branch & bound（找最优解时剪掉不可能更优的分支）。本题用最优性剪枝。
- get_next_words 可优化：加 cache，或用 build index（把 "abc" 拆成 "%bc"/"a%c"/"ab%" 三个 pattern 做 key 建倒排索引，合并即邻居）。正则表达式没用——你本来就是逐位换字母。


#### 📌 第6章 核心要点 (must-remember)

- 判 DFS：找「所有方案」基本就是 DFS；除二叉树外 90% 是排列或组合。方案=路径=节点的排列组合，点/边/路径常需自己分析（隐式图）。
- 组合 vs 排列：组合顺序无关、O(2ⁿ)、用递增 startIndex；排列顺序相关、O(n!)、用 visited 标记。
- 通用复杂度公式：O(答案个数 × 构造每个答案的时间)。组合 2ⁿ·n、排列 n!·n、算不准用 S·n（N皇后）。
- 递归三要素：定义（参数语义）/ 拆解（枚举+递归子问题）/ 出口（base case + deep copy 记录）。
- 回溯：找路径必回溯（append→dfs→pop、mark→dfs→unmark）；找点（连通块）不需显式回溯。任何 DFS 参数都被系统栈自动回溯。
- 去重：先排序让相同元素相邻，「选代表」从源头避免重复——i>start && nums[i]==nums[i-1] &&（组合: 同层 / 排列: !visited[i-1]）→ continue。
- 加约束套路：加参数并随递归递减（target、k）；一个数可重用→传 i，只用一次→传 i+1。
- BFS vs DFS：时间相同；DFS 空间 O(深度)、BFS 空间 O(宽度)。排列组合深浅宽广 → DFS 更省空间。能 BFS（最短路/分层/连通块）优先 BFS。
- 性能细节：list/string 回溯用 append+pop（O(1)），别拼新对象（O(n)）；字符串结果用 chars 列表最后 join；deep copy 必做；键盘映射等用全局常量（大写），禁全局变量。
- 实现技巧：复杂判断抽成 isValid()、输出抽成 drawBoard()；用 if 非法: continue 串联条件而非嵌套；coding style 直接影响 bug 率与面试评分（coding interview 考的是 coding 不是 algorithm，算法对但写不出代码=100% 挂）。
- 剪枝：可行性剪枝 / 最优性剪枝(branch & bound)；Word Ladder II = 先 BFS 求距离 + 正向 DFS 最优性剪枝。
- 数据结构：前缀判断用 Trie 或 prefix hash set；矩阵也是图（Word Search II）。N 通常很小，递归不会爆栈。


---

### 第7章 · 哈希表与堆 Hash & Heap — Video 7

*数据结构设计类题的三种考法：吃透哈希表/堆的每个操作复杂度，用「哈希表+链表」「哈希表+堆」组合拳解 LRU、数据流首个唯一数、Top K 等题。*


#### 🎯 THEME · 数据结构类问题的三种考法 & 衡量方法

- 什么是数据结构：一个数据存储集合 + 定义在其上的若干操作（功能）。数组是最底层、最基础的数据结构（连续/离散存储）。
- 三种考法：①问某数据结构原理并要求实现（偷懒型面试官/中小公司，如「讲哈希原理并写一个哈希表」）；②用某数据结构完成某事（如 merge k sorted lists 用堆）；③实现一种提供特定功能的数据结构（如最高频 K 项）——通常需一个或多个数据结构配合。
- 衡量复杂度：数据结构对外有「多个接口」，绝不能用一个统一复杂度描述。必须对每个操作（增/删/查/改）分别给复杂度。说「哈希表是 O(1)」「堆是 nlogn」是不专业的——要逐操作衡量。
- 面试常用数据结构 ≤10 个：Array、Linked List、Stack、Queue、Deque、Hash Map、Heap(PriorityQueue)、Binary Tree、Monotone Stack、Trie、Union Find。每个的每个操作复杂度都要烂熟，才能在「考法③」时知道选哪个。
- 反例提醒：要找最大值却用哈希表 ✗；要找区间最大却用堆 ✗（堆只支持全局最大或全局最小）。


#### Q · Set with lowerBound + add (数据结构设计引子，讲解题)

**题目**: 设计一个 Set，提供 `lowerBound`（找到比某个数小的最大值）和 `add`（插入元素）两个方法。

**思路**: 两种实现各有取舍，**不一定谁好谁坏，取决于两个方法的调用频率**。

```cpp
// 算法1：数组存储
//   add  : 直接 append 到数组末尾                -> O(1)
//   lowerBound: for 循环打擂台找比它小的最大值     -> O(n)
//
// 算法1变体：add 时保持数组有序（像插入排序一样从后往前交换到合适位置）
//   add        -> O(n)   （保持完全有序的数组必须 O(n)）
//   lowerBound -> O(logn)（二分）
//
// 算法2：红黑树 Red-black Tree（Java TreeSet / TreeMap, C++ map）
//   add        -> O(logn)
//   lowerBound -> O(logn)
//   原理：保持「大致有序」的树状结构（Balanced BST），增删查改全 O(logn)
```

**复杂度**: 算1 add O(1)/lowerBound O(n)；算2 均 O(logn)。

- 若 lowerBound 调用很少、add 很频繁 → 算法1好；若两者频率相当或 lowerBound 更多 → 算法2好。
- 通用解题哲学：算法1是「一快一慢」的极端不平衡；通常「让快的慢一点、让慢的快一点」，整体效率反而更高。
- Balanced BST 才是 O(logn)，只说「BST」是错的（BST 退化高度可达 O(n)）。常见 4 种 Balanced BST：红黑树、AVL、Splay Tree、Treap。Java TreeSet/TreeMap、C++ map 都是红黑树。
- C++11 之前无哈希表，C++11 加了 unordered_map 当哈希表用（map 仍是红黑树）。Python 没有内置红黑树——Google 的 sliding window top k 这类需要「支持删除的有序结构」的题，Python 选手吃亏（可用 Java TreeMap 应对）。


#### 🎯 THEME · 哈希表原理（冲突 / rehash / 复杂度真相）

- 无序：哈希表里的 key 取出来是无序的，千万别当成有序。
- 核心操作：O(1) Insert / O(1) Find / O(1) Delete（改 = 先 delete 再 insert）。结构是 key→value。
- 冲突解决两种：Open Hashing（拉链法）——多人占同一坑就排队挂链表，大小可变、更通用更高效；Closed Hashing——大小固定，你占我坑我去占别人坑。结论：只需学 open hashing，closed 基本不用学。
- O(1) 的真正前提不是「no collision」：哈希表一定有冲突（无穷字符串空间映射到有限数组，必然碰撞；能保证无冲突的哈希函数 = 图灵奖级别，不存在）。即使全冲突也只是常数级，仍算 O(1)。
- 真正前提：key 不能太长。严格说任何操作是 O(size of key) 而非 O(1)。你无法在 O(1) 内判断两个 1M 长字符串是否相等。我们常说 O(1) 是因为 key 常是整数（4 字节，O(4)=O(1)）。比较两个长度 m 的字符串是否相等是 O(m)。
- rehashing（重哈希）：哈希表大小非固定，发现空间不够、冲突率显著上升时，自动膨胀一倍（×2），原理同 Java ArrayList / Python list / C++ vector 的扩容。所以内存够大，哈希表可无穷大。
- 哈希函数：拿 key 的每个字节算出固定 hash code → 定位到数组某固定位置，冲突则拉链。Rabin-Karp（Robin-Karp）字符串匹配就用滚动哈希实现哈希函数 → 见 Algo.html 已有「Template: Robin Karp」滚动哈希模板。
- 先修要点（随课教程）：Hash Table / Hash Map / Hash Set 的区别；HashCode 函数作用与实现；Open vs Closed Hashing；Rehashing；Java 中 hashtable/hashmap/hashset/concurrent hashmap 的区别。


#### Q · LRU Cache (LintCode #134, Medium)

**题目**: 实现一个 LRU（Least Recently Used）缓存，支持 `get(key)` 和 `set(key,value)`，固定容量 capacity。容量满时淘汰**最久未使用**的 key。get 和 set 都算一次「use」，故都要把对应 key 调整到「最新」位置。淘汰只与 key 有关，与 value 无关。例：`[2 1 3 2 5 3 6 7]`（capacity=3）淘汰顺序演示。

**思路**: **HashMap + Singly Linked List**。链表维护「最近使用」的相对顺序（头=最久，尾=最新）；链表支持 O(1) 中间删除（前提是知道前继节点）、尾部插入；哈希表负责 O(1) 查到某 key 在链表中的位置。
关键技巧：哈希表 `key→prev node`（命名 `keyToPrev`，存「前继节点」而非当前节点，靠命名避免写错）。链表头加 **dummy 哨兵节点**（便于删头）。单链表可行的原因：在 hash 中存前继节点即可（双链表也可，但更繁琐，可作练习）。
善用**子函数**（kick / popFront / pushBack）让 get/set 尽量短，降低出错率。

```cpp
class LinkedNode:
    def __init__(self, key=None, value=None, next=None):
        self.key, self.value, self.next = key, value, next

class LRUCache:
    def __init__(self, capacity):
        self.key_to_prev = {}            # key -> 该 key 节点的「前继节点」
        self.dummy = LinkedNode()        # 哨兵头
        self.tail  = self.dummy          # 尾指针（初始 tail==dummy）
        self.capacity = capacity

    # 把 prev 的后一个节点(node)从中间摘下，挪到链表尾巴
    def kick(self, prev):
        node = prev.next
        if node == self.tail:            # 已在尾部，无需操作
            return
        # 1) 从中间删除 node：prev.next 跳过 node 指向 node.next
        prev.next = node.next
        self.key_to_prev[node.next.key] = prev   # 改了 next 必须同步改 prev 记录
        node.next = None
        # 2) push 到尾巴
        self.push_back(node)

    def push_back(self, node):
        self.key_to_prev[node.key] = self.tail   # node 的前继 = 旧 tail
        self.tail.next = node                    # 第一次插入时 tail==dummy，即 dummy.next=node
        self.tail = node                         # node 成为新 tail

    def pop_front(self):
        head = self.dummy.next                   # 真正要删的头
        del self.key_to_prev[head.key]           # 从哈希表删
        self.dummy.next = head.next              # 跳过 head
        self.key_to_prev[head.next.key] = self.dummy

    def get(self, key):
        if key not in self.key_to_prev:
            return -1
        prev = self.key_to_prev[key]
        cur  = prev.next
        self.kick(prev)                          # 一次访问 -> 移到尾部
        return cur.value

    def set(self, key, value):
        if key in self.key_to_prev:              # 已存在：移到尾部并更新值
            self.kick(self.key_to_prev[key])
            self.tail.value = value
            return
        self.push_back(LinkedNode(key, value))   # 新建节点加尾部
        if len(self.key_to_prev) > self.capacity:
            self.pop_front()                     # 超容量则淘汰头部
```

**复杂度**: get / set 均 O(1)；空间 O(capacity)。

- 联动铁律：凡是改了链表节点的 next，就一定要同步更新哈希表里的 prev 记录——「改一个，另一个一起改」，否则必出 bug。
- dummy 的好处：链表头变化时，dummy 充当头的前继节点，使删头也能 O(1)。第一个节点插入时 tail==dummy，push_back 自然完成 dummy.next=node。
- Java LinkedHashMap = DoublyLinkedList + HashMap，Python OrderedDict 同理；但面试不允许直接用——考点正是让你自己实现联动。
- 这题极高频但很多人刷过仍写不出：把「思想→代码」是核心能力。建议背下来 + 双链表版也练一遍。


#### Q · Insert Delete GetRandom O(1) (LintCode #657 / 类似 load-balancer, Medium)

**题目**: 设计支持 `insert`、`remove`、`getRandom`（等概率随机返回一个元素）三个操作均为 O(1) 的数据结构。实际背景：负载均衡器 load balancer，在活着的机器中等概率随机选一台。

**思路**: **HashMap + Array（动态数组）**。array 存所有值，`valToIndex` 哈希表存 value→下标。
难点是 remove O(1)：天然想法是删后整体挪动保持顺序（O(n)）。**解题关键：随机不要求保持元素顺序**——所以删除时**用数组最后一个元素覆盖被删元素的位置，再 pop 掉末尾**。（与**堆的删除**思想相同：拿最后一个元素盖掉被删元素。）不能留空位，否则 random 可能命中空位，破坏 O(1)。

```cpp
import random
class RandomizedSet:
    def __init__(self):
        self.nums = []                   # 数组存所有值
        self.val_to_index = {}           # value -> 在 nums 中的下标

    def insert(self, val):
        if val in self.val_to_index:
            return False
        self.nums.append(val)
        self.val_to_index[val] = len(self.nums) - 1
        return True

    def remove(self, val):
        if val not in self.val_to_index:
            return False
        index = self.val_to_index[val]
        last_val = self.nums[-1]
        # 用最后一个值覆盖被删位置，保持数组连续
        self.nums[index] = last_val
        self.val_to_index[last_val] = index   # 联动：同步更新哈希表
        self.nums.pop()                       # 删掉末尾
        del self.val_to_index[val]
        return True

    def getRandom(self):
        return self.nums[random.randint(0, len(self.nums) - 1)]
```

**复杂度**: insert / remove / getRandom 均 O(1)（假设 randint 为 O(1)）。

- 与 LRU 同属「哈希表指向另一个结构」的联动型设计题：LRU 是 哈希表→链表，本题是 哈希表→数组。
- 联动型一定要「改数组的同时立刻改哈希表」，不能想着「后面再改」（同 BFS 入队时立刻在哈希表标记 visited）。
- Follow up：允许重复数字（LintCode #954）——实现很难，99% 的人面试做不出，给思路即可，不用纠结。
- 评分标准：Strong Hire = bug-free 无重复版 + 给出有重复版思路；No Hire = 无重复版都写不对或 bug 太多。


#### Q · First Unique Number in Data Stream (LintCode #685 离线 / #960 在线 Follow up)

**题目**: 给一串数和一个 terminate 值，找出 terminate 之前第一个只出现一次的数（若找不到 terminate 则输出 -1）。例 `[1,2,2,1,3,4,4,5,6]` terminate=5 → 3。

**思路**: **离线版（#685）**：哈希表当计数器统计每个数出现次数（计数器是哈希表最经典用法），再从左到右扫一遍找第一个计数为 1 的——遍历两次 numbers，属**离线算法**。
**在线版 Follow up（#960，只能遍历一次 = 数据流问题）**：要设计成数据结构，实现 `add` 和 `firstUnique`。需要在不断加数时维护「候选唯一数」的有序序列，且支持从中间删除（当某数重复出现就把它从候选里删掉，且这种删除发生在序列中间）。**能从中间 O(1) 删除又保持有序 → 链表**，配 HashMap 快速定位 = 复用 LRU 的「HashMap→LinkedList」结构（比 LRU 更简单，只需删除、不需挪到尾部）。再加一个 set 记录「已重复（被删过）」的数，处理「删掉后又出现」的情况。

```cpp
class Node:
    def __init__(self, num):
        self.num, self.next = num, None

class DataStream:
    def __init__(self):
        self.dummy = Node(None)
        self.tail  = self.dummy
        self.num_to_prev = {}            # 候选唯一数: num -> 前继节点
        self.duplicates  = set()         # 已经重复过的数（永不再做候选）

    def push_back(self, node):
        self.num_to_prev[node.num] = self.tail
        self.tail.next = node
        self.tail = node

    def remove(self, num):               # 把已在候选链表中的 num 从中间删掉
        prev = self.num_to_prev[num]
        prev.next = prev.next.next
        del self.num_to_prev[num]
        if prev.next is not None:        # 后继的前继更新
            self.num_to_prev[prev.next.num] = prev
        else:                            # 删的是尾巴，更新 tail
            self.tail = prev

    def add(self, num):
        if num in self.duplicates:       # 早已重复，忽略
            return
        if num not in self.num_to_prev:  # 第一次见 -> 入候选链表
            self.push_back(Node(num))
        else:                            # 第二次见 -> 变重复，从候选删除
            self.duplicates.add(num)
            self.remove(num)

    def firstUnique(self):
        if self.dummy.next:
            return self.dummy.next.num
        return -1
```

**复杂度**: add / firstUnique 均 O(1)。用到 3 个结构：set(duplicates) + map(num_to_prev) + linked list。

- 为什么 2 也要存：当前 firstUnique 是 1，但若后续来个 1，则 2 成为新的 firstUnique——未来可能的候选信息都不能丢。
- 「删除后又出现」靠 duplicates set 处理：重复过的数直接 ignore。
- 数据流(Data Stream)问题 = 数据只能遍历一次 = 在线算法；大多与 Sliding Window 相关（有增有删 / 只增不删两类）。强化班深入讲。
- 面试一般单链表实现足够；若你写得快、还剩时间，再补双链表版是加分项（没写完不扣分）。


#### 📌 哈希表其他练习题（自行练习）

- Subarray Sum（前缀和 + 哈希）、Copy List with Random Pointer（有趣）、Anagrams、Longest Consecutive Sequence（有趣，O(n)）。


#### 🎯 THEME · 堆 Heap 原理（O(n) 建堆 / PQ vs Heap / 遍历）

- 操作复杂度：O(logN) Add / O(logN) Remove / O(1) Min 或 Max（min 与 max 不能同时 O(1)：堆顶定义为最小就只能 O(1) 取最小，反之亦然；要同时支持需两个堆）。
- 各语言：Java PriorityQueue、C++ priority_queue、Python heapq。
- PQ/heapq vs 自己实现的 Heap 的关键区别：自带的 remove 是 O(n)！（库实现没给快速 remove：①认为只增不减居多、用得不频繁；②要 O(logn) remove 需给每个 key 唯一编号，破坏通用性/有重复 key 时不知删哪个；③懒。）
- 需要「插入+删除+求最值」时：建议用 Java/C++ 自带的红黑树（TreeMap），保证全 O(logn)；别用 PQ（remove O(n)）也别自己手写哈希堆（150~200 行，易错）。Python 选手此时吃亏。
- 建堆是 O(n) 而非 O(nlogn)：用 heapify（Python heapq.heapify([...])）。heapify 两种做法：siftDown（下沉）是 O(n)，siftUp（上浮）是 O(nlogn)——必须用 siftDown 才最快。
- 遍历堆（从小到大 iterate）是 O(nlogn) 而非 O(n)。反证：若建堆 O(n) 且遍历 O(n)，就得到了 O(n) 的基于比较的排序——不存在。堆遍历本质是不断 pop 堆顶（每次 O(logn)，共 n 次）。直接按层取出是无序的。


#### Q · Ugly Number II (LintCode #4, Medium)

**题目**: 找第 n 个丑数（只由质因子 2、3、5 组成的数，1 算第一个）。

**思路**: 讲此题是为对比**「思维复杂度」vs「时间/编程复杂度」**。
**最优 O(n) 三指针法**（思维复杂度高、不通用、难想到）：p2/p3/p5 分别指向「最后一个还没乘过 2/3/5 的数」，每次取 `min(uglies[p2]*2, uglies[p3]*3, uglies[p5]*5)` 作为下一个丑数，并推进对应指针（相等时多个一起推进去重）。
**堆+哈希解法**（思维复杂度低、很顺、易想）：发现一个丑数就把它×2、×3、×5 丢进候选集合；下一个丑数 = 候选集合里的最小值。需要「找最小 + 去重」→ **min-heap（找最小）+ HashSet（去重，防 2×3 与 3×2 重复入堆）**。

```python
import heapq
def nthUglyNumber(n):
    heap = [1]
    seen = {1}
    curr = 1
    for _ in range(n):
        curr = heapq.heappop(heap)       # 当前最小丑数
        for factor in (2, 3, 5):
            nxt = curr * factor
            if nxt not in seen:          # 哈希表去重（同 BFS 的 visited 作用）
                seen.add(nxt)
                heapq.heappush(heap, nxt)
    return curr
```

**复杂度**: 三指针法 O(n) 时间；堆法 O(nlogn)（每次 push 是 logn）。

- 结论：堆法时间略劣（nlogn 比 n 慢不了多少），但思维复杂度大幅降低——面试写出堆法即可过；若面试官非要那个难想的 O(n) 法「那是真不想招人」。
- 「编程复杂度」「思维复杂度」是除时间/空间外常被忽视的两个维度：用高级数据结构（堆/哈希/红黑树）能降低思维复杂度，自己手写则编程复杂度高。


#### Q · K Closest Points (LintCode #612, Medium) — 离线 Top K

**题目**: 给 n 个点和一个原点 origin，求离 origin 最近的 k 个点。

**思路**: 离线题（数据一次给全，直接 return 结果）。O(n) 把每个点转成「到 origin 的距离」→ 退化为「在数组中求 top k smallest」。
**核心套路：Quick Select**（来自 Two Pointers 那节课的课后题，类快排）。先 partition 让数组「整体有序」（左边整体 &lt; 右边），带着 k 只往需要的一侧递归 → **Average O(n)** 找到第 k 小的数。然后扫一遍把「&lt; 第 k 小」的放进结果，不够 k 个再补「= 第 k 小」的，最后排序。

```cpp
// 离线 top-k-smallest 套路（伪码）
// 1. quickSelect 找到第 k 小的值 kth           -> Average O(n)
// 2. for num in numbers:
//        if num < kth:  topk.append(num)        // 严格小于，先收够
//    再补足等于 kth 的，直到 k 个                 -> O(n)
// 3. topk.sort()  （若要求有序输出）            -> O(k log k)
// 总复杂度: O(n + k log k)，k 远小于 n 时即 O(n)
```

**复杂度**: O(n + k log k)；k≈n 时退化为 O(n log n)。

- K Closest Points 实际比较距离时按 (距离, x, y) 排序保证稳定/确定的输出顺序。
- 「&lt;」用严格小于的原因：等于第 k 小的可能有多个，先收严格小于的再补，保证恰好 k 个且都是 top k smallest。


#### Q · Top K Largest Number II (LintCode #545, Medium) — 在线 Top K

**题目**: 设计数据结构，实现 `add(num)` 和 `topk()`（返回当前最大的 k 个数）。在线（只增不减，数据陆续来，不能 Quick Select 一次拿全）。Top K 是面试最高频题型。

**思路对比（重点）**：
**方法A：max-heap 全存** —— add 时全往堆里 push，topk 时 pop k 个。问题：堆里存了所有 n 个数（如 1 已永久跌出 top 3 仍占着坑），导致 add 是 O(logn)。
**方法B：min-heap 只存 k 个（更优、代码极短）** —— 堆里只保留 top k。**用小根堆**：堆顶是 top k 中**最小**的那个，新数要进 top k 必须比「top k 里最穷的」大；堆超过 k 个就 pop 掉堆顶（最小）。哲理：「富豪榜比谁更穷，新人要比榜上最穷的有钱才进得来」。

```python
import heapq
class Solution:
    def __init__(self, k):
        self.k = k
        self.min_heap = []               # 小根堆，只保留 top k 个

    def add(self, num):
        heapq.heappush(self.min_heap, num)
        if len(self.min_heap) > self.k:  # 超出 k 个，弹掉最小的
            heapq.heappop(self.min_heap)

    def topk(self):
        # 堆里就是 top k，排序后倒序输出（从大到小）
        return sorted(self.min_heap, reverse=True)
```

**复杂度**: 方法B add O(log k)（堆只 k 大），topk O(k log k)；方法A add O(log n)。min-heap 法显著更优且代码不超过几行。

- min-heap 求 top k largest，max-heap 求 top k smallest——记反了就错。
- Python heapq / Java PriorityQueue 默认小根堆（从小到大）；要 max-heap 把每个数取负号 push、取出再取负（小技巧）。（C++ priority_queue 默认大根堆）。
- 方法A若实现：取数后必须把弹出的数加回堆，否则破坏后续计算。
- Follow up：Top K Frequent Elements —— 海量数据最经典问题。要先统计出现次数 → 用哈希表计数，再对 (频次) 求 top k（堆）。详见《海量数据处理算法与面试题全集》微课堂。
- 面试评分：Strong Hire = 最优复杂度 + 无大 bug + 能给 follow up 方案。


#### Q · Merge K Sorted Lists (LintCode #104, Medium)

**题目**: 合并 k 个有序链表为一个有序链表。**→ 见 Algo.html 已有此题三解（PriorityQueue / 分治 / 迭代）**。

**思路（三种方法，都需练习，复杂度均 O(N log k)，N 为总节点数）**：

```cpp
// 方法一：PriorityQueue（最小堆）
//   把 k 个链表头放入小根堆；每次 pop 最小节点接到结果，
//   再把它的 next push 回堆。堆大小恒为 k -> 每次 O(log k)，共 N 次。
//   （Python 中节点不可比较，需 (val, idx, node) 三元组或自定义 __lt__）
//
// 方法二：分治归并 Divide & Conquer（自顶向下）
//   像归并排序：把 k 个链表二分成两半，递归合并各半，
//   再两两 mergeTwoLists。递归深度 log k，每层处理 N -> O(N log k)。
//
// 方法三：自底向上两两归并（迭代）
//   第 1 轮：lists[0]+lists[1], lists[2]+lists[3], ...
//   第 2 轮：再两两合并 ... 共 log k 轮，每轮 O(N) -> O(N log k)。
```

**复杂度**: 三法均 O(N log k) 时间；分治递归栈 O(log k)，堆法空间 O(k)。

- 三种做法都要练：分别巩固「堆」「分治」「自底向上 vs 自顶向下」三类算法思想。详见随课教程视频。
- 评分：Strong Hire = 至少 2 种方法实现且无大 bug；Hire = 1 种实现 + 对其他方法有正确想法。
- 相关题：High Five、Merge K Sorted Arrays、Data Stream Median（数据流中位数，对顶堆）、Top K Largest Numbers、Kth Smallest Number in Sorted Matrix。


#### 🎯 THEME · 高级数据结构 Cheat Sheet（破掌式）

- Heap 堆：O(logn) push/pop，O(1) top。解决全局动态找最大/找最小（一边增删一边找）。频率高，难度低（仅用 PriorityQueue）。同时求最大+最小要写两个堆。
- Hash Map 哈希表：O(1) insert/find/delete（改=delete+insert）。查元素是否存在、key-value 查询。频率高，难度低。
- Trie 前缀树：O(L) insert/find/delete（L=单词长度，哈希表也是 O(L)）。和哈希表解决问题类似。强化班。
- Union Find 并查集：O(1) union/find。动态合并集合、判断同集合、MST。强化班。
- Balanced BST（红黑树）：O(logn) insert/find/delete/max/min/lower/upper。动态增删查改 + 同时找全局最大最小 + 找「比某数小的最大值 / 比某数大的最小值」（尽可能接近）。难度高，主要 Google 考。
- Skip List 跳跃表：O(logn) 各操作，等价 Balanced BST 但更适合分布式系统（分布式数据库用 Skip List 而非 Balanced BST），并维持有序链表。系统设计班。
- Binary Indexed Tree 树状数组：O(logn) insert/delete/range sum（区间求和）。微课堂。
- Segment Tree 线段树：O(logn) insert/delete/find + range max/min/sum/lower/upper，O(1) global max/min。能完全替代树状数组，一个结构同时做区间最大/最小/求和；仅面 Google 时需学。


#### 📌 第7章 核心要点 (must-remember)

- 逐操作衡量复杂度：数据结构有多个接口，绝不用一个统一复杂度描述；说「哈希表 O(1)、堆 nlogn」不专业。
- 哈希表 O(1) 真正前提是 key 不太长（严格 O(size of key)），与有无冲突无关——哈希表必有冲突。冲突解决学 open hashing（拉链法）即可。空间不够时 rehash 翻倍扩容。
- 哈希表无序；做「精确相等查询/是否存在/key-value」用哈希表，做「比某数小的最大值」要用 Balanced BST。
- 联动型设计题铁律：改一个结构同时立刻改另一个（LRU 的链表 next ↔ 哈希表 prev；RandomizedSet 的数组 ↔ 哈希表 index），别留到后面改。
- HashMap+LinkedList 套路：哈希表 O(1) 定位 + 链表 O(1) 中间删/尾插。LRU、First Unique Number in Data Stream 都用它（链表存前继节点 + dummy 哨兵；单链表足矣）。
- 建堆 O(n)（heapify 用 siftDown）；遍历堆 O(nlogn)（不存在 O(n) 的基于比较排序）。堆只支持全局最大或全局最小之一为 O(1)。
- PQ/heapq 自带 remove 是 O(n)；需要「增删+求最值」用红黑树(TreeMap) 而非 PQ。
- Top K 经典套路：离线用 Quick Select（Average O(n)，O(n + k log k)）；在线用 min-heap 只存 k 个（求 top k largest 用小根堆，超 k 个 pop 堆顶）。Top K Frequent = 哈希表计数 + 堆。
- min-heap → top k largest，max-heap → top k smallest；Python/Java 默认小根堆，max-heap 用「取负号」技巧。
- 用高级数据结构降低思维复杂度：Ugly Number II 用「堆+哈希」虽 O(nlogn) 略慢于 O(n) 三指针，但远易想、易写，面试足够。
- 数据流(Data Stream)=只能遍历一次=在线算法，多与 Sliding Window 相关。
- 面试诚信：被问「做过没」就如实说做过（面试官已起疑，否认会被记「可能撒谎」）；没做过则讲清楚思维过程。


---

### 第8章 · 记忆化搜索入门动态规划 — Video 8

*记忆化搜索 = 动态规划：用一个 memo 缓存「纯函数」的计算结果，把指数级搜索降到多项式级 —— 这就是 DP 的本质。*


#### 🎯 THEME · 从搜索到 DP 的一条主线

- 大问题依赖小问题的结果 —— 分治、递归、搜索、动态规划核心思想都一样，区别只在「子问题是否重复」。
- 分治 vs DP 的唯一分界线：分治分出来的左右两半没有交集/没有重复子问题（如排序、二叉树）；一旦左右子问题有重叠（重复运算），就该上 DP。数字三角形向左走和向右走的两个三角形有交集 → 重复运算 → DP。
- 记忆化搜索 (Memoization Search)：把函数的计算结果存下来，下次用同样参数访问时直接返回缓存结果，避免重复运算。注意拼写是 Memoization（没有 r），不是 Memorization。
- 记忆化搜索 = DP：记忆化搜索是 DP 的一种「实现方式」（用搜索/递归实现），所以记忆化搜索就是 DP。但 DP 还有另一种实现 —— 多重循环 + 数组（自底向上），下一节课讲。
- 类比 cache：记忆化和系统设计里的 cache 很像。cache 两大作用：(1) 让慢的存储介质访问更快（L1/L2 &lt; 内存 &lt; 硬盘 &lt; 网络，相对而言快的就是慢的的 cache）；(2) 算过的东西不想再算一遍 → 把计算结果存下来。记忆化用的是第二种。
- 动态规划子类型很多（约 10 种）：区间型、背包型、前缀型、划分型、双序列型、博弈型、树形、坐标型、接龙型、矩阵型… 国内面试几乎家家考 DP，且一半题是 DP；Google / 图森 也爱考 DP。


#### 📐 DP 四要素 / 时间复杂度公式（must-remember）

- 状态 (state)：你自己要先定义 f(x,y) 代表什么。题目连问题定义都不给你，要自己分析。这是 DP 最难处 —— 本质是个数学问题，要先推出递推公式。
- 转移方程 (function)：大状态如何由小状态推出，即依赖关系。
- 初始化 / 边界：最底层 / 最小子问题的值（如空串、最后一层）。
- 答案：最终要返回哪个状态。
- DP 时间复杂度通用公式： 
  时间复杂度 = 状态总数 × 每个状态的处理时间 
  状态总数 = memo 里不同 key 的个数。


#### 🧭 何时用 DP —— 三种适用场景（独孤九剑·破箭式）

- 求最值 (max / min)
- 求方案总数 (sum)
- 求可行性 (or / true-false)

必要条件：DP 题目必须是这三者之一。但反过来不一定成立：求最值约 50% 是 DP；求方案总数基本 99% 是 DP；求可行性约 70–80% 是 DP。看到这三类题就要想到可能是 DP。


#### 🚫 何时不用 DP —— 三种不适用场景

- 求出所有「具体方案」（而非方案总数）。例：Palindrome Partitioning 求所有回文分割方案。只求一个具体方案还可以用 DP。
- 输入数据是无序的（没有依赖关系，分不出大/小问题）。例：Longest Consecutive Sequence。例外：背包型 DP 不适用此条件 —— 它按「物品个数之和」形成有序状态，不靠物品大小排序。
- 暴力算法复杂度已经是多项式级别。例：Largest Rectangle in Histogram，暴力已是 O(n²)（单调栈题）。DP 擅长把 2ⁿ / n! 降到 n² / n³，不擅长把 n³ 降到 n²、n² 降到 n。

适用条件比较准；不适用条件不那么准，要综合多个特征「协同判断」（类比机器学习的正例/反例分类）。


#### Q · Triangle 数字三角形 (LintCode #109, Medium)

**题目**: 给一个由数字组成的三角形，从顶点出发每步只能走到正下方 `(x+1, y)` 或右下方 `(x+1, y+1)`，一直走到最底层。求从顶到底所有路径中，路径上数字之和的最小值。

**坐标关系**: 点 `(x,y)` → 左下/正下 `(x+1, y)`，右下 `(x+1, y+1)`。第 n 层有 n 个点（vs 二叉树第 n 层有 2ⁿ 个点）——三角形里两条路径会汇集到同一个点，这正是重复子问题的来源。

**思路 1 · DFS Traverse（遍历所有路径，全局打擂台）**：带一个全局变量 minimum，沿途累加 path，走到第 n 层（越界）时用 path 更新答案。

```cpp
// 全局变量 minimum（不太好的习惯，仅为演示）
int minimum;

void traverse(vector<vector<int>>& triangle, int x, int y, int path) {
    // path = 从 (0,0) 走到 (x,y) 之前的和（不含 (x,y)）
    if (x == triangle.size()) {        // 走到第 n+1 层（越界），相当于二叉树走到空
        minimum = min(minimum, path);  // 全局打擂台
        return;
    }
    traverse(triangle, x + 1, y,     path + triangle[x][y]); // 左下
    traverse(triangle, x + 1, y + 1, path + triangle[x][y]); // 右下
}
```

**复杂度**: 时间 **O(2ⁿ)**（每层一分为二，无任何分支语句 break；宏观上等于找遍所有路径，路径数 1,2,4,8… = 2ⁿ）。N=100/1000 时 2ⁿ 完全跑不动。

**思路 2 · DFS Divide & Conquer（无全局变量，有返回值）**：`divideConquer(x,y)` = 从 (x,y) 出发往下走的最短路径和。等于左下、右下两个子问题取 min，再加上当前点。

```cpp
int divideConquer(vector<vector<int>>& triangle, int x, int y) {
    if (x == triangle.size()) return 0;            // 越界，空路径
    int left  = divideConquer(triangle, x + 1, y);
    int right = divideConquer(triangle, x + 1, y + 1);
    return min(left, right) + triangle[x][y];
}
```

**复杂度**: 仍是 **O(2ⁿ)** —— 本质还是把所有路径找了一遍，只是换了「从下往上」的方式，依旧没有出口阻挡 → 一分为二、二分为四。

**思路 3 · Divide & Conquer + Memoization（记忆化搜索 = DP，自顶向下）**：关键观察 —— `(x,y)` 出发的最短路径只和它后面的路径有关，跟前面怎么走来的无关（纯函数！）。所以 (x,y) 第一次算出来后存进 memo，第二次直接返回。

```cpp
// memo[(x,y)] = 从 (x,y) 出发往下的最短路径和
int divideConquer(vector<vector<int>>& triangle, int x, int y,
                  map<pair<int,int>, int>& memo) {
    if (x == triangle.size()) return 0;
    if (memo.count({x, y})) return memo[{x, y}];   // ① 命中缓存，直接返回，不再递归

    int left  = divideConquer(triangle, x + 1, y,     memo);
    int right = divideConquer(triangle, x + 1, y + 1, memo);
    int result = min(left, right) + triangle[x][y];

    memo[{x, y}] = result;                          // ② 算完先记下来
    return result;                                  // ③ 再返回
}
```

**三处改动**：① 参数多传一个 memo（哈希表，key=(x,y)、value=返回值，因 triangle 不变故只存坐标）；② 开头命中即 return；③ return 前先存。

**复杂度**: 时间 **O(n²)**，空间 O(n²)。推导：状态总数 = 点的个数 = 1+2+…+n = n(n+1)/2 = O(n²)；每个 (x,y) 最多被算 2 次（第一次从左上父亲来、算完往下递归，第二次从右上父亲来、直接命中 return），之后再也不会被访问 → O(n²)。这就是把指数级降到多项式级的关键。

- 能记忆化的函数必须是「纯函数」(pure function)：返回值只跟参数有关，与调用时间、谁调用它都无关。例：plus(a,b)=a+b。
- 从遍历(Traverse)无返回值 → 没法记忆化（记忆化基于「有返回值」可缓存）；分治(Divide&Conquer)有返回值 → 最适合做记忆化。这是为什么 DP 几乎都从分治写起。
- Traverse 也能「记忆化」（剪枝优化），但很弱：记 memo[(x,y)] = 历史上走到 (x,y) 的最短 path，若当前 path ≥ 记录则剪枝。但若最优路径恰在最右边、按从左到右顺序访问，优化效果几乎为 0。真正记忆化搜索一定要用 Divide&Conquer。
- D&C+memo 是自顶向下；下节课讲的多重循环是自底向上（依赖关系是上层依赖左下/右下，所以从最底层往上算即可）。


#### Q · Wildcard Matching 通配符匹配 (LintCode #192, Hard)

**题目**: 实现通配符匹配。pattern 含 `?` 和 `*`：`?` 匹配任意单个字符；`*` 匹配任意一段（包括空串，且不要求字母相同，如 abc、bcf 都行）。例：`"a"` 与 `"a*"` 匹配（* 配空）；`"ab"` 与 `"*?"` 匹配；`"c"` 与 `"a*"` 不匹配（首字符就错）。**类别**：双序列型 / 匹配型 DP；**场景**：求可行性。

**思路**: 从左到右匹配。普通字符 / `?` 直接各去掉一个字符往下递归。难点是 `*`：`*` 可匹配任意长度（含空串）。暴力做法是 for 循环枚举 `*` 吃掉 0..len 个字符。**关键化简**：把「`*` 匹配情况」拆成两类 —— (a) `*` 匹配空串（去掉 *，source 不变）；(b) `*` 至少匹配一个字符（去掉 source 的首字符，pattern 的 * 保留）。这两类 or 起来正好覆盖原 for 循环的全部展开，把 for 优化成两个分支。

```cpp
def is_match(self, source, pattern):
    return self.is_match_helper(source, 0, pattern, 0, {})

def is_match_helper(self, source, i, pattern, j, memo):
    # i, j 为下标，比较的永远是 source[i:] 与 pattern[j:] 两个后缀
    if (i, j) in memo:                          # 记忆化：命中直接返回
        return memo[(i, j)]

    # 边界：source 已空 -> pattern 剩下必须全是 '*'（才能匹配空串）
    if i == len(source):
        for idx in range(j, len(pattern)):
            if pattern[idx] != '*':
                memo[(i, j)] = False
                return False
        memo[(i, j)] = True
        return True
    if j == len(pattern):                       # pattern 空、source 非空 -> False
        memo[(i, j)] = False
        return False

    if pattern[j] != '*':
        # 普通字符 / '?' : 当前字符要匹配上，再各前进一格
        matched = (pattern[j] == '?' or source[i] == pattern[j]) and \
                  self.is_match_helper(source, i + 1, pattern, j + 1, memo)
    else:
        # '*' : (a) 匹配空串 -> j+1   |  (b) 至少吃一个字符 -> i+1，* 保留
        matched = self.is_match_helper(source, i,     pattern, j + 1, memo) or \
                  self.is_match_helper(source, i + 1, pattern, j,     memo)

    memo[(i, j)] = matched
    return matched
```

**复杂度**: 时间 **O(n²)**，空间 O(n²)（n = len(source) ≈ len(pattern)）。状态总数 = (i,j) 组合 ≈ n² 种，每个状态 O(1)（依赖关系 (i,j) → (i+1,j) / (i,j+1)，反向被依赖最多 2 次），所以 n² × O(1) = O(n²)。

- 为什么要 i,j 下标而不是直接切字符串做 key？ 用字符串切片做 key 每次要花 O(n) 切割 + O(n) 算 hashcode；用整数 (i,j) 元组做 key，哈希表 key 的 size 决定访问效率，i+1/j+1 都是 O(1) 运算。比较的永远是「后缀」，所以可以只记起始下标。
- 没记忆化时，若 source 后面全是 *，每次一分为二 → O(2ⁿ)。加 memo 阻挡同一状态被重复访问 → O(n²)。
- 边界化简技巧（Python）：source 空时 return set(pattern[j:]) ⊆ {'*'}（剩下全是 *，或为空串也行）。


#### Q · Regular Expression Matching 正则匹配（Wildcard 的 Follow-up） (LintCode #154, Hard)

**题目**: 与 Wildcard 几乎一样，唯一区别是 `*` 的规则：这里 `*` 不是匹配任意段，而是跟它前面那个字符有关 —— 表示「前面那个字符出现 0 次或多次」。例：`"aab"` 与 `"c*a*b"` 匹配（c* 出现 0 次、a* 出现 2 次、b 出现 1 次）；而 Wildcard 里 `"c*"` 与 `"a"` 不匹配。

**思路**: 整体框架与 Wildcard 完全相同，只是处理 `*` 时看的是 `pattern[j+1]` 是否为 `*`（c* 是一个整体），并要先判断前一个字符是否匹配。

```cpp
def is_match_helper(self, source, i, pattern, j, memo):
    if (i, j) in memo:
        return memo[(i, j)]
    if j == len(pattern):
        return i == len(source)

    # 看 j+1 是不是 '*'，因为 "字符*" 是一个整体
    if j + 1 < len(pattern) and pattern[j + 1] == '*':
        # (a) "x*" 匹配 0 个 -> j+2  |  (b) 当前字符匹配则吃一个 -> i+1，整体保留
        matched = self.is_match_helper(source, i, pattern, j + 2, memo) or \
                  (i < len(source) and
                   (pattern[j] == '.' or source[i] == pattern[j]) and
                   self.is_match_helper(source, i + 1, pattern, j, memo))
    else:
        # 普通字符 / '.' : 各前进一格
        matched = i < len(source) and \
                  (pattern[j] == '.' or source[i] == pattern[j]) and \
                  self.is_match_helper(source, i + 1, pattern, j + 1, memo)

    memo[(i, j)] = matched
    return matched
```

**复杂度**: 同样 **O(n²)** 时间、O(n²) 空间。

- 面试一定不会让你做完整版 Regex，一定是阉割版（只含 . 和 *）。
- 边界判空的区别：Wildcard 是 pattern 剩下全为 *；Regex 是「隔一位是 *」（x*x*x* 形式才能匹配空）。
- 面试评分（Wildcard + Regex）：Strong Hire = 两个都写出且 bug free/极少；Hire/Weak Hire = 两个都答出，第二个能在第一个基础上改完、允许少量提示和 bug；No Hire = 没写完或需很多提示；Strong No = 第一个都没写完。
- 双序列型 DP 经典题：Longest Common Subsequence、Edit Distance、Interleaving String —— 都是研究「串1前缀 vs 串2前缀」「串1后缀 vs 串2后缀」的匹配关系。


#### Q · Word Pattern II (LintCode #828, Hard) —— 反例：不能记忆化

**题目**: 给 pattern（如 `"abab"`）和 string。每个字母代表 string 里一段非空子串（至少一个字符），不同字母不能映射到同一个单词。判断 string 是否符合该 pattern。例：pattern `"abab"`，`"redbluerredblue"` 类型符合；要求是 ABAB 模式而非 AABB。

**思路**: 纯暴力 DFS + 回溯。维护两个结构：`mapping`（字母→单词的映射）、`used`（已被占用的单词集合，防止两字母映射到同一单词）。取出当前字母，若已有映射就检查 string 是否以该单词开头；否则枚举所有可能的前缀单词去尝试、递归、失败回溯。

```python
def word_pattern_match(self, pattern, string):
    return self.is_match(pattern, string, {}, set())

def is_match(self, pattern, string, mapping, used):
    if not pattern:
        return not string                       # 两个同时空才算匹配

    ch = pattern[0]
    if ch in mapping:                            # 该字母已有映射
        word = mapping[ch]
        if not string.startswith(word):
            return False
        return self.is_match(pattern[1:], string[len(word):], mapping, used)

    # 字母还没映射：枚举所有可能的前缀单词
    for i in range(len(string)):
        word = string[:i + 1]
        if word in used:                        # 单词已被别的字母占用
            continue
        mapping[ch] = word
        used.add(word)
        if self.is_match(pattern[1:], string[i + 1:], mapping, used):
            return True
        del mapping[ch]                          # 回溯
        used.remove(word)
    return False
```

**复杂度**: 指数级（纯暴力搜索 + 回溯）。

- 为什么不能记忆化？ 状态除了 (string后缀) 还必须包含 mapping。但 mapping 是个哈希表 —— 把它做进 key：(1) 哈希表比较的是内存地址而非内容；(2) 若序列化成字符串，mapping 的可能组合是指数级的，不是后缀那种 O(n) 种状态。本质上没有重复子问题，记忆化没意义 → 老老实实暴力搜索。
- 启示：能记忆化的状态 key 最好能用「下标」（一维/二维/三维，有明确范围 0..n-1）表示。哈希表 / 任意字符串做 key 一般不靠谱。source/pattern 能简化成 (i,j) 是因为它们始终是后缀。


#### Q · Word Break 单词拆分（分词） (LintCode #107, Medium)

**题目**: 给字符串 s 和词典 dict，判断 s 能否被切分成若干段、每段都是 dict 中的单词。返回 true/false。**类别**：序列型 DP；**场景**：求可行性。（求 false/true 问题大部分是 DP。）

**思路**: 用 `index` 表示「从 index 开始的后缀能否被切分」。枚举前缀单词，若在词典中则递归判断剩余后缀。两个优化：① memo 记忆化；② 内层循环到「词典最长单词长度 max_len」就 break（超过没意义）。

```python
def word_break(self, s, word_set):
    if not word_set:
        return not s
    max_len = max([len(w) for w in word_set])
    return self.dfs(s, 0, max_len, word_set, {})

def dfs(self, s, index, max_len, word_set, memo):
    if index == len(s):
        return True                              # 切到空串 = 成功
    if index in memo:
        return memo[index]

    memo[index] = False
    for end in range(index + 1, len(s) + 1):
        if end - index > max_len:                # 超过最长单词，剪枝
            break
        word = s[index:end]
        if word not in word_set:
            continue
        if self.dfs(s, end, max_len, word_set, memo):
            memo[index] = True
            break
    return memo[index]
```

**复杂度**: 时间 **O(n²)**（状态 O(n) 个 × 每个 O(n)）；状态总数 = O(n)，递归深度 = O(n)。

- ⚠️ 记忆化搜索的致命缺陷：StackOverflow（爆栈）。右侧记忆化代码正确性没问题，但递归深度太深无法通过测试。
- 何时能安全用记忆化搜索（不爆栈）的判定法则：看递归深度 = 状态总数。 
  • 若状态总数 / 递归深度是线性 O(n) → 慎用记忆化搜索！因为线性算法的 n 可以很大（10⁵、10⁶…，时间也不超），深度太深 → 爆栈。 
  • 若状态总数是 O(n²) 及以上 → 可以放心用。因为 n² 算法要在 1 秒内跑完（≤10⁸ 操作），n 最多 10⁴ 左右，深度 10⁴ 不会爆栈。 
（讲师中途口误纠正：决定爆栈的是「递归深度 = 状态总数」，不是整体时间复杂度。深度都 ≈ n，但 n² 算法的 n 必然小，所以不爆；线性算法的 n 可以巨大，所以爆。）
- 解决爆栈：改用另一种 DP 实现 —— 多重循环 + 数组（自底向上），无递归。

**Word Break 的循环版 DP（自底向上，避免爆栈）**：`is_possible[i]` = 从 i 开始的后缀能否被切分；依赖小下标依赖大下标，故 i 从右往左倒着算。

```python
def word_break(self, s, word_set):
    n = len(s)
    if not word_set:
        return not s
    max_len = max(len(w) for w in word_set)

    is_possible = [False] * (n + 1)
    is_possible[n] = True                        # 多开一位：空串(下标 n)视为可切分 = True

    for i in range(n - 1, -1, -1):               # 倒着算
        for length in range(1, max_len + 1):
            if i + length > n:
                break
            if s[i:i + length] in word_set and is_possible[i + length]:
                is_possible[i] = True
                break
    return is_possible[0]
```


#### Q · Word Break II 单词拆分 II (LintCode #582, Hard)

**题目**: 给 s 和 dict，返回所有能把 s 切分成词典单词的具体方案（每个方案是空格连接的句子）。**属于「求所有具体方案」** → 严格说不适用 DP，但可以用 DP 思想优化。

**核心难点**: 纯暴力 DFS 求所有方案会大量浪费。例：s = `"aaaa…aB"`（N 个 a 后跟一个 B），dict = {a, aa, aaa, …}（任意长度 a 都是单词）。前面 N 个 a 的切分方案有 **2ⁿ⁻¹** 种（n 个字母有 n-1 个缝隙，每个缝隙切/不切 → 2ⁿ⁻¹）；但词典里没有含 B 的词，前面 2ⁿ 的运算全白做。

**优化方案 1 · 可行性剪枝**：先用 Word Break 的思路算出 `is_possible[i]`（从 i 开始的后缀能否被切分），在 DFS 找方案时用它剪枝 —— 后缀不可行就直接 return，不再往下切。

```text
// DFS 求所有方案时：
if (!is_possible[index]) return;   // 后缀根本切不出来，剪掉，省掉前面无谓的 2^n 枚举
```

方案 1 缺点：能 AC，但不是最优 —— 当后面都 possible 时（如 lint#code，左右各 2 种 → 2×2），方案数仍可能被重复/浪费地展开（前面 2ⁿ × 后面 2ᵐ）。

**优化方案 2 · 记忆化搜索（参考答案）**：`memo[index]` 直接记录「从 index 开始的后缀能切出来的所有方案列表」。取前缀单词，把后面所有 sub-partition 拼上前缀即为当前方案。

```python
def word_break(self, s, word_dict):
    return self.dfs(s, 0, word_dict, {})

def dfs(self, s, index, word_dict, memo):
    if index == len(s):
        return []
    if index in memo:
        return memo[index]

    partitions = []
    for end in range(index + 1, len(s) + 1):
        prefix = s[index:end]
        if prefix not in word_dict:
            continue
        sub_partitions = self.dfs(s, end, word_dict, memo)   # 后缀的所有方案
        for sub in sub_partitions:
            partitions.append(prefix + " " + sub)
        if end == len(s):                                    # 整段恰好是一个单词
            partitions.append(prefix)
    memo[index] = partitions
    return partitions
```

**复杂度**: 记忆化避免的是「无用运算」而非重复运算。最坏情况（一堆 a、任意长度 a 都是单词）方案本身就是 2ⁿ 种，无法优化 —— 必须把 2ⁿ 个方案逐一列出。`sub_partitions` 本身可能是 2ⁿ 级别，所以内层循环也可能指数级。

- 方案 2 的依赖关系很直接：ABC 的方案依赖 BC 的所有方案、依赖 C 的所有方案 —— 把所有方案并起来。从记忆化角度比方案 1 更直接、几乎无多余浪费。
- 面试评分：Strong Hire = DFS+DP 优化；Hire/Weak Hire = DFS 能写完、bug free/不多、少量提示；No Hire = DFS 写不完或需很多提示；Strong No = 啥都想不出。
- 类似题 Palindrome Partitioning（求所有回文分割，LintCode #136）：和 Word Break II 同型，但因数据极端，记忆化优化效果甚微。


#### Q · Word Break III 单词拆分 III (LintCode #683, Medium)

**题目**: 求把 s 切分成词典单词的方案总数（不是具体方案，只要个数）。**类别**：序列型 DP；**场景**：求方案总数。

**关键区别**: 与 Word Break II 相比，求总数不需要构造每个具体方案 —— 哪怕有 2ⁿ 种方案，一次加法 O(1) 累加即可，效率高得多。所以求方案总数能避开「列举具体方案」的指数级开销。

**实现 · 循环版 DP（自底向上，避免爆栈）**：`dp[i]` = 前 i 个字符（s[0..i-1]）的拆分方案数。`dp[0]=1`（空串 1 种方案）。

```python
def word_break3(self, s, dict):
    n = len(s)
    if n == 0:
        return 0
    # 注意：本题大小写不敏感，先统一处理（此处略），核心递推如下
    max_len = max(len(w) for w in dict)

    dp = [0] * (n + 1)
    dp[0] = 1                                     # 空串 1 种方案
    for i in range(n):
        if dp[i] == 0:
            continue
        for j in range(i + 1, min(i + max_len, n) + 1):
            if s[i:j] in dict:
                dp[j] += dp[i]                    # 累加方案数
    return dp[n]
```

**复杂度**: 时间 O(n × max_len)（约 O(n²)），空间 O(n)。

- 同一题也可写记忆化搜索版（取前缀，把后面的方案总数累加再返回），但仍有递归深度问题；循环版 DP 更稳。
- 三种 Word Break 对照：I = 求可行性（true/false）；II = 求所有具体方案（指数级、不适合纯 DP）；III = 求方案总数（O(1) 累加，适合 DP）。


#### 📌 第8章 核心要点 (must-remember)

- 记忆化搜索 = 动态规划。记忆化搜索是 DP 用「搜索/递归 + memo」实现的一种方式；另一种实现是「多重循环 + 数组」（自底向上）。能用记忆化搜索就一定能用 DP，反之亦然 —— 划等号。
- 记忆化的前提：纯函数（返回值只依赖参数，与调用时间/调用者无关）。本质同 cache —— 算过的不再算。
- 分治 vs DP 唯一区别：有无重复子问题（重复计算）。有重叠 → DP；无重叠 → 分治。DP 快的原因正是避免重复运算。
- DP 四要素：状态、转移方程、初始化、答案。状态/方程要自己从题目数学推导出来 —— 题目连问题定义都不给。
- DP 时间复杂度 = 状态总数 × 每个状态处理时间。状态总数 = memo 里不同 key 的个数。
- 三种适用 DP 场景：求最值 / 求方案总数 / 求可行性（DP 必是这三者之一）。
- 三种不适用 DP 场景：求所有具体方案 / 输入数据无序（背包型例外） / 暴力已是多项式级。
- 记忆化搜索的缺陷 = StackOverflow。判定：状态总数/递归深度是 O(n) 线性 → 慎用（n 可极大，爆栈）；O(n²) 及以上 → 安全（n 必然小）。爆栈就改用循环版 DP。
- memo 的 key 用整数下标（一/二/三维，范围明确）而非哈希表或长字符串 —— 既快又能保证状态数是多项式级（Word Pattern II 不能记忆化正因 mapping 状态指数级）。
- 自顶向下（D&C + memo，先递归再缓存） vs 自底向上（循环填表，从依赖链最底层往上算）。后者天然不爆栈。
- 双序列/匹配型 DP（Wildcard、Regex、LCS、Edit Distance、Interleaving String）：用 (i,j) 两个后缀下标做状态，O(n²)。
- 本节课实际只讲了 3 道核心题：Triangle、Wildcard(+Regex follow-up)、Word Break(+II/III 变形)；Word Pattern II 作为「不能记忆化」的反例。


---

### 第9章 · 动规四要素与坐标型DP — Video 9

*动态规划入门：用「四要素」(状态/方程/初始化/答案) 拆解坐标型DP，并掌握滚动数组空间优化与接龙型(LIS) DP。*


#### 🎯 THEME · 动规四要素详解 (整堂课的脊柱)

- 核心思想：DP不是一个具体算法，而是一种「大问题依赖小问题」的解题思想。它和递归/记忆化搜索本质上是同一个算法，只是表现形式不同。Google等公司爱考；A家、S家后来很少考。
- 解DP三步骤：① 判断是否该用DP；② 归类属于哪一型DP；③ 按四要素一步步写代码。
- 判断 — 三要：求最值 / 求方案总数 / 求可行性 (必须是三者之一)。
- 判断 — 三不要：① 求所有具体方案 (DP无优化效果)；② 输入数据无序 (除背包类——背包类无序，其余DP都有左→右/上→下/左上→右下/小→大等顺序)；③ 暴力已是多项式级别 (2^n→n^2，再DP无意义)。
- 归类 — DP分类 (PPT第5页)：坐标型(二维坐标 / 一维坐标=接龙)、序列型(单序列 / 双序列 / 划分型，特点=前缀思想)、背包型(状态表示元素之和)、区间型(大区间依赖小区间)、博弈型(参数描述博弈局面)、树型(状态=树节点)、状态压缩型(二进制位表示集合元素出现与否，如 00101→5)。


#### 📐 独孤九剑·破气式 — 动规四要素 vs 递归四要素 (背下来)

**状态 State** = 递归的定义。用 `f[i]` 或 `f[i][j]` 代表「某特定条件下、某个更小规模子问题的答案」。规模用参数 i,j 划定。四要素全部围绕状态展开，状态是核心 (是 f[i] 还是 f[i][j]，取决于描述子问题需要几个参数)。

**方程 Function** = 递归的拆解。大问题怎么拆成小问题：`f[i][j] = (规模更小的一些状态) 求 max/min/sum/or 推导而来`。方程决定计算顺序 (f[i] 依赖 f[i-1] → 必须先算 i-1)。

**初始化 Initialize** = 递归的出口。设定「无法再拆解的极限小状态」的值，如 `f[i][0]`、`f[0][i]`。这些极端状态若硬套方程会拆到非法状态 (如第 -1 行)，所以直接按状态定义求值。

**答案 Answer** = 递归的调用。最后要的结果，如 `f[n][m]` 或 `max(f[n][0]…f[n][m])` (最后一行/全部里取最值)。

**结论**：递归四要素完全对应动规四要素 → 这就是为什么 DP 可以用「递归版」记忆化搜索来解。记忆化搜索靠递归自然梳理计算顺序，无需关心循环顺序。


#### ⚖️ 记忆化搜索 vs 多重循环 (两种 DP 实现方式)

- 记忆化搜索：优点——从搜索直接转换、不易写错、不用管计算顺序；缺点——递归导致 StackOverflow，没有空间优化余地 (DFS 顺序「下去上来又下去」，无法滚动)。
- 多重循环：优点——无递归、无 StackOverflow、有滚动数组空间优化余地 (类似 BFS 一层层往前推)；缺点——循环条件和顺序非常容易写错。
- 多重循环只需开一个 DP 数组 (作用等同记忆化搜索里的 memo)。


#### 📍 坐标型 DP 特征 (PPT第10页)

- 状态：坐标 (把题目中的坐标信息提炼为状态——坐标型 DP 最重要的一点)。
- 方程：根据移动规则 (从哪儿来 / 到哪儿去)。
- 初始化：第 0 行、第 0 列 (起点或终点)。
- 答案：目标坐标。
- 分二维坐标 (矩阵、数字三角形) 和一维坐标 (接龙型)。


#### Q · Triangle 数字三角形 (LintCode #109, Easy/Medium)

**题目**：给一个数字三角形，从顶到底走，每步只能走到下一行相邻的左/右一个数，求从顶到底的最小路径和。本节用多重循环 + 坐标型 DP 重做 (昨天用 traverse/分治做过)。

**思路 — 自顶向下 (top-down)**：`dp[i][j]` = 从 (0,0) 走到 (i,j) 的最小路径和 (回头看，看每个点「从哪来」)。点 (i,j) 只能由左上 (i-1,j-1) 或右上 (i-1,j) 而来。技巧：想不通坐标关系就把真实坐标数值代进去算一遍。

```text
// 自顶向下 top-down (C++/Java 风格)
int n = triangle.length;
int[][] dp = new int[n][n];
// 初始化：起点 + 左边界(无左上) + 右边界(无右上)
dp[0][0] = triangle[0][0];
for (int i = 1; i < n; i++) {
    dp[i][0] = dp[i-1][0]   + triangle[i][0];   // 左边链，无左上角
    dp[i][i] = dp[i-1][i-1] + triangle[i][i];   // 右边链，无右上角
}
// 方程：从中间小三角形(第2行起, j: 1..i-1)递推
for (int i = 2; i < n; i++)
    for (int j = 1; j < i; j++)
        dp[i][j] = min(dp[i-1][j-1], dp[i-1][j]) + triangle[i][j];
// 答案：最后一行的最小值(任意末点皆可为终点)
int best = dp[n-1][0];
for (int j = 1; j < n; j++) best = min(best, dp[n-1][j]);
return best;
```

**复杂度**：时间 O(n²) / 空间 O(n²) (可滚动数组优化到 O(n))。

- 初始化数组大小为何 i+1：坐标(下标)与个数差 1，第 0 行 1 个点、第 1 行 2 个点……下标与个数永远是 +1 关系。
- 自底向上 (bottom-up) 同样可做：dp[i][j] = 从 (i,j) 走到最底层的最小路径和；初始化最后一行 dp[n-1][j]=triangle[n-1][j]；方程 dp[i][j]=min(dp[i+1][j],dp[i+1][j+1])+triangle[i][j]；循环 i 从 n-2 倒到 0；答案 = dp[0][0]。自底向上时 x 方向不越界则 y 方向必不越界，无需考虑越界。
- 两法等价，只是计算顺序相反：一个关心「从哪来」、一个关心「到哪去」。讲师偏爱自顶向下 (正着循环不易写错)。Top/Bottom 看三角形：顶 = top，底 = bottom，别被英文资料写反误导。
- 额外考点：求具体路径方案 (从上到下走的那条路) → 用 previous 前驱指针记录 (做法见 LIS 题)。


#### 🔄 滚动数组 (Rolling Array) — 坐标 DP 的杀手锏 / 空间优化

**引子·斐波那契**：`f[i]=f[i-1]+f[i-2]` 只依赖最近两项 → 用完的旧空间可回收。让下标对长度循环利用：`f[i % 3] = f[(i-1)%3] + f[(i-2)%3]`，只需长度 3 的数组就能滚动复用。取模比 `x = 1 - x` 更通用 (模 4、模 5 也适用)。

**用到 Triangle**：`dp[i][j]` 只依赖第 i-1 层 (不依赖 i-2 层) → 把状态第一维 (行) 对 **2** 取模，只存两行：`dp[i%2][j] = min(dp[(i-1)%2][j-1], dp[(i-1)%2][j]) + triangle[i][j]`，答案 `dp[(n-1)%2][*]`。空间从 O(n²) 降到 O(n)。

**关键铁律 (必记)**：滚动哪一维，必须匹配最外层第一重循环的那一维。Triangle 大方向是从上往下 (先循环行 i) → 只能滚动行、不能滚动列 j；若错滚列 j，下一行计算时丢失的蓝色点信息会缺失。大方向从上→下就按行滚，大方向从左→右就按列滚；二者皆可时随便选一个，但滚动维与第一重循环维须一致。**记忆化搜索不能用滚动数组** (DFS 顺序决定的)。


#### Q · Knight Shortest Path II 骑士最短路 II (LintCode #630, Medium)

**题目**：棋盘上骑士走「日」字，**只能向右**跳 (右上/右下，y 坐标一直增大)，从 (0,0) 跳到 (n-1,m-1)，求最少步数 (不可达返回 -1)。对比版本 I：八个方向乱跳、起终点随便给 → **不能 DP** (无方向性 → 循环依赖)。

**为何 II 可 DP**：依赖关系必须有方向性、能被拓扑排序、不能有循环依赖。版本 II 大方向向右 (y 单调增)，无环 → 可 DP；版本 I 八方向互相可跳 → 互相依赖 (环) → 找不到计算顺序。DP 能否使用的核心：状态依赖关系能否被拓扑排序 (DP 与拓扑排序也有联系)。

**思路**：`f[i][j]` = 从 (0,0) 跳到 (i,j) 的最少步数。大方向从左到右 → 必须先循环列 j、再循环行 i (不能先循环行)。(i,j) 由其左侧的 4 个「日」字位置而来 (j-1 和 j-2 两列已算好，与 j-3 无关 → 只依赖前两列)。

```text
// 反向的 4 个来源方向 (从左侧两列跳到 (i,j))
int[] dx = {-1, 1, -2, 2};
int[] dy = {-2, -2, -1, -1};

int n = grid.length, m = grid[0].length;
int[][] f = new int[n][m];
for (int j = 0; j < m; j++)
    for (int i = 0; i < n; i++) {
        f[i][j] = Integer.MAX_VALUE;       // 求最小 → 初始化为无穷大
        if (grid[i][j]) continue;          // 障碍(石头)跳过
        if (i == 0 && j == 0) { f[0][0] = 0; continue; }  // 起点
        for (int k = 0; k < 4; k++) {
            int x = i + dx[k], y = j + dy[k];
            if (x >= 0 && x < n && y >= 0 && y < m
                && f[x][y] != Integer.MAX_VALUE)
                f[i][j] = min(f[i][j], f[x][y] + 1);
        }
    }
return f[n-1][m-1] == Integer.MAX_VALUE ? -1 : f[n-1][m-1];
```

**复杂度**：时间 O(n·m·4)=O(nm) / 空间 O(nm)，滚动后 O(n)。

- 滚动数组：只依赖前两列 → 第一维(列)对 3 取模 (像斐波那契)：f[i][j%3]，第二维(列)取模。因为第一重循环是 j，所以滚 j。为何不能滚 i：当 j→j+1 时 i 会从 0 重新循环一遍回头用旧的 i 值，滚 i 会丢失信息；j 不回头所以可滚。空间 O(3n)=O(n)。
- vs BFS：本题 BFS 也可做 (起终点确定、每步距离 1)。时间都是最坏 O(nm)；但 BFS 空间取决于「宽度」(同层最多节点数，一分为四、四分为十六呈弧形扩散，约略大于 O(n))，DP 只存前两列 O(n)，所以 DP 空间略优。(DFS 空间取决于深度、BFS 取决于宽度。)


#### 🐉 接龙型 DP 特征 (PPT第20页)

- 属于坐标型 DP 的一种，是一维坐标 (前面 Triangle/骑士是二维)。
- 题型：给一个接龙规则 (什么能接什么)，让你找最长的龙。一维数组从左跳到右、右再跳到更右。


#### Q · Longest Increasing Subsequence (LIS) 最长上升子序列 (LintCode #76, Medium — 必做经典)

**题目**：给数组 (不可换位)，从左往右找一条**严格递增**的子序列 (subsequence，可跳着选)，求其最长长度。如 [5,2,4,1,3,9] → 长度 3 (139 / 239 / 249)。接龙规则：从左到右一个比一个大。

**形象化 (梅花桩模型)**：把每个数看成一根高度为该值的木桩，从任意桩出发，只能朝右、朝上走 (从前向后、从低往高)，问最多踩几根桩。起点任意、**终点也任意** (别误以为一定结束在最大值——后面若有更小数，路径可能在中间结束)。

```python
# 状态: dp[i] = 以第 i 根桩结尾(站在 i 上)的最长上升序列长度
def longest_increasing_subsequence(nums):
    n = len(nums)
    if n == 0: return 0
    dp = [1] * n              # 初始化: 每个点都可作起点, 至少长 1
    for i in range(n):        # 阶段层循环 (从左到右)
        for j in range(i):    # 决策层循环 (枚举前驱)
            if nums[j] < nums[i]:          # 严格递增才能接
                dp[i] = max(dp[i], dp[j] + 1)  # +1 是 i 自己
    return max(dp)            # 答案: 整个 dp 的最大值 (不是 dp[n-1]!)
```

**复杂度**：时间 O(n²) / 空间 O(n)。

- 四要素：状态 dp[i]=站在 i 的最长上升序列长；方程 dp[i]=max{dp[j]+1 | j&lt;i 且 nums[j]&lt;nums[i]}；初始化 dp[0..n-1]=1；答案 max(dp[0..n-1]) (终点任意，写 dp[n-1] 是错的)。
- 存在 O(n log n) 二分法解 (看似与二分无关的题里用二分)，非必须；面试 O(n²) 通常可过。
- 决策层循环 = 内层 (枚举前驱 j、试每种可能)；阶段层循环 = 外层 (按固定方向一格格往前推)。


#### 🧭 DP 记录具体方案 (路径) — previous 前驱指针

不能再用「打擂台直接取 max」(取完不知道 dp[i] 是不是被 dp[j] 更新的)。改用 `if dp[j]+1 > dp[i]` 显式判断，更新时记 `prev[i]=j`。最后从最大 dp 的下标出发，沿 prev 倒着回溯到 -1 (无前驱)，再 reverse。

```cpp
def lis_with_path(nums):
    n = len(nums)
    dp   = [1]  * n
    prev = [-1] * n           # 前驱指针
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i] and dp[j] + 1 > dp[i]:
                dp[i]   = dp[j] + 1
                prev[i] = j
    # 找最大 dp 的下标 last
    last = 0
    for i in range(1, n):
        if dp[i] > dp[last]: last = i
    # 沿 prev 回溯
    path = []
    while last != -1:
        path.append(nums[last])
        last = prev[last]
    path = path[::-1]         # reverse, [::-1] 是简便写法
    return path
```

**要点**：若 dp 是二维数组，则 prev 也得是二维、其值是个二元组 (记录「选了谁作前驱」=记录决策)。题目虽不要求返回方案，可打印自检。


#### Q · Longest Continuous Increasing Subsequence II (LintCode #398, Hard)

**题目**：二维矩阵，可**上下左右四个方向**走，但路径必须严格递增 (相等都不行)，求最长递增路径长度。

**为何四方向仍能 DP**：能否 DP 不看「几个方向」，而看依赖关系有没有**循环依赖**。因为必须严格递增 (1→2→3 走不回 2)，所以绝不会绕出环 → 可 DP。依赖关系跟「数值」有关，不跟「下标」有关 → 必须按数值**从小到大**循环 (不是 top-down 按坐标循环)。

```cpp
# 解法: 把每个点拆成 (value, x, y) 三元组, 按 value 排序后处理
def longest_increasing_path(matrix):
    n, m = len(matrix), len(matrix[0])
    points = []
    for i in range(n):
        for j in range(m):
            points.append((matrix[i][j], i, j))
    points.sort()                       # 从小到大
    dp = {}                             # (x,y) -> 最长长度, 哈希存储
    dx = [0, 0, 1, -1]; dy = [1, -1, 0, 0]
    ans = 0
    for val, x, y in points:
        best = 1
        for k in range(4):              # 只枚举上下左右 4 邻, 不可枚举 N^2!
            nx, ny = x + dx[k], y + dy[k]
            if 0 <= nx < n and 0 <= ny < m and (nx, ny) in dp \
               and matrix[nx][ny] < val:        # 邻居数值更小
                best = max(best, dp[(nx, ny)] + 1)
        dp[(x, y)] = best
        ans = max(ans, best)
    return ans
```

**复杂度**：时间 O(nm·log(nm)) (瓶颈是排序，后面每点只看 4 邻可忽略) / 空间 O(nm)。

- 大坑：内层只能枚举上下左右 4 个相邻点，千万别再套一个 N² 的内循环枚举所有点，否则退化到 O(n⁴)。
- 排序保证从小到大处理后，「邻居数值更小」其实可不判 (顺序已保证)。
- 记忆化搜索版 可免排序 (递归自然理顺从小到大顺序)，时间更优；但会 StackOverflow —— 递归深度 = 路径长度，本题路径可绕圈到中心达 O(n²) 深 (深度跟输入是几维矩阵无关，取决于实际能走多深)。故排序法更稳。


#### Q · Russian Doll Envelopes 俄罗斯套娃信封 (LintCode #602, Hard — 略讲)

**题目**：接龙规则——后面的信封长和宽都要严格大于前面的，求最多能套几个。

**思路**：本质是二维上的 LIS。先对第一维 (宽) 排序，则从左到右第一维已保证递增；再在第二维 (高) 上求 LIS。如信封 (0,5)(1,2)(2,4)(3,1)(4,3)：宽从小到大选，再在高上求 LIS。

**复杂度**：O(n²) (LIS) 或 O(n log n) (二分版)。

- 面试做出 O(n²) LIS 解法一定能过；LintCode/LeetCode 上严格要 O(n log n) 才过 (讲师打包票面试 n² 即可)。


#### Q · Largest Divisible Subset 最大可整除子集 (LintCode #603, Medium — 略讲)

**题目**：求一个子集，任意两数能互相整除 (排序后 = 后面的数整除前面的数)。接龙规则：后面的数能整除前面的数。

**思路**：排序后类似 LIS，但别傻傻枚举前面所有数——一个数的因子没那么多。用哈希 (value→最长长度)，对每个数**枚举其因子** (j 从 1 到 √num)，`dp[num] = max(dp[num], dp[factor] + 1)`。注意特判 1 (1 能整除任何数)。

```cpp
# 排序后, 对每个数枚举因子 j*j <= num (而非枚举全部前驱)
nums.sort()
dp = {}                          # value -> 该值结尾的最长链长
for num in nums:
    best = 1
    j = 1
    while j * j <= num:
        if num % j == 0:         # j 与 num//j 都是因子
            if j in dp:        best = max(best, dp[j] + 1)
            if (num//j) in dp: best = max(best, dp[num//j] + 1)
        j += 1
    dp[num] = best
answer = max(dp.values())
```

**复杂度**：时间 O(n log n + n·√maxNumber) / 空间 O(n)。

- 傻枚举前驱是 O(n²)，可过但面试要求做到 O(n·√max)；「分解质因数/枚举因子」是基本功。dp 必须用哈希存 (key 是数值不是下标)。


#### Q · 单词接龙 (Word Chain) (开放思考题 — 不能 DP)

**题目**：给单词集合，两词可接当且仅当前词后缀与后词前缀重叠 (≥1 字符)，如 World+dog=Worldog、Hello+low=Hellow。每词只用一次，求最长接出的龙长度。能否用 DP？

**答案：不能**。判据仍是「有没有循环依赖/环」。单词接龙的依赖关系里会出现**环**，如 maybe + behavior + rem → 又能接回 may……成环。只要依赖关系里有环就不能 DP (本质是个 NP 问题/需搜索)。

- 对比 LIS/LCIS II：严格递增约束保证无环 → 可 DP；单词接龙无此单调约束 → 有环 → 不可 DP。


#### 📌 第9章 核心要点 (must-remember)

- 四要素是脊柱，全部围绕状态：状态(递归定义) / 方程(递归拆解) / 初始化(递归出口) / 答案(递归调用)。递归四要素 ↔ 动规四要素一一对应。
- 三要 (求最值/方案数/可行性) + 三不要 (求所有具体方案、输入无序、暴力已多项式)。先判断、再归类、后按四要素写码。
- 坐标型 DP：状态=坐标，方程=移动规则，初始化=第0行第0列(起点/终点)，答案=目标坐标。二维(矩阵/三角形) + 一维(接龙)。
- top-down vs bottom-up 等价 (从哪来 vs 到哪去)，计算顺序相反，随便选；讲师偏好自顶向下 (正着循环少错)。
- 滚动数组：状态某一维只依赖最近 k 层 → 该维对 k 取模复用，空间降一维 (O(n²)→O(n))。铁律：滚动的维 = 最外层第一重循环的维。取模比 1-x 更通用。记忆化搜索不能滚动 (无空间优化)。
- 能否 DP 的本质：状态依赖关系必须有方向性、无循环依赖、可被拓扑排序。方向不取决于「几个方向移动」，取决于有没有环 (严格递增约束 → 无环 → 可 DP；单词接龙 → 有环 → 不可 DP)。DP 与拓扑排序相通。
- 循环方向匹配大方向：大方向上→下就先循环行 (滚行)；大方向左→右就先循环列 (滚列)。骑士 II 必须先循环列。
- 接龙型 = 一维坐标型 DP；LIS 是必做经典 (与 LCS 并列)。dp[i]=以 i 结尾的最长链，答案取整个 dp 的 max (不是 dp[n-1])。
- 记录方案：用 previous 前驱指针记「从哪来/选了谁」，最后倒推 + reverse。dp 是几维，prev 就几维、值是几元组。
- 依赖数值而非下标时 (LCIS II / 可整除子集)，按数值从小到大循环；枚举因子用 √num，别傻枚举全部前驱。决策层循环(内)与阶段层循环(外)的概念。
