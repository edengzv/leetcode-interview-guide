# 专题 7: 回溯与贪心

> 面试中高频出现，回溯是 DFS 的扩展，贪心需要证明正确性

## 📋 题目列表

### 🟢 Easy (5题)
### 🟡 Medium (18题)
### 🔴 Hard (7题)

---

## 回溯算法通用模板

```python
def backtrack(路径, 选择列表):
    if 满足结束条件:
        result.append(路径)
        return
    
    for 选择 in 选择列表:
        做选择
        backtrack(新路径, 新选择列表)
        撤销选择
```

---

## 1. 全排列 ⭐⭐⭐

**LeetCode 46 | Medium**

### 题目描述
给定一个不含重复数字的数组，返回其所有可能的全排列。

### 代码实现

```python
def permute(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(path, remaining):
        if not remaining:
            result.append(path[:])
            return
        for i in range(len(remaining)):
            path.append(remaining[i])
            backtrack(path, remaining[:i] + remaining[i+1:])
            path.pop()
    
    backtrack([], nums)
    return result
```

**交换法（更高效）**：
```python
def permute(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(start):
        if start == len(nums):
            result.append(nums[:])
            return
        for i in range(start, len(nums)):
            nums[start], nums[i] = nums[i], nums[start]
            backtrack(start + 1)
            nums[start], nums[i] = nums[i], nums[start]
    
    backtrack(0)
    return result
```

---

## 2. 子集 ⭐⭐⭐

**LeetCode 78 | Medium**

### 题目描述
给定一个整数数组，返回所有可能的子集。

### 代码实现

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(start, path):
        result.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(0, [])
    return result
```

**迭代法**：
```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = [[]]
    for num in nums:
        result += [curr + [num] for curr in result]
    return result
```

---

## 3. 组合总和 ⭐⭐⭐

**LeetCode 39 | Medium**

### 题目描述
给定一个无重复元素的数组和一个目标数，找出所有可以使数字和为目标数的组合。

### 代码实现

```python
def combinationSum(candidates: list[int], target: int) -> list[list[int]]:
    result = []
    
    def backtrack(start, path, remaining):
        if remaining == 0:
            result.append(path[:])
            return
        if remaining < 0:
            return
        for i in range(start, len(candidates)):
            path.append(candidates[i])
            backtrack(i, path, remaining - candidates[i])  # i 不是 i+1，因为可以重复使用
            path.pop()
    
    backtrack(0, [], target)
    return result
```

---

## 4. N皇后 ⭐⭐⭐

**LeetCode 51 | Hard**

### 题目描述
在 n × n 的棋盘上放置 n 个皇后，使得它们彼此不受攻击。返回所有不同的解法。

### 代码实现

```python
def solveNQueens(n: int) -> list[list[str]]:
    result = []
    cols = set()      # 已占用的列
    diag1 = set()     # 主对角线 (row - col)
    diag2 = set()     # 副对角线 (row + col)
    board = []
    
    def backtrack(row):
        if row == n:
            result.append(['.' * c + 'Q' + '.' * (n - c - 1) for c in board])
            return
        for col in range(n):
            if col in cols or row - col in diag1 or row + col in diag2:
                continue
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)
            board.append(col)
            
            backtrack(row + 1)
            
            board.pop()
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)
    
    backtrack(0)
    return result
```

---

## 5. 贪心算法经典题目

### 跳跃游戏 ⭐⭐⭐
（已在专题 1 中讲解）

### 分发糖果 ⭐⭐⭐
**LeetCode 135 | Hard**

```python
def candy(ratings: list[int]) -> int:
    n = len(ratings)
    candies = [1] * n
    
    # 从左到右，比左边高的加 1
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1
    
    # 从右到左，比右边高的加 1
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(candies[i], candies[i + 1] + 1)
    
    return sum(candies)
```

### 无重叠区间 ⭐⭐⭐
**LeetCode 435 | Medium**

```python
def eraseOverlapIntervals(intervals: list[list[int]]) -> int:
    if not intervals: return 0
    intervals.sort(key=lambda x: x[1])  # 按结束时间排序
    count = 0
    end = intervals[0][1]
    
    for i in range(1, len(intervals)):
        if intervals[i][0] < end:
            count += 1  # 需要移除
        else:
            end = intervals[i][1]
    
    return count
```

---

## 6. 单词搜索 ⭐⭐⭐

**LeetCode 79 | Medium**

### 题目描述
给定一个二维网格和一个单词，找出网格中是否存在该单词。

### 代码实现

```python
def exist(board: list[list[str]], word: str) -> bool:
    m, n = len(board), len(board[0])
    
    def dfs(i, j, k):
        if k == len(word):
            return True
        if not (0 <= i < m and 0 <= j < n):
            return False
        if board[i][j] != word[k]:
            return False
        
        temp = board[i][j]
        board[i][j] = '#'  # 标记已访问
        found = (dfs(i+1, j, k+1) or dfs(i-1, j, k+1) or 
                 dfs(i, j+1, k+1) or dfs(i, j-1, k+1))
        board[i][j] = temp  # 恢复
        return found
    
    for i in range(m):
        for j in range(n):
            if dfs(i, j, 0):
                return True
    return False
```

---

## 7. 组合 ⭐⭐

**LeetCode 77 | Medium**

### 题目描述
从 1 到 n 中选出 k 个数的所有组合。

### 代码实现

```python
def combine(n: int, k: int) -> list[list[int]]:
    result = []
    
    def backtrack(start, path):
        if len(path) == k:
            result.append(path[:])
            return
        # 剪枝：剩余可选数字不够 k 个时提前返回
        for i in range(start, n - (k - len(path)) + 2):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(1, [])
    return result
```

---

*专题 7 共 7 道核心题目...*
