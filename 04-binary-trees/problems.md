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

## 11. 二叉树的最小深度 ⭐⭐

**LeetCode 111 | Easy | DFS**

### 题目描述
给定一个二叉树，找出其最小深度。最小深度是从根节点到最近叶子节点的最短路径上的节点数量。

### 思路分析
- 注意：叶子节点是左右子节点都为 null 的节点
- 如果只有左子树或只有右子树，最小深度在存在的那个子树中

### 代码实现

**Python**：
```python
def minDepth(root: TreeNode) -> int:
    if not root: return 0
    if not root.left: return 1 + minDepth(root.right)
    if not root.right: return 1 + minDepth(root.left)
    return 1 + min(minDepth(root.left), minDepth(root.right))
```

**BFS 版本（更快找到最小深度）**：
```python
from collections import deque

def minDepth(root: TreeNode) -> int:
    if not root: return 0
    queue = deque([(root, 1)])
    while queue:
        node, depth = queue.popleft()
        if not node.left and not node.right:
            return depth
        if node.left:
            queue.append((node.left, depth + 1))
        if node.right:
            queue.append((node.right, depth + 1))
```

### 复杂度
- 时间：O(n)
- 空间：O(n) — BFS 队列或递归栈

---

## 12. 翻转二叉树 ⭐⭐

**LeetCode 226 | Easy | 递归**

### 题目描述
翻转一棵二叉树。

### 代码实现

**递归法**：
```python
def invertTree(root: TreeNode) -> TreeNode:
    if not root: return None
    root.left, root.right = root.right, root.left
    invertTree(root.left)
    invertTree(root.right)
    return root
```

**迭代法（层序遍历）**：
```python
from collections import deque

def invertTree(root: TreeNode) -> TreeNode:
    if not root: return None
    queue = deque([root])
    while queue:
        node = queue.popleft()
        node.left, node.right = node.right, node.left
        if node.left: queue.append(node.left)
        if node.right: queue.append(node.right)
    return root
```

---

## 13. 平衡二叉树 ⭐⭐

**LeetCode 110 | Easy | DFS**

### 题目描述
判断一棵二叉树是否是高度平衡的二叉树。

### 思路分析
- 自底向上计算高度，如果发现子树不平衡，立即返回 -1
- 避免重复计算高度

### 代码实现

**Python**：
```python
def isBalanced(root: TreeNode) -> bool:
    def check_height(node):
        if not node: return 0
        left = check_height(node.left)
        if left == -1: return -1
        right = check_height(node.right)
        if right == -1: return -1
        if abs(left - right) > 1:
            return -1
        return 1 + max(left, right)
    
    return check_height(root) != -1
```

### 复杂度
- 时间：O(n)
- 空间：O(h) — 递归栈

---

## 14. 左叶子之和 ⭐

**LeetCode 404 | Easy | DFS**

### 题目描述
计算二叉树中所有左叶子节点的值之和。

### 代码实现

**Python**：
```python
def sumOfLeftLeaves(root: TreeNode) -> int:
    if not root: return 0
    total = 0
    if root.left:
        if not root.left.left and not root.left.right:
            total += root.left.val
        else:
            total += sumOfLeftLeaves(root.left)
    total += sumOfLeftLeaves(root.right)
    return total
```

---

## 15. 完全二叉树的节点个数 ⭐⭐

**LeetCode 222 | Medium | 二分**

### 题目描述
给出一个完全二叉树，求节点总数。

### 思路分析
- 完全二叉树除了最后一层，其他层都是满的
- 计算左右子树的高度，如果相等则是满二叉树，直接用 2^h - 1
- 如果不等，递归计算

### 代码实现

**Python**：
```python
def countNodes(root: TreeNode) -> int:
    if not root: return 0
    
    # 计算左子树高度
    left_height = 0
    node = root.left
    while node:
        left_height += 1
        node = node.left
    
    # 计算右子树高度
    right_height = 0
    node = root.right
    while node:
        right_height += 1
        node = node.right
    
    if left_height == right_height:
        # 左子树是满二叉树
        return (1 << left_height) + countNodes(root.right)
    else:
        # 右子树是满二叉树
        return (1 << right_height) + countNodes(root.left)
```

### 复杂度
- 时间：O(log²n)
- 空间：O(log n) — 递归栈

---

## 16. 路径总和 ⭐⭐

**LeetCode 112 | Easy | DFS**

### 题目描述
判断二叉树中是否存在根节点到叶子节点的路径，使得路径上所有节点值之和等于目标和。

### 代码实现

**Python**：
```python
def hasPathSum(root: TreeNode, targetSum: int) -> bool:
    if not root: return False
    if not root.left and not root.right:
        return targetSum == root.val
    return (hasPathSum(root.left, targetSum - root.val) or 
            hasPathSum(root.right, targetSum - root.val))
```

---

## 17. 二叉树的直径 ⭐⭐

**LeetCode 543 | Easy | DFS**

### 题目描述
计算二叉树的直径长度（任意两个节点路径长度中的最大值）。

### 思路分析
- 直径 = 左子树深度 + 右子树深度
- 在计算深度的同时更新最大直径

### 代码实现

**Python**：
```python
def diameterOfBinaryTree(root: TreeNode) -> int:
    max_diameter = 0
    
    def depth(node):
        nonlocal max_diameter
        if not node: return 0
        left = depth(node.left)
        right = depth(node.right)
        max_diameter = max(max_diameter, left + right)
        return 1 + max(left, right)
    
    depth(root)
    return max_diameter
```

---

## 18. 二叉树的右视图 ⭐⭐⭐

**LeetCode 199 | Medium | BFS/DFS**

### 题目描述
返回二叉树的右视图（从右侧看，从上到下能看到的节点值）。

### 思路分析
- BFS：取每层最后一个节点
- DFS：优先遍历右子树，记录每层第一个访问的节点

### 代码实现

**BFS 版本**：
```python
from collections import deque

def rightSideView(root: TreeNode) -> list[int]:
    if not root: return []
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i == level_size - 1:
                result.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
    
    return result
```

**DFS 版本**：
```python
def rightSideView(root: TreeNode) -> list[int]:
    result = []
    
    def dfs(node, depth):
        if not node: return
        if depth == len(result):
            result.append(node.val)
        dfs(node.right, depth + 1)  # 先右后左
        dfs(node.left, depth + 1)
    
    dfs(root, 0)
    return result
```

---

## 19. 从中序与后序遍历序列构造二叉树 ⭐⭐

**LeetCode 106 | Medium | 递归**

### 题目描述
根据中序遍历和后序遍历构造二叉树。

### 思路分析
- 后序遍历的最后一个元素是根节点
- 在中序遍历中找到根节点，左边是左子树，右边是右子树
- 递归构造

### 代码实现

**Python**：
```python
def buildTree(inorder: list[int], postorder: list[int]) -> TreeNode:
    in_map = {val: i for i, val in enumerate(inorder)}
    
    def build(in_start, in_end, post_start, post_end):
        if in_start > in_end: return None
        root_val = postorder[post_end]
        root = TreeNode(root_val)
        idx = in_map[root_val]
        right_size = in_end - idx
        
        root.right = build(idx + 1, in_end, post_end - right_size, post_end - 1)
        root.left = build(in_start, idx - 1, post_start, post_end - right_size - 1)
        return root
    
    return build(0, len(inorder) - 1, 0, len(postorder) - 1)
```

### 复杂度
- 时间：O(n)
- 空间：O(n) — 哈希表 + 递归栈

---

## 20. 路径总和 II ⭐⭐

**LeetCode 113 | Medium | DFS**

### 题目描述
返回所有从根节点到叶子节点路径总和等于目标和的路径。

### 代码实现

**Python**：
```python
def pathSum(root: TreeNode, targetSum: int) -> list[list[int]]:
    result = []
    
    def dfs(node, path, remaining):
        if not node: return
        path.append(node.val)
        if not node.left and not node.right and remaining == node.val:
            result.append(path[:])
        dfs(node.left, path, remaining - node.val)
        dfs(node.right, path, remaining - node.val)
        path.pop()
    
    dfs(root, [], targetSum)
    return result
```

---

## 21. 二叉树展开为链表 ⭐⭐

**LeetCode 114 | Medium | 递归**

### 题目描述
将二叉树展开为单链表（前序遍历顺序），使用原地算法。

### 思路分析
- 后序遍历（右→左→根），每次将当前节点的右指针指向前一个节点
- 或者：找到左子树的最右节点，将右子树接上去

### 代码实现

**后序遍历法**：
```python
def flatten(root: TreeNode) -> None:
    prev = None
    
    def dfs(node):
        nonlocal prev
        if not node: return
        dfs(node.right)
        dfs(node.left)
        node.right = prev
        node.left = None
        prev = node
    
    dfs(root)
```

**迭代法**：
```python
def flatten(root: TreeNode) -> None:
    curr = root
    while curr:
        if curr.left:
            # 找到左子树的最右节点
            predecessor = curr.left
            while predecessor.right:
                predecessor = predecessor.right
            predecessor.right = curr.right
            curr.right = curr.left
            curr.left = None
        curr = curr.right
```

---

## 22. 填充每个节点的下一个右侧节点指针 ⭐⭐

**LeetCode 116 | Medium | BFS**

### 题目描述
给定一个完美二叉树，填充每个节点的 next 指针，指向其下一个右侧节点。

### 代码实现

**BFS 版本**：
```python
def connect(root: 'Node') -> 'Node':
    if not root: return None
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i < level_size - 1:
                node.next = queue[0]
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
    
    return root
```

**递归版本（利用 next 指针）**：
```python
def connect(root: 'Node') -> 'Node':
    if not root or not root.left: return root
    root.left.next = root.right
    if root.next:
        root.right.next = root.next.left
    connect(root.left)
    connect(root.right)
    return root
```

---

## 23. 填充每个节点的下一个右侧节点指针 II ⭐⭐

**LeetCode 117 | Medium | BFS**

### 题目描述
同 116 题，但是二叉树不一定是完美二叉树。

### 代码实现

**BFS 版本**：
```python
def connect(root: 'Node') -> 'Node':
    if not root: return None
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i < level_size - 1:
                node.next = queue[0]
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
    
    return root
```

**常数空间迭代法**：
```python
def connect(root: 'Node') -> 'Node':
    curr = root
    while curr:
        dummy = Node(0)
        tail = dummy
        while curr:
            if curr.left:
                tail.next = curr.left
                tail = tail.next
            if curr.right:
                tail.next = curr.right
                tail = tail.next
            curr = curr.next
        curr = dummy.next
    return root
```

---

## 24. 二叉搜索树的最近公共祖先 ⭐⭐

**LeetCode 235 | Medium | BST**

### 题目描述
给定二叉搜索树，找到两个节点的最近公共祖先。

### 思路分析
- 利用 BST 性质：如果 p 和 q 在根的两侧，根就是 LCA
- 如果都在左侧，递归左子树；都在右侧，递归右子树

### 代码实现

**递归法**：
```python
def lowestCommonAncestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    if p.val < root.val and q.val < root.val:
        return lowestCommonAncestor(root.left, p, q)
    if p.val > root.val and q.val > root.val:
        return lowestCommonAncestor(root.right, p, q)
    return root
```

**迭代法**：
```python
def lowestCommonAncestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root
    return root
```

---

## 25. 不同的二叉搜索树 II ⭐⭐

**LeetCode 95 | Medium | 递归**

### 题目描述
给定 n，生成所有由 1...n 为节点组成的不同 BST。

### 代码实现

**Python**：
```python
def generateTrees(n: int) -> list[TreeNode]:
    def build(start, end):
        if start > end:
            return [None]
        result = []
        for i in range(start, end + 1):
            left_trees = build(start, i - 1)
            right_trees = build(i + 1, end)
            for left in left_trees:
                for right in right_trees:
                    root = TreeNode(i)
                    root.left = left
                    root.right = right
                    result.append(root)
        return result
    
    return build(1, n) if n > 0 else []
```

### 复杂度
- 时间：O(C_n)，C_n 为第 n 个卡特兰数
- 空间：O(C_n) — 存储所有树

---

## 26. 打家劫舍 III ⭐⭐

**LeetCode 337 | Medium | 树形DP**

### 题目描述
小偷发现所有房屋排列成一棵二叉树。不能同时打劫直接相连的两个房屋。求最大金额。

### 思路分析
- 树形DP：对每个节点，返回 (偷, 不偷) 两种情况的最大值
- 偷当前节点：不能偷子节点
- 不偷当前节点：可以偷也可以不偷子节点，取最大值

### 代码实现

**Python**：
```python
def rob(root: TreeNode) -> int:
    def dfs(node):
        if not node:
            return (0, 0)  # (偷, 不偷)
        
        left = dfs(node.left)
        right = dfs(node.right)
        
        # 偷当前节点：不能偷子节点
        rob_current = node.val + left[1] + right[1]
        # 不偷当前节点：子节点可以偷或不偷，取最大值
        not_rob_current = max(left) + max(right)
        
        return (rob_current, not_rob_current)
    
    return max(dfs(root))
```

### 复杂度
- 时间：O(n)
- 空间：O(h) — 递归栈

---

## 27. 二叉树的前序遍历（迭代）⭐⭐⭐

**LeetCode 144 | Easy | 迭代**

### 代码实现

```python
def preorderTraversal(root: TreeNode) -> list[int]:
    if not root: return []
    stack, result = [root], []
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right: stack.append(node.right)
        if node.left: stack.append(node.left)
    return result
```

---

## 28. 二叉树的中序遍历（迭代）⭐⭐⭐

**LeetCode 94 | Easy | 迭代**

### 代码实现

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

---

## 29. 二叉树的后序遍历（迭代）⭐⭐⭐

**LeetCode 145 | Easy | 迭代**

### 代码实现

```python
def postorderTraversal(root: TreeNode) -> list[int]:
    if not root: return []
    stack, result = [root], []
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.left: stack.append(node.left)
        if node.right: stack.append(node.right)
    return result[::-1]
```

---

## 30. 二叉搜索树中第 K 小的元素 ⭐⭐⭐

**LeetCode 230 | Medium | BST**

### 题目描述
给定二叉搜索树，找出其中第 k 小的元素。

### 思路分析
- BST 中序遍历是递增的
- 中序遍历到第 k 个元素即为答案

### 代码实现

**Python**：
```python
def kthSmallest(root: TreeNode, k: int) -> int:
    stack = []
    curr = root
    count = 0
    
    while stack or curr:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        count += 1
        if count == k:
            return curr.val
        curr = curr.right
```

### 复杂度
- 时间：O(h + k)，h 为树高
- 空间：O(h)

---

## 31. 二叉搜索树迭代器 ⭐⭐

**LeetCode 173 | Medium | 迭代器**

### 题目描述
实现 BST 的迭代器，支持 next() 和 hasNext()。

### 代码实现

**Python**：
```python
class BSTIterator:
    def __init__(self, root: TreeNode):
        self.stack = []
        self._push_left(root)
    
    def _push_left(self, node):
        while node:
            self.stack.append(node)
            node = node.left
    
    def next(self) -> int:
        node = self.stack.pop()
        self._push_left(node.right)
        return node.val
    
    def hasNext(self) -> bool:
        return len(self.stack) > 0
```

---

## 32. 有序数组转换二叉搜索树 ⭐⭐

**LeetCode 108 | Easy | 递归**

### 题目描述
将一个升序数组转换为高度平衡的二叉搜索树。

### 代码实现

**Python**：
```python
def sortedArrayToBST(nums: list[int]) -> TreeNode:
    def build(left, right):
        if left > right: return None
        mid = (left + right) // 2
        root = TreeNode(nums[mid])
        root.left = build(left, mid - 1)
        root.right = build(mid + 1, right)
        return root
    
    return build(0, len(nums) - 1)
```

---

## 33. 有序链表转换二叉搜索树 ⭐⭐

**LeetCode 109 | Medium | 递归**

### 题目描述
将一个升序链表转换为高度平衡的二叉搜索树。

### 思路分析
- 快慢指针找中点作为根
- 递归构造左右子树

### 代码实现

**Python**：
```python
def sortedListToBST(head: ListNode) -> TreeNode:
    if not head: return None
    if not head.next: return TreeNode(head.val)
    
    # 快慢指针找中点
    slow = fast = head
    prev = None
    while fast and fast.next:
        prev = slow
        slow = slow.next
        fast = fast.next.next
    
    prev.next = None  # 断开左半部分
    root = TreeNode(slow.val)
    root.left = sortedListToBST(head)
    root.right = sortedListToBST(slow.next)
    return root
```

---

## 34. 二叉树的所有路径 ⭐⭐

**LeetCode 257 | Easy | DFS**

### 题目描述
返回所有从根节点到叶子节点的路径。

### 代码实现

**Python**：
```python
def binaryTreePaths(root: TreeNode) -> list[str]:
    result = []
    
    def dfs(node, path):
        if not node: return
        path += str(node.val)
        if not node.left and not node.right:
            result.append(path)
            return
        dfs(node.left, path + "->")
        dfs(node.right, path + "->")
    
    dfs(root, "")
    return result
```

---

## 35. 最大二叉树 ⭐⭐

**LeetCode 654 | Medium | 递归**

### 题目描述
给定一个不含重复元素的整数数组，每次选择最大值作为根，左边为左子树，右边为右子树。

### 代码实现

**Python**：
```python
def constructMaximumBinaryTree(nums: list[int]) -> TreeNode:
    if not nums: return None
    max_idx = nums.index(max(nums))
    root = TreeNode(nums[max_idx])
    root.left = constructMaximumBinaryTree(nums[:max_idx])
    root.right = constructMaximumBinaryTree(nums[max_idx+1:])
    return root
```

**单调栈 O(n) 版本**：
```python
def constructMaximumBinaryTree(nums: list[int]) -> TreeNode:
    stack = []  # 单调递减栈
    for num in nums:
        node = TreeNode(num)
        last_popped = None
        while stack and stack[-1].val < num:
            last_popped = stack.pop()
        node.left = last_popped
        if stack:
            stack[-1].right = node
        stack.append(node)
    return stack[0] if stack else None
```

---

*专题 4 补充完成，共 35 题*
