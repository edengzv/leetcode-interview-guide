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

## 6. LFU 缓存 ⭐⭐⭐

**LeetCode 460 | Hard**

### 题目描述

设计并实现一个 LFU（Least Frequently Used，最不经常使用）缓存数据结构。实现 `LFUCache` 类：

- `LFUCache(int capacity)` - 用容量 `capacity` 初始化对象
- `int get(int key)` - 如果键在缓存中，返回对应的值，否则返回 -1
- `void put(int key, int value)` - 如果键已存在，则更新其值；如果不存在，插入键值对。当缓存达到容量时，应在插入新项之前使最不经常使用的项失效。

**注意**：当存在平局（多个键具有相同使用频率）时，应该去除 **最久未使用** 的键。

### 思路分析

- 使用 **哈希表 + 双向链表** 的组合
- 维护一个频率映射 `freq_map`：频率 → 该频率下的双向链表
- 维护一个键映射 `key_map`：key → (key, value, freq)
- 维护最小频率 `min_freq`
- `get`：更新频率，将节点从旧频率链表移到新频率链表
- `put`：若 key 存在则更新值并提升频率；若不存在则插入，若满则淘汰 `min_freq` 链表的头节点

### 代码实现

```python
class Node:
    def __init__(self, key=0, val=0, freq=0):
        self.key = key
        self.val = val
        self.freq = freq
        self.prev = None
        self.next = None

class DoublyList:
    def __init__(self):
        self.head = Node()
        self.tail = Node()
        self.head.next = self.tail
        self.tail.prev = self.head
        self.size = 0

    def add(self, node):
        node.prev = self.tail.prev
        node.next = self.tail
        self.tail.prev.next = node
        self.tail.prev = node
        self.size += 1

    def remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev
        self.size -= 1

    def pop_first(self):
        if self.size == 0:
            return None
        node = self.head.next
        self.remove(node)
        return node

    def is_empty(self):
        return self.size == 0

class LFUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.key_map = {}
        self.freq_map = {}
        self.min_freq = 0
        self.size = 0

    def _update_freq(self, node):
        freq = node.freq
        self.freq_map[freq].remove(node)
        if self.freq_map[freq].is_empty():
            del self.freq_map[freq]
            if self.min_freq == freq:
                self.min_freq += 1
        node.freq += 1
        if node.freq not in self.freq_map:
            self.freq_map[node.freq] = DoublyList()
        self.freq_map[node.freq].add(node)

    def get(self, key: int) -> int:
        if key not in self.key_map:
            return -1
        node = self.key_map[key]
        self._update_freq(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if self.capacity <= 0:
            return
        if key in self.key_map:
            node = self.key_map[key]
            node.val = value
            self._update_freq(node)
            return
        if self.size >= self.capacity:
            # 淘汰 min_freq 的链表头
            lst = self.freq_map[self.min_freq]
            removed = lst.pop_first()
            del self.key_map[removed.key]
            self.size -= 1
        node = Node(key, value, 1)
        self.key_map[key] = node
        if 1 not in self.freq_map:
            self.freq_map[1] = DoublyList()
        self.freq_map[1].add(node)
        self.min_freq = 1
        self.size += 1
```

```java
class Node {
    int key, val, freq;
    Node prev, next;
    Node(int k, int v) { key = k; val = v; freq = 1; }
}

class DoublyList {
    Node head = new Node(0, 0), tail = new Node(0, 0);
    int size = 0;
    DoublyList() { head.next = tail; tail.prev = head; }

    void add(Node node) {
        node.prev = tail.prev;
        node.next = tail;
        tail.prev.next = node;
        tail.prev = node;
        size++;
    }

    void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        size--;
    }

    Node popFirst() {
        if (size == 0) return null;
        Node node = head.next;
        remove(node);
        return node;
    }

    boolean isEmpty() { return size == 0; }
}

class LFUCache {
    int capacity, size, minFreq;
    Map<Integer, Node> keyMap = new HashMap<>();
    Map<Integer, DoublyList> freqMap = new HashMap<>();

    public LFUCache(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        this.minFreq = 0;
    }

    void updateFreq(Node node) {
        int freq = node.freq;
        freqMap.get(freq).remove(node);
        if (freqMap.get(freq).isEmpty()) {
            freqMap.remove(freq);
            if (minFreq == freq) minFreq++;
        }
        node.freq++;
        freqMap.computeIfAbsent(node.freq, k -> new DoublyList()).add(node);
    }

    public int get(int key) {
        if (!keyMap.containsKey(key)) return -1;
        Node node = keyMap.get(key);
        updateFreq(node);
        return node.val;
    }

    public void put(int key, int value) {
        if (capacity <= 0) return;
        if (keyMap.containsKey(key)) {
            Node node = keyMap.get(key);
            node.val = value;
            updateFreq(node);
            return;
        }
        if (size >= capacity) {
            Node removed = freqMap.get(minFreq).popFirst();
            keyMap.remove(removed.key);
            size--;
        }
        Node node = new Node(key, value);
        keyMap.put(key, node);
        freqMap.computeIfAbsent(1, k -> new DoublyList()).add(node);
        minFreq = 1;
        size++;
    }
}
```

```cpp
class Node {
public:
    int key, val, freq;
    Node *prev, *next;
    Node(int k, int v) : key(k), val(v), freq(1), prev(nullptr), next(nullptr) {}
};

class DoublyList {
public:
    Node *head, *tail;
    int size;
    DoublyList() {
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head->next = tail;
        tail->prev = head;
        size = 0;
    }

    void add(Node* node) {
        node->prev = tail->prev;
        node->next = tail;
        tail->prev->next = node;
        tail->prev = node;
        size++;
    }

    void remove(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
        size--;
    }

    Node* popFirst() {
        if (size == 0) return nullptr;
        Node* node = head->next;
        remove(node);
        return node;
    }

    bool isEmpty() { return size == 0; }
};

class LFUCache {
    int capacity, size, minFreq;
    unordered_map<int, Node*> keyMap;
    unordered_map<int, DoublyList*> freqMap;

public:
    LFUCache(int cap) : capacity(cap), size(0), minFreq(0) {}

    void updateFreq(Node* node) {
        int freq = node->freq;
        freqMap[freq]->remove(node);
        if (freqMap[freq]->isEmpty()) {
            delete freqMap[freq];
            freqMap.erase(freq);
            if (minFreq == freq) minFreq++;
        }
        node->freq++;
        if (freqMap.find(node->freq) == freqMap.end())
            freqMap[node->freq] = new DoublyList();
        freqMap[node->freq]->add(node);
    }

    int get(int key) {
        if (keyMap.find(key) == keyMap.end()) return -1;
        Node* node = keyMap[key];
        updateFreq(node);
        return node->val;
    }

    void put(int key, int value) {
        if (capacity <= 0) return;
        if (keyMap.find(key) != keyMap.end()) {
            keyMap[key]->val = value;
            updateFreq(keyMap[key]);
            return;
        }
        if (size >= capacity) {
            Node* removed = freqMap[minFreq]->popFirst();
            keyMap.erase(removed->key);
            size--;
        }
        Node* node = new Node(key, value);
        keyMap[key] = node;
        if (freqMap.find(1) == freqMap.end())
            freqMap[1] = new DoublyList();
        freqMap[1]->add(node);
        minFreq = 1;
        size++;
    }
};
```

### 复杂度分析

- **时间复杂度**：`get` 和 `put` 均为 O(1)
- **空间复杂度**：O(capacity)，存储最多 capacity 个节点

---

## 7. 前缀树（补充删除操作）⭐⭐

**LeetCode 208 | Medium**

### 题目描述

在标准 Trie 实现的基础上，补充 **删除操作**（delete）：从 Trie 中删除一个单词。

### 思路分析

- 递归遍历 Trie，到达单词末尾后将 `is_end` 设为 false
- 回溯时，如果某个节点没有子节点且不是其他单词的结尾，则将其从父节点中移除
- 删除操作需要小心处理：一个节点可能同时是多个单词的前缀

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

    def delete(self, word: str) -> bool:
        """删除单词，返回是否成功删除"""
        return self._delete(word, 0)

    def _delete(self, word: str, depth: int) -> bool:
        if depth == len(word):
            if not self.is_end:
                return False  # 单词不存在
            self.is_end = False
            return self._is_empty()  # 是否可以被删除
        idx = ord(word[depth]) - ord('a')
        if not self.children[idx]:
            return False
        should_delete_child = self.children[idx]._delete(word, depth + 1)
        if should_delete_child:
            self.children[idx] = None
            return self._is_empty()
        return False

    def _is_empty(self) -> bool:
        """判断节点是否为空（无子节点且不是结尾）"""
        return not self.is_end and all(c is None for c in self.children)
```

```java
class Trie {
    Trie[] children = new Trie[26];
    boolean isEnd = false;

    public void insert(String word) {
        Trie node = this;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null)
                node.children[idx] = new Trie();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        Trie node = find(word);
        return node != null && node.isEnd;
    }

    public boolean startsWith(String prefix) {
        return find(prefix) != null;
    }

    private Trie find(String s) {
        Trie node = this;
        for (char c : s.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return null;
            node = node.children[idx];
        }
        return node;
    }

    public boolean delete(String word) {
        return delete(this, word, 0);
    }

    private boolean delete(Trie node, String word, int depth) {
        if (depth == word.length()) {
            if (!node.isEnd) return false;
            node.isEnd = false;
            return isEmpty(node);
        }
        int idx = word.charAt(depth) - 'a';
        if (node.children[idx] == null) return false;
        boolean shouldDelete = delete(node.children[idx], word, depth + 1);
        if (shouldDelete) {
            node.children[idx] = null;
            return isEmpty(node);
        }
        return false;
    }

    private boolean isEmpty(Trie node) {
        for (Trie child : node.children) {
            if (child != null) return false;
        }
        return !node.isEnd;
    }
}
```

```cpp
class Trie {
public:
    Trie* children[26];
    bool isEnd;

    Trie() : isEnd(false) {
        memset(children, 0, sizeof(children));
    }

    void insert(string word) {
        Trie* node = this;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new Trie();
            node = node->children[idx];
        }
        node->isEnd = true;
    }

    bool search(string word) {
        Trie* node = find(word);
        return node && node->isEnd;
    }

    bool startsWith(string prefix) {
        return find(prefix) != nullptr;
    }

    bool deleteWord(string word) {
        return deleteHelper(this, word, 0);
    }

private:
    Trie* find(string s) {
        Trie* node = this;
        for (char c : s) {
            int idx = c - 'a';
            if (!node->children[idx]) return nullptr;
            node = node->children[idx];
        }
        return node;
    }

    bool isEmpty(Trie* node) {
        for (int i = 0; i < 26; i++) {
            if (node->children[i]) return false;
        }
        return !node->isEnd;
    }

    bool deleteHelper(Trie* node, string& word, int depth) {
        if (depth == word.size()) {
            if (!node->isEnd) return false;
            node->isEnd = false;
            return isEmpty(node);
        }
        int idx = word[depth] - 'a';
        if (!node->children[idx]) return false;
        bool shouldDelete = deleteHelper(node->children[idx], word, depth + 1);
        if (shouldDelete) {
            delete node->children[idx];
            node->children[idx] = nullptr;
            return isEmpty(node);
        }
        return false;
    }
};
```

### 复杂度分析

- **时间复杂度**：`insert`/`search`/`delete` 均为 O(L)，L 为单词长度
- **空间复杂度**：O(ALPHABET × N × L)，N 为单词数

---

## 8. 单词搜索 II ⭐⭐⭐

**LeetCode 212 | Hard**

### 题目描述

给定一个 m × n 二维字符网格 `board` 和一个单词列表 `words`，返回所有能在网格中找到的单词。

单词必须按照字母顺序，通过 **相邻的单元格** 内的字母构成，其中「相邻」单元格是那些水平或垂直相邻的单元格。同一个单元格内的字母不允许被重复使用。

### 思路分析

- 将所有单词插入 Trie 树
- 对网格中每个位置进行 DFS 搜索，沿着 Trie 树的路径走
- 找到完整单词后，标记已找到避免重复
- 利用 Trie 前缀剪枝：如果当前路径不在 Trie 中，直接返回

### 代码实现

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
        if node.word is not None:
            result.append(node.word)
            node.word = None  # 去重

        temp = board[i][j]
        board[i][j] = '#'  # 标记已访问

        for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
            if 0 <= ni < m and 0 <= nj < n and board[ni][nj] in node.children:
                dfs(ni, nj, node.children[board[ni][nj]])

        board[i][j] = temp  # 回溯

    for i in range(m):
        for j in range(n):
            if board[i][j] in root.children:
                dfs(i, j, root.children[board[i][j]])

    return result
```

```java
class TrieNode {
    Map<Character, TrieNode> children = new HashMap<>();
    String word = null;
}

class Solution {
    public List<String> findWords(char[][] board, String[] words) {
        TrieNode root = new TrieNode();
        for (String word : words) {
            TrieNode node = root;
            for (char c : word.toCharArray()) {
                node.children.putIfAbsent(c, new TrieNode());
                node = node.children.get(c);
            }
            node.word = word;
        }

        List<String> result = new ArrayList<>();
        int m = board.length, n = board[0].length;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (root.children.containsKey(board[i][j])) {
                    dfs(board, i, j, root.children.get(board[i][j]), result);
                }
            }
        }
        return result;
    }

    private void dfs(char[][] board, int i, int j, TrieNode node, List<String> result) {
        if (node.word != null) {
            result.add(node.word);
            node.word = null;  // 去重
        }

        char temp = board[i][j];
        board[i][j] = '#';

        int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
        for (int[] d : dirs) {
            int ni = i + d[0], nj = j + d[1];
            if (ni >= 0 && ni < board.length && nj >= 0 && nj < board[0].length
                && node.children.containsKey(board[ni][nj])) {
                dfs(board, ni, nj, node.children.get(board[ni][nj]), result);
            }
        }

        board[i][j] = temp;
    }
}
```

```cpp
class TrieNode {
public:
    unordered_map<char, TrieNode*> children;
    string word = "";
};

class Solution {
public:
    vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
        TrieNode* root = new TrieNode();
        for (string& word : words) {
            TrieNode* node = root;
            for (char c : word) {
                if (!node->children.count(c))
                    node->children[c] = new TrieNode();
                node = node->children[c];
            }
            node->word = word;
        }

        vector<string> result;
        int m = board.size(), n = board[0].size();

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (root->children.count(board[i][j])) {
                    dfs(board, i, j, root->children[board[i][j]], result);
                }
            }
        }
        return result;
    }

private:
    void dfs(vector<vector<char>>& board, int i, int j, TrieNode* node, vector<string>& result) {
        if (!node->word.empty()) {
            result.push_back(node->word);
            node->word = "";  // 去重
        }

        char temp = board[i][j];
        board[i][j] = '#';

        int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
        for (auto& d : dirs) {
            int ni = i + d[0], nj = j + d[1];
            if (ni >= 0 && ni < board.size() && nj >= 0 && nj < board[0].size()
                && node->children.count(board[ni][nj])) {
                dfs(board, ni, nj, node->children[board[ni][nj]], result);
            }
        }

        board[i][j] = temp;
    }
};
```

### 复杂度分析

- **时间复杂度**：O(M × N × 4^L)，M/N 为网格尺寸，L 为最长单词长度（实际因 Trie 剪枝远小于此）
- **空间复杂度**：O(W × L)，W 为单词数量，L 为平均单词长度（Trie 存储）

---

## 9. 数据流的中位数 ⭐⭐⭐

**LeetCode 295 | Hard**

### 题目描述

设计一个数据结构，支持以下操作：

- `void addNum(int num)` - 从数据流中添加一个整数
- `double findMedian()` - 返回当前所有元素的中位数

### 思路分析

- 使用 **最大堆 + 最小堆** 的双堆结构
- 最大堆存储较小的一半元素，最小堆存储较大的一半元素
- 保持两个堆的大小平衡（相差不超过 1）
- 中位数：若总数为偶数，取两堆顶平均值；若为奇数，取较大堆的堆顶

### 代码实现

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.lo = []  # 最大堆（存负数）
        self.hi = []  # 最小堆

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lo, -num)
        # 确保 lo 的最大值 <= hi 的最小值
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        # 平衡堆大小
        if len(self.lo) < len(self.hi):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def findMedian(self) -> float:
        if len(self.lo) > len(self.hi):
            return float(-self.lo[0])
        return (-self.lo[0] + self.hi[0]) / 2.0
```

```java
class MedianFinder {
    PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder());
    PriorityQueue<Integer> hi = new PriorityQueue<>();

    public void addNum(int num) {
        lo.offer(num);
        hi.offer(lo.poll());
        if (lo.size() < hi.size()) {
            lo.offer(hi.poll());
        }
    }

    public double findMedian() {
        if (lo.size() > hi.size()) {
            return lo.peek();
        }
        return (lo.peek() + hi.peek()) / 2.0;
    }
}
```

```cpp
class MedianFinder {
    priority_queue<int> lo;  // 最大堆
    priority_queue<int, vector<int>, greater<int>> hi;  // 最小堆

public:
    void addNum(int num) {
        lo.push(num);
        hi.push(lo.top());
        lo.pop();
        if (lo.size() < hi.size()) {
            lo.push(hi.top());
            hi.pop();
        }
    }

    double findMedian() {
        if (lo.size() > hi.size()) {
            return lo.top();
        }
        return (lo.top() + hi.top()) / 2.0;
    }
};
```

### 复杂度分析

- **时间复杂度**：`addNum` 为 O(log N)，`findMedian` 为 O(1)
- **空间复杂度**：O(N)，存储所有元素

---

## 10. 实现 Trie ⭐⭐

**LeetCode 208 | Medium**

### 题目描述

实现 Trie（前缀树），支持以下操作：

- `insert(word)` - 插入字符串
- `search(word)` - 搜索完整单词
- `startsWith(prefix)` - 搜索前缀

### 思路分析

- Trie 是一种树形数据结构，每个节点有 26 个子节点（对应小写字母）
- `is_end` 标记是否为单词结尾
- 插入：逐字符创建/遍历节点，末尾标记 `is_end`
- 搜索：逐字符遍历，最后检查 `is_end`
- 前缀搜索：逐字符遍历，能走到最后即可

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

```java
class Trie {
    Trie[] children = new Trie[26];
    boolean isEnd = false;

    public void insert(String word) {
        Trie node = this;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null)
                node.children[idx] = new Trie();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        Trie node = find(word);
        return node != null && node.isEnd;
    }

    public boolean startsWith(String prefix) {
        return find(prefix) != null;
    }

    private Trie find(String s) {
        Trie node = this;
        for (char c : s.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return null;
            node = node.children[idx];
        }
        return node;
    }
}
```

```cpp
class Trie {
    Trie* children[26];
    bool isEnd;

public:
    Trie() : isEnd(false) {
        memset(children, 0, sizeof(children));
    }

    void insert(string word) {
        Trie* node = this;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new Trie();
            node = node->children[idx];
        }
        node->isEnd = true;
    }

    bool search(string word) {
        Trie* node = find(word);
        return node && node->isEnd;
    }

    bool startsWith(string prefix) {
        return find(prefix) != nullptr;
    }

private:
    Trie* find(string s) {
        Trie* node = this;
        for (char c : s) {
            int idx = c - 'a';
            if (!node->children[idx]) return nullptr;
            node = node->children[idx];
        }
        return node;
    }
};
```

### 复杂度分析

- **时间复杂度**：`insert`/`search`/`startsWith` 均为 O(L)，L 为字符串长度
- **空间复杂度**：O(ALPHABET × N × L)，N 为插入的单词数

---

## 11. 随机集合 ⭐⭐

**LeetCode 380 | Medium**

### 题目描述

设计一个数据结构，支持以下操作，平均时间复杂度 O(1)：

- `insert(val)` - 插入元素
- `remove(val)` - 删除元素
- `getRandom()` - 随机返回一个元素

### 思路分析

- 使用 **数组 + 哈希表** 的组合
- 数组用于支持 O(1) 随机访问
- 哈希表记录值到数组索引的映射
- 删除时，将要删除的元素与末尾元素交换，再删除末尾，保证 O(1)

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

```java
class RandomizedSet {
    List<Integer> nums = new ArrayList<>();
    Map<Integer, Integer> valToIdx = new HashMap<>();
    Random rand = new Random();

    public boolean insert(int val) {
        if (valToIdx.containsKey(val)) return false;
        valToIdx.put(val, nums.size());
        nums.add(val);
        return true;
    }

    public boolean remove(int val) {
        if (!valToIdx.containsKey(val)) return false;
        int idx = valToIdx.get(val);
        int last = nums.get(nums.size() - 1);
        nums.set(idx, last);
        valToIdx.put(last, idx);
        nums.remove(nums.size() - 1);
        valToIdx.remove(val);
        return true;
    }

    public int getRandom() {
        return nums.get(rand.nextInt(nums.size()));
    }
}
```

```cpp
class RandomizedSet {
    vector<int> nums;
    unordered_map<int, int> valToIdx;
    mt19937 rng{random_device{}()};

public:
    bool insert(int val) {
        if (valToIdx.count(val)) return false;
        valToIdx[val] = nums.size();
        nums.push_back(val);
        return true;
    }

    bool remove(int val) {
        if (!valToIdx.count(val)) return false;
        int idx = valToIdx[val];
        int last = nums.back();
        nums[idx] = last;
        valToIdx[last] = idx;
        nums.pop_back();
        valToIdx.erase(val);
        return true;
    }

    int getRandom() {
        uniform_int_distribution<int> dist(0, nums.size() - 1);
        return nums[dist(rng)];
    }
};
```

### 复杂度分析

- **时间复杂度**：`insert`/`remove`/`getRandom` 平均均为 O(1)
- **空间复杂度**：O(N)，N 为元素个数

---

## 12. 最大栈 ⭐⭐⭐

**LeetCode 716 | Hard**

### 题目描述

设计一个支持以下操作的栈：

- `push(x)` - 入栈
- `pop()` - 出栈
- `top()` - 获取栈顶
- `peekMax()` - 获取最大值
- `popMax()` - 弹出并返回最大值

### 思路分析

- 使用 **双向链表 + TreeMap/有序映射** 的组合
- 双向链表维护元素顺序（支持任意位置删除）
- TreeMap 维护值到节点列表的映射（自动排序）
- `popMax`：从 TreeMap 获取最大值，在链表中删除对应节点

### 代码实现

```python
from sortedcontainers import SortedList

class MaxStack:
    def __init__(self):
        self.stack = []  # 存储 (值, popMax_id)
        self.max_map = {}  # 值 -> 在 stack 中的索引列表
        self.counter = 0

    def push(self, x: int) -> None:
        self.stack.append((x, self.counter))
        if x not in self.max_map:
            self.max_map[x] = []
        self.max_map[x].append(self.counter)
        self.counter += 1

    def pop(self) -> int:
        while self.stack:
            val, cid = self.stack.pop()
            if cid == self.max_map[val][-1]:
                self.max_map[val].pop()
                if not self.max_map[val]:
                    del self.max_map[val]
                return val

    def top(self) -> int:
        while self.stack:
            val, cid = self.stack[-1]
            if cid == self.max_map[val][-1]:
                return val
            self.stack.pop()
        return -1

    def peekMax(self) -> int:
        return max(self.max_map.keys())

    def popMax(self) -> int:
        max_val = max(self.max_map.keys())
        cid = self.max_map[max_val].pop()
        if not self.max_map[max_val]:
            del self.max_map[max_val]
        # 标记删除（惰性删除）
        self.stack = [(v, c) for v, c in self.stack if c != cid]
        return max_val
```

```java
import java.util.*;

class MaxStack {
    TreeMap<Integer, List<Node>> map = new TreeMap<>();
    DoublyLinkedList dll = new DoublyLinkedList();

    public void push(int x) {
        Node node = dll.addFirst(x);
        map.computeIfAbsent(x, k -> new ArrayList<>()).add(node);
    }

    public int pop() {
        Node node = dll.removeFirst();
        List<Node> list = map.get(node.val);
        list.remove(list.size() - 1);
        if (list.isEmpty()) map.remove(node.val);
        return node.val;
    }

    public int top() {
        return dll.peekFirst().val;
    }

    public int peekMax() {
        return map.lastKey();
    }

    public int popMax() {
        int maxVal = map.lastKey();
        List<Node> list = map.get(maxVal);
        Node node = list.remove(list.size() - 1);
        if (list.isEmpty()) map.remove(maxVal);
        dll.remove(node);
        return maxVal;
    }

    class Node {
        int val;
        Node prev, next;
        Node(int v) { val = v; }
    }

    class DoublyLinkedList {
        Node head = new Node(0), tail = new Node(0);

        DoublyLinkedList() { head.next = tail; tail.prev = head; }

        Node addFirst(int val) {
            Node node = new Node(val);
            node.next = head.next;
            node.prev = head;
            head.next.prev = node;
            head.next = node;
            return node;
        }

        Node removeFirst() {
            return remove(head.next);
        }

        Node remove(Node node) {
            node.prev.next = node.next;
            node.next.prev = node.prev;
            return node;
        }

        Node peekFirst() {
            return head.next;
        }
    }
}
```

```cpp
class MaxStack {
    list<int> dll;
    map<int, vector<list<int>::iterator>> map;

public:
    void push(int x) {
        dll.push_front(x);
        map[x].push_back(dll.begin());
    }

    int pop() {
        int val = *dll.begin();
        map[val].pop_back();
        if (map[val].empty()) map.erase(val);
        dll.pop_front();
        return val;
    }

    int top() {
        return *dll.begin();
    }

    int peekMax() {
        return map.rbegin()->first;
    }

    int popMax() {
        int maxVal = map.rbegin()->first;
        auto it = map[maxVal].back();
        map[maxVal].pop_back();
        if (map[maxVal].empty()) map.erase(maxVal);
        dll.erase(it);
        return maxVal;
    }
};
```

### 复杂度分析

- **时间复杂度**：`push` 为 O(log N)，`pop`/`top` 为 O(1)，`peekMax` 为 O(1)，`popMax` 为 O(log N)
- **空间复杂度**：O(N)

---

## 13. 最小高度树 ⭐⭐

**LeetCode 310 | Medium**

### 题目描述

给定一个有 n 个节点的无向树（标号 0 到 n-1），找到所有可以构成最小高度树的根节点。

树的高度定义为根节点到最远叶子节点的最长路径上的边数。

### 思路分析

- **核心思路**：从外向内逐层剥叶子节点（类似拓扑排序）
- 每次删除当前所有叶子节点（度为 1 的节点）
- 最后剩下的 1 个或 2 个节点就是最小高度树的根
- 原因：最小高度树的根一定在树的"中心"位置

### 代码实现

```python
from collections import deque

def findMinHeightTrees(n: int, edges: list[list[int]]) -> list[int]:
    if n == 1:
        return [0]

    # 构建邻接表
    adj = [set() for _ in range(n)]
    for u, v in edges:
        adj[u].add(v)
        adj[v].add(u)

    # 初始叶子节点
    leaves = deque(i for i in range(n) if len(adj[i]) == 1)

    remaining = n
    while remaining > 2:
        leaves_count = len(leaves)
        remaining -= leaves_count
        for _ in range(leaves_count):
            leaf = leaves.popleft()
            neighbor = adj[leaf].pop()
            adj[neighbor].remove(leaf)
            if len(adj[neighbor]) == 1:
                leaves.append(neighbor)

    return list(leaves)
```

```java
class Solution {
    public List<Integer> findMinHeightTrees(int n, int[][] edges) {
        if (n == 1) return Collections.singletonList(0);

        List<Set<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) adj.add(new HashSet<>());
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            adj.get(e[1]).add(e[0]);
        }

        List<Integer> leaves = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if (adj.get(i).size() == 1) leaves.add(i);
        }

        int remaining = n;
        while (remaining > 2) {
            remaining -= leaves.size();
            List<Integer> newLeaves = new ArrayList<>();
            for (int leaf : leaves) {
                int neighbor = adj.get(leaf).iterator().next();
                adj.get(neighbor).remove(leaf);
                if (adj.get(neighbor).size() == 1) {
                    newLeaves.add(neighbor);
                }
            }
            leaves = newLeaves;
        }
        return leaves;
    }
}
```

```cpp
class Solution {
public:
    vector<int> findMinHeightTrees(int n, vector<vector<int>>& edges) {
        if (n == 1) return {0};

        vector<unordered_set<int>> adj(n);
        for (auto& e : edges) {
            adj[e[0]].insert(e[1]);
            adj[e[1]].insert(e[0]);
        }

        vector<int> leaves;
        for (int i = 0; i < n; i++) {
            if (adj[i].size() == 1) leaves.push_back(i);
        }

        int remaining = n;
        while (remaining > 2) {
            remaining -= leaves.size();
            vector<int> newLeaves;
            for (int leaf : leaves) {
                int neighbor = *adj[leaf].begin();
                adj[neighbor].erase(leaf);
                if (adj[neighbor].size() == 1) {
                    newLeaves.push_back(neighbor);
                }
            }
            leaves = newLeaves;
        }
        return leaves;
    }
};
```

### 复杂度分析

- **时间复杂度**：O(N)，每个节点和边只被处理一次
- **空间复杂度**：O(N)，邻接表和队列的空间

---

## 14. 设计 Twitter ⭐⭐

**LeetCode 355 | Medium**

### 题目描述

设计一个简化版的 Twitter，支持以下操作：

- `postTweet(userId, tweetId)` - 发布推文
- `getNewsFeed(userId)` - 获取用户新闻推送（最近 10 条，包括自己和关注的人）
- `follow(followerId, followeeId)` - 关注
- `unfollow(followerId, followeeId)` - 取关

### 思路分析

- 使用哈希表存储每个用户的关注列表
- 使用哈希表存储每个用户的推文列表（带时间戳）
- `getNewsFeed`：收集自己和关注用户的所有推文，按时间排序取前 10 条
- 优化：使用最大堆合并多个有序推文列表

### 代码实现

```python
import heapq
from collections import defaultdict

class Twitter:
    def __init__(self):
        self.following = defaultdict(set)
        self.tweets = defaultdict(list)  # userId -> [(timestamp, tweetId)]
        self.timestamp = 0

    def postTweet(self, userId: int, tweetId: int) -> None:
        self.tweets[userId].append((self.timestamp, tweetId))
        self.timestamp -= 1  # 用负数实现最小堆模拟最大堆

    def getNewsFeed(self, userId: int) -> list[int]:
        users = self.following[userId] | {userId}
        heap = []
        for u in users:
            for ts, tid in self.tweets[u]:
                heapq.heappush(heap, (ts, tid))
        result = []
        while heap and len(result) < 10:
            result.append(heapq.heappop(heap)[1])
        return result

    def follow(self, followerId: int, followeeId: int) -> None:
        self.following[followerId].add(followeeId)

    def unfollow(self, followerId: int, followeeId: int) -> None:
        self.following[followerId].discard(followeeId)
```

```java
class Twitter {
    int timestamp = 0;
    Map<Integer, Set<Integer>> following = new HashMap<>();
    Map<Integer, List<int[]>> tweets = new HashMap<>();

    public void postTweet(int userId, int tweetId) {
        tweets.computeIfAbsent(userId, k -> new ArrayList<>())
              .add(new int[]{timestamp++, tweetId});
    }

    public List<Integer> getNewsFeed(int userId) {
        Set<Integer> users = new HashSet<>(following.getOrDefault(userId, Collections.emptySet()));
        users.add(userId);

        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> b[0] - a[0]);
        for (int u : users) {
            if (tweets.containsKey(u)) {
                for (int[] t : tweets.get(u)) {
                    heap.offer(t);
                }
            }
        }

        List<Integer> result = new ArrayList<>();
        while (!heap.isEmpty() && result.size() < 10) {
            result.add(heap.poll()[1]);
        }
        return result;
    }

    public void follow(int followerId, int followeeId) {
        following.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        if (following.containsKey(followerId)) {
            following.get(followerId).remove(followeeId);
        }
    }
}
```

```cpp
class Twitter {
    int timestamp = 0;
    unordered_map<int, unordered_set<int>> following;
    unordered_map<int, vector<pair<int, int>>> tweets;

public:
    void postTweet(int userId, int tweetId) {
        tweets[userId].push_back({timestamp++, tweetId});
    }

    vector<int> getNewsFeed(int userId) {
        priority_queue<pair<int, int>> heap;
        for (int u : following[userId]) {
            for (auto& t : tweets[u]) {
                heap.push(t);
            }
        }
        for (auto& t : tweets[userId]) {
            heap.push(t);
        }

        vector<int> result;
        while (!heap.empty() && result.size() < 10) {
            result.push_back(heap.top().second);
            heap.pop();
        }
        return result;
    }

    void follow(int followerId, int followeeId) {
        following[followerId].insert(followeeId);
    }

    void unfollow(int followerId, int followeeId) {
        following[followerId].erase(followeeId);
    }
};
```

### 复杂度分析

- **时间复杂度**：`postTweet`/`follow`/`unfollow` 为 O(1)，`getNewsFeed` 为 O(N log N)，N 为相关推文总数
- **空间复杂度**：O(N + F)，N 为推文总数，F 为关注关系数

---

## 15. 有序流 ⭐

**LeetCode 2034 | Easy**

### 题目描述

设计一个有序流 `OrderedStream`，支持：

- `OrderedStream(int n)` - 创建能接收 n 个值的流
- `String[] insert(int idKey, String value)` - 插入 (idKey, value) 对，返回按当前连续顺序可以输出的值列表

idKey 范围 1 到 n，按任意顺序插入。当插入后 ptr 指向的 idKey 有值时，连续输出并移动 ptr。

### 思路分析

- 使用数组存储所有值，维护一个指针 ptr（初始为 1）
- 每次插入后，检查 ptr 位置是否有值，有则连续输出直到遇到空位

### 代码实现

```python
class OrderedStream:
    def __init__(self, n: int):
        self.stream = [None] * (n + 1)
        self.ptr = 1

    def insert(self, idKey: int, value: str) -> list[str]:
        self.stream[idKey] = value
        result = []
        while self.ptr < len(self.stream) and self.stream[self.ptr] is not None:
            result.append(self.stream[self.ptr])
            self.ptr += 1
        return result
```

```java
class OrderedStream {
    String[] stream;
    int ptr;

    public OrderedStream(int n) {
        stream = new String[n + 1];
        ptr = 1;
    }

    public List<String> insert(int idKey, String value) {
        stream[idKey] = value;
        List<String> result = new ArrayList<>();
        while (ptr < stream.length && stream[ptr] != null) {
            result.add(stream[ptr]);
            ptr++;
        }
        return result;
    }
}
```

```cpp
class OrderedStream {
    vector<string> stream;
    int ptr;

public:
    OrderedStream(int n) : stream(n + 1), ptr(1) {}

    vector<string> insert(int idKey, string value) {
        stream[idKey] = value;
        vector<string> result;
        while (ptr < stream.size() && !stream[ptr].empty()) {
            result.push_back(stream[ptr]);
            ptr++;
        }
        return result;
    }
};
```

### 复杂度分析

- **时间复杂度**：`insert` 均摊 O(1)，每个元素只被输出一次
- **空间复杂度**：O(N)，存储 N 个值

---

## 16. 环形链表设计版（LRU 变体）⭐⭐

**LeetCode 146 变体 | Medium**

### 题目描述

设计一个基于 **环形双向链表** 的 LRU 缓存，不使用哈希表，仅通过链表操作实现。

支持 `get(key)` 和 `put(key, value)` 操作，容量固定。当缓存满时，淘汰最久未使用的元素。

### 思路分析

- 使用环形双向链表，头节点为 MRU（最近使用），尾节点的前驱为 LRU（最久未使用）
- `get`：遍历链表找到节点，将其移到头部
- `put`：若存在则移到头部并更新值；若不存在则插入头部；若满则删除尾部
- 注意：无哈希表时操作为 O(N)，但空间更紧凑

### 代码实现

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.size = 0
        # 创建环形虚拟头节点
        self.head = Node()
        self.head.next = self.head
        self.head.prev = self.head

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_head(self, node):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def _move_to_head(self, node):
        self._remove(node)
        self._add_to_head(node)

    def _pop_tail(self):
        node = self.head.prev
        self._remove(node)
        return node

    def get(self, key: int) -> int:
        curr = self.head.next
        while curr != self.head:
            if curr.key == key:
                self._move_to_head(curr)
                return curr.val
            curr = curr.next
        return -1

    def put(self, key: int, value: int) -> None:
        curr = self.head.next
        while curr != self.head:
            if curr.key == key:
                curr.value = value
                self._move_to_head(curr)
                return
            curr = curr.next
        node = Node(key, value)
        self._add_to_head(node)
        self.size += 1
        if self.size > self.capacity:
            removed = self._pop_tail()
            self.size -= 1
```

```java
class LRUCache {
    class Node {
        int key, val;
        Node prev, next;
        Node(int k, int v) { key = k; val = v; }
    }

    int capacity, size;
    Node head;

    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        head = new Node(0, 0);
        head.next = head;
        head.prev = head;
    }

    void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    void addToHead(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }

    void moveToHead(Node node) {
        remove(node);
        addToHead(node);
    }

    Node popTail() {
        Node node = head.prev;
        remove(node);
        return node;
    }

    public int get(int key) {
        Node curr = head.next;
        while (curr != head) {
            if (curr.key == key) {
                moveToHead(curr);
                return curr.val;
            }
            curr = curr.next;
        }
        return -1;
    }

    public void put(int key, int value) {
        Node curr = head.next;
        while (curr != head) {
            if (curr.key == key) {
                curr.val = value;
                moveToHead(curr);
                return;
            }
            curr = curr.next;
        }
        Node node = new Node(key, value);
        addToHead(node);
        size++;
        if (size > capacity) {
            popTail();
            size--;
        }
    }
}
```

```cpp
class LRUCache {
    struct Node {
        int key, val;
        Node *prev, *next;
        Node(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
    };

    int capacity, size;
    Node* head;

    void remove(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }

    void addToHead(Node* node) {
        node->next = head->next;
        node->prev = head;
        head->next->prev = node;
        head->next = node;
    }

    void moveToHead(Node* node) {
        remove(node);
        addToHead(node);
    }

    Node* popTail() {
        Node* node = head->prev;
        remove(node);
        return node;
    }

public:
    LRUCache(int cap) : capacity(cap), size(0) {
        head = new Node(0, 0);
        head->next = head;
        head->prev = head;
    }

    int get(int key) {
        Node* curr = head->next;
        while (curr != head) {
            if (curr->key == key) {
                moveToHead(curr);
                return curr->val;
            }
            curr = curr->next;
        }
        return -1;
    }

    void put(int key, int value) {
        Node* curr = head->next;
        while (curr != head) {
            if (curr->key == key) {
                curr->val = value;
                moveToHead(curr);
                return;
            }
            curr = curr->next;
        }
        Node* node = new Node(key, value);
        addToHead(node);
        size++;
        if (size > capacity) {
            delete popTail();
            size--;
        }
    }
};
```

### 复杂度分析

- **时间复杂度**：`get` 和 `put` 均为 O(N)，N 为缓存容量
- **空间复杂度**：O(N)

---

## 17. 最近请求次数 ⭐

**LeetCode 933 | Easy**

### 题目描述

实现 `RecentCounter` 类，计算过去 3000 毫秒内的请求数：

- `RecentCounter()` - 初始化
- `int ping(int t)` - 添加一个在时间 t 的请求，返回 [t-3000, t] 范围内的请求数

### 思路分析

- 使用 **队列** 存储请求时间
- 每次 ping 时，将新时间入队
- 移除队首所有 < t-3000 的元素
- 返回队列大小

### 代码实现

```python
from collections import deque

class RecentCounter:
    def __init__(self):
        self.queue = deque()

    def ping(self, t: int) -> int:
        self.queue.append(t)
        while self.queue[0] < t - 3000:
            self.queue.popleft()
        return len(self.queue)
```

```java
class RecentCounter {
    Queue<Integer> queue = new ArrayDeque<>();

    public int ping(int t) {
        queue.offer(t);
        while (queue.peek() < t - 3000) {
            queue.poll();
        }
        return queue.size();
    }
}
```

```cpp
class RecentCounter {
    queue<int> q;

public:
    int ping(int t) {
        q.push(t);
        while (q.front() < t - 3000) {
            q.pop();
        }
        return q.size();
    }
};
```

### 复杂度分析

- **时间复杂度**：`ping` 均摊 O(1)，每个元素最多入队和出队一次
- **空间复杂度**：O(W)，W 为时间窗口内的请求数

---

## 18. 交替打印 FooBar ⭐⭐

**LeetCode 1115 | Medium**

### 题目描述

两个线程交替执行：线程 A 调用 `foo()` 打印 "foo"，线程 B 调用 `bar()` 打印 "bar"。要求输出 "foobar" n 次。

### 思路分析

- 使用 **信号量（Semaphore）** 控制线程交替
- `fooSem` 初始为 1，`barSem` 初始为 0
- `foo` 先获取 `fooSem`，打印后释放 `barSem`
- `bar` 先获取 `barSem`，打印后释放 `fooSem`

### 代码实现

```python
import threading

class FooBar:
    def __init__(self, n):
        self.n = n
        self.fooSem = threading.Semaphore(1)
        self.barSem = threading.Semaphore(0)

    def foo(self, printFoo):
        for i in range(self.n):
            self.fooSem.acquire()
            printFoo()
            self.barSem.release()

    def bar(self, printBar):
        for i in range(self.n):
            self.barSem.acquire()
            printBar()
            self.fooSem.release()
```

```java
class FooBar {
    private int n;
    Semaphore fooSem = new Semaphore(1);
    Semaphore barSem = new Semaphore(0);

    public FooBar(int n) { this.n = n; }

    public void foo(Runnable printFoo) throws InterruptedException {
        for (int i = 0; i < n; i++) {
            fooSem.acquire();
            printFoo.run();
            barSem.release();
        }
    }

    public void bar(Runnable printBar) throws InterruptedException {
        for (int i = 0; i < n; i++) {
            barSem.acquire();
            printBar.run();
            fooSem.release();
        }
    }
}
```

```cpp
#include <semaphore.h>

class FooBar {
private:
    int n;
    sem_t fooSem, barSem;

public:
    FooBar(int n) : n(n) {
        sem_init(&fooSem, 0, 1);
        sem_init(&barSem, 0, 0);
    }

    void foo(function<void()> printFoo) {
        for (int i = 0; i < n; i++) {
            sem_wait(&fooSem);
            printFoo();
            sem_post(&barSem);
        }
    }

    void bar(function<void()> printBar) {
        for (int i = 0; i < n; i++) {
            sem_wait(&barSem);
            printBar();
            sem_post(&fooSem);
        }
    }
};
```

### 复杂度分析

- **时间复杂度**：O(N)，每个线程执行 N 次
- **空间复杂度**：O(1)

---

## 19. H 指数 ⭐⭐

**LeetCode 274 | Medium**

### 题目描述

给定一个整数数组 `citations`，其中 `citations[i]` 表示研究者的第 i 篇论文被引用的次数。计算研究者的 h 指数。

h 指数的定义：如果研究者有至少 h 篇论文分别被引用了至少 h 次，则 h 指数为 h。

### 思路分析

- **方法一（排序）**：降序排序，找到最大的 i 使得 citations[i] >= i+1
- **方法二（计数排序/桶排序）**：引用次数超过 n 的论文可以归入 n 桶，从后往前累加计数

### 代码实现

```python
# 方法一：排序
def hIndex(citations: list[int]) -> int:
    citations.sort(reverse=True)
    h = 0
    for i, c in enumerate(citations):
        if c >= i + 1:
            h = i + 1
        else:
            break
    return h

# 方法二：计数排序（O(N)）
def hIndex(citations: list[int]) -> int:
    n = len(citations)
    buckets = [0] * (n + 1)
    for c in citations:
        buckets[min(c, n)] += 1

    paper_count = 0
    for h in range(n, -1, -1):
        paper_count += buckets[h]
        if paper_count >= h:
            return h
    return 0
```

```java
// 方法一：排序
class Solution {
    public int hIndex(int[] citations) {
        Arrays.sort(citations);
        int n = citations.length;
        for (int i = 0; i < n; i++) {
            if (citations[i] >= n - i) {
                return n - i;
            }
        }
        return 0;
    }
}

// 方法二：计数排序
class Solution {
    public int hIndex(int[] citations) {
        int n = citations.length;
        int[] buckets = new int[n + 1];
        for (int c : citations) {
            buckets[Math.min(c, n)]++;
        }

        int paperCount = 0;
        for (int h = n; h >= 0; h--) {
            paperCount += buckets[h];
            if (paperCount >= h) {
                return h;
            }
        }
        return 0;
    }
}
```

```cpp
// 方法一：排序
class Solution {
public:
    int hIndex(vector<int>& citations) {
        sort(citations.rbegin(), citations.rend());
        int h = 0;
        for (int i = 0; i < citations.size(); i++) {
            if (citations[i] >= i + 1) {
                h = i + 1;
            } else {
                break;
            }
        }
        return h;
    }
};

// 方法二：计数排序
class Solution {
public:
    int hIndex(vector<int>& citations) {
        int n = citations.size();
        vector<int> buckets(n + 1, 0);
        for (int c : citations) {
            buckets[min(c, n)]++;
        }

        int paperCount = 0;
        for (int h = n; h >= 0; h--) {
            paperCount += buckets[h];
            if (paperCount >= h) {
                return h;
            }
        }
        return 0;
    }
};
```

### 复杂度分析

- **方法一（排序）**：时间 O(N log N)，空间 O(1) 或 O(N)（取决于排序实现）
- **方法二（计数）**：时间 O(N)，空间 O(N)

---

## 20. 计数不同回文子序列 ⭐⭐⭐

**LeetCode 变体 | Hard**

### 题目描述

给定一个字符串 s，计算其中 **不同的非空回文子序列** 的数量。结果对 10^9 + 7 取模。

回文子序列是指从原字符串中删除零个或多个字符后得到的回文字符串。

### 思路分析

- **区间 DP**：`dp[i][j]` 表示 s[i..j] 中不同回文子序列的数量
- 状态转移：
  - 若 s[i] != s[j]：`dp[i][j] = dp[i+1][j] + dp[i][j-1] - dp[i+1][j-1]`（容斥原理）
  - 若 s[i] == s[j]：
    - 找到 i 和 j 之间第一个和最后一个等于 s[i] 的位置 l 和 r
    - 若 l > r（中间没有相同字符）：`dp[i][j] = dp[i+1][j-1] * 2 + 2`
    - 若 l == r（中间有一个相同字符）：`dp[i][j] = dp[i+1][j-1] * 2 + 1`
    - 若 l < r（中间有多个相同字符）：`dp[i][j] = dp[i+1][j-1] * 2 - dp[l+1][r-1]`

### 代码实现

```python
def countPalindromicSubsequences(s: str) -> int:
    MOD = 10**9 + 7
    n = len(s)
    dp = [[0] * n for _ in range(n)]

    # 预处理：每个字符在 i 之后第一次出现和 j 之前最后一次出现的位置
    next_occurrence = [n] * n
    prev_occurrence = [-1] * n
    last = {}

    for i in range(n - 1, -1, -1):
        c = s[i]
        if c in last:
            next_occurrence[i] = last[c]
        last[c] = i

    last = {}
    for i in range(n):
        c = s[i]
        if c in last:
            prev_occurrence[i] = last[c]
        last[c] = i

    # 初始化：单个字符的回文子序列
    for i in range(n):
        dp[i][i] = 1

    # 区间 DP
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] != s[j]:
                dp[i][j] = dp[i + 1][j] + dp[i][j - 1] - dp[i + 1][j - 1]
            else:
                # 找 i+1..j-1 中第一个等于 s[i] 和最后一个等于 s[i] 的位置
                l, r = i + 1, j - 1
                while l <= r and s[l] != s[i]:
                    l += 1
                while l <= r and s[r] != s[i]:
                    r -= 1

                if l > r:
                    dp[i][j] = dp[i + 1][j - 1] * 2 + 2
                elif l == r:
                    dp[i][j] = dp[i + 1][j - 1] * 2 + 1
                else:
                    dp[i][j] = dp[i + 1][j - 1] * 2 - dp[l + 1][r - 1]

            dp[i][j] = (dp[i][j] + MOD) % MOD

    return dp[0][n - 1]
```

```java
class Solution {
    public int countPalindromicSubsequences(String s) {
        int MOD = 1_000_000_007;
        int n = s.length();
        int[][] dp = new int[n][n];

        for (int i = 0; i < n; i++) dp[i][i] = 1;

        for (int len = 2; len <= n; len++) {
            for (int i = 0; i <= n - len; i++) {
                int j = i + len - 1;
                if (s.charAt(i) != s.charAt(j)) {
                    dp[i][j] = dp[i + 1][j] + dp[i][j - 1] - dp[i + 1][j - 1];
                } else {
                    int l = i + 1, r = j - 1;
                    while (l <= r && s.charAt(l) != s.charAt(i)) l++;
                    while (l <= r && s.charAt(r) != s.charAt(i)) r--;

                    if (l > r) {
                        dp[i][j] = dp[i + 1][j - 1] * 2 + 2;
                    } else if (l == r) {
                        dp[i][j] = dp[i + 1][j - 1] * 2 + 1;
                    } else {
                        dp[i][j] = dp[i + 1][j - 1] * 2 - dp[l + 1][r - 1];
                    }
                }
                dp[i][j] = (dp[i][j] % MOD + MOD) % MOD;
            }
        }
        return dp[0][n - 1];
    }
}
```

```cpp
class Solution {
public:
    int countPalindromicSubsequences(string s) {
        int MOD = 1e9 + 7;
        int n = s.size();
        vector<vector<int>> dp(n, vector<int>(n, 0));

        for (int i = 0; i < n; i++) dp[i][i] = 1;

        for (int len = 2; len <= n; len++) {
            for (int i = 0; i <= n - len; i++) {
                int j = i + len - 1;
                if (s[i] != s[j]) {
                    dp[i][j] = dp[i + 1][j] + dp[i][j - 1] - dp[i + 1][j - 1];
                } else {
                    int l = i + 1, r = j - 1;
                    while (l <= r && s[l] != s[i]) l++;
                    while (l <= r && s[r] != s[i]) r--;

                    if (l > r) {
                        dp[i][j] = dp[i + 1][j - 1] * 2 + 2;
                    } else if (l == r) {
                        dp[i][j] = dp[i + 1][j - 1] * 2 + 1;
                    } else {
                        dp[i][j] = dp[i + 1][j - 1] * 2 - dp[l + 1][r - 1];
                    }
                }
                dp[i][j] = (dp[i][j] % MOD + MOD) % MOD;
            }
        }
        return dp[0][n - 1];
    }
};
```

### 复杂度分析

- **时间复杂度**：O(N²)，N 为字符串长度，每个状态转移 O(1)（找 l、r 可预处理优化）
- **空间复杂度**：O(N²)，DP 表空间

---

*专题 10 补充题目共 15 道，覆盖 LFU、Trie、堆设计、栈设计、图设计、并发设计等场景。*
