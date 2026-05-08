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

## 8. 克隆图 ⭐⭐

**LeetCode 133 | Medium | BFS/DFS**

### 题目描述

给你无向连通图中一个节点的引用，请你返回该图的深拷贝（克隆）。图中的每个节点包含它的值 `val` 和其邻居的列表（`list[Node]`）。

### 思路分析

- 图的克隆需要遍历所有节点，同时维护 `原节点 → 新节点` 的映射
- BFS 和 DFS 均可，关键是用哈希表记录已克隆的节点，避免重复创建和无限递归
- BFS 适合迭代实现，DFS 适合递归实现

### 代码实现

**BFS 版本**：

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val = 0, neighbors = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
"""

from collections import deque

def cloneGraph(node: 'Node') -> 'Node':
    if not node:
        return None
    
    clone_map = {node: Node(node.val)}
    queue = deque([node])
    
    while queue:
        curr = queue.popleft()
        for neighbor in curr.neighbors:
            if neighbor not in clone_map:
                clone_map[neighbor] = Node(neighbor.val)
                queue.append(neighbor)
            clone_map[curr].neighbors.append(clone_map[neighbor])
    
    return clone_map[node]
```

**DFS 版本**：

```python
def cloneGraph(node: 'Node') -> 'Node':
    if not node:
        return None
    
    clone_map = {}
    
    def dfs(curr):
        if curr in clone_map:
            return clone_map[curr]
        clone = Node(curr.val)
        clone_map[curr] = clone
        for neighbor in curr.neighbors:
            clone.neighbors.append(dfs(neighbor))
        return clone
    
    return dfs(node)
```

**Java 版本**：

```java
class Solution {
    Map<Node, Node> map = new HashMap<>();
    
    public Node cloneGraph(Node node) {
        if (node == null) return null;
        if (map.containsKey(node)) return map.get(node);
        
        Node clone = new Node(node.val);
        map.put(node, clone);
        for (Node neighbor : node.neighbors) {
            clone.neighbors.add(cloneGraph(neighbor));
        }
        return clone;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    unordered_map<Node*, Node*> mp;
public:
    Node* cloneGraph(Node* node) {
        if (!node) return nullptr;
        if (mp.count(node)) return mp[node];
        
        Node* clone = new Node(node->val);
        mp[node] = clone;
        for (Node* neighbor : node->neighbors) {
            clone->neighbors.push_back(cloneGraph(neighbor));
        }
        return clone;
    }
};
```

### 复杂度

- 时间：O(V + E)，每个节点和每条边各访问一次
- 空间：O(V)，哈希表存储映射关系 + 递归栈/BFS 队列

---

## 9. 省份数量 ⭐⭐

**LeetCode 547 | Medium | 并查集/BFS**

### 题目描述

有 n 个城市，其中一些彼此相连，另一些没有相连。如果城市 a 与城市 b 直接相连，且城市 b 与城市 c 直接相连，那么城市 a 与城市 c 间接相连。省份 是一组直接或间接相连的城市。给定 n × n 的连通矩阵 `isConnected`，返回省份数量。

### 思路分析

- 本质是求无向图的连通分量个数
- **并查集**：遍历矩阵，将相连的城市 union，最后统计连通分量数
- **BFS/DFS**：遍历每个城市，若未访问则启动 BFS/DFS 标记整个连通分量

### 代码实现

**并查集版本**：

```python
def findCircleNum(isConnected: list[list[int]]) -> int:
    n = len(isConnected)
    parent = list(range(n))
    
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    
    def union(x, y):
        px, py = find(x), find(y)
        if px != py:
            parent[px] = py
            return True
        return False
    
    count = n
    for i in range(n):
        for j in range(i + 1, n):
            if isConnected[i][j] == 1 and union(i, j):
                count -= 1
    
    return count
```

**BFS 版本**：

```python
from collections import deque

def findCircleNum(isConnected: list[list[int]]) -> int:
    n = len(isConnected)
    visited = [False] * n
    count = 0
    
    for i in range(n):
        if not visited[i]:
            count += 1
            queue = deque([i])
            visited[i] = True
            while queue:
                curr = queue.popleft()
                for j in range(n):
                    if isConnected[curr][j] == 1 and not visited[j]:
                        visited[j] = True
                        queue.append(j)
    
    return count
```

**Java 版本**：

```java
class Solution {
    public int findCircleNum(int[][] isConnected) {
        int n = isConnected.length;
        boolean[] visited = new boolean[n];
        int count = 0;
        
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                count++;
                dfs(isConnected, visited, i);
            }
        }
        return count;
    }
    
    private void dfs(int[][] isConnected, boolean[] visited, int i) {
        for (int j = 0; j < isConnected.length; j++) {
            if (isConnected[i][j] == 1 && !visited[j]) {
                visited[j] = true;
                dfs(isConnected, visited, j);
            }
        }
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    vector<int> parent;
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
public:
    int findCircleNum(vector<vector<int>>& isConnected) {
        int n = isConnected.size();
        parent.resize(n);
        iota(parent.begin(), parent.end(), 0);
        int count = n;
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (isConnected[i][j] == 1) {
                    int pi = find(i), pj = find(j);
                    if (pi != pj) {
                        parent[pi] = pj;
                        count--;
                    }
                }
            }
        }
        return count;
    }
};
```

### 复杂度

- 时间：O(n²)，遍历整个矩阵
- 空间：O(n)，并查集数组 / BFS 队列 / DFS 递归栈

---

## 10. 太平洋大西洋水流问题 ⭐⭐

**LeetCode 417 | Medium | BFS/DFS**

### 题目描述

给定一个 m × n 的矩阵，左上角与太平洋相邻，右下角与大西洋相邻。雨水可以从高处流向低处或相等高度的相邻单元格。返回可以同时流向太平洋和大西洋的单元格坐标。

### 思路分析

- **逆向思维**：从海洋边界出发，往高处走（水往低处流的逆过程）
- 分别从太平洋边界和大西洋边界做 BFS/DFS，标记能到达的单元格
- 两个集合的交集即为答案

### 代码实现

```python
def pacificAtlantic(heights: list[list[int]]) -> list[list[int]]:
    if not heights:
        return []
    
    m, n = len(heights), len(heights[0])
    
    def bfs(starts):
        visited = set(starts)
        queue = deque(starts)
        while queue:
            i, j = queue.popleft()
            for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
                if 0 <= ni < m and 0 <= nj < n and (ni, nj) not in visited:
                    if heights[ni][nj] >= heights[i][j]:
                        visited.add((ni, nj))
                        queue.append((ni, nj))
        return visited
    
    pacific = [(0, j) for j in range(n)] + [(i, 0) for i in range(m)]
    atlantic = [(m-1, j) for j in range(n)] + [(i, n-1) for i in range(m)]
    
    pacific_reach = bfs(pacific)
    atlantic_reach = bfs(atlantic)
    
    return list(pacific_reach & atlantic_reach)
```

**Java 版本**：

```java
class Solution {
    int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
    
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        int m = heights.length, n = heights[0].length;
        boolean[][] pacific = new boolean[m][n];
        boolean[][] atlantic = new boolean[m][n];
        
        for (int i = 0; i < m; i++) {
            dfs(heights, pacific, i, 0);
            dfs(heights, atlantic, i, n - 1);
        }
        for (int j = 0; j < n; j++) {
            dfs(heights, pacific, 0, j);
            dfs(heights, atlantic, m - 1, j);
        }
        
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (pacific[i][j] && atlantic[i][j]) {
                    result.add(Arrays.asList(i, j));
                }
            }
        }
        return result;
    }
    
    private void dfs(int[][] heights, boolean[][] visited, int i, int j) {
        visited[i][j] = true;
        for (int[] d : dirs) {
            int ni = i + d[0], nj = j + d[1];
            if (ni >= 0 && ni < heights.length && nj >= 0 && nj < heights[0].length
                && !visited[ni][nj] && heights[ni][nj] >= heights[i][j]) {
                dfs(heights, visited, ni, nj);
            }
        }
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
    int m, n;
    
    void dfs(vector<vector<int>>& h, vector<vector<bool>>& v, int i, int j) {
        v[i][j] = true;
        for (auto& d : dirs) {
            int ni = i + d[0], nj = j + d[1];
            if (ni >= 0 && ni < m && nj >= 0 && nj < n && !v[ni][nj] && h[ni][nj] >= h[i][j]) {
                dfs(h, v, ni, nj);
            }
        }
    }
public:
    vector<vector<int>> pacificAtlantic(vector<vector<int>>& heights) {
        m = heights.size(), n = heights[0].size();
        vector<vector<bool>> pacific(m, vector<bool>(n)), atlantic(m, vector<bool>(n));
        
        for (int i = 0; i < m; i++) {
            dfs(heights, pacific, i, 0);
            dfs(heights, atlantic, i, n - 1);
        }
        for (int j = 0; j < n; j++) {
            dfs(heights, pacific, 0, j);
            dfs(heights, atlantic, m - 1, j);
        }
        
        vector<vector<int>> result;
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                if (pacific[i][j] && atlantic[i][j])
                    result.push_back({i, j});
        return result;
    }
};
```

### 复杂度

- 时间：O(m × n)，每个单元格最多被两个 BFS/DFS 各访问一次
- 空间：O(m × n)，visited 集合 + 队列/递归栈

---

## 11. 01矩阵 ⭐⭐

**LeetCode 542 | Medium | BFS**

### 题目描述

给定一个由 0 和 1 组成的矩阵，找出每个元素到最近的 0 的距离。两个相邻元素间的距离为 1。

### 思路分析

- **多源 BFS**：将所有 0 的位置作为起点同时入队
- 逐层扩展，第一次访问到某个 1 时，其距离就是最短距离
- 也可以用动态规划（两次遍历），但 BFS 更直观

### 代码实现

```python
from collections import deque

def updateMatrix(mat: list[list[int]]) -> list[list[int]]:
    m, n = len(mat), len(mat[0])
    dist = [[-1] * n for _ in range(m)]
    queue = deque()
    
    # 所有 0 入队
    for i in range(m):
        for j in range(n):
            if mat[i][j] == 0:
                dist[i][j] = 0
                queue.append((i, j))
    
    # 多源 BFS
    while queue:
        i, j = queue.popleft()
        for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
            if 0 <= ni < m and 0 <= nj < n and dist[ni][nj] == -1:
                dist[ni][nj] = dist[i][j] + 1
                queue.append((ni, nj))
    
    return dist
```

**Java 版本**：

```java
class Solution {
    public int[][] updateMatrix(int[][] mat) {
        int m = mat.length, n = mat[0].length;
        int[][] dist = new int[m][n];
        Queue<int[]> queue = new LinkedList<>();
        
        for (int i = 0; i < m; i++) {
            Arrays.fill(dist[i], -1);
            for (int j = 0; j < n; j++) {
                if (mat[i][j] == 0) {
                    dist[i][j] = 0;
                    queue.offer(new int[]{i, j});
                }
            }
        }
        
        int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            for (int[] d : dirs) {
                int ni = cell[0] + d[0], nj = cell[1] + d[1];
                if (ni >= 0 && ni < m && nj >= 0 && nj < n && dist[ni][nj] == -1) {
                    dist[ni][nj] = dist[cell[0]][cell[1]] + 1;
                    queue.offer(new int[]{ni, nj});
                }
            }
        }
        return dist;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
        int m = mat.size(), n = mat[0].size();
        vector<vector<int>> dist(m, vector<int>(n, -1));
        queue<pair<int,int>> q;
        
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                if (mat[i][j] == 0) {
                    dist[i][j] = 0;
                    q.push({i, j});
                }
        
        int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!q.empty()) {
            auto [i, j] = q.front(); q.pop();
            for (auto& d : dirs) {
                int ni = i + d[0], nj = j + d[1];
                if (ni >= 0 && ni < m && nj >= 0 && nj < n && dist[ni][nj] == -1) {
                    dist[ni][nj] = dist[i][j] + 1;
                    q.push({ni, nj});
                }
            }
        }
        return dist;
    }
};
```

### 复杂度

- 时间：O(m × n)，每个单元格入队出队各一次
- 空间：O(m × n)，dist 数组 + 队列

---

## 12. 岛屿的最大面积 ⭐⭐（BFS 版本补充）

**LeetCode 695 | Medium | BFS/DFS**

### 题目描述

给定一个只包含 0 和 1 的二进制矩阵，找到最大的岛屿面积。

### 思路分析

- 遍历矩阵，遇到 1 就进行 BFS 遍历整个岛屿并计数
- 将访问过的 1 标记为 0，避免重复计数

### 代码实现

**BFS 版本**：

```python
from collections import deque

def maxAreaOfIsland(grid: list[list[int]]) -> int:
    if not grid:
        return 0
    m, n = len(grid), len(grid[0])
    max_area = 0
    
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                area = 0
                queue = deque([(i, j)])
                grid[i][j] = 0
                while queue:
                    x, y = queue.popleft()
                    area += 1
                    for nx, ny in [(x+1,y),(x-1,y),(x,y+1),(x,y-1)]:
                        if 0 <= nx < m and 0 <= ny < n and grid[nx][ny] == 1:
                            grid[nx][ny] = 0
                            queue.append((nx, ny))
                max_area = max(max_area, area)
    
    return max_area
```

**Java 版本**：

```java
class Solution {
    public int maxAreaOfIsland(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        int maxArea = 0;
        int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    int area = 0;
                    Queue<int[]> queue = new LinkedList<>();
                    queue.offer(new int[]{i, j});
                    grid[i][j] = 0;
                    while (!queue.isEmpty()) {
                        int[] cell = queue.poll();
                        area++;
                        for (int[] d : dirs) {
                            int ni = cell[0] + d[0], nj = cell[1] + d[1];
                            if (ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 1) {
                                grid[ni][nj] = 0;
                                queue.offer(new int[]{ni, nj});
                            }
                        }
                    }
                    maxArea = Math.max(maxArea, area);
                }
            }
        }
        return maxArea;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    int maxAreaOfIsland(vector<vector<int>>& grid) {
        int m = grid.size(), n = grid[0].size();
        int maxArea = 0;
        int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    int area = 0;
                    queue<pair<int,int>> q;
                    q.push({i, j});
                    grid[i][j] = 0;
                    while (!q.empty()) {
                        auto [x, y] = q.front(); q.pop();
                        area++;
                        for (auto& d : dirs) {
                            int ni = x + d[0], nj = y + d[1];
                            if (ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 1) {
                                grid[ni][nj] = 0;
                                q.push({ni, nj});
                            }
                        }
                    }
                    maxArea = max(maxArea, area);
                }
            }
        }
        return maxArea;
    }
};
```

### 复杂度

- 时间：O(m × n)，每个单元格最多访问一次
- 空间：O(m × n)，BFS 队列最坏情况

---

## 13. 被围绕的区域 ⭐⭐（并查集版本补充）

**LeetCode 130 | Medium | BFS/DFS/并查集**

### 题目描述

给定一个二维矩阵包含 'X' 和 'O'，将所有被 'X' 围绕的 'O' 区域填充为 'X'。

### 思路分析

- **并查集版本**：将所有边界上的 'O' 与一个虚拟节点 union
- 遍历内部 'O'，将其与相邻的 'O' union
- 最后，不与虚拟节点连通的 'O' 即为被围绕的

### 代码实现

**并查集版本**：

```python
def solve(board: list[list[str]]) -> None:
    if not board:
        return
    m, n = len(board), len(board[0])
    parent = list(range(m * n + 1))
    dummy = m * n  # 虚拟节点，代表边界
    
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    
    def union(x, y):
        px, py = find(x), find(y)
        if px != py:
            parent[px] = py
    
    for i in range(m):
        for j in range(n):
            if board[i][j] == 'O':
                if i == 0 or i == m-1 or j == 0 or j == n-1:
                    union(i * n + j, dummy)
                for ni, nj in [(i+1,j),(i,j+1)]:
                    if 0 <= ni < m and 0 <= nj < n and board[ni][nj] == 'O':
                        union(i * n + j, ni * n + nj)
    
    for i in range(m):
        for j in range(n):
            if board[i][j] == 'O' and find(i * n + j) != find(dummy):
                board[i][j] = 'X'
```

**Java 版本**：

```java
class Solution {
    int[] parent;
    
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    
    void union(int x, int y) {
        int px = find(x), py = find(y);
        if (px != py) parent[px] = py;
    }
    
    public void solve(char[][] board) {
        if (board == null || board.length == 0) return;
        int m = board.length, n = board[0].length;
        parent = new int[m * n + 1];
        for (int i = 0; i < parent.length; i++) parent[i] = i;
        int dummy = m * n;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == 'O') {
                    if (i == 0 || i == m-1 || j == 0 || j == n-1) {
                        union(i * n + j, dummy);
                    }
                    int[][] dirs = {{1,0},{0,1}};
                    for (int[] d : dirs) {
                        int ni = i + d[0], nj = j + d[1];
                        if (ni < m && nj < n && board[ni][nj] == 'O') {
                            union(i * n + j, ni * n + nj);
                        }
                    }
                }
            }
        }
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == 'O' && find(i * n + j) != find(dummy)) {
                    board[i][j] = 'X';
                }
            }
        }
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    vector<int> parent;
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    void unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px != py) parent[px] = py;
    }
public:
    void solve(vector<vector<char>>& board) {
        if (board.empty()) return;
        int m = board.size(), n = board[0].size();
        parent.resize(m * n + 1);
        iota(parent.begin(), parent.end(), 0);
        int dummy = m * n;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == 'O') {
                    if (i == 0 || i == m-1 || j == 0 || j == n-1)
                        unite(i * n + j, dummy);
                    int dirs[2][2] = {{1,0},{0,1}};
                    for (auto& d : dirs) {
                        int ni = i + d[0], nj = j + d[1];
                        if (ni < m && nj < n && board[ni][nj] == 'O')
                            unite(i * n + j, ni * n + nj);
                    }
                }
            }
        }
        
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                if (board[i][j] == 'O' && find(i * n + j) != find(dummy))
                    board[i][j] = 'X';
    }
};
```

### 复杂度

- 时间：O(m × n × α(mn))，α 为反阿克曼函数，接近常数
- 空间：O(mn)，并查集数组

---

## 14. 课程表 II ⭐⭐

**LeetCode 210 | Medium | 拓扑排序**

### 题目描述

给定课程总数和先修关系列表，返回完成所有课程的一种顺序。如果不可能完成，返回空数组。

### 思路分析

- 在课程表（207）的基础上，需要返回具体的拓扑排序序列
- Kahn 算法：入度为 0 的节点依次入队出队，出队顺序即为拓扑排序
- 如果最终入队的节点数不等于课程数，说明有环

### 代码实现

```python
from collections import deque

def findOrder(numCourses: int, prerequisites: list[list[int]]) -> list[int]:
    adj = [[] for _ in range(numCourses)]
    in_degree = [0] * numCourses
    
    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1
    
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        for neighbor in adj[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return result if len(result) == numCourses else []
```

**Java 版本**：

```java
class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
        int[] inDegree = new int[numCourses];
        
        for (int[] p : prerequisites) {
            adj.get(p[1]).add(p[0]);
            inDegree[p[0]]++;
        }
        
        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) queue.offer(i);
        }
        
        int[] result = new int[numCourses];
        int idx = 0;
        while (!queue.isEmpty()) {
            int node = queue.poll();
            result[idx++] = node;
            for (int neighbor : adj.get(node)) {
                inDegree[neighbor]--;
                if (inDegree[neighbor] == 0) queue.offer(neighbor);
            }
        }
        
        return idx == numCourses ? result : new int[0];
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        vector<int> inDegree(numCourses, 0);
        
        for (auto& p : prerequisites) {
            adj[p[1]].push_back(p[0]);
            inDegree[p[0]]++;
        }
        
        queue<int> q;
        for (int i = 0; i < numCourses; i++)
            if (inDegree[i] == 0) q.push(i);
        
        vector<int> result;
        while (!q.empty()) {
            int node = q.front(); q.pop();
            result.push_back(node);
            for (int neighbor : adj[node]) {
                inDegree[neighbor]--;
                if (inDegree[neighbor] == 0) q.push(neighbor);
            }
        }
        
        return result.size() == numCourses ? result : vector<int>();
    }
};
```

### 复杂度

- 时间：O(V + E)，V 为课程数，E 为先修关系数
- 空间：O(V + E)，邻接表 + 入度数组 + 队列

---

## 15. 除法求值 ⭐⭐⭐

**LeetCode 399 | Medium | 并查集/BFS**

### 题目描述

给定一系列除法方程 `equations` 和对应的值 `values`，以及若干查询 `queries`。每个查询返回两个变量的除法结果。如果无法确定则返回 -1.0。

### 思路分析

- 将变量看作节点，除法关系看作有向边（a/b = k → a→b 权重 k，b→a 权重 1/k）
- **带权并查集**：维护每个节点到根节点的权重比值
- **BFS**：对每个查询在图中搜索路径，累乘路径权重

### 代码实现

**BFS 版本**：

```python
from collections import defaultdict, deque

def calcEquation(equations: list[list[str]], values: list[float], queries: list[list[str]]) -> list[float]:
    # 建图
    graph = defaultdict(list)
    for (a, b), v in zip(equations, values):
        graph[a].append((b, v))
        graph[b].append((a, 1.0 / v))
    
    def bfs(start, end):
        if start not in graph or end not in graph:
            return -1.0
        if start == end:
            return 1.0
        
        queue = deque([(start, 1.0)])
        visited = {start}
        
        while queue:
            node, val = queue.popleft()
            for neighbor, weight in graph[node]:
                if neighbor == end:
                    return val * weight
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append((neighbor, val * weight))
        
        return -1.0
    
    return [bfs(a, b) for a, b in queries]
```

**带权并查集版本**：

```python
def calcEquation(equations: list[list[str]], values: list[float], queries: list[list[str]]) -> list[float]:
    parent = {}
    weight = {}  # weight[x] = x / parent[x]
    
    def find(x):
        if parent[x] != x:
            root = find(parent[x])
            weight[x] *= weight[parent[x]]
            parent[x] = root
        return parent[x]
    
    def union(x, y, w):
        rx, ry = find(x), find(y)
        if rx != ry:
            parent[rx] = ry
            weight[rx] = weight[y] * w / weight[x]
    
    for (a, b), v in zip(equations, values):
        if a not in parent:
            parent[a] = a
            weight[a] = 1.0
        if b not in parent:
            parent[b] = b
            weight[b] = 1.0
        union(a, b, v)
    
    result = []
    for a, b in queries:
        if a not in parent or b not in parent:
            result.append(-1.0)
        elif find(a) != find(b):
            result.append(-1.0)
        else:
            result.append(weight[a] / weight[b])
    
    return result
```

**Java 版本**（BFS）：

```java
class Solution {
    public double[] calcEquation(List<List<String>> equations, double[] values, List<List<String>> queries) {
        Map<String, List<Pair<String, Double>>> graph = new HashMap<>();
        
        for (int i = 0; i < equations.size(); i++) {
            String a = equations.get(i).get(0), b = equations.get(i).get(1);
            graph.computeIfAbsent(a, k -> new ArrayList<>()).add(new Pair<>(b, values[i]));
            graph.computeIfAbsent(b, k -> new ArrayList<>()).add(new Pair<>(a, 1.0 / values[i]));
        }
        
        double[] result = new double[queries.size()];
        for (int i = 0; i < queries.size(); i++) {
            result[i] = bfs(graph, queries.get(i).get(0), queries.get(i).get(1));
        }
        return result;
    }
    
    private double bfs(Map<String, List<Pair<String, Double>>> graph, String start, String end) {
        if (!graph.containsKey(start) || !graph.containsKey(end)) return -1.0;
        if (start.equals(end)) return 1.0;
        
        Queue<Pair<String, Double>> queue = new LinkedList<>();
        queue.offer(new Pair<>(start, 1.0));
        Set<String> visited = new HashSet<>();
        visited.add(start);
        
        while (!queue.isEmpty()) {
            Pair<String, Double> cur = queue.poll();
            String node = cur.getKey();
            double val = cur.getValue();
            
            for (Pair<String, Double> neighbor : graph.get(node)) {
                if (neighbor.getKey().equals(end)) return val * neighbor.getValue();
                if (!visited.contains(neighbor.getKey())) {
                    visited.add(neighbor.getKey());
                    queue.offer(new Pair<>(neighbor.getKey(), val * neighbor.getValue()));
                }
            }
        }
        return -1.0;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    vector<double> calcEquation(vector<vector<string>>& equations, vector<double>& values, vector<vector<string>>& queries) {
        unordered_map<string, vector<pair<string, double>>> graph;
        
        for (int i = 0; i < equations.size(); i++) {
            graph[equations[i][0]].push_back({equations[i][1], values[i]});
            graph[equations[i][1]].push_back({equations[i][0], 1.0 / values[i]});
        }
        
        vector<double> result;
        for (auto& q : queries) {
            string start = q[0], end = q[1];
            if (!graph.count(start) || !graph.count(end)) {
                result.push_back(-1.0);
                continue;
            }
            if (start == end) { result.push_back(1.0); continue; }
            
            queue<pair<string, double>> qu;
            qu.push({start, 1.0});
            unordered_set<string> visited = {start};
            double ans = -1.0;
            
            while (!qu.empty()) {
                auto [node, val] = qu.front(); qu.pop();
                for (auto& [neighbor, weight] : graph[node]) {
                    if (neighbor == end) { ans = val * weight; break; }
                    if (!visited.count(neighbor)) {
                        visited.insert(neighbor);
                        qu.push({neighbor, val * weight});
                    }
                }
                if (ans > 0) break;
            }
            result.push_back(ans);
        }
        return result;
    }
};
```

### 复杂度

- 时间：O(Q × (V + E))，Q 为查询数，BFS 每次 O(V+E)
- 空间：O(V + E)，图的存储

---

## 16. 网络延迟时间 ⭐⭐⭐

**LeetCode 743 | Medium | 最短路径 (Dijkstra)**

### 题目描述

给定有向图和边的传递时间，求从节点 K 出发，信号传播到所有节点所需的最短时间。如果无法到达所有节点，返回 -1。

### 思路分析

- 单源最短路径问题，使用 Dijkstra 算法
- 维护每个节点的最短距离，用优先队列（最小堆）贪心扩展
- 最终答案为所有可达节点最大距离，若有不可达节点返回 -1

### 代码实现

```python
import heapq
from collections import defaultdict

def networkDelayTime(times: list[list[int]], n: int, k: int) -> int:
    # 建图
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))
    
    # Dijkstra
    dist = {i: float('inf') for i in range(1, n + 1)}
    dist[k] = 0
    heap = [(0, k)]  # (distance, node)
    
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                heapq.heappush(heap, (dist[v], v))
    
    max_dist = max(dist.values())
    return max_dist if max_dist < float('inf') else -1
```

**Java 版本**：

```java
class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        Map<Integer, List<int[]>> graph = new HashMap<>();
        for (int[] t : times) {
            graph.computeIfAbsent(t[0], x -> new ArrayList<>()).add(new int[]{t[1], t[2]});
        }
        
        int[] dist = new int[n + 1];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[k] = 0;
        
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
        pq.offer(new int[]{k, 0});
        
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int u = cur[0], d = cur[1];
            if (d > dist[u]) continue;
            if (graph.containsKey(u)) {
                for (int[] edge : graph.get(u)) {
                    int v = edge[0], w = edge[1];
                    if (dist[u] + w < dist[v]) {
                        dist[v] = dist[u] + w;
                        pq.offer(new int[]{v, dist[v]});
                    }
                }
            }
        }
        
        int maxDist = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == Integer.MAX_VALUE) return -1;
            maxDist = Math.max(maxDist, dist[i]);
        }
        return maxDist;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    int networkDelayTime(vector<vector<int>>& times, int n, int k) {
        vector<vector<pair<int,int>>> graph(n + 1);
        for (auto& t : times) {
            graph[t[0]].push_back({t[1], t[2]});
        }
        
        vector<int> dist(n + 1, INT_MAX);
        dist[k] = 0;
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
        pq.push({0, k});
        
        while (!pq.empty()) {
            auto [d, u] = pq.top(); pq.pop();
            if (d > dist[u]) continue;
            for (auto& [v, w] : graph[u]) {
                if (dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    pq.push({dist[v], v});
                }
            }
        }
        
        int maxDist = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == INT_MAX) return -1;
            maxDist = max(maxDist, dist[i]);
        }
        return maxDist;
    }
};
```

### 复杂度

- 时间：O(E log V)，E 为边数，V 为节点数（优先队列操作）
- 空间：O(V + E)，图的存储 + 距离数组 + 优先队列

---

## 17. 最短的桥 ⭐⭐⭐

**LeetCode 934 | Medium | BFS/DFS**

### 题目描述

给定一个二元方阵，其中 1 表示陆地，0 表示水。恰好有两个岛屿。求连接两个岛屿需要翻转的最少 0 的数量。

### 思路分析

- 先用 DFS 找到第一个岛屿，将其所有格子标记为 2，同时加入 BFS 队列
- 从第一个岛屿的所有格子出发做多源 BFS，逐层扩展
- 第一次遇到第二个岛屿的格子（值为 1）时，当前的层数就是最短桥的长度

### 代码实现

```python
from collections import deque

def shortestBridge(grid: list[list[int]]) -> int:
    m, n = len(grid), len(grid[0])
    island = deque()
    found = False
    
    # DFS 找到第一个岛屿
    def dfs(i, j):
        if not (0 <= i < m and 0 <= j < n) or grid[i][j] != 1:
            return
        grid[i][j] = 2
        island.append((i, j))
        dfs(i + 1, j)
        dfs(i - 1, j)
        dfs(i, j + 1)
        dfs(i, j - 1)
    
    # 找到第一个岛屿
    for i in range(m):
        if found:
            break
        for j in range(n):
            if grid[i][j] == 1:
                dfs(i, j)
                found = True
                break
    
    # BFS 扩展
    steps = 0
    while island:
        for _ in range(len(island)):
            i, j = island.popleft()
            for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
                if 0 <= ni < m and 0 <= nj < n:
                    if grid[ni][nj] == 1:
                        return steps
                    if grid[ni][nj] == 0:
                        grid[ni][nj] = 2
                        island.append((ni, nj))
        steps += 1
    
    return -1
```

**Java 版本**：

```java
class Solution {
    int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
    
    public int shortestBridge(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        Queue<int[]> queue = new LinkedList<>();
        boolean found = false;
        
        // DFS 找第一个岛屿
        for (int i = 0; i < m && !found; i++) {
            for (int j = 0; j < n && !found; j++) {
                if (grid[i][j] == 1) {
                    dfs(grid, i, j, queue);
                    found = true;
                }
            }
        }
        
        // BFS 扩展
        int steps = 0;
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int s = 0; s < size; s++) {
                int[] cell = queue.poll();
                for (int[] d : dirs) {
                    int ni = cell[0] + d[0], nj = cell[1] + d[1];
                    if (ni >= 0 && ni < m && nj >= 0 && nj < n) {
                        if (grid[ni][nj] == 1) return steps;
                        if (grid[ni][nj] == 0) {
                            grid[ni][nj] = 2;
                            queue.offer(new int[]{ni, nj});
                        }
                    }
                }
            }
            steps++;
        }
        return -1;
    }
    
    private void dfs(int[][] grid, int i, int j, Queue<int[]> queue) {
        if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] != 1) return;
        grid[i][j] = 2;
        queue.offer(new int[]{i, j});
        for (int[] d : dirs) {
            dfs(grid, i + d[0], j + d[1], queue);
        }
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
    int m, n;
    
    void dfs(vector<vector<int>>& grid, int i, int j, queue<pair<int,int>>& q) {
        if (i < 0 || i >= m || j < 0 || j >= n || grid[i][j] != 1) return;
        grid[i][j] = 2;
        q.push({i, j});
        for (auto& d : dirs) {
            dfs(grid, i + d[0], j + d[1], q);
        }
    }
public:
    int shortestBridge(vector<vector<int>>& grid) {
        m = grid.size(), n = grid[0].size();
        queue<pair<int,int>> q;
        bool found = false;
        
        for (int i = 0; i < m && !found; i++) {
            for (int j = 0; j < n && !found; j++) {
                if (grid[i][j] == 1) {
                    dfs(grid, i, j, q);
                    found = true;
                }
            }
        }
        
        int steps = 0;
        while (!q.empty()) {
            int size = q.size();
            while (size--) {
                auto [i, j] = q.front(); q.pop();
                for (auto& d : dirs) {
                    int ni = i + d[0], nj = j + d[1];
                    if (ni >= 0 && ni < m && nj >= 0 && nj < n) {
                        if (grid[ni][nj] == 1) return steps;
                        if (grid[ni][nj] == 0) {
                            grid[ni][nj] = 2;
                            q.push({ni, nj});
                        }
                    }
                }
            }
            steps++;
        }
        return -1;
    }
};
```

### 复杂度

- 时间：O(m × n)，DFS 访问第一个岛屿 + BFS 遍历水区域
- 空间：O(m × n)，DFS 递归栈 + BFS 队列

---

## 18. 打开转盘锁 ⭐⭐（双向 BFS 版本补充）

**LeetCode 752 | Medium | BFS/双向 BFS**

### 题目描述

一个 4 位密码锁，每次可以旋转一位。给定 deadends 和 target，求最少旋转次数。

### 思路分析

- 标准 BFS 从起点单向搜索
- **双向 BFS**：从起点和终点同时搜索，当两个搜索方向相遇时即为最短路径
- 双向 BFS 大幅减少搜索空间，每层节点数从 8^d 降到 2 × 8^(d/2)

### 代码实现

**双向 BFS 版本**：

```python
from collections import deque

def openLock(deadends: list[str], target: str) -> int:
    dead_set = set(deadends)
    if '0000' in dead_set:
        return -1
    if '0000' == target:
        return 0
    
    def get_neighbors(state):
        neighbors = []
        for i in range(4):
            for d in (-1, 1):
                new_digit = (int(state[i]) + d) % 10
                neighbors.append(state[:i] + str(new_digit) + state[i+1:])
        return neighbors
    
    begin = {'0000'}
    end = {target}
    visited = {'0000'}
    steps = 0
    
    while begin and end:
        steps += 1
        next_begin = set()
        
        for state in begin:
            for neighbor in get_neighbors(state):
                if neighbor in end:
                    return steps
                if neighbor in dead_set or neighbor in visited:
                    continue
                visited.add(neighbor)
                next_begin.add(neighbor)
        
        begin = next_begin
        
        # 优化：始终扩展较小的集合
        if len(begin) > len(end):
            begin, end = end, begin
    
    return -1
```

**Java 版本**：

```java
class Solution {
    public int openLock(String[] deadends, String target) {
        Set<String> deadSet = new HashSet<>(Arrays.asList(deadends));
        if (deadSet.contains("0000")) return -1;
        if (target.equals("0000")) return 0;
        
        Set<String> begin = new HashSet<>(), end = new HashSet<>();
        begin.add("0000");
        end.add(target);
        Set<String> visited = new HashSet<>(begin);
        int steps = 0;
        
        while (!begin.isEmpty() && !end.isEmpty()) {
            steps++;
            Set<String> next = new HashSet<>();
            
            for (String state : begin) {
                for (String neighbor : getNeighbors(state)) {
                    if (end.contains(neighbor)) return steps;
                    if (deadSet.contains(neighbor) || visited.contains(neighbor)) continue;
                    visited.add(neighbor);
                    next.add(neighbor);
                }
            }
            begin = next;
            if (begin.size() > end.size()) {
                Set<String> temp = begin;
                begin = end;
                end = temp;
            }
        }
        return -1;
    }
    
    private List<String> getNeighbors(String s) {
        List<String> list = new ArrayList<>();
        for (int i = 0; i < 4; i++) {
            for (int d = -1; d <= 1; d += 2) {
                char[] chars = s.toCharArray();
                chars[i] = (char) ((chars[i] - '0' + d + 10) % 10 + '0');
                list.add(new String(chars));
            }
        }
        return list;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    vector<string> getNeighbors(const string& s) {
        vector<string> neighbors;
        for (int i = 0; i < 4; i++) {
            for (int d = -1; d <= 1; d += 2) {
                string ns = s;
                ns[i] = (ns[i] - '0' + d + 10) % 10 + '0';
                neighbors.push_back(ns);
            }
        }
        return neighbors;
    }
public:
    int openLock(vector<string>& deadends, string target) {
        unordered_set<string> dead(deadends.begin(), deadends.end());
        if (dead.count("0000")) return -1;
        if (target == "0000") return 0;
        
        unordered_set<string> begin{"0000"}, end{target}, visited{"0000"};
        int steps = 0;
        
        while (!begin.empty() && !end.empty()) {
            steps++;
            unordered_set<string> next;
            
            for (const string& state : begin) {
                for (const string& neighbor : getNeighbors(state)) {
                    if (end.count(neighbor)) return steps;
                    if (dead.count(neighbor) || visited.count(neighbor)) continue;
                    visited.insert(neighbor);
                    next.insert(neighbor);
                }
            }
            begin = next;
            if (begin.size() > end.size()) swap(begin, end);
        }
        return -1;
    }
};
```

### 复杂度

- 时间：O(10^D / 2)，D = 4（双向 BFS 将搜索空间减半）
- 空间：O(10^D)，visited 集合

---

## 19. K 站中最便宜的航班 ⭐⭐⭐

**LeetCode 787 | Medium | 最短路径 (Bellman-Ford)**

### 题目描述

有 n 个城市和 m 条航班，每条航班有起点、终点和价格。从 src 出发，最多经过 k 站中转，找到到达 dst 的最便宜价格。如果不存在这样的路线，返回 -1。

### 思路分析

- **Bellman-Ford**：最多 k+1 条边（k 次中转 = k+1 条边），进行 k+1 轮松弛
- 每轮松弛需要上一轮的距离快照，避免同轮多次更新
- 也可用修改版 Dijkstra，但需要额外记录中转次数

### 代码实现

**Bellman-Ford 版本**：

```python
def findCheapestPrice(n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
    # Bellman-Ford: k+1 轮松弛
    dist = [float('inf')] * n
    dist[src] = 0
    
    for _ in range(k + 1):
        prev_dist = dist[:]  # 快照，避免同轮多次更新
        for u, v, w in flights:
            if prev_dist[u] != float('inf') and prev_dist[u] + w < dist[v]:
                dist[v] = prev_dist[u] + w
    
    return dist[dst] if dist[dst] != float('inf') else -1
```

**DFS + 记忆化版本**：

```python
from functools import lru_cache
from collections import defaultdict

def findCheapestPrice(n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
    graph = defaultdict(list)
    for u, v, w in flights:
        graph[u].append((v, w))
    
    memo = {}
    
    def dfs(node, stops):
        if node == dst:
            return 0
        if stops < 0:
            return float('inf')
        if (node, stops) in memo:
            return memo[(node, stops)]
        
        min_cost = float('inf')
        for neighbor, cost in graph[node]:
            min_cost = min(min_cost, cost + dfs(neighbor, stops - 1))
        
        memo[(node, stops)] = min_cost
        return min_cost
    
    result = dfs(src, k)
    return result if result != float('inf') else -1
```

**Java 版本**（Bellman-Ford）：

```java
class Solution {
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;
        
        for (int i = 0; i <= k; i++) {
            int[] prev = dist.clone();
            for (int[] f : flights) {
                int u = f[0], v = f[1], w = f[2];
                if (prev[u] != Integer.MAX_VALUE && prev[u] + w < dist[v]) {
                    dist[v] = prev[u] + w;
                }
            }
        }
        
        return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
        vector<int> dist(n, INT_MAX);
        dist[src] = 0;
        
        for (int i = 0; i <= k; i++) {
            vector<int> prev = dist;
            for (auto& f : flights) {
                int u = f[0], v = f[1], w = f[2];
                if (prev[u] != INT_MAX && prev[u] + w < dist[v]) {
                    dist[v] = prev[u] + w;
                }
            }
        }
        
        return dist[dst] == INT_MAX ? -1 : dist[dst];
    }
};
```

### 复杂度

- 时间：O(k × E)，E 为航班数
- 空间：O(n)，距离数组

---

## 20. 矩阵中的最长递增路径 ⭐⭐⭐

**LeetCode 329 | Hard | DFS + 记忆化**

### 题目描述

给定一个 m × n 整数矩阵，找出其中的最长递增路径的长度。对于每个单元格，可以往上、下、左、右四个方向移动。

### 思路分析

- 对每个单元格做 DFS，找到从该单元格出发的最长递增路径
- 用记忆化数组 `memo[i][j]` 记录从 (i,j) 出发的最长路径，避免重复计算
- 本质是 DAG 上的最长路径问题

### 代码实现

```python
def longestIncreasingPath(matrix: list[list[int]]) -> int:
    if not matrix:
        return 0
    m, n = len(matrix), len(matrix[0])
    memo = [[0] * n for _ in range(m)]
    
    def dfs(i, j):
        if memo[i][j] != 0:
            return memo[i][j]
        
        max_len = 1
        for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
            if 0 <= ni < m and 0 <= nj < n and matrix[ni][nj] > matrix[i][j]:
                max_len = max(max_len, 1 + dfs(ni, nj))
        
        memo[i][j] = max_len
        return max_len
    
    result = 0
    for i in range(m):
        for j in range(n):
            result = max(result, dfs(i, j))
    
    return result
```

**Java 版本**：

```java
class Solution {
    int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
    int m, n;
    int[][] memo;
    
    public int longestIncreasingPath(int[][] matrix) {
        m = matrix.length; n = matrix[0].length;
        memo = new int[m][n];
        int result = 0;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                result = Math.max(result, dfs(matrix, i, j));
            }
        }
        return result;
    }
    
    private int dfs(int[][] matrix, int i, int j) {
        if (memo[i][j] != 0) return memo[i][j];
        int maxLen = 1;
        
        for (int[] d : dirs) {
            int ni = i + d[0], nj = j + d[1];
            if (ni >= 0 && ni < m && nj >= 0 && nj < n && matrix[ni][nj] > matrix[i][j]) {
                maxLen = Math.max(maxLen, 1 + dfs(matrix, ni, nj));
            }
        }
        memo[i][j] = maxLen;
        return maxLen;
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
    int m, n;
    vector<vector<int>> memo;
    
    int dfs(vector<vector<int>>& matrix, int i, int j) {
        if (memo[i][j] != 0) return memo[i][j];
        int maxLen = 1;
        
        for (auto& d : dirs) {
            int ni = i + d[0], nj = j + d[1];
            if (ni >= 0 && ni < m && nj >= 0 && nj < n && matrix[ni][nj] > matrix[i][j]) {
                maxLen = max(maxLen, 1 + dfs(matrix, ni, nj));
            }
        }
        memo[i][j] = maxLen;
        return maxLen;
    }
public:
    int longestIncreasingPath(vector<vector<int>>& matrix) {
        m = matrix.size(), n = matrix[0].size();
        memo.assign(m, vector<int>(n, 0));
        int result = 0;
        
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                result = max(result, dfs(matrix, i, j));
        
        return result;
    }
};
```

### 复杂度

- 时间：O(m × n)，每个单元格计算一次
- 空间：O(m × n)，记忆化数组 + 递归栈

---

## 21. 单词接龙 II ⭐⭐⭐⭐

**LeetCode 126 | Hard | BFS**

### 题目描述

给定 beginWord、endWord 和 wordList，找到所有从 beginWord 到 endWord 的最短转换序列。每次只能改变一个字母，中间单词必须在 wordList 中。

### 思路分析

- 需要找到**所有**最短路径，而不仅仅是长度
- **BFS 分层搜索**：逐层扩展，记录每个节点的前驱节点
- 当找到 endWord 时停止 BFS，然后从 endWord 回溯构建所有路径
- 关键优化：同一层内首次访问的节点才加入下一层，避免遗漏等价路径

### 代码实现

```python
from collections import defaultdict, deque

def findLadders(beginWord: str, endWord: str, wordList: list[str]) -> list[list[str]]:
    word_set = set(wordList)
    if endWord not in word_set:
        return []
    
    # BFS 构建前驱图
    parents = defaultdict(list)  # node -> [predecessors]
    current_level = {beginWord}
    visited = {beginWord}
    found = False
    
    while current_level and not found:
        # 从 word_set 中移除当前层已访问的单词
        word_set -= current_level
        next_level = set()
        
        for word in current_level:
            for i in range(len(word)):
                for c in 'abcdefghijklmnopqrstuvwxyz':
                    new_word = word[:i] + c + word[i+1:]
                    if new_word in word_set:
                        next_level.add(new_word)
                        parents[new_word].append(word)
        
        current_level = next_level
        visited |= current_level
        if endWord in current_level:
            found = True
    
    if not found:
        return []
    
    # 从 endWord 回溯构建所有路径
    result = []
    
    def backtrack(word, path):
        if word == beginWord:
            result.append(path[::-1])
            return
        for parent in parents[word]:
            backtrack(parent, path + [parent])
    
    backtrack(endWord, [endWord])
    return result
```

**Java 版本**：

```java
class Solution {
    public List<List<String>> findLadders(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        List<List<String>> result = new ArrayList<>();
        if (!wordSet.contains(endWord)) return result;
        
        Map<String, List<String>> parents = new HashMap<>();
        Set<String> currentLevel = new HashSet<>();
        currentLevel.add(beginWord);
        boolean found = false;
        
        while (!currentLevel.isEmpty() && !found) {
            wordSet.removeAll(currentLevel);
            Set<String> nextLevel = new HashSet<>();
            
            for (String word : currentLevel) {
                char[] chars = word.toCharArray();
                for (int i = 0; i < chars.length; i++) {
                    char old = chars[i];
                    for (char c = 'a'; c <= 'z'; c++) {
                        chars[i] = c;
                        String newWord = new String(chars);
                        if (wordSet.contains(newWord)) {
                            nextLevel.add(newWord);
                            parents.computeIfAbsent(newWord, k -> new ArrayList<>()).add(word);
                        }
                    }
                    chars[i] = old;
                }
            }
            currentLevel = nextLevel;
            if (currentLevel.contains(endWord)) found = true;
        }
        
        if (found) {
            backtrack(result, parents, beginWord, endWord, new ArrayList<>());
        }
        return result;
    }
    
    private void backtrack(List<List<String>> result, Map<String, List<String>> parents,
                           String beginWord, String word, List<String> path) {
        path.add(0, word);
        if (word.equals(beginWord)) {
            result.add(new ArrayList<>(path));
        } else if (parents.containsKey(word)) {
            for (String parent : parents.get(word)) {
                backtrack(result, parents, beginWord, parent, path);
            }
        }
        path.remove(0);
    }
}
```

**C++ 版本**：

```cpp
class Solution {
public:
    vector<vector<string>> findLadders(string beginWord, string endWord, vector<string>& wordList) {
        unordered_set<string> wordSet(wordList.begin(), wordList.end());
        vector<vector<string>> result;
        if (!wordSet.count(endWord)) return result;
        
        unordered_map<string, vector<string>> parents;
        unordered_set<string> currentLevel{beginWord};
        bool found = false;
        
        while (!currentLevel.empty() && !found) {
            for (const string& w : currentLevel) wordSet.erase(w);
            unordered_set<string> nextLevel;
            
            for (const string& word : currentLevel) {
                string nw = word;
                for (int i = 0; i < nw.size(); i++) {
                    char old = nw[i];
                    for (char c = 'a'; c <= 'z'; c++) {
                        nw[i] = c;
                        if (wordSet.count(nw)) {
                            nextLevel.insert(nw);
                            parents[nw].push_back(word);
                        }
                    }
                    nw[i] = old;
                }
            }
            currentLevel = nextLevel;
            if (currentLevel.count(endWord)) found = true;
        }
        
        if (found) {
            vector<string> path;
            backtrack(result, parents, beginWord, endWord, path);
        }
        return result;
    }
    
    void backtrack(vector<vector<string>>& result, unordered_map<string, vector<string>>& parents,
                   const string& beginWord, const string& word, vector<string>& path) {
        path.push_back(word);
        if (word == beginWord) {
            reverse(path.begin(), path.end());
            result.push_back(path);
            reverse(path.begin(), path.end());
        } else if (parents.count(word)) {
            for (const string& parent : parents[word]) {
                backtrack(result, parents, beginWord, parent, path);
            }
        }
        path.pop_back();
    }
};
```

### 复杂度

- 时间：O(N × L² + N × L × 26)，N 为单词数，L 为单词长度
- 空间：O(N × L)，存储图和路径

---

## 22. 冗余连接 II ⭐⭐⭐⭐

**LeetCode 685 | Hard | 并查集**

### 题目描述

给定一个有向图（由一个根节点树加上一条额外边构成），返回一条可以删除的边，使得剩余部分是一棵有根树。如果有多个答案，返回最后出现的那条。

### 思路分析

有向图加一条边后可能出现两种情况：

1. **某个节点入度为 2**：存在两条边指向同一节点
   - 需要删除其中一条，使得图成为有根树
   - 尝试删除后一条边，检查是否形成有效树
   - 如果不行，删除前一条边

2. **存在环但所有节点入度为 1**：
   - 直接找到环中的最后一条边删除
   - 用并查集检测环

### 代码实现

```python
def findRedundantDirectedConnection(edges: list[list[int]]) -> list[int]:
    n = len(edges)
    parent = list(range(n + 1))
    
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    
    # 检测入度为 2 的节点
    node_with_two_parents = -1
    edge1, edge2 = None, None
    
    in_degree = [0] * (n + 1)
    for i, (u, v) in enumerate(edges):
        in_degree[v] += 1
        if in_degree[v] == 2:
            node_with_two_parents = v
            # 找到指向该节点的两条边
            for u2, v2 in edges:
                if v2 == v:
                    if edge1 is None:
                        edge1 = [u2, v2]
                    else:
                        edge2 = [u2, v2]
            break
    
    # 情况 1: 存在入度为 2 的节点
    if node_with_two_parents != -1:
        # 尝试删除 edge2
        parent = list(range(n + 1))
        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x
        
        has_cycle = False
        for u, v in edges:
            if [u, v] == edge2:
                continue
            pu, pv = find(u), find(v)
            if pu == pv:
                has_cycle = True
                break
            parent[pu] = pv
        
        if has_cycle:
            return edge1
        else:
            return edge2
    
    # 情况 2: 存在环，用并查集找最后一条形成环的边
    parent = list(range(n + 1))
    for u, v in edges:
        pu, pv = find(u), find(v)
        if pu == pv:
            return [u, v]
        parent[pu] = pv
    
    return []
```

**Java 版本**：

```java
class Solution {
    int[] parent;
    
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    
    public int[] findRedundantDirectedConnection(int[][] edges) {
        int n = edges.length;
        int[] inDegree = new int[n + 1];
        int[] parentOfTwo = null;
        
        // 找入度为 2 的节点
        for (int[] edge : edges) {
            inDegree[edge[1]]++;
            if (inDegree[edge[1]] == 2) {
                parentOfTwo = edge;
                break;
            }
        }
        
        if (parentOfTwo != null) {
            // 尝试删除 parentOfTwo
            parent = new int[n + 1];
            for (int i = 1; i <= n; i++) parent[i] = i;
            
            boolean hasCycle = false;
            int[] edgeToRemove = parentOfTwo;
            
            for (int[] edge : edges) {
                if (edge == parentOfTwo) continue;
                int pu = find(edge[0]), pv = find(edge[1]);
                if (pu == pv) {
                    hasCycle = true;
                    break;
                }
                parent[pu] = pv;
            }
            
            if (hasCycle) {
                // 找到另一条指向 parentOfTwo[1] 的边
                for (int[] edge : edges) {
                    if (edge[1] == parentOfTwo[1] && edge != parentOfTwo) {
                        return edge;
                    }
                }
            }
            return parentOfTwo;
        }
        
        // 无入度为 2 的节点，直接找环
        parent = new int[n + 1];
        for (int i = 1; i <= n; i++) parent[i] = i;
        
        for (int[] edge : edges) {
            int pu = find(edge[0]), pv = find(edge[1]);
            if (pu == pv) return edge;
            parent[pu] = pv;
        }
        
        return new int[0];
    }
}
```

**C++ 版本**：

```cpp
class Solution {
    vector<int> parent;
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
public:
    vector<int> findRedundantDirectedConnection(vector<vector<int>>& edges) {
        int n = edges.size();
        vector<int> inDegree(n + 1, 0);
        vector<int>* edge1 = nullptr, *edge2 = nullptr;
        
        // 找入度为 2 的节点
        for (auto& edge : edges) {
            inDegree[edge[1]]++;
            if (inDegree[edge[1]] == 2) {
                for (auto& e : edges) {
                    if (e[1] == edge[1]) {
                        if (!edge1) edge1 = &e;
                        else edge2 = &e;
                    }
                }
                break;
            }
        }
        
        if (edge2) {
            // 尝试删除 edge2
            parent.resize(n + 1);
            iota(parent.begin(), parent.end(), 0);
            
            bool hasCycle = false;
            for (auto& edge : edges) {
                if (&edge == edge2) continue;
                int pu = find(edge[0]), pv = find(edge[1]);
                if (pu == pv) { hasCycle = true; break; }
                parent[pu] = pv;
            }
            
            return hasCycle ? *edge1 : *edge2;
        }
        
        // 无入度为 2 的节点
        parent.resize(n + 1);
        iota(parent.begin(), parent.end(), 0);
        
        for (auto& edge : edges) {
            int pu = find(edge[0]), pv = find(edge[1]);
            if (pu == pv) return edge;
            parent[pu] = pv;
        }
        
        return {};
    }
};
```

### 复杂度

- 时间：O(n × α(n))，n 为边数，α 为反阿克曼函数
- 空间：O(n)，并查集数组

---

*专题 5 补充题目共 15 道，涵盖 BFS/DFS/并查集/拓扑排序/最短路径/记忆化搜索等核心图论算法。*
