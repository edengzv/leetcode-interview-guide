# 专题 4: 二叉树

> 面试最高频专题之一，遍历和递归是核心

## 📋 题目列表

### 🟢 Easy (13题)
### 🟡 Medium (14题)
### 🔴 Hard (3题)

---

## 二叉树定义（面试必备）

**Python**：
```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

---

## 1. 二叉树遍历（前序/中序/后序）⭐⭐⭐

**LeetCode 144/94/145 | Easy**

### 思路分析
三种遍历的递归写法非常简单，面试常考**迭代写法**。

### 代码实现

**前序遍历（迭代）**：
```python
def preorderTraversal(root: TreeNode) -> list[int]:
    if not root: return []
    stack, result = [root], []
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right: stack.append(node.right)  # 右先入栈
        if node.left: stack.append(node.left)    # 左后入栈，先弹出
    return result
```

**中序遍历（迭代）**：
```python
def inorderTraversal(root: TreeNode) -> list[int]:
    stack, result, curr = [], [], root
    while stack or curr:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        result.append(curr.val)
        curr = curr.right
    return result
```

**后序遍历（迭代）**：
```python
def postorderTraversal(root: TreeNode) -> list[int]:
    if not root: return []
    stack, result = [root], []
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.left: stack.append(node.left)
        if node.right: stack.append(node.right)
    return result[::-1]  # 反转得到后序
```

### 递归模板（面试白板必写）
```python
# 前序
def preorder(node):
    if not node: return
    visit(node)           # 根
    preorder(node.left)   # 左
    preorder(node.right)  # 右

# 中序
def inorder(node):
    if not node: return
    inorder(node.left)    # 左
    visit(node)           # 根
    inorder(node.right)   # 右

# 后序
def postorder(node):
    if not node: return
    postorder(node.left)  # 左
    postorder(node.right) # 右
    visit(node)           # 根
```

---

## 2. 二叉树的层序遍历 ⭐⭐⭐

**LeetCode 102 | Medium**

### 题目描述
返回二叉树的层序遍历结果（从上到下，从左到右）。

### 思路分析
- BFS 标准写法：用队列，每层记录节点数
- 也可以 DFS 按深度记录

### 代码实现

**BFS 版本**：
```python
from collections import deque

def levelOrder(root: TreeNode) -> list[list[int]]:
    if not root: return []
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        level = []
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

**DFS 版本**：
```python
def levelOrder(root: TreeNode) -> list[list[int]]:
    result = []
    def dfs(node, depth):
        if not node: return
        if depth == len(result):
            result.append([])
        result[depth].append(node.val)
        dfs(node.left, depth + 1)
        dfs(node.right, depth + 1)
    dfs(root, 0)
    return result
```

### 面试追问
1. 锯齿形层序遍历（左右交替）？→ BFS + 每层反转
2. 层序遍历的右视图？→ BFS 取每层最后一个

---

## 3. 二叉树的最大深度 ⭐⭐⭐

**LeetCode 104 | Easy**

### 代码实现

```python
def maxDepth(root: TreeNode) -> int:
    if not root: return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))
```

### 迭代版（层序遍历）
```python
def maxDepth(root: TreeNode) -> int:
    if not root: return 0
    depth = 0
    queue = deque([root])
    while queue:
        depth += 1
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
    return depth
```

---

## 4. 对称二叉树 ⭐⭐⭐

**LeetCode 101 | Easy**

### 题目描述
检查二叉树是否轴对称。

### 思路分析
- 递归：左子树的左孩子 == 右子树的右孩子，且左子树的右孩子 == 右子树的左孩子
- 迭代：用队列同时遍历左右子树

### 代码实现

```python
def isSymmetric(root: TreeNode) -> bool:
    def check(left, right):
        if not left and not right: return True
        if not left or not right: return False
        return (left.val == right.val and 
                check(left.left, right.right) and 
                check(left.right, left.left))
    return check(root, root)
```

---

## 5. 二叉树的最近公共祖先 ⭐⭐⭐

**LeetCode 236 | Medium**

### 题目描述
给定二叉树，找到两个节点的最近公共祖先。

### 思路分析
- 递归：如果当前节点是 p 或 q，返回当前节点
- 分别在左右子树查找，如果两边都找到，当前节点就是 LCA
- 如果只有一边找到，返回那一边的结果

### 代码实现

```python
def lowestCommonAncestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    if not root or root == p or root == q:
        return root
    
    left = lowestCommonAncestor(root.left, p, q)
    right = lowestCommonAncestor(root.right, p, q)
    
    if left and right:
        return root  # p 和 q 分别在两侧
    return left or right  # 都在同一侧
```

### 如果是 BST？
```python
def lowestCommonAncestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    if p.val < root.val and q.val < root.val:
        return lowestCommonAncestor(root.left, p, q)
    if p.val > root.val and q.val > root.val:
        return lowestCommonAncestor(root.right, p, q)
    return root
```

---

## 6. 从前序与中序遍历构造二叉树 ⭐⭐⭐

**LeetCode 105 | Medium**

### 题目描述
根据前序遍历和中序遍历构造二叉树。

### 思路分析
- 前序遍历的第一个元素是根节点
- 在中序遍历中找到根节点，左边是左子树，右边是右子树
- 递归构造

### 代码实现

```python
def buildTree(preorder: list[int], inorder: list[int]) -> TreeNode:
    if not preorder: return None
    
    root_val = preorder[0]
    root = TreeNode(root_val)
    
    # 在中序中找到根的位置
    idx = inorder.index(root_val)
    
    root.left = buildTree(preorder[1:idx+1], inorder[:idx])
    root.right = buildTree(preorder[idx+1:], inorder[idx+1:])
    
    return root
```

**优化版（用哈希表避免 index 查找）**：
```python
def buildTree(preorder: list[int], inorder: list[int]) -> TreeNode:
    in_map = {val: i for i, val in enumerate(inorder)}
    
    def build(pre_start, pre_end, in_start, in_end):
        if pre_start > pre_end: return None
        root_val = preorder[pre_start]
        root = TreeNode(root_val)
        idx = in_map[root_val]
        left_size = idx - in_start
        
        root.left = build(pre_start + 1, pre_start + left_size, in_start, idx - 1)
        root.right = build(pre_start + left_size + 1, pre_end, idx + 1, in_end)
        return root
    
    return build(0, len(preorder) - 1, 0, len(inorder) - 1)
```

---

## 7. 二叉树中的最大路径和 ⭐⭐⭐

**LeetCode 124 | Hard**

### 题目描述
二叉树中路径被定义为任意节点序列。返回最大路径和。

### 思路分析
- 对每个节点，计算经过该节点的最大路径和
- 一个节点贡献的最大值 = 节点值 + max(左子树贡献, 0) + max(右子树贡献, 0)
- 向上返回：节点值 + max(左子树贡献, 右子树贡献, 0)

### 代码实现

```python
def maxPathSum(root: TreeNode) -> int:
    max_sum = float('-inf')
    
    def max_gain(node):
        nonlocal max_sum
        if not node: return 0
        
        # 递归计算左右子树的最大贡献（负数取 0）
        left_gain = max(max_gain(node.left), 0)
        right_gain = max(max_gain(node.right), 0)
        
        # 经过当前节点的最大路径
        max_sum = max(max_sum, node.val + left_gain + right_gain)
        
        # 返回当前节点能向上贡献的最大值
        return node.val + max(left_gain, right_gain)
    
    max_gain(root)
    return max_sum
```

### 复杂度
- 时间：O(n)
- 空间：O(h) — 递归栈，h 为树高

---

## 8. 二叉树的序列化与反序列化 ⭐⭐⭐

**LeetCode 297 | Hard**

### 题目描述
将二叉树序列化为字符串，并能从字符串反序列化回二叉树。

### 思路分析
- 前序遍历序列化，用特殊字符表示 null
- 反序列化时按相同顺序重建

### 代码实现

```python
def serialize(root: TreeNode) -> str:
    """前序遍历序列化"""
    def preorder(node):
        if not node:
            vals.append('#')
            return
        vals.append(str(node.val))
        preorder(node.left)
        preorder(node.right)
    
    vals = []
    preorder(root)
    return ','.join(vals)

def deserialize(data: str) -> TreeNode:
    """前序遍历反序列化"""
    def build():
        val = next(vals)
        if val == '#':
            return None
        node = TreeNode(int(val))
        node.left = build()
        node.right = build()
        return node
    
    vals = iter(data.split(','))
    return build()
```

**层序遍历版本**：
```python
from collections import deque

def serialize(root):
    if not root: return ""
    result = []
    queue = deque([root])
    while queue:
        node = queue.popleft()
        if node:
            result.append(str(node.val))
            queue.append(node.left)
            queue.append(node.right)
        else:
            result.append('#')
    return ','.join(result)

def deserialize(data):
    if not data: return None
    vals = deque(data.split(','))
    root = TreeNode(int(vals.popleft()))
    queue = deque([root])
    while queue:
        node = queue.popleft()
        left_val = vals.popleft()
        right_val = vals.popleft()
        if left_val != '#':
            node.left = TreeNode(int(left_val))
            queue.append(node.left)
        if right_val != '#':
            node.right = TreeNode(int(right_val))
            queue.append(node.right)
    return root
```

---

## 9. 验证二叉搜索树 ⭐⭐⭐

**LeetCode 98 | Medium**

### 题目描述
验证一棵二叉树是否是有效的二叉搜索树。

### 思路分析
- BST 性质：中序遍历是严格递增的
- 或者：每个节点有上下界约束
- 常见错误：只比较节点和直接子节点，需要和整个子树比较

### 代码实现

**上下界法**：
```python
def isValidBST(root: TreeNode) -> bool:
    def validate(node, low=float('-inf'), high=float('inf')):
        if not node: return True
        if node.val <= low or node.val >= high:
            return False
        return (validate(node.left, low, node.val) and 
                validate(node.right, node.val, high))
    return validate(root)
```

**中序遍历法**：
```python
def isValidBST(root: TreeNode) -> bool:
    prev = float('-inf')
    def inorder(node):
        nonlocal prev
        if not node: return True
        if not inorder(node.left): return False
        if node.val <= prev: return False
        prev = node.val
        return inorder(node.right)
    return inorder(root)
```

---

## 10. 不同的二叉搜索树 ⭐⭐

**LeetCode 96 | Medium**

### 题目描述
给定 n，求由 1...n 为节点组成的不同 BST 的数量。

### 思路分析
- 卡特兰数：G(n) = Σ G(i-1) * G(n-i)，i 从 1 到 n
- DP：dp[i] 表示 i 个节点能组成的 BST 数量

### 代码实现

```python
def numTrees(n: int) -> int:
    dp = [0] * (n + 1)
    dp[0] = dp[1] = 1
    for i in range(2, n + 1):
        for j in range(1, i + 1):
            dp[i] += dp[j - 1] * dp[i - j]
    return dp[n]
```

### 复杂度
- 时间：O(n²)
- 空间：O(n)

---

*专题 4 共 10 道核心题目...*
