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

## 7. 用栈实现队列

**LeetCode 232 | Easy | 栈/队列**

### 题目描述
请你仅使用两个栈实现先入先出队列。队列支持一般队列支持的所有操作（push、pop、peek、empty）。

**示例**：
```
输入：
["MyQueue", "push", "push", "peek", "pop", "empty"]
[[], [1], [2], [], [], []]
输出：
[null, null, null, 1, 1, false]
```

### 思路分析
- 使用两个栈：`in_stack` 负责入队，`out_stack` 负责出队
- push 操作直接压入 `in_stack`
- pop/peek 时，如果 `out_stack` 为空，将 `in_stack` 中所有元素依次弹出并压入 `out_stack`，这样元素顺序就反转为队列顺序
- 均摊时间复杂度为 O(1)

### 代码实现

```python
class MyQueue:
    def __init__(self):
        self.in_stack = []
        self.out_stack = []
    
    def push(self, x: int) -> None:
        self.in_stack.append(x)
    
    def pop(self) -> int:
        self._transfer()
        return self.out_stack.pop()
    
    def peek(self) -> int:
        self._transfer()
        return self.out_stack[-1]
    
    def empty(self) -> bool:
        return not self.in_stack and not self.out_stack
    
    def _transfer(self):
        if not self.out_stack:
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())
```

```java
class MyQueue {
    private Stack<Integer> inStack = new Stack<>();
    private Stack<Integer> outStack = new Stack<>();
    
    public MyQueue() {}
    
    public void push(int x) {
        inStack.push(x);
    }
    
    public int pop() {
        transfer();
        return outStack.pop();
    }
    
    public int peek() {
        transfer();
        return outStack.peek();
    }
    
    public boolean empty() {
        return inStack.isEmpty() && outStack.isEmpty();
    }
    
    private void transfer() {
        if (outStack.isEmpty()) {
            while (!inStack.isEmpty()) {
                outStack.push(inStack.pop());
            }
        }
    }
}
```

```cpp
class MyQueue {
    stack<int> inStack, outStack;
    
    void transfer() {
        if (outStack.empty()) {
            while (!inStack.empty()) {
                outStack.push(inStack.top());
                inStack.pop();
            }
        }
    }
    
public:
    MyQueue() {}
    
    void push(int x) {
        inStack.push(x);
    }
    
    int pop() {
        transfer();
        int val = outStack.top();
        outStack.pop();
        return val;
    }
    
    int peek() {
        transfer();
        return outStack.top();
    }
    
    bool empty() {
        return inStack.empty() && outStack.empty();
    }
};
```

### 复杂度
- push：时间 O(1)
- pop / peek：均摊时间 O(1)，最坏 O(n)
- empty：时间 O(1)
- 空间：O(n)

---

## 8. 用队列实现栈

**LeetCode 225 | Easy | 栈/队列**

### 题目描述
请你仅使用两个队列实现一个后入先出（LIFO）的栈，并支持普通栈的全部四种操作（push、top、pop、empty）。

**示例**：
```
输入：
["MyStack", "push", "push", "top", "pop", "empty"]
[[], [1], [2], [], [], []]
输出：
[null, null, null, 2, 2, false]
```

### 思路分析
- 使用两个队列 `q1` 和 `q2`
- push 时，将新元素加入空队列，再将另一个队列的所有元素依次移到这个队列，保证新元素始终在队首
- pop / top 直接操作队首元素即可
- 也可以只用一个队列：push 后将队列前面的元素依次出队再入队，旋转 n-1 次

### 代码实现

```python
class MyStack:
    def __init__(self):
        self.q = []
    
    def push(self, x: int) -> None:
        self.q.append(x)
        # 将前面的元素旋转到最后，使新元素在队首
        for _ in range(len(self.q) - 1):
            self.q.append(self.q.pop(0))
    
    def pop(self) -> int:
        return self.q.pop(0)
    
    def top(self) -> int:
        return self.q[0]
    
    def empty(self) -> bool:
        return not self.q
```

```java
class MyStack {
    private Queue<Integer> q = new LinkedList<>();
    
    public MyStack() {}
    
    public void push(int x) {
        q.offer(x);
        int size = q.size();
        for (int i = 1; i < size; i++) {
            q.offer(q.poll());
        }
    }
    
    public int pop() {
        return q.poll();
    }
    
    public int top() {
        return q.peek();
    }
    
    public boolean empty() {
        return q.isEmpty();
    }
}
```

```cpp
class MyStack {
    queue<int> q;
    
public:
    MyStack() {}
    
    void push(int x) {
        q.push(x);
        int size = q.size();
        for (int i = 1; i < size; i++) {
            q.push(q.front());
            q.pop();
        }
    }
    
    int pop() {
        int val = q.front();
        q.pop();
        return val;
    }
    
    int top() {
        return q.front();
    }
    
    bool empty() {
        return q.empty();
    }
};
```

### 复杂度
- push：时间 O(n)
- pop / top / empty：时间 O(1)
- 空间：O(n)

---

## 9. 下一个更大元素 I

**LeetCode 496 | Easy | 单调栈**

### 题目描述
nums1 中数字 x 的下一个更大元素是指 x 在 nums2 中对应位置右侧的第一个比 x 大的元素。
给你两个没有重复元素的数组 nums1 和 nums2，其中 nums1 是 nums2 的子集。
对于每个 0 <= i < nums1.length，找出满足 nums1[i] == nums2[j] 的下标 j，并在 nums2 中确定 nums2[j] 的下一个更大元素。

**示例**：
```
输入: nums1 = [4,1,2], nums2 = [1,3,4,2]
输出: [-1,3,-1]
```

### 思路分析
- 先用单调栈对 nums2 中每个元素求出下一个更大元素，存入哈希表
- 单调栈维护递减序列：当前元素大于栈顶时，栈顶的下一个更大元素就是当前元素
- 最后查表得到 nums1 的结果

### 代码实现

```python
def nextGreaterElement(nums1: list[int], nums2: list[int]) -> list[int]:
    next_greater = {}
    stack = []
    
    for num in nums2:
        while stack and num > stack[-1]:
            next_greater[stack.pop()] = num
        stack.append(num)
    
    return [next_greater.get(x, -1) for x in nums1]
```

```java
class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Map<Integer, Integer> nextGreater = new HashMap<>();
        Stack<Integer> stack = new Stack<>();
        
        for (int num : nums2) {
            while (!stack.isEmpty() && num > stack.peek()) {
                nextGreater.put(stack.pop(), num);
            }
            stack.push(num);
        }
        
        int[] result = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            result[i] = nextGreater.getOrDefault(nums1[i], -1);
        }
        return result;
    }
}
```

```cpp
class Solution {
public:
    vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
        unordered_map<int, int> nextGreater;
        stack<int> st;
        
        for (int num : nums2) {
            while (!st.empty() && num > st.top()) {
                nextGreater[st.top()] = num;
                st.pop();
            }
            st.push(num);
        }
        
        vector<int> result;
        for (int x : nums1) {
            result.push_back(nextGreater.count(x) ? nextGreater[x] : -1);
        }
        return result;
    }
};
```

### 复杂度
- 时间：O(n + m)，n = len(nums1)，m = len(nums2)
- 空间：O(m)

---

## 10. 下一个更大元素 II

**LeetCode 503 | Medium | 单调栈**

### 题目描述
给定一个循环数组（最后一个元素的下一个元素是数组的第一个元素），输出每个元素的下一个更大元素。
数字 x 的下一个更大的元素是按数组遍历顺序，这个数字之后的第一个比它更大的数。
如果不存在，则输出 -1。

**示例**：
```
输入: [1,2,1]
输出: [2,-1,2]
```

### 思路分析
- 循环数组可以等价于将数组拼接两次（遍历 2n 次）
- 使用单调递减栈，栈中存储下标
- 遍历 2n 个位置（用 i % n 取模），当前元素大于栈顶时更新结果
- 只需要在第一次遍历时入栈，第二次遍历时只处理不出栈

### 代码实现

```python
def nextGreaterElements(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [-1] * n
    stack = []  # 存储下标
    
    for i in range(2 * n):
        num = nums[i % n]
        while stack and num > nums[stack[-1]]:
            result[stack.pop()] = num
        if i < n:
            stack.append(i)
    
    return result
```

```java
class Solution {
    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        Arrays.fill(result, -1);
        Stack<Integer> stack = new Stack<>();
        
        for (int i = 0; i < 2 * n; i++) {
            int num = nums[i % n];
            while (!stack.isEmpty() && num > nums[stack.peek()]) {
                result[stack.pop()] = num;
            }
            if (i < n) {
                stack.push(i);
            }
        }
        return result;
    }
}
```

```cpp
class Solution {
public:
    vector<int> nextGreaterElements(vector<int>& nums) {
        int n = nums.size();
        vector<int> result(n, -1);
        stack<int> st;
        
        for (int i = 0; i < 2 * n; i++) {
            int num = nums[i % n];
            while (!st.empty() && num > nums[st.top()]) {
                result[st.top()] = num;
                st.pop();
            }
            if (i < n) {
                st.push(i);
            }
        }
        return result;
    }
};
```

### 复杂度
- 时间：O(n) — 每个元素最多入栈出栈各两次
- 空间：O(n)

---

## 11. 逆波兰表达式求值

**LeetCode 150 | Medium | 栈**

### 题目描述
给你一个字符串数组 tokens，表示一个根据逆波兰表示法表示的算术表达式。
请你计算该表达式，返回一个表示表达式值的整数。

**有效算符**：`+`、`-`、`*`、`/`
**注意**：两个整数之间的除法总是向零截断。

**示例**：
```
输入: ["2","1","+","3","*"]
输出: 9
解释: ((2 + 1) * 3) = 9
```

### 思路分析
- 逆波兰表达式（后缀表达式）不需要括号，用栈即可求解
- 遇到数字入栈，遇到运算符弹出两个操作数进行计算，结果再入栈
- 除法向零截断：Python 中用 `int(a / b)` 而非 `a // b`（后者向下取整）

### 代码实现

```python
def evalRPN(tokens: list[str]) -> int:
    stack = []
    for token in tokens:
        if token not in "+-*/":
            stack.append(int(token))
        else:
            b = stack.pop()
            a = stack.pop()
            if token == '+':
                stack.append(a + b)
            elif token == '-':
                stack.append(a - b)
            elif token == '*':
                stack.append(a * b)
            else:
                stack.append(int(a / b))  # 向零截断
    return stack[0]
```

```java
class Solution {
    public int evalRPN(String[] tokens) {
        Stack<Integer> stack = new Stack<>();
        for (String token : tokens) {
            if (token.equals("+") || token.equals("-") || 
                token.equals("*") || token.equals("/")) {
                int b = stack.pop();
                int a = stack.pop();
                switch (token) {
                    case "+": stack.push(a + b); break;
                    case "-": stack.push(a - b); break;
                    case "*": stack.push(a * b); break;
                    case "/": stack.push(a / b); break;
                }
            } else {
                stack.push(Integer.parseInt(token));
            }
        }
        return stack.pop();
    }
}
```

```cpp
class Solution {
public:
    int evalRPN(vector<string>& tokens) {
        stack<int> st;
        for (const string& token : tokens) {
            if (token == "+" || token == "-" || token == "*" || token == "/") {
                int b = st.top(); st.pop();
                int a = st.top(); st.pop();
                if (token == "+") st.push(a + b);
                else if (token == "-") st.push(a - b);
                else if (token == "*") st.push(a * b);
                else st.push(a / b);
            } else {
                st.push(stoi(token));
            }
        }
        return st.top();
    }
};
```

### 复杂度
- 时间：O(n) — 每个 token 处理一次
- 空间：O(n) — 栈的深度

---

## 12. 基本计算器 II

**LeetCode 227 | Medium | 栈**

### 题目描述
实现一个基本的计算器来计算并返回一个简单字符串表达式的值。
表达式字符串只包含非负整数、`+`、`-`、`*`、`/` 运算符和空格。
整数除法仅保留整数部分。

**示例**：
```
输入: "3+2*2"
输出: 7
输入: " 3/2 "
输出: 1
```

### 思路分析
- 没有括号，只需处理优先级：`*` 和 `/` 优先于 `+` 和 `-`
- 用一个栈保存中间结果，遇到 `+` 直接入栈，遇到 `-` 入负数
- 遇到 `*` 或 `/` 时，弹出栈顶与当前数计算后再入栈
- 最后将栈中所有元素求和

### 代码实现

```python
def calculate(s: str) -> int:
    stack = []
    num = 0
    sign = '+'  # 上一个运算符
    
    for i, c in enumerate(s):
        if c.isdigit():
            num = num * 10 + int(c)
        
        # 遇到运算符或最后一个字符时处理
        if c in '+-*/' or i == len(s) - 1:
            if sign == '+':
                stack.append(num)
            elif sign == '-':
                stack.append(-num)
            elif sign == '*':
                stack.append(stack.pop() * num)
            elif sign == '/':
                stack.append(int(stack.pop() / num))  # 向零截断
            
            sign = c
            num = 0
    
    return sum(stack)
```

```java
class Solution {
    public int calculate(String s) {
        Stack<Integer> stack = new Stack<>();
        int num = 0;
        char sign = '+';
        
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            }
            if ((!Character.isDigit(c) && c != ' ') || i == s.length() - 1) {
                if (sign == '+') stack.push(num);
                else if (sign == '-') stack.push(-num);
                else if (sign == '*') stack.push(stack.pop() * num);
                else if (sign == '/') stack.push(stack.pop() / num);
                sign = c;
                num = 0;
            }
        }
        
        int result = 0;
        for (int val : stack) result += val;
        return result;
    }
}
```

```cpp
class Solution {
public:
    int calculate(string s) {
        stack<int> st;
        int num = 0;
        char sign = '+';
        
        for (int i = 0; i < s.size(); i++) {
            char c = s[i];
            if (isdigit(c)) {
                num = num * 10 + (c - '0');
            }
            if ((!isdigit(c) && c != ' ') || i == s.size() - 1) {
                if (sign == '+') st.push(num);
                else if (sign == '-') st.push(-num);
                else if (sign == '*') {
                    int top = st.top(); st.pop();
                    st.push(top * num);
                }
                else if (sign == '/') {
                    int top = st.top(); st.pop();
                    st.push(top / num);
                }
                sign = c;
                num = 0;
            }
        }
        
        int result = 0;
        while (!st.empty()) {
            result += st.top();
            st.pop();
        }
        return result;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(n)

---

## 13. 每日温度（简洁版）

**LeetCode 739 | Medium | 单调栈**

> 本题在核心题目中已有详细版，此处提供简洁实现。

### 题目描述
给定一个整数数组 temperatures，表示每天的温度。返回一个数组 answer，其中 answer[i] 是第 i 天之后需要等待多少天才会有更高的温度。如果气温在这之后都不会升高，则在该位置用 0 来代替。

### 思路分析
- 单调递减栈，栈中存下标
- 当前温度高于栈顶温度时弹出，计算天数差
- 每个元素入栈出栈各一次

### 代码实现

```python
def dailyTemperatures(temperatures: list[int]) -> list[int]:
    n = len(temperatures)
    ans = [0] * n
    stack = []
    for i, t in enumerate(temperatures):
        while stack and t > temperatures[stack[-1]]:
            j = stack.pop()
            ans[j] = i - j
        stack.append(i)
    return ans
```

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] ans = new int[n];
        Stack<Integer> stack = new Stack<>();
        
        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {
                int j = stack.pop();
                ans[j] = i - j;
            }
            stack.push(i);
        }
        return ans;
    }
}
```

```cpp
class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& temperatures) {
        int n = temperatures.size();
        vector<int> ans(n, 0);
        stack<int> st;
        
        for (int i = 0; i < n; i++) {
            while (!st.empty() && temperatures[i] > temperatures[st.top()]) {
                int j = st.top(); st.pop();
                ans[j] = i - j;
            }
            st.push(i);
        }
        return ans;
    }
};
```

### 复杂度
- 时间：O(n) — 每个元素最多入栈出栈各一次
- 空间：O(n)

---

## 14. 柱状图中最大的矩形

**LeetCode 84 | Hard | 单调栈**

### 题目描述
给定 n 个非负整数，用来表示柱状图中各个柱子的高度。每个柱子彼此相邻，且宽度为 1。
求在该柱状图中，能够勾勒出来的矩形的最大面积。

**示例**：
```
输入: heights = [2,1,5,6,2,3]
输出: 10
```

### 思路分析
- 对每个柱子，找到它向左和向右能延伸的最远边界（即左边第一个更矮和右边第一个更矮的位置）
- 用单调递增栈：栈中保存递增的高度下标
- 当遇到比栈顶矮的柱子时，弹出栈顶作为矩形高度，右边界是当前下标，左边界是新的栈顶
- 在数组首尾各加一个高度 0 的哨兵，简化边界处理

### 代码实现

```python
def largestRectangleArea(heights: list[int]) -> int:
    heights = [0] + heights + [0]  # 哨兵
    stack = [0]  # 存下标，单调递增
    max_area = 0
    
    for i in range(1, len(heights)):
        while heights[i] < heights[stack[-1]]:
            h = heights[stack.pop()]
            w = i - stack[-1] - 1
            max_area = max(max_area, h * w)
        stack.append(i)
    
    return max_area
```

```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        int[] newHeights = new int[n + 2];
        System.arraycopy(heights, 0, newHeights, 1, n);
        // newHeights[0] = 0, newHeights[n+1] = 0 已默认
        
        Stack<Integer> stack = new Stack<>();
        stack.push(0);
        int maxArea = 0;
        
        for (int i = 1; i < n + 2; i++) {
            while (newHeights[i] < newHeights[stack.peek()]) {
                int h = newHeights[stack.pop()];
                int w = i - stack.peek() - 1;
                maxArea = Math.max(maxArea, h * w);
            }
            stack.push(i);
        }
        return maxArea;
    }
}
```

```cpp
class Solution {
public:
    int largestRectangleArea(vector<int>& heights) {
        heights.insert(heights.begin(), 0);
        heights.push_back(0);
        int n = heights.size();
        stack<int> st;
        st.push(0);
        int maxArea = 0;
        
        for (int i = 1; i < n; i++) {
            while (heights[i] < heights[st.top()]) {
                int h = heights[st.top()]; st.pop();
                int w = i - st.top() - 1;
                maxArea = max(maxArea, h * w);
            }
            st.push(i);
        }
        return maxArea;
    }
};
```

### 复杂度
- 时间：O(n) — 每个柱子入栈出栈各一次
- 空间：O(n)

---

## 15. 最小栈（迭代器版本）

**LeetCode 155 | Medium | 栈**

> 本题在核心题目中已有双栈版，此处补充迭代器友好的版本（使用辅助栈记录最小值变化点）。

### 题目描述
设计一个栈，支持 push、pop、top 操作，并能在 O(1) 时间内检索到最小元素。

### 思路分析
- 双栈法：主栈存所有元素，辅助栈存每个阶段的最小值
- 优化版：辅助栈只在遇到更小值时才入栈，减少空间
- pop 时如果弹出的值等于辅助栈顶，辅助栈也弹出
- 此版本对迭代器友好，可以遍历主栈获取所有元素

### 代码实现

```python
class MinStack:
    def __init__(self):
        self.stack = []        # 主栈：存储所有元素
        self.min_stack = []    # 辅助栈：只存储最小值变化点
    
    def push(self, val: int) -> None:
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)
    
    def pop(self) -> None:
        val = self.stack.pop()
        if val == self.min_stack[-1]:
            self.min_stack.pop()
    
    def top(self) -> int:
        return self.stack[-1]
    
    def getMin(self) -> int:
        return self.min_stack[-1]
    
    def __iter__(self):
        """支持迭代器遍历主栈元素"""
        return iter(self.stack)
    
    def __len__(self):
        return len(self.stack)
```

```java
class MinStack implements Iterable<Integer> {
    private List<Integer> stack = new ArrayList<>();
    private List<Integer> minStack = new ArrayList<>();
    
    public MinStack() {}
    
    public void push(int val) {
        stack.add(val);
        if (minStack.isEmpty() || val <= minStack.get(minStack.size() - 1)) {
            minStack.add(val);
        }
    }
    
    public void pop() {
        int val = stack.remove(stack.size() - 1);
        if (val == minStack.get(minStack.size() - 1)) {
            minStack.remove(minStack.size() - 1);
        }
    }
    
    public int top() {
        return stack.get(stack.size() - 1);
    }
    
    public int getMin() {
        return minStack.get(minStack.size() - 1);
    }
    
    @Override
    public Iterator<Integer> iterator() {
        return stack.iterator();
    }
}
```

```cpp
class MinStack {
    vector<int> stack;
    vector<int> minStack;
    
public:
    MinStack() {}
    
    void push(int val) {
        stack.push_back(val);
        if (minStack.empty() || val <= minStack.back()) {
            minStack.push_back(val);
        }
    }
    
    void pop() {
        int val = stack.back();
        stack.pop_back();
        if (val == minStack.back()) {
            minStack.pop_back();
        }
    }
    
    int top() {
        return stack.back();
    }
    
    int getMin() {
        return minStack.back();
    }
    
    auto begin() { return stack.begin(); }
    auto end()   { return stack.end(); }
};
```

### 复杂度
- 所有操作：时间 O(1)
- 空间：O(n) 最坏情况，平均情况优于全量辅助栈

---

## 16. 棒球比赛

**LeetCode 682 | Easy | 栈**

### 题目描述
你现在是一场采用特殊赛制棒球赛记录员。记录操作如下：

- 整数 x：表示本回合新获得分数 x
- "+"：表示本回合新获得的得分是前两次得分的总和
- "D"：表示本回合新获得的得分是前一次得分的两倍
- "C"：表示前一次得分无效，将其从记录中移除

返回记录中所有得分的总和。

**示例**：
```
输入: ["5","2","C","D","+"]
输出: 30
解释:
"5" -> 记录 [5]
"2" -> 记录 [5, 2]
"C" -> 记录 [5]
"D" -> 记录 [5, 10]
"+" -> 记录 [5, 10, 15]
总和 = 30
```

### 思路分析
- 直接用栈模拟记录过程
- 遇到数字入栈，遇到操作符执行对应操作
- 最后求和

### 代码实现

```python
def calPoints(operations: list[str]) -> int:
    stack = []
    for op in operations:
        if op == '+':
            stack.append(stack[-1] + stack[-2])
        elif op == 'D':
            stack.append(stack[-1] * 2)
        elif op == 'C':
            stack.pop()
        else:
            stack.append(int(op))
    return sum(stack)
```

```java
class Solution {
    public int calPoints(String[] operations) {
        Stack<Integer> stack = new Stack<>();
        for (String op : operations) {
            switch (op) {
                case "+":
                    int top = stack.pop();
                    int newTop = top + stack.peek();
                    stack.push(top);
                    stack.push(newTop);
                    break;
                case "D":
                    stack.push(stack.peek() * 2);
                    break;
                case "C":
                    stack.pop();
                    break;
                default:
                    stack.push(Integer.parseInt(op));
                    break;
            }
        }
        
        int sum = 0;
        for (int val : stack) sum += val;
        return sum;
    }
}
```

```cpp
class Solution {
public:
    int calPoints(vector<string>& operations) {
        vector<int> stack;
        for (const string& op : operations) {
            if (op == "+") {
                stack.push_back(stack.back() + stack[stack.size() - 2]);
            } else if (op == "D") {
                stack.push_back(stack.back() * 2);
            } else if (op == "C") {
                stack.pop_back();
            } else {
                stack.push_back(stoi(op));
            }
        }
        
        int sum = 0;
        for (int val : stack) sum += val;
        return sum;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(n)

---

## 17. 简化路径

**LeetCode 71 | Medium | 栈**

### 题目描述
给你一个字符串 path，表示 Unix 风格文件系统中的绝对路径，请你将其简化为规范路径。

**规则**：
- `.` 表示当前目录
- `..` 表示切换到上一级目录
- 多个连续斜杠 `//` 视为单个 `/`
- 其他格式的点（如 `...`）视为有效目录名

**示例**：
```
输入: "/home/"
输出: "/home"
输入: "/../"
输出: "/"
```

### 思路分析
- 按 `/` 分割路径，过滤空字符串和 `.`
- 遇到 `..` 则弹出栈顶（回退一级）
- 其余部分入栈
- 最后用 `/` 拼接

### 代码实现

```python
def simplifyPath(path: str) -> str:
    stack = []
    for part in path.split('/'):
        if part == '..':
            if stack:
                stack.pop()
        elif part and part != '.':
            stack.append(part)
    return '/' + '/'.join(stack)
```

```java
class Solution {
    public String simplifyPath(String path) {
        Deque<String> stack = new ArrayDeque<>();
        String[] parts = path.split("/");
        
        for (String part : parts) {
            if (part.equals("..")) {
                if (!stack.isEmpty()) {
                    stack.pollLast();
                }
            } else if (!part.isEmpty() && !part.equals(".")) {
                stack.offerLast(part);
            }
        }
        
        return "/" + String.join("/", stack);
    }
}
```

```cpp
class Solution {
public:
    string simplifyPath(string path) {
        vector<string> stack;
        stringstream ss(path);
        string part;
        
        while (getline(ss, part, '/')) {
            if (part == "..") {
                if (!stack.empty()) stack.pop_back();
            } else if (!part.empty() && part != ".") {
                stack.push_back(part);
            }
        }
        
        string result;
        for (const string& dir : stack) {
            result += "/" + dir;
        }
        return result.empty() ? "/" : result;
    }
};
```

### 复杂度
- 时间：O(n) — 分割和拼接各遍历一次
- 空间：O(n)

---

## 18. 设计循环队列

**LeetCode 622 | Medium | 队列设计**

### 题目描述
设计你的循环队列实现。循环队列是一种线性数据结构，其操作表现基于 FIFO（先进先出）原则，并且队尾被连接在队首之后以形成一个循环。

需要实现以下操作：
- `MyCircularQueue(k)`: 构造器，设置队列长度为 k
- `Front`: 从队首获取元素。如果队列为空，返回 -1
- `Rear`: 获取队尾元素。如果队列为空，返回 -1
- `enQueue(value)`: 向循环队列插入一个元素。如果成功插入则返回真
- `deQueue()`: 从循环队列中删除一个元素。如果成功删除则返回真
- `isEmpty()`: 检查循环队列是否为空
- `isFull()`: 检查循环队列是否已满

### 思路分析
- 使用固定大小数组 + 头尾指针实现
- 关键：区分队空和队满。分配 k+1 个槽位，浪费一个空间
- 队空：`front == rear`
- 队满：`(rear + 1) % capacity == front`
- 入队：`rear = (rear + 1) % capacity`
- 出队：`front = (front + 1) % capacity`

### 代码实现

```python
class MyCircularQueue:
    def __init__(self, k: int):
        self.capacity = k + 1  # 多开一个空间区分队空和队满
        self.queue = [0] * self.capacity
        self.front = 0  # 队首索引
        self.rear = 0   # 队尾索引（下一个插入位置）
    
    def enQueue(self, value: int) -> bool:
        if self.isFull():
            return False
        self.queue[self.rear] = value
        self.rear = (self.rear + 1) % self.capacity
        return True
    
    def deQueue(self) -> bool:
        if self.isEmpty():
            return False
        self.front = (self.front + 1) % self.capacity
        return True
    
    def Front(self) -> int:
        if self.isEmpty():
            return -1
        return self.queue[self.front]
    
    def Rear(self) -> int:
        if self.isEmpty():
            return -1
        return self.queue[(self.rear - 1 + self.capacity) % self.capacity]
    
    def isEmpty(self) -> bool:
        return self.front == self.rear
    
    def isFull(self) -> bool:
        return (self.rear + 1) % self.capacity == self.front
```

```java
class MyCircularQueue {
    private int[] queue;
    private int front;
    private int rear;
    private int capacity;
    
    public MyCircularQueue(int k) {
        this.capacity = k + 1;
        this.queue = new int[this.capacity];
        this.front = 0;
        this.rear = 0;
    }
    
    public boolean enQueue(int value) {
        if (isFull()) return false;
        queue[rear] = value;
        rear = (rear + 1) % capacity;
        return true;
    }
    
    public boolean deQueue() {
        if (isEmpty()) return false;
        front = (front + 1) % capacity;
        return true;
    }
    
    public int Front() {
        if (isEmpty()) return -1;
        return queue[front];
    }
    
    public int Rear() {
        if (isEmpty()) return -1;
        return queue[(rear - 1 + capacity) % capacity];
    }
    
    public boolean isEmpty() {
        return front == rear;
    }
    
    public boolean isFull() {
        return (rear + 1) % capacity == front;
    }
}
```

```cpp
class MyCircularQueue {
    vector<int> queue;
    int front, rear, capacity;
    
public:
    MyCircularQueue(int k) {
        capacity = k + 1;
        queue.resize(capacity);
        front = rear = 0;
    }
    
    bool enQueue(int value) {
        if (isFull()) return false;
        queue[rear] = value;
        rear = (rear + 1) % capacity;
        return true;
    }
    
    bool deQueue() {
        if (isEmpty()) return false;
        front = (front + 1) % capacity;
        return true;
    }
    
    int Front() {
        if (isEmpty()) return -1;
        return queue[front];
    }
    
    int Rear() {
        if (isEmpty()) return -1;
        return queue[(rear - 1 + capacity) % capacity];
    }
    
    bool isEmpty() {
        return front == rear;
    }
    
    bool isFull() {
        return (rear + 1) % capacity == front;
    }
};
```

### 复杂度
- 所有操作：时间 O(1)
- 空间：O(k) — 数组大小为 k+1

---

*专题 3 扩展题目共 12 道，覆盖栈与队列的核心变形与经典应用。*
