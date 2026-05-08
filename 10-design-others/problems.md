# 专题 10: 设计与其他

> 面试中的设计题考察系统设计能力和代码组织能力

## 📋 题目列表

### 🟢 Easy (4题)
### 🟡 Medium (10题)
### 🔴 Hard (6题)

---

## 1. LRU 缓存 ⭐⭐⭐

**LeetCode 146 | Medium**

### 题目描述
设计一个 LRU（最近最少使用）缓存结构，支持 get 和 put 操作，时间复杂度 O(1)。

### 思路分析
- 哈希表 + 双向链表
- 哈希表提供 O(1) 查找
- 双向链表维护使用顺序（最近使用的在尾部）

### 代码实现

```python
class DLinkedNode:
    def __init__(self, key=0, value=0):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}
        # 创建虚拟头尾节点
        self.head = DLinkedNode()
        self.tail = DLinkedNode()
        self.head.next = self.tail
        self.tail.prev = self.head
        self.size = 0
    
    def _add_node(self, node):
        """在尾部添加节点"""
        node.prev = self.tail.prev
        node.next = self.tail
        self.tail.prev.next = node
        self.tail.prev = node
    
    def _remove_node(self, node):
        """移除节点"""
        node.prev.next = node.next
        node.next.prev = node.prev
    
    def _move_to_tail(self, node):
        """将节点移到尾部"""
        self._remove_node(node)
        self._add_node(node)
    
    def _pop_head(self):
        """移除头节点"""
        node = self.head.next
        self._remove_node(node)
        return node
    
    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._move_to_tail(node)
        return node.value
    
    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.value = value
            self._move_to_tail(node)
        else:
            node = DLinkedNode(key, value)
            self.cache[key] = node
            self._add_node(node)
            self.size += 1
            if self.size > self.capacity:
                removed = self._pop_head()
                del self.cache[removed.key]
                self.size -= 1
```

**Python 内置实现**（面试时了解原理即可）：
```python
from collections import OrderedDict

class LRUCache(OrderedDict):
    def __init__(self, capacity: int):
        super().__init__()
        self.capacity = capacity
    
    def get(self, key: int) -> int:
        if key not in self: return -1
        self.move_to_end(key)
        return self[key]
    
    def put(self, key: int, value: int) -> None:
        if key in self:
            self.move_to_end(key)
        self[key] = value
        if len(self) > self.capacity:
            self.popitem(last=False)
```

---

## 2. 前缀树（Trie）⭐⭐⭐

**LeetCode 208 | Medium**

### 题目描述
实现前缀树：插入、搜索、前缀搜索。

### 代码实现

```python
class Trie:
    def __init__(self):
        self.children = [None] * 26
        self.is_end = False
    
    def insert(self, word: str) -> None:
        node = self
        for c in word:
            idx = ord(c) - ord('a')
            if not node.children[idx]:
                node.children[idx] = Trie()
            node = node.children[idx]
        node.is_end = True
    
    def search(self, word: str) -> bool:
        node = self._find(word)
        return node is not None and node.is_end
    
    def startsWith(self, prefix: str) -> bool:
        return self._find(prefix) is not None
    
    def _find(self, s: str):
        node = self
        for c in s:
            idx = ord(c) - ord('a')
            if not node.children[idx]:
                return None
            node = node.children[idx]
        return node
```

**带通配符搜索**（LeetCode 212）：
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None

def findWords(board: list[list[str]], words: list[str]) -> list[str]:
    root = TrieNode()
    for word in words:
        node = root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.word = word
    
    result = []
    m, n = len(board), len(board[0])
    
    def dfs(i, j, node):
        if node.word:
            result.append(node.word)
            node.word = None  # 去重
        
        temp = board[i][j]
        board[i][j] = '#'
        
        for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
            if 0 <= ni < m and 0 <= nj < n and board[ni][nj] in node.children:
                dfs(ni, nj, node.children[board[ni][nj]])
        
        board[i][j] = temp
    
    for i in range(m):
        for j in range(n):
            if board[i][j] in root.children:
                dfs(i, j, root.children[board[i][j]])
    
    return result
```

---

## 3. 常数时间插入删除获取随机元素 ⭐⭐⭐

**LeetCode 380 | Medium**

### 题目描述
设计数据结构支持 insert、remove、getRandom 操作，都是 O(1) 时间。

### 思路分析
- 数组存储元素，哈希表存储值到索引的映射
- 删除时，将要删除的元素与最后一个元素交换，然后删除末尾

### 代码实现

```python
import random

class RandomizedSet:
    def __init__(self):
        self.nums = []
        self.val_to_idx = {}
    
    def insert(self, val: int) -> bool:
        if val in self.val_to_idx:
            return False
        self.val_to_idx[val] = len(self.nums)
        self.nums.append(val)
        return True
    
    def remove(self, val: int) -> bool:
        if val not in self.val_to_idx:
            return False
        idx = self.val_to_idx[val]
        last = self.nums[-1]
        self.nums[idx] = last
        self.val_to_idx[last] = idx
        self.nums.pop()
        del self.val_to_idx[val]
        return True
    
    def getRandom(self) -> int:
        return random.choice(self.nums)
```

---

## 4. 最小栈 ⭐⭐⭐

（已在专题 3 中讲解）

---

## 5. 设计循环队列 ⭐⭐

**LeetCode 622 | Medium**

### 代码实现

```python
class MyCircularQueue:
    def __init__(self, k: int):
        self.queue = [0] * k
        self.head = 0
        self.count = 0
        self.capacity = k
    
    def enQueue(self, value: int) -> bool:
        if self.count == self.capacity:
            return False
        self.queue[(self.head + self.count) % self.capacity] = value
        self.count += 1
        return True
    
    def deQueue(self) -> bool:
        if self.count == 0:
            return False
        self.head = (self.head + 1) % self.capacity
        self.count -= 1
        return True
    
    def Front(self) -> int:
        if self.count == 0:
            return -1
        return self.queue[self.head]
    
    def Rear(self) -> int:
        if self.count == 0:
            return -1
        return self.queue[(self.head + self.count - 1) % self.capacity]
    
    def isEmpty(self) -> bool:
        return self.count == 0
    
    def isFull(self) -> bool:
        return self.count == self.capacity
```

---

*专题 10 共 5 道核心题目...*
