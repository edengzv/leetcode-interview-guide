# 专题 3: 栈与队列

> 面试高频专题，单调栈是近年面试新热点

## 📋 题目列表

### 🟢 Easy (6题)
### 🟡 Medium (9题)
### 🔴 Hard (3题)

---

## 1. 有效的括号 ⭐⭐⭐

**LeetCode 20 | Easy**

### 题目描述
给定一个只包含 '(', ')', '{', '}', '[', ']' 的字符串，判断字符串是否有效。

**有效条件**：
1. 左括号必须用相同类型的右括号闭合
2. 左括号必须以正确的顺序闭合
3. 每个右括号都有一个对应的相同类型的左括号

### 思路分析
- 栈的经典应用
- 遇到左括号入栈，遇到右括号检查栈顶是否匹配
- 最后栈为空则有效

### 代码实现

```python
def isValid(s: str) -> bool:
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    for c in s:
        if c in mapping:
            top = stack.pop() if stack else '#'
            if mapping[c] != top:
                return False
        else:
            stack.append(c)
    return not stack
```

### 复杂度
- 时间：O(n)
- 空间：O(n)

---

## 2. 最小栈 ⭐⭐⭐

**LeetCode 155 | Medium**

### 题目描述
设计一个栈，支持 push、pop、top 操作，并能在 O(1) 时间内检索到最小元素。

### 思路分析
- 用两个栈：主栈存储所有元素，辅助栈存储每个位置对应的最小值
- 辅助栈的栈顶始终是当前栈中的最小值

### 代码实现

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = [float('inf')]
    
    def push(self, val: int) -> None:
        self.stack.append(val)
        self.min_stack.append(min(val, self.min_stack[-1]))
    
    def pop(self) -> None:
        self.stack.pop()
        self.min_stack.pop()
    
    def top(self) -> int:
        return self.stack[-1]
    
    def getMin(self) -> int:
        return self.min_stack[-1]
```

### 复杂度
- 所有操作：时间 O(1)，空间 O(n)

---

## 3. 每日温度 ⭐⭐⭐

**LeetCode 739 | Medium | 单调栈**

### 题目描述
给定一个整数数组 temperatures，表示每天的温度。返回一个数组 answer，其中 answer[i] 是第 i 天之后需要等待多少天才会有更高的温度。

### 思路分析
- **单调递减栈**：栈中存储下标，保证对应温度递减
- 当前温度高于栈顶温度时，说明找到了栈顶的"下一个更高温度"
- 计算距离并弹出栈顶

### 代码实现

```python
def dailyTemperatures(temperatures: list[int]) -> list[int]:
    n = len(temperatures)
    answer = [0] * n
    stack = []  # 存储下标，单调递减
    
    for i, temp in enumerate(temperatures):
        while stack and temp > temperatures[stack[-1]]:
            prev_idx = stack.pop()
            answer[prev_idx] = i - prev_idx
        stack.append(i)
    
    return answer
```

### 单调栈通用模板
```python
# 找下一个更大元素
stack = []
result = [0] * len(nums)
for i in range(len(nums)):
    while stack and nums[i] > nums[stack[-1]]:
        idx = stack.pop()
        result[idx] = nums[i]  # 或 i - idx
    stack.append(i)
```

### 复杂度
- 时间：O(n) — 每个元素最多入栈出栈各一次
- 空间：O(n)

---

## 4. 字符串解码 ⭐⭐⭐

**LeetCode 394 | Medium**

### 题目描述
给定一个经过编码的字符串，返回它解码后的字符串。编码规则为：`k[encoded_string]`，表示方括号内的内容正好重复 k 次。

**示例**：
```
输入: "3[a]2[bc]"
输出: "aaabcbc"
输入: "3[a2[c]]"
输出: "accaccacc"
```

### 思路分析
- 用栈处理嵌套结构
- 遇到 `[` 将当前结果和数字入栈，重置
- 遇到 `]` 弹出数字，重复当前字符串并拼接

### 代码实现

```python
def decodeString(s: str) -> str:
    stack = []
    curr_num = 0
    curr_str = ""
    
    for c in s:
        if c.isdigit():
            curr_num = curr_num * 10 + int(c)
        elif c == '[':
            stack.append((curr_str, curr_num))
            curr_str, curr_num = "", 0
        elif c == ']':
            prev_str, num = stack.pop()
            curr_str = prev_str + curr_str * num
        else:
            curr_str += c
    
    return curr_str
```

### 复杂度
- 时间：O(n)
- 空间：O(n)

---

## 5. 滑动窗口最大值 ⭐⭐⭐

**LeetCode 239 | Hard | 单调队列**

### 题目描述
给定一个数组 nums 和滑动窗口大小 k，返回每个滑动窗口中的最大值。

### 思路分析
- **单调递减双端队列**：队首始终是当前窗口的最大值
- 新元素从队尾入队，比它小的元素全部出队
- 队首元素如果超出窗口范围则出队

### 代码实现

```python
from collections import deque

def maxSlidingWindow(nums: list[int], k: int) -> list[int]:
    dq = deque()  # 存储下标，单调递减
    result = []
    
    for i, num in enumerate(nums):
        # 移除超出窗口范围的队首
        if dq and dq[0] == i - k:
            dq.popleft()
        # 维护单调递减
        while dq and nums[dq[-1]] <= num:
            dq.pop()
        dq.append(i)
        # 窗口形成后记录结果
        if i >= k - 1:
            result.append(nums[dq[0]])
    
    return result
```

### 复杂度
- 时间：O(n) — 每个元素最多入队出队各一次
- 空间：O(k) — 队列最多存储 k 个元素

---

## 6. 基本计算器 ⭐⭐

**LeetCode 224 | Hard**

### 题目描述
实现一个基本计算器来计算并返回字符串表达式的值。支持 +、-、()。

### 思路分析
- 用栈处理括号嵌套
- 维护当前结果和符号
- 遇到 `(` 将当前结果和符号入栈，遇到 `)` 弹出

### 代码实现

```python
def calculate(s: str) -> int:
    stack = []
    num = 0
    sign = 1  # 1 表示正，-1 表示负
    result = 0
    
    for c in s:
        if c.isdigit():
            num = num * 10 + int(c)
        elif c == '+':
            result += sign * num
            num = 0
            sign = 1
        elif c == '-':
            result += sign * num
            num = 0
            sign = -1
        elif c == '(':
            stack.append(result)
            stack.append(sign)
            result = 0
            sign = 1
        elif c == ')':
            result += sign * num
            num = 0
            result *= stack.pop()  # 弹出符号
            result += stack.pop()  # 弹出之前的结果
    
    result += sign * num
    return result
```

### 复杂度
- 时间：O(n)
- 空间：O(n)

---

*专题 3 共 6 道核心题目...*
