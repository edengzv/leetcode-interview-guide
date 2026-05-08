# 专题 2: 链表

> 面试必考专题，几乎每轮面试都会涉及链表操作

## 📋 题目列表

### 🟢 Easy (8题)
### 🟡 Medium (10题)
### 🔴 Hard (3题)

---

## 链表定义（面试必备）

**Python**：
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

**Java**：
```java
public class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}
```

**C++**：
```cpp
struct ListNode {
    int val;
    ListNode *next;
    ListNode() : val(0), next(nullptr) {}
    ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode *next) : val(x), next(next) {}
};
```

---

## 1. 反转链表 ⭐⭐⭐

**LeetCode 206 | Easy**

### 题目描述
反转一个单链表。

**示例**：
```
输入: 1→2→3→4→5→NULL
输出: 5→4→3→2→1→NULL
```

### 思路分析
- **迭代法**：用三个指针 prev、curr、next，逐个翻转指针方向
- **递归法**：先反转后面的节点，再把当前节点接到后面
- 面试两种方法都要会

### 代码实现

**迭代法（Python）**：
```python
def reverseList(head: ListNode) -> ListNode:
    prev, curr = None, head
    while curr:
        next_node = curr.next  # 保存下一个节点
        curr.next = prev       # 反转指针
        prev = curr            # prev 前进
        curr = next_node       # curr 前进
    return prev
```

**递归法（Python）**：
```python
def reverseList(head: ListNode) -> ListNode:
    if not head or not head.next:
        return head
    new_head = reverseList(head.next)
    head.next.next = head  # 让下一个节点指向当前节点
    head.next = None       # 断开当前节点的 next
    return new_head
```

**Java 迭代**：
```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

**C++ 迭代**：
```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr, *curr = head;
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)（迭代）或 O(n)（递归栈）

---

## 2. 合并两个有序链表 ⭐⭐⭐

**LeetCode 21 | Easy**

### 题目描述
将两个升序链表合并为一个新的升序链表。

### 思路分析
- 迭代：用哑节点 + 双指针，每次取较小节点
- 递归：比较头节点，较小者的 next 指向剩余部分的合并结果

### 代码实现

**迭代法**：
```python
def mergeTwoLists(l1: ListNode, l2: ListNode) -> ListNode:
    dummy = ListNode(0)
    curr = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next
    curr.next = l1 or l2  # 接上剩余部分
    return dummy.next
```

**递归法**：
```python
def mergeTwoLists(l1: ListNode, l2: ListNode) -> ListNode:
    if not l1: return l2
    if not l2: return l1
    if l1.val <= l2.val:
        l1.next = mergeTwoLists(l1.next, l2)
        return l1
    else:
        l2.next = mergeTwoLists(l1, l2.next)
        return l2
```

### 复杂度
- 时间：O(m + n)
- 空间：O(1)（迭代）或 O(m + n)（递归）

---

## 3. 回文链表 ⭐⭐⭐

**LeetCode 234 | Easy**

### 题目描述
判断一个链表是否为回文链表。要求 O(n) 时间 O(1) 空间。

### 思路分析
1. 快慢指针找到链表中点
2. 反转后半部分链表
3. 比较前后两半是否相同
4. （可选）恢复链表

### 代码实现

```python
def isPalindrome(head: ListNode) -> bool:
    # 1. 快慢指针找中点
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    
    # 2. 反转后半部分
    prev, curr = None, slow
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    
    # 3. 比较前后两半
    left, right = head, prev
    while right:  # 右半部分较短或相等
        if left.val != right.val:
            return False
        left = left.next
        right = right.next
    return True
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 4. 环形链表 ⭐⭐⭐

**LeetCode 141 | Easy**

### 题目描述
判断链表中是否有环。

### 思路分析
- **快慢指针（Floyd 判圈算法）**：快指针每次走两步，慢指针每次走一步
- 如果有环，快指针一定会追上慢指针
- 如果没有环，快指针会先到达末尾

### 代码实现

```python
def hasCycle(head: ListNode) -> bool:
    if not head or not head.next:
        return False
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

### 面试追问：如何找到环的入口？

```python
def detectCycle(head: ListNode) -> ListNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:  # 有环
            # 从头和相遇点同时出发，相遇点即为环入口
            ptr1, ptr2 = head, slow
            while ptr1 != ptr2:
                ptr1 = ptr1.next
                ptr2 = ptr2.next
            return ptr1
    return None
```

**数学证明**：设头到入口距离为 a，入口到相遇点为 b，相遇点到入口为 c
- 慢指针走了 a + b，快指针走了 a + b + n(b + c)
- 快指针速度是慢指针的 2 倍：2(a + b) = a + b + n(b + c)
- 化简得：a = (n-1)(b + c) + c，即从头到入口 = 从相遇点到入口

---

## 5. 相交链表 ⭐⭐

**LeetCode 160 | Easy**

### 题目描述
找到两个单链表相交的起始节点。

### 思路分析
- 双指针：A 走完走 B，B 走完走 A，如果有交点必然相遇
- 原理：a + c + b = b + c + a（a 是 A 独有长度，b 是 B 独有长度，c 是公共长度）

### 代码实现

```python
def getIntersectionNode(headA: ListNode, headB: ListNode) -> ListNode:
    pa, pb = headA, headB
    while pa != pb:
        pa = pa.next if pa else headB
        pb = pb.next if pb else headA
    return pa  # 相交节点或 None
```

### 复杂度
- 时间：O(m + n)
- 空间：O(1)

---

## 6. 删除链表的倒数第 N 个节点 ⭐⭐⭐

**LeetCode 19 | Medium**

### 题目描述
删除链表的倒数第 n 个节点，并返回头节点。

### 思路分析
- 快慢指针：快指针先走 n 步，然后快慢一起走
- 当快指针到达末尾时，慢指针正好在倒数第 n 个节点的前一个
- 用哑节点处理删除头节点的特殊情况

### 代码实现

```python
def removeNthFromEnd(head: ListNode, n: int) -> ListNode:
    dummy = ListNode(0, head)
    slow = fast = dummy
    
    # 快指针先走 n 步
    for _ in range(n):
        fast = fast.next
    
    # 快慢一起走
    while fast.next:
        slow = slow.next
        fast = fast.next
    
    # 删除倒数第 n 个节点
    slow.next = slow.next.next
    return dummy.next
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 7. 两数相加 ⭐⭐⭐

**LeetCode 2 | Medium**

### 题目描述
两个非空链表表示两个非负整数，数字按逆序存储，每位存储一个数字。将两数相加并返回链表。

**示例**：
```
输入: (2→4→3) + (5→6→4)
输出: 7→0→8
解释: 342 + 465 = 807
```

### 思路分析
- 模拟加法：逐位相加，处理进位
- 注意：两个链表长度可能不同，最后可能还有进位

### 代码实现

```python
def addTwoNumbers(l1: ListNode, l2: ListNode) -> ListNode:
    dummy = ListNode(0)
    curr = dummy
    carry = 0
    
    while l1 or l2 or carry:
        val = carry
        if l1:
            val += l1.val
            l1 = l1.next
        if l2:
            val += l2.val
            l2 = l2.next
        
        carry = val // 10
        curr.next = ListNode(val % 10)
        curr = curr.next
    
    return dummy.next
```

### 复杂度
- 时间：O(max(m, n))
- 空间：O(max(m, n)) — 新链表

---

## 8. 复制带随机指针的链表 ⭐⭐⭐

**LeetCode 138 | Medium**

### 题目描述
给定一个链表，每个节点包含一个随机指针（random），随机指针可以指向链表中的任何节点或 null。返回该链表的深拷贝。

### 思路分析
- **方法一：哈希表** — 先复制所有节点存入哈希表，再连接 next 和 random
- **方法二：原地复制** — 在每个节点后面插入复制节点，然后连接 random，最后拆分

### 代码实现（原地复制）

```python
def copyRandomList(head: 'Node') -> 'Node':
    if not head: return None
    
    # 1. 在每个节点后面插入复制节点
    curr = head
    while curr:
        copy = Node(curr.val)
        copy.next = curr.next
        curr.next = copy
        curr = copy.next
    
    # 2. 连接 random 指针
    curr = head
    while curr:
        if curr.random:
            curr.next.random = curr.random.next
        curr = curr.next.next
    
    # 3. 拆分两个链表
    curr = head
    copy_head = head.next
    while curr:
        copy = curr.next
        curr.next = copy.next
        copy.next = copy.next.next if copy.next else None
        curr = curr.next
    
    return copy_head
```

### 复杂度
- 时间：O(n)
- 空间：O(1)（不计结果）

---

## 9. 合并 K 个升序链表 ⭐⭐⭐

**LeetCode 23 | Hard**

### 题目描述
合并 k 个升序链表，返回合并后的升序链表。

### 思路分析
- **方法一：最小堆** — 将 k 个链表的头节点放入最小堆，每次弹出最小节点
- **方法二：分治** — 两两合并，类似归并排序
- **方法三：逐个合并** — 依次合并，效率最低

### 代码实现（最小堆）

```python
import heapq

def mergeKLists(lists: list[ListNode]) -> ListNode:
    heap = []
    # 将每个链表的头节点加入堆
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))
    
    dummy = ListNode(0)
    curr = dummy
    
    while heap:
        val, i, node = heapq.heappop(heap)
        curr.next = node
        curr = curr.next
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))
    
    return dummy.next
```

**分治法**：
```python
def mergeKLists(lists: list[ListNode]) -> ListNode:
    if not lists: return None
    
    def merge_two(l1, l2):
        dummy = ListNode(0)
        curr = dummy
        while l1 and l2:
            if l1.val <= l2.val:
                curr.next, l1 = l1, l1.next
            else:
                curr.next, l2 = l2, l2.next
            curr = curr.next
        curr.next = l1 or l2
        return dummy.next
    
    while len(lists) > 1:
        merged = []
        for i in range(0, len(lists), 2):
            l1 = lists[i]
            l2 = lists[i + 1] if i + 1 < len(lists) else None
            merged.append(merge_two(l1, l2))
        lists = merged
    return lists[0]
```

### 复杂度
- 最小堆：时间 O(N log k)，空间 O(k)
- 分治：时间 O(N log k)，空间 O(log k)

---

## 10. K 个一组翻转链表 ⭐⭐

**LeetCode 25 | Hard**

### 题目描述
每 k 个节点一组翻转链表，如果节点总数不是 k 的整数倍，最后剩余节点保持原样。

### 思路分析
- 先数 k 个节点，够 k 个就翻转，不够就保持原样
- 翻转后需要正确连接前一段和后一段
- 关键：记录翻转段的前驱和后继

### 代码实现

```python
def reverseKGroup(head: ListNode, k: int) -> ListNode:
    def reverse(start, end):
        """翻转 [start, end) 区间的链表"""
        prev, curr = None, start
        while curr != end:
            curr.next, prev, curr = prev, curr, curr.next
        return prev  # 返回新的头节点
    
    dummy = ListNode(0, head)
    prev_group = dummy
    
    while True:
        # 检查是否还有 k 个节点
        tail = prev_group
        for _ in range(k):
            if not tail.next:
                return dummy.next
            tail = tail.next
        
        # 翻转 [prev_group.next, tail.next) 区间
        next_group = tail.next
        prev_group.next = reverse(prev_group.next, next_group)
        # 连接下一组
        # 注意：翻转后原来的头变成了尾，需要连接到 next_group
        curr = prev_group.next
        while curr.next != next_group:
            curr = curr.next
        curr.next = next_group
        
        prev_group = tail
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

*专题 2 共 10 道核心题目...*
