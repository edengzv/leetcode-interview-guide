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

## 11. 反转链表 II ⭐⭐

**LeetCode 92 | Medium**

### 题目描述
反转从位置 m 到 n 的链表。请使用一趟扫描完成反转。

**示例**：
```
输入: 1→2→3→4→5→NULL, m = 2, n = 4
输出: 1→4→3→2→5→NULL
```

### 思路分析
- 找到第 m 个节点的前驱（pre）
- 在 [m, n] 区间内逐个反转，使用头插法
- 需要记录四个关键节点：pre、m 位置的节点（反转后的尾）、n 位置的节点、n 的后继

### 代码实现

**Python**：
```python
def reverseBetween(head: ListNode, m: int, n: int) -> ListNode:
    dummy = ListNode(0, head)
    pre = dummy
    # 找到第 m 个节点的前驱
    for _ in range(m - 1):
        pre = pre.next
    
    curr = pre.next
    # 头插法：将 curr 后面的节点逐个插到 pre 后面
    for _ in range(n - m):
        node = curr.next
        curr.next = node.next
        node.next = pre.next
        pre.next = node
    
    return dummy.next
```

**Java**：
```java
public ListNode reverseBetween(ListNode head, int m, int n) {
    ListNode dummy = new ListNode(0, head);
    ListNode pre = dummy;
    for (int i = 0; i < m - 1; i++) {
        pre = pre.next;
    }
    ListNode curr = pre.next;
    for (int i = 0; i < n - m; i++) {
        ListNode node = curr.next;
        curr.next = node.next;
        node.next = pre.next;
        pre.next = node;
    }
    return dummy.next;
}
```

**C++**：
```cpp
ListNode* reverseBetween(ListNode* head, int m, int n) {
    ListNode* dummy = new ListNode(0, head);
    ListNode* pre = dummy;
    for (int i = 0; i < m - 1; i++) {
        pre = pre->next;
    }
    ListNode* curr = pre->next;
    for (int i = 0; i < n - m; i++) {
        ListNode* node = curr->next;
        curr->next = node->next;
        node->next = pre->next;
        pre->next = node;
    }
    return dummy->next;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

### 面试追问
- 如果 m、n 超出链表长度怎么办？需要加边界检查
- 能否不用哑节点？可以，但需要单独处理 m=1 的情况

---

## 12. 排序链表 ⭐⭐

**LeetCode 148 | Medium**

### 题目描述
给你链表的头节点 head，将其按升序排列并返回排序后的链表。要求 O(n log n) 时间复杂度和常数级空间复杂度。

**示例**：
```
输入: 4→2→1→3
输出: 1→2→3→4
```

### 思路分析
- 归并排序：快慢指针找中点，递归排序左右两半，最后合并
- 不能用数组的快排，因为链表不支持随机访问
- 自底向上的归并排序可以达到 O(1) 额外空间

### 代码实现

**Python（自顶向下归并）**：
```python
def sortList(head: ListNode) -> ListNode:
    if not head or not head.next:
        return head
    
    # 快慢指针找中点
    slow = fast = head
    prev = None
    while fast and fast.next:
        prev = slow
        slow = slow.next
        fast = fast.next.next
    prev.next = None  # 断开
    
    # 递归排序
    left = sortList(head)
    right = sortList(slow)
    
    # 合并
    return mergeTwoLists(left, right)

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
    curr.next = l1 or l2
    return dummy.next
```

**Java**：
```java
public ListNode sortList(ListNode head) {
    if (head == null || head.next == null) return head;
    
    // 找中点
    ListNode slow = head, fast = head, prev = null;
    while (fast != null && fast.next != null) {
        prev = slow;
        slow = slow.next;
        fast = fast.next.next;
    }
    prev.next = null;
    
    ListNode left = sortList(head);
    ListNode right = sortList(slow);
    return merge(left, right);
}

private ListNode merge(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            curr.next = l1;
            l1 = l1.next;
        } else {
            curr.next = l2;
            l2 = l2.next;
        }
        curr = curr.next;
    }
    curr.next = l1 != null ? l1 : l2;
    return dummy.next;
}
```

**C++**：
```cpp
ListNode* sortList(ListNode* head) {
    if (!head || !head->next) return head;
    
    ListNode* slow = head, *fast = head, *prev = nullptr;
    while (fast && fast->next) {
        prev = slow;
        slow = slow->next;
        fast = fast->next->next;
    }
    prev->next = nullptr;
    
    ListNode* left = sortList(head);
    ListNode* right = sortList(slow);
    return merge(left, right);
}

ListNode* merge(ListNode* l1, ListNode* l2) {
    ListNode* dummy = new ListNode(0);
    ListNode* curr = dummy;
    while (l1 && l2) {
        if (l1->val <= l2->val) {
            curr->next = l1;
            l1 = l1->next;
        } else {
            curr->next = l2;
            l2 = l2->next;
        }
        curr = curr->next;
    }
    curr->next = l1 ? l1 : l2;
    return dummy->next;
}
```

### 复杂度
- 时间：O(n log n)
- 空间：O(log n)（递归栈），自底向上归并可做到 O(1)

---

## 13. 旋转链表 ⭐⭐

**LeetCode 61 | Medium**

### 题目描述
给定一个链表，将链表每个节点向右移动 k 个位置。

**示例**：
```
输入: 1→2→3→4→5→NULL, k = 2
输出: 4→5→1→2→3→NULL
```

### 思路分析
- 先遍历链表得到长度 len，将链表连成环
- 实际旋转位置为 k % len
- 新的尾节点在 len - (k % len) 位置，新的头节点在其后一个

### 代码实现

**Python**：
```python
def rotateRight(head: ListNode, k: int) -> ListNode:
    if not head or not head.next or k == 0:
        return head
    
    # 计算长度并连成环
    length = 1
    tail = head
    while tail.next:
        tail = tail.next
        length += 1
    tail.next = head  # 成环
    
    # 找到新的尾节点
    steps = length - (k % length)
    new_tail = head
    for _ in range(steps - 1):
        new_tail = new_tail.next
    
    new_head = new_tail.next
    new_tail.next = None
    return new_head
```

**Java**：
```java
public ListNode rotateRight(ListNode head, int k) {
    if (head == null || head.next == null || k == 0) return head;
    
    int length = 1;
    ListNode tail = head;
    while (tail.next != null) {
        tail = tail.next;
        length++;
    }
    tail.next = head;
    
    int steps = length - (k % length);
    ListNode newTail = head;
    for (int i = 0; i < steps - 1; i++) {
        newTail = newTail.next;
    }
    
    ListNode newHead = newTail.next;
    newTail.next = null;
    return newHead;
}
```

**C++**：
```cpp
ListNode* rotateRight(ListNode* head, int k) {
    if (!head || !head->next || k == 0) return head;
    
    int length = 1;
    ListNode* tail = head;
    while (tail->next) {
        tail = tail->next;
        length++;
    }
    tail->next = head;
    
    int steps = length - (k % length);
    ListNode* newTail = head;
    for (int i = 0; i < steps - 1; i++) {
        newTail = newTail->next;
    }
    
    ListNode* newHead = newTail->next;
    newTail->next = nullptr;
    return newHead;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 14. 重排链表 ⭐⭐

**LeetCode 143 | Medium**

### 题目描述
给定链表 L0→L1→…→Ln-1→Ln，将其重新排列为 L0→Ln→L1→Ln-1→L2→Ln-2→…

**示例**：
```
输入: 1→2→3→4→5
输出: 1→5→2→4→3
```

### 思路分析
1. 快慢指针找中点
2. 反转后半部分
3. 交替合并前后两半

### 代码实现

**Python**：
```python
def reorderList(head: ListNode) -> None:
    if not head or not head.next:
        return
    
    # 1. 找中点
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
    
    # 3. 交替合并
    first, second = head, prev
    while second.next:
        tmp1, tmp2 = first.next, second.next
        first.next = second
        second.next = tmp1
        first, second = tmp1, tmp2
```

**Java**：
```java
public void reorderList(ListNode head) {
    if (head == null || head.next == null) return;
    
    // 找中点
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // 反转后半部分
    ListNode prev = null, curr = slow;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    
    // 交替合并
    ListNode first = head, second = prev;
    while (second.next != null) {
        ListNode tmp1 = first.next, tmp2 = second.next;
        first.next = second;
        second.next = tmp1;
        first = tmp1;
        second = tmp2;
    }
}
```

**C++**：
```cpp
void reorderList(ListNode* head) {
    if (!head || !head->next) return;
    
    ListNode* slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    ListNode* prev = nullptr, *curr = slow;
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    
    ListNode* first = head, *second = prev;
    while (second->next) {
        ListNode* tmp1 = first->next, *tmp2 = second->next;
        first->next = second;
        second->next = tmp1;
        first = tmp1;
        second = tmp2;
    }
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

### 面试追问
- 如果不要求原地修改，可以用数组存储节点再重排，空间 O(n)

---

## 15. 奇偶链表 ⭐⭐

**LeetCode 328 | Medium**

### 题目描述
给定单链表，将所有索引为奇数的节点和索引为偶数的节点分别排在一起。第一个节点的索引被认为是奇数，第二个为偶数，以此类推。

**示例**：
```
输入: 1→2→3→4→5→NULL
输出: 1→3→5→2→4→NULL
```

### 思路分析
- 用 odd 和 even 两个指针分别遍历奇数位和偶数位
- 最后将偶数位链表接到奇数位链表末尾
- 注意：按索引奇偶，不是按值奇偶

### 代码实现

**Python**：
```python
def oddEvenList(head: ListNode) -> ListNode:
    if not head or not head.next:
        return head
    
    odd = head
    even = head.next
    even_head = even  # 保存偶数链表的头
    
    while even and even.next:
        odd.next = even.next
        odd = odd.next
        even.next = odd.next
        even = even.next
    
    odd.next = even_head  # 连接
    return head
```

**Java**：
```java
public ListNode oddEvenList(ListNode head) {
    if (head == null || head.next == null) return head;
    
    ListNode odd = head, even = head.next;
    ListNode evenHead = even;
    
    while (even != null && even.next != null) {
        odd.next = even.next;
        odd = odd.next;
        even.next = odd.next;
        even = even.next;
    }
    odd.next = evenHead;
    return head;
}
```

**C++**：
```cpp
ListNode* oddEvenList(ListNode* head) {
    if (!head || !head->next) return head;
    
    ListNode* odd = head, *even = head->next;
    ListNode* evenHead = even;
    
    while (even && even->next) {
        odd->next = even->next;
        odd = odd->next;
        even->next = odd->next;
        even = even->next;
    }
    odd->next = evenHead;
    return head;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 16. 回文链表 ⭐⭐

**LeetCode 234 | Easy**

### 题目描述
判断一个链表是否为回文链表。要求 O(n) 时间 O(1) 空间。

**示例**：
```
输入: 1→2→2→1
输出: true

输入: 1→2
输出: false
```

### 思路分析
1. 快慢指针找到链表中点
2. 反转后半部分链表
3. 比较前后两半是否相同
4. （可选）恢复链表原状

### 代码实现

**Python**：
```python
def isPalindrome(head: ListNode) -> bool:
    if not head or not head.next:
        return True
    
    # 1. 快慢指针找中点
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next
    
    # 2. 反转后半部分
    prev, curr = None, slow.next
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    
    # 3. 比较
    left, right = head, prev
    while right:
        if left.val != right.val:
            return False
        left = left.next
        right = right.next
    return True
```

**Java**：
```java
public boolean isPalindrome(ListNode head) {
    if (head == null || head.next == null) return true;
    
    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // 反转后半部分
    ListNode prev = null, curr = slow.next;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    
    // 比较
    ListNode left = head, right = prev;
    while (right != null) {
        if (left.val != right.val) return false;
        left = left.next;
        right = right.next;
    }
    return true;
}
```

**C++**：
```cpp
bool isPalindrome(ListNode* head) {
    if (!head || !head->next) return true;
    
    ListNode* slow = head, *fast = head;
    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    ListNode* prev = nullptr, *curr = slow->next;
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    
    ListNode* left = head, *right = prev;
    while (right) {
        if (left->val != right->val) return false;
        left = left->next;
        right = right->next;
    }
    return true;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

### 面试追问
- 如果不允许修改链表结构怎么办？可以用栈存储前半部分，空间 O(n)
- 如何用递归判断？递归到末尾再逐层比较，空间 O(n) 栈空间

---

## 17. 相交链表 ⭐⭐

**LeetCode 160 | Easy**

### 题目描述
找到两个单链表相交的起始节点。如果不相交返回 null。

**示例**：
```
输入: A: 4→1→8→4→5, B: 5→0→1→8→4→5
输出: 节点值为 8 的节点
```

### 思路分析
- 双指针法：A 走完走 B，B 走完走 A
- 原理：a + c + b = b + c + a（a 是 A 独有长度，b 是 B 独有长度，c 是公共长度）
- 如果相交，两个指针会在交点相遇；如果不相交，会同时到达 null

### 代码实现

**Python**：
```python
def getIntersectionNode(headA: ListNode, headB: ListNode) -> ListNode:
    pa, pb = headA, headB
    while pa != pb:
        pa = pa.next if pa else headB
        pb = pb.next if pb else headA
    return pa  # 相交节点或 None
```

**Java**：
```java
public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
    ListNode pa = headA, pb = headB;
    while (pa != pb) {
        pa = (pa == null) ? headB : pa.next;
        pb = (pb == null) ? headA : pb.next;
    }
    return pa;
}
```

**C++**：
```cpp
ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
    ListNode* pa = headA;
    ListNode* pb = headB;
    while (pa != pb) {
        pa = pa ? pa->next : headB;
        pb = pb ? pb->next : headA;
    }
    return pa;
}
```

### 复杂度
- 时间：O(m + n)
- 空间：O(1)

### 面试追问
- 如果链表有环还能用这个方法吗？不能，需要先判断环
- 另一种方法：先算长度差，长链表先走差值步，再一起走

---

## 18. 环形链表 II ⭐⭐

**LeetCode 142 | Medium**

### 题目描述
给定一个链表，返回链表开始入环的第一个节点。如果链表无环，返回 null。

**示例**：
```
输入: 3→2→0→-4
         ↑    |
         └────┘ (环)
输出: 节点值为 2 的节点
```

### 思路分析
- Floyd 判圈算法：快慢指针判断是否有环
- 找到环后，从头和相遇点同时出发，相遇点即为环入口
- 数学证明：设头到入口为 a，入口到相遇点为 b，相遇点到入口为 c
  - 慢指针走了 a + b，快指针走了 a + b + n(b + c)
  - 2(a + b) = a + b + n(b + c) → a = (n-1)(b+c) + c

### 代码实现

**Python**：
```python
def detectCycle(head: ListNode) -> ListNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:  # 有环
            # 从头和相遇点同时出发
            ptr1, ptr2 = head, slow
            while ptr1 != ptr2:
                ptr1 = ptr1.next
                ptr2 = ptr2.next
            return ptr1
    return None
```

**Java**：
```java
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode ptr1 = head, ptr2 = slow;
            while (ptr1 != ptr2) {
                ptr1 = ptr1.next;
                ptr2 = ptr2.next;
            }
            return ptr1;
        }
    }
    return null;
}
```

**C++**：
```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode* slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            ListNode* ptr1 = head, *ptr2 = slow;
            while (ptr1 != ptr2) {
                ptr1 = ptr1->next;
                ptr2 = ptr2->next;
            }
            return ptr1;
        }
    }
    return nullptr;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 19. 移除链表元素 ⭐⭐

**LeetCode 203 | Easy**

### 题目描述
删除链表中所有值等于 val 的节点。

**示例**：
```
输入: 1→2→6→3→4→5→6, val = 6
输出: 1→2→3→4→5
```

### 思路分析
- 使用哑节点统一处理头节点可能被删除的情况
- 遍历链表，跳过值等于 val 的节点

### 代码实现

**Python**：
```python
def removeElements(head: ListNode, val: int) -> ListNode:
    dummy = ListNode(0, head)
    curr = dummy
    while curr.next:
        if curr.next.val == val:
            curr.next = curr.next.next
        else:
            curr = curr.next
    return dummy.next
```

**Java**：
```java
public ListNode removeElements(ListNode head, int val) {
    ListNode dummy = new ListNode(0, head);
    ListNode curr = dummy;
    while (curr.next != null) {
        if (curr.next.val == val) {
            curr.next = curr.next.next;
        } else {
            curr = curr.next;
        }
    }
    return dummy.next;
}
```

**C++**：
```cpp
ListNode* removeElements(ListNode* head, int val) {
    ListNode* dummy = new ListNode(0, head);
    ListNode* curr = dummy;
    while (curr->next) {
        if (curr->next->val == val) {
            curr->next = curr->next->next;
        } else {
            curr = curr->next;
        }
    }
    return dummy->next;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

### 面试追问
- 递归写法：先递归处理后续节点，再判断当前节点是否需要删除

---

## 20. 删除排序链表中的重复元素 ⭐⭐

**LeetCode 83 | Easy**

### 题目描述
给定一个已排序的链表，删除所有重复元素，使每个元素只出现一次。

**示例**：
```
输入: 1→1→2
输出: 1→2

输入: 1→1→2→3→3
输出: 1→2→3
```

### 思路分析
- 链表已排序，重复元素必然相邻
- 遍历时如果当前节点和下一个节点值相同，跳过下一个节点

### 代码实现

**Python**：
```python
def deleteDuplicates(head: ListNode) -> ListNode:
    curr = head
    while curr and curr.next:
        if curr.val == curr.next.val:
            curr.next = curr.next.next
        else:
            curr = curr.next
    return head
```

**Java**：
```java
public ListNode deleteDuplicates(ListNode head) {
    ListNode curr = head;
    while (curr != null && curr.next != null) {
        if (curr.val == curr.next.val) {
            curr.next = curr.next.next;
        } else {
            curr = curr.next;
        }
    }
    return head;
}
```

**C++**：
```cpp
ListNode* deleteDuplicates(ListNode* head) {
    ListNode* curr = head;
    while (curr && curr->next) {
        if (curr->val == curr->next->val) {
            curr->next = curr->next->next;
        } else {
            curr = curr->next;
        }
    }
    return head;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 21. 删除排序链表中的重复元素 II ⭐⭐

**LeetCode 82 | Medium**

### 题目描述
给定一个已排序的链表，删除所有有重复数字的节点，只保留原始链表中没有重复出现的数字。

**示例**：
```
输入: 1→2→3→3→4→4→5
输出: 1→2→5

输入: 1→1→1→2→3
输出: 2→3
```

### 思路分析
- 与上一题不同，这道题需要删除所有重复的节点（一个不留）
- 使用哑节点 + 双指针，当发现重复时，跳过所有重复节点
- 注意处理头节点被删除的情况

### 代码实现

**Python**：
```python
def deleteDuplicates(head: ListNode) -> ListNode:
    dummy = ListNode(0, head)
    curr = dummy
    
    while curr.next and curr.next.next:
        if curr.next.val == curr.next.next.val:
            # 找到所有重复节点
            val = curr.next.val
            while curr.next and curr.next.val == val:
                curr.next = curr.next.next
        else:
            curr = curr.next
    
    return dummy.next
```

**Java**：
```java
public ListNode deleteDuplicates(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode curr = dummy;
    
    while (curr.next != null && curr.next.next != null) {
        if (curr.next.val == curr.next.next.val) {
            int val = curr.next.val;
            while (curr.next != null && curr.next.val == val) {
                curr.next = curr.next.next;
            }
        } else {
            curr = curr.next;
        }
    }
    return dummy.next;
}
```

**C++**：
```cpp
ListNode* deleteDuplicates(ListNode* head) {
    ListNode* dummy = new ListNode(0, head);
    ListNode* curr = dummy;
    
    while (curr->next && curr->next->next) {
        if (curr->next->val == curr->next->next->val) {
            int val = curr->next->val;
            while (curr->next && curr->next->val == val) {
                curr->next = curr->next->next;
            }
        } else {
            curr = curr->next;
        }
    }
    return dummy->next;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 22. 两两交换链表中的节点 ⭐⭐

**LeetCode 24 | Medium**

### 题目描述
给定链表，两两交换其中相邻的节点，并返回交换后的链表。不能修改节点内部的值。

**示例**：
```
输入: 1→2→3→4
输出: 2→1→4→3
```

### 思路分析
- 使用哑节点，每次处理两个节点
- 需要记录前驱节点来正确连接
- 迭代和递归两种写法

### 代码实现

**Python（迭代）**：
```python
def swapPairs(head: ListNode) -> ListNode:
    dummy = ListNode(0, head)
    prev = dummy
    
    while prev.next and prev.next.next:
        first = prev.next
        second = first.next
        
        # 交换
        prev.next = second
        first.next = second.next
        second.next = first
        
        prev = first
    
    return dummy.next
```

**Python（递归）**：
```python
def swapPairs(head: ListNode) -> ListNode:
    if not head or not head.next:
        return head
    first = head
    second = head.next
    first.next = swapPairs(second.next)
    second.next = first
    return second
```

**Java**：
```java
public ListNode swapPairs(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode prev = dummy;
    
    while (prev.next != null && prev.next.next != null) {
        ListNode first = prev.next;
        ListNode second = first.next;
        
        prev.next = second;
        first.next = second.next;
        second.next = first;
        
        prev = first;
    }
    return dummy.next;
}
```

**C++**：
```cpp
ListNode* swapPairs(ListNode* head) {
    ListNode* dummy = new ListNode(0, head);
    ListNode* prev = dummy;
    
    while (prev->next && prev->next->next) {
        ListNode* first = prev->next;
        ListNode* second = first->next;
        
        prev->next = second;
        first->next = second->next;
        second->next = first;
        
        prev = first;
    }
    return dummy->next;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)（迭代）或 O(n)（递归栈）

---

## 23. 对链表进行插入排序 ⭐⭐

**LeetCode 147 | Medium**

### 题目描述
对链表进行插入排序。

**示例**：
```
输入: 4→2→1→3
输出: 1→2→3→4
```

### 思路分析
- 维护一个已排序的子链表
- 每次从未排序部分取一个节点，插入到已排序部分的正确位置
- 需要遍历已排序部分找到插入点

### 代码实现

**Python**：
```python
def insertionSortList(head: ListNode) -> ListNode:
    dummy = ListNode(0, head)
    curr = head
    
    while curr and curr.next:
        if curr.val <= curr.next.val:
            # 已经有序，继续
            curr = curr.next
        else:
            # 需要插入
            to_insert = curr.next
            curr.next = to_insert.next
            
            # 找到插入位置
            prev = dummy
            while prev.next.val < to_insert.val:
                prev = prev.next
            
            # 插入
            to_insert.next = prev.next
            prev.next = to_insert
    
    return dummy.next
```

**Java**：
```java
public ListNode insertionSortList(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode curr = head;
    
    while (curr != null && curr.next != null) {
        if (curr.val <= curr.next.val) {
            curr = curr.next;
        } else {
            ListNode toInsert = curr.next;
            curr.next = toInsert.next;
            
            ListNode prev = dummy;
            while (prev.next.val < toInsert.val) {
                prev = prev.next;
            }
            
            toInsert.next = prev.next;
            prev.next = toInsert;
        }
    }
    return dummy.next;
}
```

**C++**：
```cpp
ListNode* insertionSortList(ListNode* head) {
    ListNode* dummy = new ListNode(0, head);
    ListNode* curr = head;
    
    while (curr && curr->next) {
        if (curr->val <= curr->next->val) {
            curr = curr->next;
        } else {
            ListNode* toInsert = curr->next;
            curr->next = toInsert->next;
            
            ListNode* prev = dummy;
            while (prev->next->val < toInsert->val) {
                prev = prev->next;
            }
            
            toInsert->next = prev->next;
            prev->next = toInsert;
        }
    }
    return dummy->next;
}
```

### 复杂度
- 时间：O(n²)
- 空间：O(1)

---

## 24. 链表组件 ⭐⭐

**LeetCode 817 | Medium**

### 题目描述
给定链表头节点 head，以及一个由链表唯一值组成的列表 G。如果链表中一段连续节点的值都在 G 中，则称其为组件。返回组件的数量。

**示例**：
```
输入: head = 0→1→2→3→4, G = [0, 3, 1, 4]
输出: 2
解释: 0→1 和 4 是两个组件（3 和 4 不连续）
```

### 思路分析
- 将 G 放入哈希集合加速查找
- 遍历链表，当当前节点在 G 中且下一个节点不在 G（或为 null）时，组件数 +1

### 代码实现

**Python**：
```python
def numComponents(head: ListNode, G: list[int]) -> int:
    g_set = set(G)
    result = 0
    in_component = False
    
    while head:
        if head.val in g_set:
            if not in_component:
                result += 1
                in_component = True
        else:
            in_component = False
        head = head.next
    
    return result
```

**Java**：
```java
public int numComponents(ListNode head, int[] G) {
    Set<Integer> gSet = new HashSet<>();
    for (int val : G) gSet.add(val);
    
    int result = 0;
    boolean inComponent = false;
    
    while (head != null) {
        if (gSet.contains(head.val)) {
            if (!inComponent) {
                result++;
                inComponent = true;
            }
        } else {
            inComponent = false;
        }
        head = head.next;
    }
    return result;
}
```

**C++**：
```cpp
int numComponents(ListNode* head, vector<int>& G) {
    unordered_set<int> gSet(G.begin(), G.end());
    int result = 0;
    bool inComponent = false;
    
    while (head) {
        if (gSet.count(head->val)) {
            if (!inComponent) {
                result++;
                inComponent = true;
            }
        } else {
            inComponent = false;
        }
        head = head->next;
    }
    return result;
}
```

### 复杂度
- 时间：O(n + m)，n 为链表长度，m 为 G 的长度
- 空间：O(m)（哈希集合）

---

## 25. 链表求和 ⭐⭐

**LeetCode 02.05 | Medium**

### 题目描述
给定两个用链表表示的整数，每个节点包含一个数位。这些数位是正向存放的（高位在前）。写一个函数将这两个数相加并返回结果链表。

**示例**：
```
输入: (7→1→6) + (5→9→2)，即 716 + 592
输出: 2→0→9，即 1308
```

### 思路分析
- 由于是正向存储，需要先反转两个链表（或借助栈）
- 然后从低位开始逐位相加，处理进位
- 最后将结果反转回来

### 代码实现

**Python**：
```python
def addTwoNumbers(l1: ListNode, l2: ListNode) -> ListNode:
    # 反转链表
    def reverse(head):
        prev, curr = None, head
        while curr:
            curr.next, prev, curr = prev, curr, curr.next
        return prev
    
    l1 = reverse(l1)
    l2 = reverse(l2)
    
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
    
    return reverse(dummy.next)
```

**Java**：
```java
public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
    l1 = reverse(l1);
    l2 = reverse(l2);
    
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    int carry = 0;
    
    while (l1 != null || l2 != null || carry > 0) {
        int val = carry;
        if (l1 != null) { val += l1.val; l1 = l1.next; }
        if (l2 != null) { val += l2.val; l2 = l2.next; }
        
        carry = val / 10;
        curr.next = new ListNode(val % 10);
        curr = curr.next;
    }
    return reverse(dummy.next);
}

private ListNode reverse(ListNode head) {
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

**C++**：
```cpp
ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
    l1 = reverse(l1);
    l2 = reverse(l2);
    
    ListNode* dummy = new ListNode(0);
    ListNode* curr = dummy;
    int carry = 0;
    
    while (l1 || l2 || carry) {
        int val = carry;
        if (l1) { val += l1->val; l1 = l1->next; }
        if (l2) { val += l2->val; l2 = l2->next; }
        
        carry = val / 10;
        curr->next = new ListNode(val % 10);
        curr = curr->next;
    }
    return reverse(dummy->next);
}

ListNode* reverse(ListNode* head) {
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
- 时间：O(max(m, n))
- 空间：O(max(m, n))

### 面试追问
- 如果不允许修改输入链表怎么办？可以用栈代替反转

---

## 26. 分隔链表 ⭐⭐

**LeetCode 725 | Medium**

### 题目描述
给定一个头节点为 root 的链表，编写一个函数以将链表分隔为 k 个连续的部分。每部分的长度应该尽可能相等：任意两部分的长度差距不能超过 1。

**示例**：
```
输入: root = 1→2→3, k = 5
输出: [[1],[2],[3],[],[]]

输入: root = 1→2→3→4→5→6→7→8→9→10, k = 3
输出: [[1→2→3→4],[5→6→7],[8→9→10]]
```

### 思路分析
- 先计算链表总长度
- 每部分基础长度为 n // k，前 n % k 个部分多一个节点
- 遍历链表，按分配的长度断开

### 代码实现

**Python**：
```python
def splitListToParts(root: ListNode, k: int) -> list[ListNode]:
    # 计算长度
    length = 0
    curr = root
    while curr:
        length += 1
        curr = curr.next
    
    # 计算每部分的大小
    base_size = length // k
    extra = length % k
    
    result = []
    curr = root
    
    for i in range(k):
        result.append(curr)
        # 计算当前部分的大小
        part_size = base_size + (1 if i < extra else 0)
        
        # 走到当前部分的末尾
        for _ in range(part_size - 1):
            if curr:
                curr = curr.next
        
        # 断开
        if curr:
            curr.next, curr = None, curr.next
    
    return result
```

**Java**：
```java
public ListNode[] splitListToParts(ListNode root, int k) {
    int length = 0;
    ListNode curr = root;
    while (curr != null) {
        length++;
        curr = curr.next;
    }
    
    int baseSize = length / k;
    int extra = length % k;
    
    ListNode[] result = new ListNode[k];
    curr = root;
    
    for (int i = 0; i < k; i++) {
        result[i] = curr;
        int partSize = baseSize + (i < extra ? 1 : 0);
        
        for (int j = 0; j < partSize - 1; j++) {
            if (curr != null) curr = curr.next;
        }
        
        if (curr != null) {
            ListNode next = curr.next;
            curr.next = null;
            curr = next;
        }
    }
    return result;
}
```

**C++**：
```cpp
vector<ListNode*> splitListToParts(ListNode* root, int k) {
    int length = 0;
    ListNode* curr = root;
    while (curr) {
        length++;
        curr = curr->next;
    }
    
    int baseSize = length / k;
    int extra = length % k;
    
    vector<ListNode*> result(k);
    curr = root;
    
    for (int i = 0; i < k; i++) {
        result[i] = curr;
        int partSize = baseSize + (i < extra ? 1 : 0);
        
        for (int j = 0; j < partSize - 1; j++) {
            if (curr) curr = curr->next;
        }
        
        if (curr) {
            ListNode* next = curr->next;
            curr->next = nullptr;
            curr = next;
        }
    }
    return result;
}
```

### 复杂度
- 时间：O(n + k)
- 空间：O(k)（结果数组）

---

## 27. 二进制链表转整数 ⭐⭐

**LeetCode 1290 | Easy**

### 题目描述
给定一个二进制链表（每个节点值为 0 或 1），返回其表示的十进制值。最高位在链表头部。

**示例**：
```
输入: 1→0→1
输出: 5
解释: (101)₂ = (5)₁₀

输入: 0
输出: 0
```

### 思路分析
- 从左到右遍历链表，每遇到一个节点，将当前结果左移一位（乘以 2）再加上新节点的值
- 类似二进制转十进制的过程

### 代码实现

**Python**：
```python
def getDecimalValue(head: ListNode) -> int:
    result = 0
    while head:
        result = result * 2 + head.val
        head = head.next
    return result
```

**Java**：
```java
public int getDecimalValue(ListNode head) {
    int result = 0;
    while (head != null) {
        result = result * 2 + head.val;
        head = head.next;
    }
    return result;
}
```

**C++**：
```cpp
int getDecimalValue(ListNode* head) {
    int result = 0;
    while (head) {
        result = result * 2 + head->val;
        head = head->next;
    }
    return result;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 28. 链表随机指针 ⭐⭐

**LeetCode 138 | Medium**

### 题目描述
给定一个链表，每个节点包含一个额外随机指针，该指针可以指向链表中的任何节点或空节点。返回这个链表的深拷贝。

**示例**：
```
输入: [[7,null],[13,0],[11,4],[10,2],[1,0]]
输出: [[7,null],[13,0],[11,4],[10,2],[1,0]]
```

### 思路分析
- **方法一：哈希表** — 先复制所有节点存入哈希表，再连接 next 和 random
- **方法二：原地复制（推荐）** — 在每个节点后面插入复制节点，连接 random，最后拆分

### 代码实现（原地复制）

**Python**：
```python
def copyRandomList(head: 'Node') -> 'Node':
    if not head:
        return None
    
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

**Python（哈希表法）**：
```python
def copyRandomList(head: 'Node') -> 'Node':
    if not head:
        return None
    
    # 复制所有节点
    mapping = {}
    curr = head
    while curr:
        mapping[curr] = Node(curr.val)
        curr = curr.next
    
    # 连接指针
    curr = head
    while curr:
        mapping[curr].next = mapping.get(curr.next)
        mapping[curr].random = mapping.get(curr.random)
        curr = curr.next
    
    return mapping[head]
```

**Java**：
```java
public Node copyRandomList(Node head) {
    if (head == null) return null;
    
    // 1. 插入复制节点
    Node curr = head;
    while (curr != null) {
        Node copy = new Node(curr.val);
        copy.next = curr.next;
        curr.next = copy;
        curr = copy.next;
    }
    
    // 2. 连接 random
    curr = head;
    while (curr != null) {
        if (curr.random != null) {
            curr.next.random = curr.random.next;
        }
        curr = curr.next.next;
    }
    
    // 3. 拆分
    curr = head;
    Node copyHead = head.next;
    while (curr != null) {
        Node copy = curr.next;
        curr.next = copy.next;
        copy.next = copy.next != null ? copy.next.next : null;
        curr = curr.next;
    }
    
    return copyHead;
}
```

**C++**：
```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    
    // 1. 插入复制节点
    Node* curr = head;
    while (curr) {
        Node* copy = new Node(curr->val);
        copy->next = curr->next;
        curr->next = copy;
        curr = copy->next;
    }
    
    // 2. 连接 random
    curr = head;
    while (curr) {
        if (curr->random) {
            curr->next->random = curr->random->next;
        }
        curr = curr->next->next;
    }
    
    // 3. 拆分
    curr = head;
    Node* copyHead = head->next;
    while (curr) {
        Node* copy = curr->next;
        curr->next = copy->next;
        copy->next = copy->next ? copy->next->next : nullptr;
        curr = curr->next;
    }
    
    return copyHead;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)（原地复制法）或 O(n)（哈希表法）

### 面试追问
- 哈希表法更直观，但需要 O(n) 额外空间
- 原地复制法空间最优，但会短暂修改原链表结构
- 注意 random 指针可能指向 null 的边界情况

---

*专题 2 补充题目共 18 道。建议先掌握 problems.md 中的 10 道核心题，再练习本文件中的进阶题。*
