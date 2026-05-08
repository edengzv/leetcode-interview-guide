# 专题 5: 图

> 面试高频专题，BFS/DFS/并查集是核心

## 📋 题目列表

### 🟢 Easy (2题)
### 🟡 Medium (16题)
### 🔴 Hard (5题)

---

## 图的通用 BFS/DFS 模板

### BFS 模板
```python
from collections import deque

def bfs(start):
    visited = set([start])
    queue = deque([start])
    
    while queue:
        node = queue.popleft()
        for neighbor in get_neighbors(node):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

### DFS 模板
```python
def dfs(node, visited):
    if node in visited: return
    visited.add(node)
    for neighbor in get_neighbors(node):
        dfs(neighbor, visited)
```

---

## 1. 岛屿数量 ⭐⭐⭐

**LeetCode 200 | Medium | BFS/DFS/并查集**

### 题目描述
给定一个由 '1'（陆地）和 '0'（水）组成的二维网格，计算岛屿的数量。一个岛屿被水包围，且由水平或垂直方向相邻的陆地连接形成。

### 思路分析
- 遍历网格，遇到 '1' 就进行 BFS/DFS 将整个岛屿标记为 '0'
- 每次遇到新的 '1'，岛屿计数 +1
- 也可以用并查集

### 代码实现

**DFS 版本**：
```python
def numIslands(grid: list[list[str]]) -> int:
    if not grid: return 0
    m, n = len(grid), len(grid[0])
    count = 0
    
    def dfs(i, j):
        if 0 <= i < m and 0 <= j < n and grid[i][j] == '1':
            grid[i][j] = '0'  # 标记为已访问
            dfs(i + 1, j)
            dfs(i - 1, j)
            dfs(i, j + 1)
            dfs(i, j - 1)
    
    for i in range(m):
        for j in range(n):
            if grid[i][j] == '1':
                count += 1
                dfs(i, j)
    return count
```

**BFS 版本**：
```python
from collections import deque

def numIslands(grid: list[list[str]]) -> int:
    if not grid: return 0
    m, n = len(grid), len(grid[0])
    count = 0
    
    for i in range(m):
        for j in range(n):
            if grid[i][j] == '1':
                count += 1
                grid[i][j] = '0'
                queue = deque([(i, j)])
                while queue:
                    x, y = queue.popleft()
                    for nx, ny in [(x+1,y),(x-1,y),(x,y+1),(x,y-1)]:
                        if 0 <= nx < m and 0 <= ny < n and grid[nx][ny] == '1':
                            grid[nx][ny] = '0'
                            queue.append((nx, ny))
    return count
```

### 并查集版本
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.count = 0
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px != py:
            self.parent[px] = py
            self.count -= 1

def numIslands(grid: list[list[str]]) -> int:
    if not grid: return 0
    m, n = len(grid), len(grid[0])
    uf = UnionFind(m * n)
    zeros = 0
    
    for i in range(m):
        for j in range(n):
            if grid[i][j] == '1':
                for ni, nj in [(i+1,j),(i,j+1)]:  # 只检查下和右
                    if 0 <= ni < m and 0 <= nj < n and grid[ni][nj] == '1':
                        uf.union(i * n + j, ni * n + nj)
            else:
                zeros += 1
    
    return m * n - zeros - (m * n - uf.count) + zeros
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n) — DFS 递归栈或 BFS 队列

---

## 2. 课程表 ⭐⭐⭐

**LeetCode 207 | Medium | 拓扑排序**

### 题目描述
共有 numCourses 门课程，有些课程有先修要求。判断是否可能完成所有课程。

### 思路分析
- 转化为有向图判环问题
- **Kahn 算法（BFS 拓扑排序）**：统计入度，入度为 0 的节点入队，依次删除
- **DFS 判环**：三种状态（未访问/访问中/已访问），访问中遇到访问中节点说明有环

### 代码实现

**Kahn 算法（BFS）**：
```python
def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    # 构建邻接表和入度数组
    adj = [[] for _ in range(numCourses)]
    in_degree = [0] * numCourses
    
    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1
    
    # 入度为 0 的节点入队
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    visited_count = 0
    
    while queue:
        node = queue.popleft()
        visited_count += 1
        for neighbor in adj[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return visited_count == numCourses
```

**DFS 判环**：
```python
def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    adj = [[] for _ in range(numCourses)]
    for course, prereq in prerequisites:
        adj[prereq].append(course)
    
    # 0=未访问, 1=访问中, 2=已访问
    state = [0] * numCourses
    
    def has_cycle(node):
        if state[node] == 1: return True  # 遇到访问中的节点，有环
        if state[node] == 2: return False  # 已访问，无环
        state[node] = 1
        for neighbor in adj[node]:
            if has_cycle(neighbor):
                return True
        state[node] = 2
        return False
    
    for i in range(numCourses):
        if has_cycle(i):
            return False
    return True
```

### 复杂度
- 时间：O(V + E)，V 为课程数，E 为先修关系数
- 空间：O(V + E)

---

## 3. 单词接龙 ⭐⭐⭐

**LeetCode 127 | Hard | BFS**

### 题目描述
给定 beginWord、endWord 和 wordList，找到从 beginWord 到 endWord 的最短转换序列长度。每次只能改变一个字母。

### 思路分析
- BFS 最短路径问题
- 每个单词的邻居是只相差一个字母的单词
- 优化：双向 BFS

### 代码实现

```python
def ladderLength(beginWord: str, endWord: str, wordList: list[str]) -> int:
    word_set = set(wordList)
    if endWord not in word_set: return 0
    
    queue = deque([(beginWord, 1)])
    visited = {beginWord}
    
    while queue:
        word, length = queue.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + c + word[i+1:]
                if new_word == endWord:
                    return length + 1
                if new_word in word_set and new_word not in visited:
                    visited.add(new_word)
                    queue.append((new_word, length + 1))
    
    return 0
```

### 复杂度
- 时间：O(M² × N)，M 为单词长度，N 为单词数量
- 空间：O(M × N)

---

## 4. 岛屿的最大面积 ⭐⭐

**LeetCode 695 | Medium | DFS/BFS**

### 题目描述
给定一个只包含 0 和 1 的二进制矩阵，找到最大的岛屿面积。

### 代码实现

```python
def maxAreaOfIsland(grid: list[list[int]]) -> int:
    if not grid: return 0
    m, n = len(grid), len(grid[0])
    max_area = 0
    
    def dfs(i, j):
        if 0 <= i < m and 0 <= j < n and grid[i][j] == 1:
            grid[i][j] = 0
            return 1 + dfs(i+1, j) + dfs(i-1, j) + dfs(i, j+1) + dfs(i, j-1)
        return 0
    
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                max_area = max(max_area, dfs(i, j))
    
    return max_area
```

---

## 5. 冗余连接 ⭐⭐

**LeetCode 684 | Medium | 并查集**

### 题目描述
给定一个图，删除一条边使得剩余部分是一棵树。返回能删除的边。

### 代码实现

```python
def findRedundantConnection(edges: list[list[int]]) -> list[int]:
    parent = list(range(len(edges) + 1))
    
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    
    for u, v in edges:
        pu, pv = find(u), find(v)
        if pu == pv:
            return [u, v]  # 已经连通，这条边是冗余的
        parent[pu] = pv
    
    return []
```

---

## 6. 打开转盘锁 ⭐⭐

**LeetCode 752 | Medium | BFS**

### 题目描述
一个 4 位密码锁，每次可以旋转一位。给定 deadends 和 target，求最少旋转次数。

### 思路分析
- BFS 最短路径，每次有 8 种旋转可能（4 位 × 2 方向）
- 需要记录已访问的状态避免重复

### 代码实现

```python
def openLock(deadends: list[str], target: str) -> int:
    dead_set = set(deadends)
    if '0000' in dead_set: return -1
    
    queue = deque([('0000', 0)])
    visited = {'0000'}
    
    while queue:
        state, moves = queue.popleft()
        if state == target:
            return moves
        
        for i in range(4):
            for d in (-1, 1):
                new_digit = (int(state[i]) + d) % 10
                new_state = state[:i] + str(new_digit) + state[i+1:]
                if new_state not in visited and new_state not in dead_set:
                    visited.add(new_state)
                    queue.append((new_state, moves + 1))
    
    return -1
```

---

## 7. 被围绕的区域 ⭐⭐

**LeetCode 130 | Medium | BFS/DFS**

### 题目描述
给定一个二维矩阵包含 'X' 和 'O'，将所有被 'X' 围绕的 'O' 区域填充为 'X'。

### 思路分析
- 从边界上的 'O' 开始 BFS/DFS，标记所有与边界连通的 'O'
- 剩下的 'O' 就是被围绕的

### 代码实现

```python
def solve(board: list[list[str]]) -> None:
    if not board: return
    m, n = len(board), len(board[0])
    
    def dfs(i, j):
        if 0 <= i < m and 0 <= j < n and board[i][j] == 'O':
            board[i][j] = 'T'  # 标记为临时
            dfs(i+1, j); dfs(i-1, j); dfs(i, j+1); dfs(i, j-1)
    
    # 从边界开始
    for i in range(m):
        dfs(i, 0); dfs(i, n-1)
    for j in range(n):
        dfs(0, j); dfs(m-1, j)
    
    # 更新
    for i in range(m):
        for j in range(n):
            if board[i][j] == 'O':
                board[i][j] = 'X'
            elif board[i][j] == 'T':
                board[i][j] = 'O'
```

---

*专题 5 共 7 道核心题目...*
