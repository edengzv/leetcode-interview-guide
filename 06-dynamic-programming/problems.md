# 专题 6: 动态规划

> 面试最难也最重要的专题，需要系统学习

## 📋 题目列表

### 🟢 Easy (8题)
### 🟡 Medium (30题)
### 🔴 Hard (17题)

---

## DP 通用解题思路

### 五步法
1. **确定状态**：dp[i] 表示什么
2. **状态转移方程**：dp[i] 如何从之前的状态推导出来
3. **初始化**：边界条件
4. **遍历顺序**：从前往后还是从后往前
5. **空间优化**：能否用滚动数组

### DP 分类
- 线性 DP：爬楼梯、打家劫舍、最长递增子序列
- 背包 DP：0-1 背包、完全背包
- 区间DP：最长回文子串、矩阵链乘法
- 树形DP：打家劫舍 III
- 状态机 DP：股票买卖、字符串解码

---

## 1. 爬楼梯 ⭐⭐

**LeetCode 70 | Easy**

### 题目描述
爬楼梯，每次可以爬 1 或 2 个台阶，求有多少种不同的方法。

### 思路分析
- dp[i] = dp[i-1] + dp[i-2]（最后一步走 1 阶或 2 阶）
- 本质是斐波那契数列

### 代码实现

```python
def climbStairs(n: int) -> int:
    if n <= 2: return n
    a, b = 1, 2
    for _ in range(3, n + 1):
        a, b = b, a + b
    return b
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 2. 打家劫舍 ⭐⭐⭐

**LeetCode 198 | Medium**

### 题目描述
沿街的房屋，不能偷相邻的两家。求能偷到的最大金额。

### 思路分析
- dp[i] = max(dp[i-1], dp[i-2] + nums[i])
- 偷或不偷第 i 家

### 代码实现

```python
def rob(nums: list[int]) -> int:
    prev2 = prev1 = 0  # prev2 = dp[i-2], prev1 = dp[i-1]
    for num in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + num)
    return prev1
```

### 进阶：环形房屋
```python
def rob(nums: list[int]) -> int:
    if len(nums) <= 3: return max(nums) if nums else 0
    
    def helper(arr):
        prev2 = prev1 = 0
        for num in arr:
            prev2, prev1 = prev1, max(prev1, prev2 + num)
        return prev1
    
    return max(helper(nums[:-1]), helper(nums[1:]))  # 不偷第一家 或 不偷最后一家
```

---

## 3. 最长递增子序列 ⭐⭐⭐

**LeetCode 300 | Medium**

### 题目描述
给定一个无序整数数组，找到其中最长递增子序列的长度。

### 思路分析
- **O(n²) DP**：dp[i] 表示以 i 结尾的 LIS 长度
- **O(n log n) 贪心 + 二分**：维护一个递增数组 tails

### 代码实现

**O(n²) DP**：
```python
def lengthOfLIS(nums: list[int]) -> int:
    if not nums: return 0
    dp = [1] * len(nums)
    for i in range(1, len(nums)):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
```

**O(n log n) 贪心 + 二分**：
```python
import bisect

def lengthOfLIS(nums: list[int]) -> int:
    tails = []
    for num in nums:
        idx = bisect.bisect_left(tails, num)
        if idx == len(tails):
            tails.append(num)
        else:
            tails[idx] = num
    return len(tails)
```

### 复杂度
- O(n²)：时间 O(n²)，空间 O(n)
- O(n log n)：时间 O(n log n)，空间 O(n)

---

## 4. 零钱兑换 ⭐⭐⭐

**LeetCode 322 | Medium | 完全背包**

### 题目描述
给定不同面额的硬币和总金额，求组成总金额的最少硬币数。

### 思路分析
- 完全背包问题：每种硬币可以选无限次
- dp[i] = min(dp[i], dp[i - coin] + 1)

### 代码实现

```python
def coinChange(coins: list[int], amount: int) -> int:
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    
    for i in range(1, amount + 1):
        for coin in coins:
            if i >= coin:
                dp[i] = min(dp[i], dp[i - coin] + 1)
    
    return dp[amount] if dp[amount] != float('inf') else -1
```

### 空间优化
```python
def coinChange(coins: list[int], amount: int) -> int:
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] = min(dp[i], dp[i - coin] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```

---

## 5. 最长公共子序列 ⭐⭐⭐

**LeetCode 1143 | Medium**

### 题目描述
给定两个字符串，找到最长公共子序列的长度。

### 思路分析
- 二维 DP：dp[i][j] 表示 text1 前 i 个和 text2 前 j 个的 LCS 长度
- 状态转移：
  - 如果 text1[i-1] == text2[j-1]：dp[i][j] = dp[i-1][j-1] + 1
  - 否则：dp[i][j] = max(dp[i-1][j], dp[i][j-1])

### 代码实现

```python
def longestCommonSubsequence(text1: str, text2: str) -> int:
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    
    return dp[m][n]
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)，可优化到 O(min(m, n))

---

## 6. 不同路径 ⭐⭐

**LeetCode 62 | Medium**

### 题目描述
m × n 的网格，从左上角到右下角，每次只能向右或向下，求不同路径数。

### 思路分析
- dp[i][j] = dp[i-1][j] + dp[i][j-1]
- 也可以直接用组合数学：C(m+n-2, m-1)

### 代码实现

```python
def uniquePaths(m: int, n: int) -> int:
    dp = [1] * n
    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]
    return dp[n - 1]
```

---

## 7. 买卖股票的最佳时机 ⭐⭐⭐

**LeetCode 121 | Easy**

### 题目描述
给定股票每天的价格，只能买卖一次，求最大利润。

### 思路分析
- 维护一个最低价格，每天计算当前卖出的利润

### 代码实现

```python
def maxProfit(prices: list[int]) -> int:
    min_price = float('inf')
    max_profit = 0
    for price in prices:
        max_profit = max(max_profit, price - min_price)
        min_price = min(min_price, price)
    return max_profit
```

### 进阶：可以买卖多次（LeetCode 122）
```python
def maxProfit(prices: list[int]) -> int:
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i - 1]:
            profit += prices[i] - prices[i - 1]
    return profit
```

### 进阶：最多买卖两次（LeetCode 123）
```python
def maxProfit(prices: list[int]) -> int:
    buy1 = buy2 = float('-inf')
    sell1 = sell2 = 0
    for price in prices:
        buy1 = max(buy1, -price)
        sell1 = max(sell1, buy1 + price)
        buy2 = max(buy2, sell1 - price)
        sell2 = max(sell2, buy2 + price)
    return sell2
```

---

## 8. 子数组最大和 ⭐⭐⭐

**LeetCode 53 | Easy |  Kadane 算法**

### 题目描述
找到一个具有最大和的连续子数组。

### 思路分析
- Kadane 算法：dp[i] = max(nums[i], dp[i-1] + nums[i])
- 如果前面的和是负数，不如从当前元素重新开始

### 代码实现

```python
def maxSubArray(nums: list[int]) -> int:
    max_sum = current_sum = nums[0]
    for num in nums[1:]:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)
    return max_sum
```

---

## 9. 矩阵中的最长递增路径 ⭐⭐

**LeetCode 329 | Hard | DFS + 记忆化**

### 题目描述
给定矩阵，找到最长递增路径的长度。

### 思路分析
- 对每个格子做 DFS，记忆化存储结果
- 只向四个方向中值更大的格子走

### 代码实现

```python
def longestIncreasingPath(matrix: list[list[int]]) -> int:
    if not matrix: return 0
    m, n = len(matrix), len(matrix[0])
    memo = {}
    
    def dfs(i, j):
        if (i, j) in memo:
            return memo[(i, j)]
        max_len = 1
        for ni, nj in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
            if 0 <= ni < m and 0 <= nj < n and matrix[ni][nj] > matrix[i][j]:
                max_len = max(max_len, 1 + dfs(ni, nj))
        memo[(i, j)] = max_len
        return max_len
    
    return max(dfs(i, j) for i in range(m) for j in range(n))
```

---

## 10. 正则表达式匹配 ⭐⭐⭐

**LeetCode 44 | Hard | DP**

### 题目描述
实现支持 '.' 和 '*' 的正则表达式匹配。

### 思路分析
- dp[i][j] 表示 s 前 i 个字符和 p 前 j 个字符是否匹配
- 如果 p[j-1] == '*'：
  - 匹配 0 次：dp[i][j-2]
  - 匹配多次：s[i-1] == p[j-2] 且 dp[i-1][j]

### 代码实现

```python
def isMatch(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    
    for j in range(2, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '*':
                dp[i][j] = dp[i][j - 2]  # 匹配 0 次
                if p[j - 2] == '.' or p[j - 2] == s[i - 1]:
                    dp[i][j] = dp[i][j] or dp[i - 1][j]  # 匹配多次
            else:
                if p[j - 1] == '.' or p[j - 1] == s[i - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
    
    return dp[m][n]
```

---

## 11. 背包问题通用模板

### 0-1 背包（每件物品最多选一次）
```python
def zeroOnePack(weights: list[int], values: list[int], capacity: int) -> int:
    dp = [0] * (capacity + 1)
    for w, v in zip(weights, values):
        for j in range(capacity, w - 1, -1):  # 从后往前！
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[capacity]
```

### 完全背包（每件物品可以选无限次）
```python
def completePack(weights: list[int], values: list[int], capacity: int) -> int:
    dp = [0] * (capacity + 1)
    for w, v in zip(weights, values):
        for j in range(w, capacity + 1):  # 从前往后！
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[capacity]
```

### 0-1 背包恰好装满
```python
def zeroOnePackExact(capacity: int, weights: list[int], values: list[int]) -> int:
    dp = [float('-inf')] * (capacity + 1)
    dp[0] = 0  # 恰好装满的初始化
    for w, v in zip(weights, values):
        for j in range(capacity, w - 1, -1):
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[capacity] if dp[capacity] > 0 else -1
```

---

## 12. 编辑距离 ⭐⭐⭐

**LeetCode 72 | Hard**

（已在专题 1 中详细讲解）

---

## 13. 三角形最小路径和 ⭐⭐

**LeetCode 120 | Medium**

### 题目描述
给定一个三角形，找出自顶向下的最小路径和。

### 代码实现

```python
def minimumTotal(triangle: list[list[int]]) -> int:
    dp = triangle[-1][:]  # 从倒数第二行开始
    for i in range(len(triangle) - 2, -1, -1):
        for j in range(len(triangle[i])):
            dp[j] = triangle[i][j] + min(dp[j], dp[j + 1])
    return dp[0]
```

---

*专题 6 共 13 道核心题目...*
