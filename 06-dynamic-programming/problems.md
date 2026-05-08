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

## 14. 不同路径 ⭐⭐

**LeetCode 62 | Medium | 二维 DP**

### 题目描述
m × n 的网格，从左上角到右下角，每次只能向右或向下，求不同路径数。

### 思路分析
- dp[i][j] = dp[i-1][j] + dp[i][j-1]
- 第一行和第一列初始化为 1
- 空间优化：用一维数组 dp[j] += dp[j-1]

### 代码实现

```python
def uniquePaths(m: int, n: int) -> int:
    dp = [1] * n
    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]
    return dp[n - 1]
```

```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[] dp = new int[n];
        java.util.Arrays.fill(dp, 1);
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[j] += dp[j - 1];
            }
        }
        return dp[n - 1];
    }
}
```

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<int> dp(n, 1);
        for (int i = 1; i < m; i++)
            for (int j = 1; j < n; j++)
                dp[j] += dp[j - 1];
        return dp[n - 1];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 15. 不同路径 II ⭐⭐

**LeetCode 63 | Medium | 二维 DP**

### 题目描述
m × n 网格中有障碍物（用 1 表示），求从左上角到右下角的不同路径数。

### 思路分析
- dp[i][j] = 0 如果 obstacleGrid[i][j] == 1
- dp[i][j] = dp[i-1][j] + dp[i][j-1] 否则
- 起点有障碍物直接返回 0

### 代码实现

```python
def uniquePathsWithObstacles(obstacleGrid: list[list[int]]) -> int:
    m, n = len(obstacleGrid), len(obstacleGrid[0])
    if obstacleGrid[0][0] == 1:
        return 0
    dp = [0] * n
    dp[0] = 1
    for i in range(m):
        for j in range(n):
            if obstacleGrid[i][j] == 1:
                dp[j] = 0
            elif j > 0:
                dp[j] += dp[j - 1]
    return dp[n - 1]
```

```java
class Solution {
    public int uniquePathsWithObstacles(int[][] obstacleGrid) {
        int m = obstacleGrid.length, n = obstacleGrid[0].length;
        if (obstacleGrid[0][0] == 1) return 0;
        int[] dp = new int[n];
        dp[0] = 1;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (obstacleGrid[i][j] == 1) {
                    dp[j] = 0;
                } else if (j > 0) {
                    dp[j] += dp[j - 1];
                }
            }
        }
        return dp[n - 1];
    }
}
```

```cpp
class Solution {
public:
    int uniquePathsWithObstacles(vector<vector<int>>& obstacleGrid) {
        int m = obstacleGrid.size(), n = obstacleGrid[0].size();
        if (obstacleGrid[0][0] == 1) return 0;
        vector<int> dp(n, 0);
        dp[0] = 1;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (obstacleGrid[i][j] == 1) dp[j] = 0;
                else if (j > 0) dp[j] += dp[j - 1];
            }
        }
        return dp[n - 1];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 16. 最小路径和 ⭐⭐

**LeetCode 64 | Medium | 二维 DP**

### 题目描述
给定 m × n 的非负整数网格，找一条从左上角到右下角的路径，使路径上的数字之和最小。

### 思路分析
- dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])
- 第一行只能从左来，第一列只能从上来

### 代码实现

```python
def minPathSum(grid: list[list[int]]) -> int:
    m, n = len(grid), len(grid[0])
    dp = grid[0][:]
    for j in range(1, n):
        dp[j] += dp[j - 1]
    for i in range(1, m):
        dp[0] += grid[i][0]
        for j in range(1, n):
            dp[j] = grid[i][j] + min(dp[j], dp[j - 1])
    return dp[n - 1]
```

```java
class Solution {
    public int minPathSum(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        int[] dp = new int[n];
        dp[0] = grid[0][0];
        for (int j = 1; j < n; j++) dp[j] = dp[j - 1] + grid[0][j];
        for (int i = 1; i < m; i++) {
            dp[0] += grid[i][0];
            for (int j = 1; j < n; j++) {
                dp[j] = grid[i][j] + Math.min(dp[j], dp[j - 1]);
            }
        }
        return dp[n - 1];
    }
}
```

```cpp
class Solution {
public:
    int minPathSum(vector<vector<int>>& grid) {
        int m = grid.size(), n = grid[0].size();
        vector<int> dp(n);
        dp[0] = grid[0][0];
        for (int j = 1; j < n; j++) dp[j] = dp[j - 1] + grid[0][j];
        for (int i = 1; i < m; i++) {
            dp[0] += grid[i][0];
            for (int j = 1; j < n; j++)
                dp[j] = grid[i][j] + min(dp[j], dp[j - 1]);
        }
        return dp[n - 1];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 17. 三角形最小路径和 ⭐⭐

**LeetCode 120 | Medium | 二维 DP**

### 题目描述
给定一个三角形，找出自顶向下的最小路径和。每一步只能移动到下一行相邻的数字。

### 思路分析
- 从下往上 DP：dp[j] = triangle[i][j] + min(dp[j], dp[j+1])
- 只需一行数组，空间 O(n)

### 代码实现

```python
def minimumTotal(triangle: list[list[int]]) -> int:
    dp = triangle[-1][:]
    for i in range(len(triangle) - 2, -1, -1):
        for j in range(len(triangle[i])):
            dp[j] = triangle[i][j] + min(dp[j], dp[j + 1])
    return dp[0]
```

```java
class Solution {
    public int minimumTotal(List<List<Integer>> triangle) {
        int n = triangle.size();
        int[] dp = new int[n];
        for (int j = 0; j < n; j++) dp[j] = triangle.get(n - 1).get(j);
        for (int i = n - 2; i >= 0; i--) {
            for (int j = 0; j <= i; j++) {
                dp[j] = triangle.get(i).get(j) + Math.min(dp[j], dp[j + 1]);
            }
        }
        return dp[0];
    }
}
```

```cpp
class Solution {
public:
    int minimumTotal(vector<vector<int>>& triangle) {
        int n = triangle.size();
        vector<int> dp = triangle.back();
        for (int i = n - 2; i >= 0; i--)
            for (int j = 0; j <= i; j++)
                dp[j] = triangle[i][j] + min(dp[j], dp[j + 1]);
        return dp[0];
    }
};
```

### 复杂度
- 时间：O(n²)，n 为行数
- 空间：O(n)

---

## 18. 打家劫舍 II ⭐⭐⭐

**LeetCode 213 | Medium | 线性 DP**

### 题目描述
房屋围成一圈，不能偷相邻的两家。求能偷到的最大金额。

### 思路分析
- 环形问题：拆成两种情况 — 不偷第一家 或 不偷最后一家
- 分别调用线性版本 rob，取最大值

### 代码实现

```python
def rob(nums: list[int]) -> int:
    if len(nums) <= 3:
        return max(nums) if nums else 0

    def helper(arr: list[int]) -> int:
        prev2 = prev1 = 0
        for num in arr:
            prev2, prev1 = prev1, max(prev1, prev2 + num)
        return prev1

    return max(helper(nums[:-1]), helper(nums[1:]))
```

```java
class Solution {
    public int rob(int[] nums) {
        if (nums.length <= 3) {
            int max = 0;
            for (int n : nums) max = Math.max(max, n);
            return max;
        }
        return Math.max(robRange(nums, 0, nums.length - 2),
                        robRange(nums, 1, nums.length - 1));
    }

    private int robRange(int[] nums, int start, int end) {
        int prev2 = 0, prev1 = 0;
        for (int i = start; i <= end; i++) {
            int tmp = prev1;
            prev1 = Math.max(prev1, prev2 + nums[i]);
            prev2 = tmp;
        }
        return prev1;
    }
}
```

```cpp
class Solution {
public:
    int rob(vector<int>& nums) {
        if (nums.size() <= 3) {
            int max_val = 0;
            for (int n : nums) max_val = max(max_val, n);
            return max_val;
        }
        return max(robRange(nums, 0, nums.size() - 2),
                   robRange(nums, 1, nums.size() - 1));
    }

    int robRange(vector<int>& nums, int start, int end) {
        int prev2 = 0, prev1 = 0;
        for (int i = start; i <= end; i++) {
            int tmp = prev1;
            prev1 = max(prev1, prev2 + nums[i]);
            prev2 = tmp;
        }
        return prev1;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 19. 打家劫舍 III ⭐⭐⭐

**LeetCode 337 | Medium | 树形 DP**

### 题目描述
房屋按二叉树排列，不能同时偷相邻的两个节点。求能偷到的最大金额。

### 思路分析
- 对每个节点返回 [偷, 不偷] 两个状态
- 偷当前节点：不能偷子节点
- 不偷当前节点：子节点可偷可不偷

### 代码实现

```python
def rob(root: TreeNode) -> int:
    def dfs(node):
        if not node:
            return (0, 0)
        left = dfs(node.left)
        right = dfs(node.right)
        # (偷当前节点, 不偷当前节点)
        steal = node.val + left[1] + right[1]
        skip = max(left) + max(right)
        return (steal, skip)

    return max(dfs(root))
```

```java
class Solution {
    public int rob(TreeNode root) {
        int[] res = dfs(root);
        return Math.max(res[0], res[1]);
    }

    private int[] dfs(TreeNode node) {
        if (node == null) return new int[2];
        int[] left = dfs(node.left);
        int[] right = dfs(node.right);
        int[] res = new int[2];
        res[0] = node.val + left[1] + right[1];  // 偷
        res[1] = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);  // 不偷
        return res;
    }
}
```

```cpp
class Solution {
public:
    int rob(TreeNode* root) {
        auto [steal, skip] = dfs(root);
        return max(steal, skip);
    }

    pair<int, int> dfs(TreeNode* node) {
        if (!node) return {0, 0};
        auto [l_steal, l_skip] = dfs(node->left);
        auto [r_steal, r_skip] = dfs(node->right);
        return {node->val + l_skip + r_skip, max(l_steal, l_skip) + max(r_steal, r_skip)};
    }
};
```

### 复杂度
- 时间：O(n)，每个节点访问一次
- 空间：O(h)，递归栈高度

---

## 20. 零钱兑换 II ⭐⭐⭐

**LeetCode 518 | Medium | 完全背包**

### 题目描述
给定不同面额的硬币和总金额，求可以凑成总金额的硬币组合数。

### 思路分析
- 完全背包求组合数：外层遍历硬币，内层遍历金额
- dp[i] += dp[i - coin]

### 代码实现

```python
def change(amount: int, coins: list[int]) -> int:
    dp = [0] * (amount + 1)
    dp[0] = 1
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]
    return dp[amount]
```

```java
class Solution {
    public int change(int amount, int[] coins) {
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int coin : coins) {
            for (int i = coin; i <= amount; i++) {
                dp[i] += dp[i - coin];
            }
        }
        return dp[amount];
    }
}
```

```cpp
class Solution {
public:
    int change(int amount, vector<int>& coins) {
        vector<int> dp(amount + 1, 0);
        dp[0] = 1;
        for (int coin : coins)
            for (int i = coin; i <= amount; i++)
                dp[i] += dp[i - coin];
        return dp[amount];
    }
};
```

### 复杂度
- 时间：O(amount × len(coins))
- 空间：O(amount)

---

## 21. 组合总和 IV ⭐⭐⭐

**LeetCode 377 | Medium | 完全背包**

### 题目描述
给定一个由不同正整数构成的数组和一个目标值，求所有和为 target 的组合数（考虑顺序）。

### 思路分析
- 与零钱兑换 II 的区别：考虑顺序
- 外层遍历金额，内层遍历数字：dp[i] += dp[i - num]

### 代码实现

```python
def combinationSum4(nums: list[int], target: int) -> int:
    dp = [0] * (target + 1)
    dp[0] = 1
    for i in range(1, target + 1):
        for num in nums:
            if i >= num:
                dp[i] += dp[i - num]
    return dp[target]
```

```java
class Solution {
    public int combinationSum4(int[] nums, int target) {
        int[] dp = new int[target + 1];
        dp[0] = 1;
        for (int i = 1; i <= target; i++) {
            for (int num : nums) {
                if (i >= num && dp[i - num] < Integer.MAX_VALUE - dp[i]) {
                    dp[i] += dp[i - num];
                }
            }
        }
        return dp[target];
    }
}
```

```cpp
class Solution {
public:
    int combinationSum4(vector<int>& nums, int target) {
        vector<unsigned int> dp(target + 1, 0);
        dp[0] = 1;
        for (int i = 1; i <= target; i++)
            for (int num : nums)
                if (i >= num) dp[i] += dp[i - num];
        return dp[target];
    }
};
```

### 复杂度
- 时间：O(target × len(nums))
- 空间：O(target)

---

## 22. 最长公共子串 ⭐⭐

**Medium | 二维 DP**

### 题目描述
给定两个字符串，找到它们的最长公共子串（连续）的长度。

### 思路分析
- 与 LCS 不同，子串要求连续
- dp[i][j] = dp[i-1][j-1] + 1 如果 s1[i-1] == s2[j-1]，否则为 0
- 维护一个全局最大值

### 代码实现

```python
def longestCommonSubstring(s1: str, s2: str) -> int:
    m, n = len(s1), len(s2)
    dp = [0] * (n + 1)
    max_len = 0
    for i in range(1, m + 1):
        for j in range(n, 0, -1):
            if s1[i - 1] == s2[j - 1]:
                dp[j] = dp[j - 1] + 1
                max_len = max(max_len, dp[j])
            else:
                dp[j] = 0
    return max_len
```

```java
class Solution {
    public int longestCommonSubstring(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[] dp = new int[n + 1];
        int maxLen = 0;
        for (int i = 1; i <= m; i++) {
            for (int j = n; j >= 1; j--) {
                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                    dp[j] = dp[j - 1] + 1;
                    maxLen = Math.max(maxLen, dp[j]);
                } else {
                    dp[j] = 0;
                }
            }
        }
        return maxLen;
    }
}
```

```cpp
class Solution {
public:
    int longestCommonSubstring(string s1, string s2) {
        int m = s1.size(), n = s2.size();
        vector<int> dp(n + 1, 0);
        int maxLen = 0;
        for (int i = 1; i <= m; i++)
            for (int j = n; j >= 1; j--) {
                if (s1[i - 1] == s2[j - 1]) {
                    dp[j] = dp[j - 1] + 1;
                    maxLen = max(maxLen, dp[j]);
                } else {
                    dp[j] = 0;
                }
            }
        return maxLen;
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 23. 最大子数组和 — 分治版本 ⭐⭐⭐

**LeetCode 53 | Easy | Kadane / 分治**

### 题目描述
找到一个具有最大和的连续子数组。

### 思路分析（分治）
- 将数组分为左右两半，最大子数组要么在左、要么在右、要么跨越中点
- 跨越中点的最大子数组从中点向两侧扩展

### 代码实现

```python
def maxSubArray(nums: list[int]) -> int:
    def divide(lo: int, hi: int) -> int:
        if lo == hi:
            return nums[lo]
        mid = (lo + hi) // 2
        # 跨越中点
        left_sum = right_sum = float('-inf')
        cur = 0
        for i in range(mid, lo - 1, -1):
            cur += nums[i]
            left_sum = max(left_sum, cur)
        cur = 0
        for i in range(mid + 1, hi + 1):
            cur += nums[i]
            right_sum = max(right_sum, cur)
        cross = left_sum + right_sum
        return max(divide(lo, mid), divide(mid + 1, hi), cross)

    return divide(0, len(nums) - 1)
```

```java
class Solution {
    public int maxSubArray(int[] nums) {
        return divide(nums, 0, nums.length - 1);
    }

    private int divide(int[] nums, int lo, int hi) {
        if (lo == hi) return nums[lo];
        int mid = (lo + hi) / 2;
        int leftSum = Integer.MIN_VALUE, rightSum = Integer.MIN_VALUE;
        int cur = 0;
        for (int i = mid; i >= lo; i--) {
            cur += nums[i];
            leftSum = Math.max(leftSum, cur);
        }
        cur = 0;
        for (int i = mid + 1; i <= hi; i++) {
            cur += nums[i];
            rightSum = Math.max(rightSum, cur);
        }
        return Math.max(Math.max(divide(nums, lo, mid), divide(nums, mid + 1, hi)),
                        leftSum + rightSum);
    }
}
```

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        return divide(nums, 0, nums.size() - 1);
    }

    int divide(vector<int>& nums, int lo, int hi) {
        if (lo == hi) return nums[lo];
        int mid = (lo + hi) / 2;
        int leftSum = INT_MIN, rightSum = INT_MIN, cur = 0;
        for (int i = mid; i >= lo; i--) { cur += nums[i]; leftSum = max(leftSum, cur); }
        cur = 0;
        for (int i = mid + 1; i <= hi; i++) { cur += nums[i]; rightSum = max(rightSum, cur); }
        return max({divide(nums, lo, mid), divide(nums, mid + 1, hi), leftSum + rightSum});
    }
};
```

### 复杂度
- 时间：O(n log n)
- 空间：O(log n) 递归栈

---

## 24. 乘积最大子数组 ⭐⭐⭐

**LeetCode 152 | Medium | 线性 DP**

### 题目描述
找到一个乘积最大的连续子数组。

### 思路分析
- 维护当前最大值和最小值（因为有负数，最小值乘负数可能变最大）
- cur_max = max(nums[i], cur_max * nums[i], cur_min * nums[i])

### 代码实现

```python
def maxProduct(nums: list[int]) -> int:
    cur_max = cur_min = result = nums[0]
    for num in nums[1:]:
        cur_max, cur_min = max(num, cur_max * num, cur_min * num), min(num, cur_max * num, cur_min * num)
        result = max(result, cur_max)
    return result
```

```java
class Solution {
    public int maxProduct(int[] nums) {
        int curMax = nums[0], curMin = nums[0], result = nums[0];
        for (int i = 1; i < nums.length; i++) {
            int num = nums[i];
            int tmpMax = Math.max(num, Math.max(curMax * num, curMin * num));
            curMin = Math.min(num, Math.min(curMax * num, curMin * num));
            curMax = tmpMax;
            result = Math.max(result, curMax);
        }
        return result;
    }
}
```

```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int curMax = nums[0], curMin = nums[0], result = nums[0];
        for (int i = 1; i < nums.size(); i++) {
            int num = nums[i];
            int tmpMax = max({num, curMax * num, curMin * num});
            curMin = min({num, curMax * num, curMin * num});
            curMax = tmpMax;
            result = max(result, curMax);
        }
        return result;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 25. 最长递增子序列的个数 ⭐⭐⭐

**LeetCode 673 | Medium | 线性 DP**

### 题目描述
找到最长递增子序列的长度，以及具有该长度的子序列个数。

### 思路分析
- dp[i] 表示以 i 结尾的 LIS 长度
- count[i] 表示以 i 结尾的 LIS 个数
- 当 dp[j] + 1 > dp[i] 时更新长度和计数
- 当 dp[j] + 1 == dp[i] 时累加计数

### 代码实现

```python
def findNumberOfLIS(nums: list[int]) -> int:
    n = len(nums)
    if n <= 1:
        return n
    dp = [1] * n
    count = [1] * n
    for i in range(1, n):
        for j in range(i):
            if nums[i] > nums[j]:
                if dp[j] + 1 > dp[i]:
                    dp[i] = dp[j] + 1
                    count[i] = count[j]
                elif dp[j] + 1 == dp[i]:
                    count[i] += count[j]
    max_len = max(dp)
    return sum(c for i, c in enumerate(count) if dp[i] == max_len)
```

```java
class Solution {
    public int findNumberOfLIS(int[] nums) {
        int n = nums.length;
        if (n <= 1) return n;
        int[] dp = new int[n];
        int[] count = new int[n];
        java.util.Arrays.fill(dp, 1);
        java.util.Arrays.fill(count, 1);
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    if (dp[j] + 1 > dp[i]) {
                        dp[i] = dp[j] + 1;
                        count[i] = count[j];
                    } else if (dp[j] + 1 == dp[i]) {
                        count[i] += count[j];
                    }
                }
            }
        }
        int maxLen = 0;
        for (int d : dp) maxLen = Math.max(maxLen, d);
        int result = 0;
        for (int i = 0; i < n; i++) if (dp[i] == maxLen) result += count[i];
        return result;
    }
}
```

```cpp
class Solution {
public:
    int findNumberOfLIS(vector<int>& nums) {
        int n = nums.size();
        if (n <= 1) return n;
        vector<int> dp(n, 1), count(n, 1);
        for (int i = 1; i < n; i++)
            for (int j = 0; j < i; j++)
                if (nums[i] > nums[j]) {
                    if (dp[j] + 1 > dp[i]) {
                        dp[i] = dp[j] + 1;
                        count[i] = count[j];
                    } else if (dp[j] + 1 == dp[i]) {
                        count[i] += count[j];
                    }
                }
        int maxLen = *max_element(dp.begin(), dp.end());
        int result = 0;
        for (int i = 0; i < n; i++) if (dp[i] == maxLen) result += count[i];
        return result;
    }
};
```

### 复杂度
- 时间：O(n²)
- 空间：O(n)

---

## 26. 俄罗斯套娃信封问题 ⭐⭐⭐⭐

**LeetCode 354 | Hard | LIS 扩展**

### 题目描述
给定一些信封的宽高，求最多能嵌套多少层信封。

### 思路分析
- 按宽度升序排序，宽度相同时高度降序（防止同宽度被计入）
- 对高度数组求 LIS（O(n log n)）

### 代码实现

```python
def maxEnvelopes(envelopes: list[list[int]]) -> int:
    import bisect
    envelopes.sort(key=lambda x: (x[0], -x[1]))
    tails = []
    for _, h in envelopes:
        idx = bisect.bisect_left(tails, h)
        if idx == len(tails):
            tails.append(h)
        else:
            tails[idx] = h
    return len(tails)
```

```java
class Solution {
    public int maxEnvelopes(int[][] envelopes) {
        java.util.Arrays.sort(envelopes, (a, b) -> a[0] == b[0] ? b[1] - a[1] : a[0] - b[0]);
        int[] tails = new int[envelopes.length];
        int len = 0;
        for (int[] e : envelopes) {
            int idx = java.util.Arrays.binarySearch(tails, 0, len, e[1]);
            if (idx < 0) idx = -(idx + 1);
            if (idx == len) tails[len++] = e[1];
            else tails[idx] = e[1];
        }
        return len;
    }
}
```

```cpp
class Solution {
public:
    int maxEnvelopes(vector<vector<int>>& envelopes) {
        sort(envelopes.begin(), envelopes.end(), [](const auto& a, const auto& b) {
            return a[0] < b[0] || (a[0] == b[0] && a[1] > b[1]);
        });
        vector<int> tails;
        for (auto& e : envelopes) {
            auto it = lower_bound(tails.begin(), tails.end(), e[1]);
            if (it == tails.end()) tails.push_back(e[1]);
            else *it = e[1];
        }
        return tails.size();
    }
};
```

### 复杂度
- 时间：O(n log n)
- 空间：O(n)

---

## 27. 最长公共子序列 ⭐⭐⭐

**LeetCode 1143 | Medium | 二维 DP**

> 已在 problems.md 中详细讲解，此处补充 Java/C++ 完整实现。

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

```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length(), n = text2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = text1.charAt(i - 1) == text2.charAt(j - 1)
                    ? dp[i - 1][j - 1] + 1
                    : Math.max(dp[i - 1][j], dp[i][j - 1]);
        return dp[m][n];
    }
}
```

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        int m = text1.size(), n = text2.size();
        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = text1[i - 1] == text2[j - 1]
                    ? dp[i - 1][j - 1] + 1
                    : max(dp[i - 1][j], dp[i][j - 1]);
        return dp[m][n];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)，可优化到 O(min(m, n))

---

## 28. 最短公共超序列 ⭐⭐⭐

**Medium | LCS 扩展**

### 题目描述
给定两个字符串，找到最短的字符串，使得两个字符串都是它的子序列。

### 思路分析
- 本质是 LCS 的扩展：最短公共超序列长度 = m + n - LCS 长度
- 构造方法：按 LCS 路径回溯，同时输出两个字符串的字符

### 代码实现

```python
def shortestCommonSupersequence(str1: str, str2: str) -> str:
    m, n = len(str1), len(str2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if str1[i - 1] == str2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    # 回溯构造结果
    result = []
    i, j = m, n
    while i > 0 or j > 0:
        if i > 0 and j > 0 and str1[i - 1] == str2[j - 1]:
            result.append(str1[i - 1])
            i -= 1
            j -= 1
        elif i > 0 and (j == 0 or dp[i - 1][j] >= dp[i][j - 1]):
            result.append(str1[i - 1])
            i -= 1
        else:
            result.append(str2[j - 1])
            j -= 1
    return ''.join(reversed(result))
```

```java
class Solution {
    public String shortestCommonSupersequence(String str1, String str2) {
        int m = str1.length(), n = str2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = str1.charAt(i - 1) == str2.charAt(j - 1)
                    ? dp[i - 1][j - 1] + 1
                    : Math.max(dp[i - 1][j], dp[i][j - 1]);
        StringBuilder sb = new StringBuilder();
        int i = m, j = n;
        while (i > 0 || j > 0) {
            if (i > 0 && j > 0 && str1.charAt(i - 1) == str2.charAt(j - 1)) {
                sb.append(str1.charAt(i - 1));
                i--; j--;
            } else if (i > 0 && (j == 0 || dp[i - 1][j] >= dp[i][j - 1])) {
                sb.append(str1.charAt(i - 1));
                i--;
            } else {
                sb.append(str2.charAt(j - 1));
                j--;
            }
        }
        return sb.reverse().toString();
    }
}
```

```cpp
class Solution {
public:
    string shortestCommonSupersequence(string str1, string str2) {
        int m = str1.size(), n = str2.size();
        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = str1[i - 1] == str2[j - 1]
                    ? dp[i - 1][j - 1] + 1
                    : max(dp[i - 1][j], dp[i][j - 1]);
        string result;
        int i = m, j = n;
        while (i > 0 || j > 0) {
            if (i > 0 && j > 0 && str1[i - 1] == str2[j - 1]) {
                result += str1[i - 1];
                i--; j--;
            } else if (i > 0 && (j == 0 || dp[i - 1][j] >= dp[i][j - 1])) {
                result += str1[i - 1];
                i--;
            } else {
                result += str2[j - 1];
                j--;
            }
        }
        reverse(result.begin(), result.end());
        return result;
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)

---

## 29. 编辑距离 ⭐⭐⭐⭐

**LeetCode 72 | Hard | 二维 DP**

> 已在 problems.md 中讲解，此处补充 Java/C++ 完整实现。

### 代码实现

```python
def minDistance(word1: str, word2: str) -> int:
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]
```

```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length(), n = word2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 0; i <= m; i++) dp[i][0] = i;
        for (int j = 0; j <= n; j++) dp[0][j] = j;
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = word1.charAt(i - 1) == word2.charAt(j - 1)
                    ? dp[i - 1][j - 1]
                    : Math.min(dp[i - 1][j], Math.min(dp[i][j - 1], dp[i - 1][j - 1])) + 1;
        return dp[m][n];
    }
}
```

```cpp
class Solution {
public:
    int minDistance(string word1, string word2) {
        int m = word1.size(), n = word2.size();
        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
        for (int i = 0; i <= m; i++) dp[i][0] = i;
        for (int j = 0; j <= n; j++) dp[0][j] = j;
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = word1[i - 1] == word2[j - 1]
                    ? dp[i - 1][j - 1]
                    : min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]}) + 1;
        return dp[m][n];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)，可优化到 O(min(m, n))

---

## 30. 正则表达式匹配 ⭐⭐⭐⭐

**LeetCode 10 | Hard | DP**

> 已在 problems.md 中讲解，此处补充 Java/C++ 完整实现。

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
                dp[i][j] = dp[i][j - 2]
                if p[j - 2] == '.' or p[j - 2] == s[i - 1]:
                    dp[i][j] = dp[i][j] or dp[i - 1][j]
            else:
                if p[j - 1] == '.' or p[j - 1] == s[i - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
    return dp[m][n]
```

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 2; j <= n; j++)
            if (p.charAt(j - 1) == '*') dp[0][j] = dp[0][j - 2];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (p.charAt(j - 1) == '*') {
                    dp[i][j] = dp[i][j - 2];
                    if (p.charAt(j - 2) == '.' || p.charAt(j - 2) == s.charAt(i - 1))
                        dp[i][j] = dp[i][j] || dp[i - 1][j];
                } else if (p.charAt(j - 1) == '.' || p.charAt(j - 1) == s.charAt(i - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
        return dp[m][n];
    }
}
```

```cpp
class Solution {
public:
    bool isMatch(string s, string p) {
        int m = s.size(), n = p.size();
        vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
        dp[0][0] = true;
        for (int j = 2; j <= n; j++)
            if (p[j - 1] == '*') dp[0][j] = dp[0][j - 2];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (p[j - 1] == '*') {
                    dp[i][j] = dp[i][j - 2];
                    if (p[j - 2] == '.' || p[j - 2] == s[i - 1])
                        dp[i][j] = dp[i][j] || dp[i - 1][j];
                } else if (p[j - 1] == '.' || p[j - 1] == s[i - 1]) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
        return dp[m][n];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)

---

## 31. 通配符匹配 ⭐⭐⭐⭐

**LeetCode 44 | Hard | DP**

### 题目描述
实现支持 '?' 和 '*' 的通配符匹配。'?' 匹配任意单个字符，'*' 匹配任意字符序列（包括空序列）。

### 思路分析
- dp[i][j] 表示 s 前 i 个和 p 前 j 个是否匹配
- p[j-1] == '*'：dp[i][j] = dp[i-1][j] (匹配至少一个) 或 dp[i][j-1] (匹配零个)
- p[j-1] == '?' 或相等：dp[i][j] = dp[i-1][j-1]

### 代码实现

```python
def isMatch(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for j in range(1, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 1]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '*':
                dp[i][j] = dp[i - 1][j] or dp[i][j - 1]
            elif p[j - 1] == '?' or p[j - 1] == s[i - 1]:
                dp[i][j] = dp[i - 1][j - 1]
    return dp[m][n]
```

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 1; j <= n; j++)
            if (p.charAt(j - 1) == '*') dp[0][j] = dp[0][j - 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (p.charAt(j - 1) == '*') {
                    dp[i][j] = dp[i - 1][j] || dp[i][j - 1];
                } else if (p.charAt(j - 1) == '?' || p.charAt(j - 1) == s.charAt(i - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
        return dp[m][n];
    }
}
```

```cpp
class Solution {
public:
    bool isMatch(string s, string p) {
        int m = s.size(), n = p.size();
        vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
        dp[0][0] = true;
        for (int j = 1; j <= n; j++)
            if (p[j - 1] == '*') dp[0][j] = dp[0][j - 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (p[j - 1] == '*') {
                    dp[i][j] = dp[i - 1][j] || dp[i][j - 1];
                } else if (p[j - 1] == '?' || p[j - 1] == s[i - 1]) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
        return dp[m][n];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)

---

## 32. 回文子串 ⭐⭐⭐

**LeetCode 647 | Medium | 区间 DP**

### 题目描述
给定一个字符串，统计其中回文子串的个数。

### 思路分析
- dp[i][j] 表示 s[i..j] 是否为回文
- s[i] == s[j] 且 (j - i <= 1 或 dp[i+1][j-1]) 时为回文
- 从下往上、从左往右遍历

### 代码实现

```python
def countSubstrings(s: str) -> int:
    n = len(s)
    dp = [[False] * n for _ in range(n)]
    count = 0
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j] and (j - i <= 1 or dp[i + 1][j - 1]):
                dp[i][j] = True
                count += 1
    return count
```

```java
class Solution {
    public int countSubstrings(String s) {
        int n = s.length();
        boolean[][] dp = new boolean[n][n];
        int count = 0;
        for (int i = n - 1; i >= 0; i--)
            for (int j = i; j < n; j++)
                if (s.charAt(i) == s.charAt(j) && (j - i <= 1 || dp[i + 1][j - 1])) {
                    dp[i][j] = true;
                    count++;
                }
        return count;
    }
}
```

```cpp
class Solution {
public:
    int countSubstrings(string s) {
        int n = s.size(), count = 0;
        vector<vector<bool>> dp(n, vector<bool>(n, false));
        for (int i = n - 1; i >= 0; i--)
            for (int j = i; j < n; j++)
                if (s[i] == s[j] && (j - i <= 1 || dp[i + 1][j - 1])) {
                    dp[i][j] = true;
                    count++;
                }
        return count;
    }
};
```

### 复杂度
- 时间：O(n²)
- 空间：O(n²)

---

## 33. 最长回文子序列 ⭐⭐⭐

**LeetCode 516 | Medium | 区间 DP**

### 题目描述
给定一个字符串，找到其中最长的回文子序列长度。

### 思路分析
- dp[i][j] 表示 s[i..j] 的最长回文子序列长度
- s[i] == s[j]：dp[i][j] = dp[i+1][j-1] + 2
- s[i] != s[j]：dp[i][j] = max(dp[i+1][j], dp[i][j-1])

### 代码实现

```python
def longestPalindromeSubseq(s: str) -> int:
    n = len(s)
    dp = [1] * n
    for i in range(n - 2, -1, -1):
        prev = 0
        for j in range(i + 1, n):
            tmp = dp[j]
            if s[i] == s[j]:
                dp[j] = prev + 2
            else:
                dp[j] = max(dp[j], dp[j - 1])
            prev = tmp
    return dp[n - 1]
```

```java
class Solution {
    public int longestPalindromeSubseq(String s) {
        int n = s.length();
        int[] dp = new int[n];
        java.util.Arrays.fill(dp, 1);
        for (int i = n - 2; i >= 0; i--) {
            int prev = 0;
            for (int j = i + 1; j < n; j++) {
                int tmp = dp[j];
                if (s.charAt(i) == s.charAt(j)) {
                    dp[j] = prev + 2;
                } else {
                    dp[j] = Math.max(dp[j], dp[j - 1]);
                }
                prev = tmp;
            }
        }
        return dp[n - 1];
    }
}
```

```cpp
class Solution {
public:
    int longestPalindromeSubseq(string s) {
        int n = s.size();
        vector<int> dp(n, 1);
        for (int i = n - 2; i >= 0; i--) {
            int prev = 0;
            for (int j = i + 1; j < n; j++) {
                int tmp = dp[j];
                if (s[i] == s[j]) dp[j] = prev + 2;
                else dp[j] = max(dp[j], dp[j - 1]);
                prev = tmp;
            }
        }
        return dp[n - 1];
    }
};
```

### 复杂度
- 时间：O(n²)
- 空间：O(n)

---

## 34. 不同的二叉搜索树 ⭐⭐⭐

**LeetCode 96 | Medium | DP (卡特兰数)**

> 已在 problems.md 中讲解，此处补充 Java/C++ 完整实现。

### 代码实现

```python
def numTrees(n: int) -> int:
    dp = [0] * (n + 1)
    dp[0] = dp[1] = 1
    for i in range(2, n + 1):
        for j in range(i):
            dp[i] += dp[j] * dp[i - 1 - j]
    return dp[n]
```

```java
class Solution {
    public int numTrees(int n) {
        int[] dp = new int[n + 1];
        dp[0] = dp[1] = 1;
        for (int i = 2; i <= n; i++)
            for (int j = 0; j < i; j++)
                dp[i] += dp[j] * dp[i - 1 - j];
        return dp[n];
    }
}
```

```cpp
class Solution {
public:
    int numTrees(int n) {
        vector<int> dp(n + 1, 0);
        dp[0] = dp[1] = 1;
        for (int i = 2; i <= n; i++)
            for (int j = 0; j < i; j++)
                dp[i] += dp[j] * dp[i - 1 - j];
        return dp[n];
    }
};
```

### 复杂度
- 时间：O(n²)
- 空间：O(n)

---

## 35. 戳气球 ⭐⭐⭐⭐

**LeetCode 312 | Hard | 区间 DP**

### 题目描述
有 n 个气球，戳破第 i 个得到 nums[i-1] * nums[i] * nums[i+1] 个硬币。求能获得的最大硬币数。

### 思路分析
- 区间 DP：dp[i][j] 表示戳破 (i, j) 区间内所有气球的最大收益
- 枚举最后戳破的气球 k：dp[i][j] = max(dp[i][k] + dp[k][j] + left * nums[k] * right)
- 在数组两端各添加一个 1

### 代码实现

```python
def maxCoins(nums: list[int]) -> int:
    nums = [1] + nums + [1]
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n):
        for i in range(n - length):
            j = i + length
            for k in range(i + 1, j):
                dp[i][j] = max(dp[i][j],
                               dp[i][k] + dp[k][j] + nums[i] * nums[k] * nums[j])
    return dp[0][n - 1]
```

```java
class Solution {
    public int maxCoins(int[] nums) {
        int n = nums.length + 2;
        int[] arr = new int[n];
        arr[0] = arr[n - 1] = 1;
        for (int i = 1; i < n - 1; i++) arr[i] = nums[i - 1];
        int[][] dp = new int[n][n];
        for (int length = 2; length < n; length++)
            for (int i = 0; i < n - length; i++) {
                int j = i + length;
                for (int k = i + 1; k < j; k++)
                    dp[i][j] = Math.max(dp[i][j],
                        dp[i][k] + dp[k][j] + arr[i] * arr[k] * arr[j]);
            }
        return dp[0][n - 1];
    }
}
```

```cpp
class Solution {
public:
    int maxCoins(vector<int>& nums) {
        int n = nums.size() + 2;
        vector<int> arr(n, 1);
        for (int i = 1; i < n - 1; i++) arr[i] = nums[i - 1];
        vector<vector<int>> dp(n, vector<int>(n, 0));
        for (int length = 2; length < n; length++)
            for (int i = 0; i < n - length; i++) {
                int j = i + length;
                for (int k = i + 1; k < j; k++)
                    dp[i][j] = max(dp[i][j], dp[i][k] + dp[k][j] + arr[i] * arr[k] * arr[j]);
            }
        return dp[0][n - 1];
    }
};
```

### 复杂度
- 时间：O(n³)
- 空间：O(n²)

---

## 36. 分割数组的最大值 ⭐⭐⭐⭐

**LeetCode 410 | Hard | DP + 二分**

### 题目描述
将数组分割为 m 个非空连续子数组，使得这些子数组各自和的最大值最小。

### 思路分析
- 二分答案：对最大子数组和做二分，检查能否在 m 组内完成
- 贪心检查：从左到右累加，超过 mid 就分一组

### 代码实现

```python
def splitArray(nums: list[int], m: int) -> int:
    def canSplit(max_sum: int) -> bool:
        groups = 1
        cur = 0
        for num in nums:
            if num > max_sum:
                return False
            if cur + num > max_sum:
                groups += 1
                cur = num
            else:
                cur += num
        return groups <= m

    lo, hi = max(nums), sum(nums)
    while lo < hi:
        mid = (lo + hi) // 2
        if canSplit(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

```java
class Solution {
    public int splitArray(int[] nums, int m) {
        long lo = 0, hi = 0;
        for (int num : nums) {
            lo = Math.max(lo, num);
            hi += num;
        }
        while (lo < hi) {
            long mid = (lo + hi) / 2;
            if (canSplit(nums, m, mid)) hi = (int) mid;
            else lo = (int) mid + 1;
        }
        return (int) lo;
    }

    private boolean canSplit(int[] nums, int m, long maxSum) {
        int groups = 1;
        long cur = 0;
        for (int num : nums) {
            if (cur + num > maxSum) {
                groups++;
                cur = num;
            } else {
                cur += num;
            }
        }
        return groups <= m;
    }
}
```

```cpp
class Solution {
public:
    int splitArray(vector<int>& nums, int m) {
        long long lo = 0, hi = 0;
        for (int n : nums) { lo = max(lo, (long long)n); hi += n; }
        while (lo < hi) {
            long long mid = (lo + hi) / 2;
            if (canSplit(nums, m, mid)) hi = mid;
            else lo = mid + 1;
        }
        return (int) lo;
    }

    bool canSplit(vector<int>& nums, int m, long long maxSum) {
        int groups = 1;
        long long cur = 0;
        for (int n : nums) {
            if (cur + n > maxSum) { groups++; cur = n; }
            else cur += n;
        }
        return groups <= m;
    }
};
```

### 复杂度
- 时间：O(n × log(sum(nums)))
- 空间：O(1)

---

## 37. 整数拆分 ⭐⭐⭐

**LeetCode 343 | Medium | 线性 DP**

### 题目描述
给定正整数 n，拆分为至少两个正整数之和，使乘积最大。

### 思路分析
- dp[i] 表示拆分 i 的最大乘积
- dp[i] = max(dp[i], j * (i-j), j * dp[i-j]) for j in 1..i-1
- 数学结论：尽可能拆成 3

### 代码实现

```python
def integerBreak(n: int) -> int:
    if n <= 3:
        return n - 1
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        for j in range(1, i):
            dp[i] = max(dp[i], j * (i - j), j * dp[i - j])
    return dp[n]
```

```java
class Solution {
    public int integerBreak(int n) {
        if (n <= 3) return n - 1;
        int[] dp = new int[n + 1];
        dp[1] = 1;
        for (int i = 2; i <= n; i++)
            for (int j = 1; j < i; j++)
                dp[i] = Math.max(dp[i], Math.max(j * (i - j), j * dp[i - j]));
        return dp[n];
    }
}
```

```cpp
class Solution {
public:
    int integerBreak(int n) {
        if (n <= 3) return n - 1;
        vector<int> dp(n + 1, 0);
        dp[1] = 1;
        for (int i = 2; i <= n; i++)
            for (int j = 1; j < i; j++)
                dp[i] = max(dp[i], max(j * (i - j), j * dp[i - j]));
        return dp[n];
    }
};
```

### 复杂度
- 时间：O(n²)
- 空间：O(n)

---

## 38. 完全平方数 ⭐⭐⭐

**LeetCode 279 | Medium | 完全背包**

### 题目描述
给定正整数 n，找到若干个完全平方数使它们的和为 n，求最少数量。

### 思路分析
- 完全背包：物品为所有 ≤ n 的完全平方数
- dp[i] = min(dp[i], dp[i - j*j] + 1)

### 代码实现

```python
def numSquares(n: int) -> int:
    dp = [float('inf')] * (n + 1)
    dp[0] = 0
    for i in range(1, n + 1):
        j = 1
        while j * j <= i:
            dp[i] = min(dp[i], dp[i - j * j] + 1)
            j += 1
    return dp[n]
```

```java
class Solution {
    public int numSquares(int n) {
        int[] dp = new int[n + 1];
        java.util.Arrays.fill(dp, Integer.MAX_VALUE);
        dp[0] = 0;
        for (int i = 1; i <= n; i++)
            for (int j = 1; j * j <= i; j++)
                dp[i] = Math.min(dp[i], dp[i - j * j] + 1);
        return dp[n];
    }
}
```

```cpp
class Solution {
public:
    int numSquares(int n) {
        vector<int> dp(n + 1, INT_MAX);
        dp[0] = 0;
        for (int i = 1; i <= n; i++)
            for (int j = 1; j * j <= i; j++)
                dp[i] = min(dp[i], dp[i - j * j] + 1);
        return dp[n];
    }
};
```

### 复杂度
- 时间：O(n√n)
- 空间：O(n)

---

## 39. 比特位计数 ⭐⭐

**LeetCode 338 | Easy | 位运算 + DP**

### 题目描述
给定非负整数 num，求 0 到 num 每个数的二进制表示中 1 的个数。

### 思路分析
- dp[i] = dp[i >> 1] + (i & 1) 或 dp[i] = dp[i & (i-1)] + 1
- i & (i-1) 可以去掉最低位的 1

### 代码实现

```python
def countBits(n: int) -> list[int]:
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i & (i - 1)] + 1
    return dp
```

```java
class Solution {
    public int[] countBits(int n) {
        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++)
            dp[i] = dp[i & (i - 1)] + 1;
        return dp;
    }
}
```

```cpp
class Solution {
public:
    vector<int> countBits(int n) {
        vector<int> dp(n + 1, 0);
        for (int i = 1; i <= n; i++)
            dp[i] = dp[i & (i - 1)] + 1;
        return dp;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)（不计返回值）

---

## 40. 解码方法 ⭐⭐⭐

**LeetCode 91 | Medium | 线性 DP**

### 题目描述
给定只含数字的非空字符串，'A'-'Z' 对应 1-26，求解码方法总数。

### 思路分析
- dp[i] 表示前 i 个字符的解码方法数
- 如果 s[i-1] != '0'：dp[i] += dp[i-1]
- 如果 10 ≤ int(s[i-2:i]) ≤ 26：dp[i] += dp[i-2]

### 代码实现

```python
def numDecodings(s: str) -> int:
    if not s or s[0] == '0':
        return 0
    n = len(s)
    dp = [0] * (n + 1)
    dp[0] = dp[1] = 1
    for i in range(2, n + 1):
        if s[i - 1] != '0':
            dp[i] += dp[i - 1]
        two = int(s[i - 2:i])
        if 10 <= two <= 26:
            dp[i] += dp[i - 2]
    return dp[n]
```

```java
class Solution {
    public int numDecodings(String s) {
        if (s.isEmpty() || s.charAt(0) == '0') return 0;
        int n = s.length();
        int[] dp = new int[n + 1];
        dp[0] = dp[1] = 1;
        for (int i = 2; i <= n; i++) {
            if (s.charAt(i - 1) != '0') dp[i] += dp[i - 1];
            int two = Integer.parseInt(s.substring(i - 2, i));
            if (two >= 10 && two <= 26) dp[i] += dp[i - 2];
        }
        return dp[n];
    }
}
```

```cpp
class Solution {
public:
    int numDecodings(string s) {
        if (s.empty() || s[0] == '0') return 0;
        int n = s.size();
        vector<int> dp(n + 1, 0);
        dp[0] = dp[1] = 1;
        for (int i = 2; i <= n; i++) {
            if (s[i - 1] != '0') dp[i] += dp[i - 1];
            int two = stoi(s.substr(i - 2, 2));
            if (two >= 10 && two <= 26) dp[i] += dp[i - 2];
        }
        return dp[n];
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(n)，可优化到 O(1)

---

## 41. 最长湍流子数组 ⭐⭐⭐

**LeetCode 978 | Medium | 线性 DP**

### 题目描述
当子数组中相邻元素之间的比较符号翻转时，称该子数组为湍流子数组。求最长湍流子数组的长度。

### 思路分析
- up[i] 表示以 i 结尾且上升的湍流长度
- down[i] 表示以 i 结尾且下降的湍流长度
- 如果 arr[i] > arr[i-1]：up[i] = down[i-1] + 1
- 如果 arr[i] < arr[i-1]：down[i] = up[i-1] + 1

### 代码实现

```python
def maxTurbulenceSize(arr: list[int]) -> int:
    if len(arr) <= 1:
        return len(arr)
    up = down = 1
    result = 1
    for i in range(1, len(arr)):
        if arr[i] > arr[i - 1]:
            up = down + 1
            down = 1
        elif arr[i] < arr[i - 1]:
            down = up + 1
            up = 1
        else:
            up = down = 1
        result = max(result, up, down)
    return result
```

```java
class Solution {
    public int maxTurbulenceSize(int[] arr) {
        if (arr.length <= 1) return arr.length;
        int up = 1, down = 1, result = 1;
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > arr[i - 1]) {
                up = down + 1;
                down = 1;
            } else if (arr[i] < arr[i - 1]) {
                down = up + 1;
                up = 1;
            } else {
                up = down = 1;
            }
            result = Math.max(result, Math.max(up, down));
        }
        return result;
    }
}
```

```cpp
class Solution {
public:
    int maxTurbulenceSize(vector<int>& arr) {
        if (arr.size() <= 1) return arr.size();
        int up = 1, down = 1, result = 1;
        for (int i = 1; i < arr.size(); i++) {
            if (arr[i] > arr[i - 1]) { up = down + 1; down = 1; }
            else if (arr[i] < arr[i - 1]) { down = up + 1; up = 1; }
            else { up = down = 1; }
            result = max(result, max(up, down));
        }
        return result;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 42. 使序列递增的最小交换次数 ⭐⭐⭐⭐

**LeetCode 801 | Hard | 线性 DP**

### 题目描述
给定两个长度相同的数组 A 和 B，可以在相同位置交换 A[i] 和 B[i]。求使两个数组都严格递增的最小交换次数。

### 思路分析
- keep[i]：不交换 i 位置的最小交换次数
- swap[i]：交换 i 位置的最小交换次数
- 根据 A[i] > A[i-1] 且 B[i] > B[i-1] 以及交叉条件来更新

### 代码实现

```python
def minSwap(A: list[int], B: list[int]) -> int:
    n = len(A)
    keep = 0
    swap = 1
    for i in range(1, n):
        new_keep = new_swap = float('inf')
        if A[i] > A[i - 1] and B[i] > B[i - 1]:
            new_keep = min(new_keep, keep)
            new_swap = min(new_swap, swap + 1)
        if A[i] > B[i - 1] and B[i] > A[i - 1]:
            new_keep = min(new_keep, swap)
            new_swap = min(new_swap, keep + 1)
        keep, swap = new_keep, new_swap
    return min(keep, swap)
```

```java
class Solution {
    public int minSwap(int[] A, int[] B) {
        int n = A.length;
        int keep = 0, swap = 1;
        for (int i = 1; i < n; i++) {
            int newKeep = Integer.MAX_VALUE, newSwap = Integer.MAX_VALUE;
            if (A[i] > A[i - 1] && B[i] > B[i - 1]) {
                newKeep = Math.min(newKeep, keep);
                newSwap = Math.min(newSwap, swap + 1);
            }
            if (A[i] > B[i - 1] && B[i] > A[i - 1]) {
                newKeep = Math.min(newKeep, swap);
                newSwap = Math.min(newSwap, keep + 1);
            }
            keep = newKeep;
            swap = newSwap;
        }
        return Math.min(keep, swap);
    }
}
```

```cpp
class Solution {
public:
    int minSwap(vector<int>& A, vector<int>& B) {
        int n = A.size();
        int keep = 0, swap = 1;
        for (int i = 1; i < n; i++) {
            int newKeep = INT_MAX, newSwap = INT_MAX;
            if (A[i] > A[i - 1] && B[i] > B[i - 1]) {
                newKeep = min(newKeep, keep);
                newSwap = min(newSwap, swap + 1);
            }
            if (A[i] > B[i - 1] && B[i] > A[i - 1]) {
                newKeep = min(newKeep, swap);
                newSwap = min(newSwap, keep + 1);
            }
            keep = newKeep;
            swap = newSwap;
        }
        return min(keep, swap);
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 43. 买卖股票的最佳时机 II ⭐⭐

**LeetCode 122 | Easy | 状态机**

### 题目描述
可以无限次买卖股票，求最大利润。

### 思路分析
- 贪心：只要明天比今天贵就今天买明天卖
- 状态机：hold / not_hold 两个状态

### 代码实现

```python
def maxProfit(prices: list[int]) -> int:
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i - 1]:
            profit += prices[i] - prices[i - 1]
    return profit
```

```java
class Solution {
    public int maxProfit(int[] prices) {
        int profit = 0;
        for (int i = 1; i < prices.length; i++)
            if (prices[i] > prices[i - 1])
                profit += prices[i] - prices[i - 1];
        return profit;
    }
}
```

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int profit = 0;
        for (int i = 1; i < prices.size(); i++)
            if (prices[i] > prices[i - 1])
                profit += prices[i] - prices[i - 1];
        return profit;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 44. 买卖股票的最佳时机 III ⭐⭐⭐⭐

**LeetCode 123 | Hard | 状态机**

### 题目描述
最多可以完成两笔交易，求最大利润。

### 思路分析
- 4 个状态：buy1, sell1, buy2, sell2
- 每天更新：buy1 = max(buy1, -price), sell1 = max(sell1, buy1 + price) ...

### 代码实现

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

```java
class Solution {
    public int maxProfit(int[] prices) {
        int buy1 = Integer.MIN_VALUE, buy2 = Integer.MIN_VALUE;
        int sell1 = 0, sell2 = 0;
        for (int price : prices) {
            buy1 = Math.max(buy1, -price);
            sell1 = Math.max(sell1, buy1 + price);
            buy2 = Math.max(buy2, sell1 - price);
            sell2 = Math.max(sell2, buy2 + price);
        }
        return sell2;
    }
}
```

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int buy1 = INT_MIN, buy2 = INT_MIN;
        int sell1 = 0, sell2 = 0;
        for (int price : prices) {
            buy1 = max(buy1, -price);
            sell1 = max(sell1, buy1 + price);
            buy2 = max(buy2, sell1 - price);
            sell2 = max(sell2, buy2 + price);
        }
        return sell2;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 45. 买卖股票的最佳时机 IV ⭐⭐⭐⭐

**LeetCode 188 | Hard | 状态机**

### 题目描述
最多可以完成 k 笔交易，求最大利润。

### 思路分析
- 通用状态机：buy[j] 和 sell[j] 表示第 j 次交易的状态
- 当 k >= n/2 时退化为无限次交易（贪心）

### 代码实现

```python
def maxProfit(k: int, prices: list[int]) -> int:
    n = len(prices)
    if k >= n // 2:
        profit = 0
        for i in range(1, n):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit

    buy = [float('-inf')] * (k + 1)
    sell = [0] * (k + 1)
    for price in prices:
        for j in range(1, k + 1):
            buy[j] = max(buy[j], sell[j - 1] - price)
            sell[j] = max(sell[j], buy[j] + price)
    return sell[k]
```

```java
class Solution {
    public int maxProfit(int k, int[] prices) {
        int n = prices.length;
        if (k >= n / 2) {
            int profit = 0;
            for (int i = 1; i < n; i++)
                if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
            return profit;
        }
        int[] buy = new int[k + 1];
        int[] sell = new int[k + 1];
        java.util.Arrays.fill(buy, Integer.MIN_VALUE);
        for (int price : prices)
            for (int j = 1; j <= k; j++) {
                buy[j] = Math.max(buy[j], sell[j - 1] - price);
                sell[j] = Math.max(sell[j], buy[j] + price);
            }
        return sell[k];
    }
}
```

```cpp
class Solution {
public:
    int maxProfit(int k, vector<int>& prices) {
        int n = prices.size();
        if (k >= n / 2) {
            int profit = 0;
            for (int i = 1; i < n; i++)
                if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
            return profit;
        }
        vector<int> buy(k + 1, INT_MIN), sell(k + 1, 0);
        for (int price : prices)
            for (int j = 1; j <= k; j++) {
                buy[j] = max(buy[j], sell[j - 1] - price);
                sell[j] = max(sell[j], buy[j] + price);
            }
        return sell[k];
    }
};
```

### 复杂度
- 时间：O(n × k)
- 空间：O(k)

---

## 46. 买卖股票含手续费 ⭐⭐⭐

**LeetCode 714 | Medium | 状态机**

### 题目描述
可以无限次买卖，每次交易需要支付手续费，求最大利润。

### 思路分析
- 两个状态：cash（不持有）和 hold（持有）
- cash = max(cash, hold + price - fee)
- hold = max(hold, cash - price)

### 代码实现

```python
def maxProfit(prices: list[int], fee: int) -> int:
    cash, hold = 0, -prices[0]
    for price in prices[1:]:
        cash = max(cash, hold + price - fee)
        hold = max(hold, cash - price)
    return cash
```

```java
class Solution {
    public int maxProfit(int[] prices, int fee) {
        int cash = 0, hold = -prices[0];
        for (int i = 1; i < prices.length; i++) {
            int newCash = Math.max(cash, hold + prices[i] - fee);
            hold = Math.max(hold, newCash - prices[i]);
            cash = newCash;
        }
        return cash;
    }
}
```

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices, int fee) {
        int cash = 0, hold = -prices[0];
        for (int i = 1; i < prices.size(); i++) {
            int newCash = max(cash, hold + prices[i] - fee);
            hold = max(hold, newCash - prices[i]);
            cash = newCash;
        }
        return cash;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 47. 最佳买卖股票时机含冷冻期 ⭐⭐⭐

**LeetCode 309 | Medium | 状态机**

### 题目描述
可以无限次买卖，卖出后有一天冷冻期不能买入，求最大利润。

### 思路分析
- 三个状态：hold（持有）, sold（刚卖出）, rest（冷冻/空闲）
- sold = hold + price
- hold = max(hold, rest - price)
- rest = max(rest, sold)

### 代码实现

```python
def maxProfit(prices: list[int]) -> int:
    hold = float('-inf')
    sold = 0
    rest = 0
    for price in prices:
        prev_hold = hold
        hold = max(hold, rest - price)
        rest = max(rest, sold)
        sold = prev_hold + price
    return max(sold, rest)
```

```java
class Solution {
    public int maxProfit(int[] prices) {
        int hold = Integer.MIN_VALUE, sold = 0, rest = 0;
        for (int price : prices) {
            int prevHold = hold;
            hold = Math.max(hold, rest - price);
            rest = Math.max(rest, sold);
            sold = prevHold + price;
        }
        return Math.max(sold, rest);
    }
}
```

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int hold = INT_MIN, sold = 0, rest = 0;
        for (int price : prices) {
            int prevHold = hold;
            hold = max(hold, rest - price);
            rest = max(rest, sold);
            sold = prevHold + price;
        }
        return max(sold, rest);
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 48. 地下城游戏 ⭐⭐⭐⭐

**LeetCode 174 | Hard | DP**

### 题目描述
骑士从左上角出发到右下角拯救公主，每个格子有正负值（加血/扣血），求初始最小生命值。

### 思路分析
- 从右下往左上 DP：dp[i][j] 表示从 (i,j) 到终点需要的最小生命值
- dp[i][j] = max(1, min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j])

### 代码实现

```python
def calculateMinimumHP(dungeon: list[list[int]]) -> int:
    m, n = len(dungeon), len(dungeon[0])
    dp = [float('inf')] * (n + 1)
    dp[n - 1] = 1
    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            dp[j] = max(1, min(dp[j], dp[j + 1]) - dungeon[i][j])
    return dp[0]
```

```java
class Solution {
    public int calculateMinimumHP(int[][] dungeon) {
        int m = dungeon.length, n = dungeon[0].length;
        int[] dp = new int[n + 1];
        java.util.Arrays.fill(dp, Integer.MAX_VALUE);
        dp[n - 1] = 1;
        for (int i = m - 1; i >= 0; i--)
            for (int j = n - 1; j >= 0; j--)
                dp[j] = Math.max(1, Math.min(dp[j], dp[j + 1]) - dungeon[i][j]);
        return dp[0];
    }
}
```

```cpp
class Solution {
public:
    int calculateMinimumHP(vector<vector<int>>& dungeon) {
        int m = dungeon.size(), n = dungeon[0].size();
        vector<int> dp(n + 1, INT_MAX);
        dp[n - 1] = 1;
        for (int i = m - 1; i >= 0; i--)
            for (int j = n - 1; j >= 0; j--)
                dp[j] = max(1, min(dp[j], dp[j + 1]) - dungeon[i][j]);
        return dp[0];
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 49. 最大化网格收获 ⭐⭐⭐

**LeetCode 1289 | Medium | 二维 DP**

### 题目描述
给定一个矩阵，每行选一个数，相邻行不能选同一列，求最小和。

### 思路分析
- dp[i][j] = grid[i][j] + min(dp[i-1][k]) for k != j
- 优化：记录上一行的最小值和次小值

### 代码实现

```python
def minFallingPathSum(grid: list[list[int]]) -> int:
    n = len(grid)
    dp = grid[0][:]
    for i in range(1, n):
        new_dp = [0] * n
        min1 = min2 = float('inf')
        for v in dp:
            if v < min1:
                min2 = min1
                min1 = v
            elif v < min2:
                min2 = v
        for j in range(n):
            new_dp[j] = grid[i][j] + (min2 if dp[j] == min1 else min1)
        dp = new_dp
    return min(dp)
```

```java
class Solution {
    public int minFallingPathSum(int[][] grid) {
        int n = grid.length;
        int[] dp = grid[0].clone();
        for (int i = 1; i < n; i++) {
            int min1 = Integer.MAX_VALUE, min2 = Integer.MAX_VALUE;
            for (int v : dp) {
                if (v < min1) { min2 = min1; min1 = v; }
                else if (v < min2) { min2 = v; }
            }
            int[] newDp = new int[n];
            for (int j = 0; j < n; j++)
                newDp[j] = grid[i][j] + (dp[j] == min1 ? min2 : min1);
            dp = newDp;
        }
        int result = dp[0];
        for (int v : dp) result = Math.min(result, v);
        return result;
    }
}
```

```cpp
class Solution {
public:
    int minFallingPathSum(vector<vector<int>>& grid) {
        int n = grid.size();
        vector<int> dp = grid[0];
        for (int i = 1; i < n; i++) {
            int min1 = INT_MAX, min2 = INT_MAX;
            for (int v : dp) {
                if (v < min1) { min2 = min1; min1 = v; }
                else if (v < min2) { min2 = v; }
            }
            vector<int> newDp(n);
            for (int j = 0; j < n; j++)
                newDp[j] = grid[i][j] + (dp[j] == min1 ? min2 : min1);
            dp = newDp;
        }
        return *min_element(dp.begin(), dp.end());
    }
};
```

### 复杂度
- 时间：O(n²)
- 空间：O(n)

---

## 50. 统计全 1 子矩阵 ⭐⭐⭐

**LeetCode 1504 | Medium | DP**

### 题目描述
给定一个二元矩阵，统计全部由 1 组成的子矩阵数量。

### 思路分析
- 对每个位置 (i,j)，计算以它为右下角的全 1 子矩阵数量
- 向左扩展宽度，向上扩展高度，维护最小宽度

### 代码实现

```python
def numSubmat(mat: list[list[int]]) -> int:
    m, n = len(mat), len(mat[0])
    # 预处理：每行连续 1 的个数
    width = [row[:] for row in mat]
    for i in range(m):
        for j in range(1, n):
            if mat[i][j] == 1:
                width[i][j] += width[i][j - 1]

    result = 0
    for i in range(m):
        for j in range(n):
            if mat[i][j] == 0:
                continue
            min_width = width[i][j]
            for k in range(i, -1, -1):
                min_width = min(min_width, width[k][j])
                if min_width == 0:
                    break
                result += min_width
    return result
```

```java
class Solution {
    public int numSubmat(int[][] mat) {
        int m = mat.length, n = mat[0].length;
        int[][] width = new int[m][n];
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                width[i][j] = mat[i][j] == 1 ? (j > 0 ? width[i][j - 1] + 1 : 1) : 0;
        int result = 0;
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++) {
                if (mat[i][j] == 0) continue;
                int minW = width[i][j];
                for (int k = i; k >= 0; k--) {
                    minW = Math.min(minW, width[k][j]);
                    if (minW == 0) break;
                    result += minW;
                }
            }
        return result;
    }
}
```

```cpp
class Solution {
public:
    int numSubmat(vector<vector<int>>& mat) {
        int m = mat.size(), n = mat[0].size();
        vector<vector<int>> width(m, vector<int>(n));
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                width[i][j] = mat[i][j] == 1 ? (j > 0 ? width[i][j - 1] + 1 : 1) : 0;
        int result = 0;
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++) {
                if (mat[i][j] == 0) continue;
                int minW = width[i][j];
                for (int k = i; k >= 0; k--) {
                    minW = min(minW, width[k][j]);
                    if (minW == 0) break;
                    result += minW;
                }
            }
        return result;
    }
};
```

### 复杂度
- 时间：O(m × n × min(m, n))
- 空间：O(m × n)

---

## 51. 最大矩形 ⭐⭐⭐⭐

**LeetCode 85 | Hard | DP + 单调栈**

### 题目描述
给定一个只含 0 和 1 的矩阵，找到只含 1 的最大矩形面积。

### 思路分析
- 将每行看作柱状图的底部，逐行计算最大矩形
- 用单调栈求柱状图最大矩形面积
- 高度数组：height[j] 表示从当前行向上连续 1 的个数

### 代码实现

```python
def maximalRectangle(matrix: list[list[str]]) -> int:
    if not matrix:
        return 0
    m, n = len(matrix), len(matrix[0])
    height = [0] * (n + 1)
    result = 0
    for row in matrix:
        for j in range(n):
            height[j] = height[j] + 1 if row[j] == '1' else 0
        # 单调栈求柱状图最大面积
        stack = [-1]
        for j in range(n + 1):
            while height[stack[-1]] > height[j]:
                h = height[stack.pop()]
                w = j - stack[-1] - 1
                result = max(result, h * w)
            stack.append(j)
    return result
```

```java
class Solution {
    public int maximalRectangle(char[][] matrix) {
        if (matrix.length == 0) return 0;
        int m = matrix.length, n = matrix[0].length;
        int[] height = new int[n + 1];
        int result = 0;
        for (char[] row : matrix) {
            for (int j = 0; j < n; j++)
                height[j] = row[j] == '1' ? height[j] + 1 : 0;
            java.util.Stack<Integer> stack = new java.util.Stack<>();
            stack.push(-1);
            for (int j = 0; j <= n; j++) {
                while (stack.peek() != -1 && height[stack.peek()] > height[j]) {
                    int h = height[stack.pop()];
                    result = Math.max(result, h * (j - stack.peek() - 1));
                }
                stack.push(j);
            }
        }
        return result;
    }
}
```

```cpp
class Solution {
public:
    int maximalRectangle(vector<vector<char>>& matrix) {
        if (matrix.empty()) return 0;
        int m = matrix.size(), n = matrix[0].size();
        vector<int> height(n + 1, 0);
        int result = 0;
        for (auto& row : matrix) {
            for (int j = 0; j < n; j++)
                height[j] = row[j] == '1' ? height[j] + 1 : 0;
            stack<int> stk;
            stk.push(-1);
            for (int j = 0; j <= n; j++) {
                while (stk.top() != -1 && height[stk.top()] > height[j]) {
                    int h = height[stk.top()]; stk.pop();
                    result = max(result, h * (j - stk.top() - 1));
                }
                stk.push(j);
            }
        }
        return result;
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 52. 最大正方形 ⭐⭐⭐

**LeetCode 221 | Medium | 二维 DP**

### 题目描述
给定一个只含 0 和 1 的矩阵，找到只含 1 的最大正方形面积。

### 思路分析
- dp[i][j] 表示以 (i,j) 为右下角的最大正方形边长
- dp[i][j] = min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1

### 代码实现

```python
def maximalSquare(matrix: list[list[str]]) -> int:
    if not matrix:
        return 0
    m, n = len(matrix), len(matrix[0])
    dp = [0] * (n + 1)
    max_side = 0
    for i in range(1, m + 1):
        prev = 0
        for j in range(1, n + 1):
            tmp = dp[j]
            if matrix[i - 1][j - 1] == '1':
                dp[j] = min(dp[j], dp[j - 1], prev) + 1
                max_side = max(max_side, dp[j])
            else:
                dp[j] = 0
            prev = tmp
    return max_side * max_side
```


```java
class Solution {
    public int maximalSquare(char[][] matrix) {
        if (matrix.length == 0) return 0;
        int m = matrix.length, n = matrix[0].length;
        int[] dp = new int[n + 1];
        int maxSide = 0;
        for (int i = 1; i <= m; i++) {
            int prev = 0;
            for (int j = 1; j <= n; j++) {
                int tmp = dp[j];
                if (matrix[i - 1][j - 1] == '1') {
                    dp[j] = Math.min(dp[j], Math.min(dp[j - 1], prev)) + 1;
                    maxSide = Math.max(maxSide, dp[j]);
                } else {
                    dp[j] = 0;
                }
                prev = tmp;
            }
        }
        return maxSide * maxSide;
    }
}
```

```cpp
class Solution {
public:
    int maximalSquare(vector<vector<char>>& matrix) {
        int m = matrix.size(), n = matrix[0].size();
        vector<int> dp(n + 1, 0);
        int maxSide = 0;
        for (int i = 1; i <= m; i++) {
            int prev = 0;
            for (int j = 1; j <= n; j++) {
                int tmp = dp[j];
                if (matrix[i - 1][j - 1] == '1') {
                    dp[j] = min({dp[j], dp[j - 1], prev}) + 1;
                    maxSide = max(maxSide, dp[j]);
                } else {
                    dp[j] = 0;
                }
                prev = tmp;
            }
        }
        return maxSide * maxSide;
    }
};
```

### 复杂度
- 时间：O(m × n)
- 空间：O(n)

---

## 53. 连续数列 ⭐⭐

**LeetCode LCR 172 | Easy | Kadane**

### 题目描述
给定一个整数数组，求连续子数组的最大和。

### 思路分析
- Kadane 算法：dp[i] 表示以 i 结尾的最大子数组和
- dp[i] = max(nums[i], dp[i-1] + nums[i])

### 代码实现

```python
def maxSubArray(nums: list[int]) -> int:
    max_sum = cur = nums[0]
    for num in nums[1:]:
        cur = max(num, cur + num)
        max_sum = max(max_sum, cur)
    return max_sum
```

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = nums[0], cur = nums[0];
        for (int i = 1; i < nums.length; i++) {
            cur = Math.max(nums[i], cur + nums[i]);
            maxSum = Math.max(maxSum, cur);
        }
        return maxSum;
    }
}
```

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int maxSum = nums[0], cur = nums[0];
        for (int i = 1; i < nums.size(); i++) {
            cur = max(nums[i], cur + nums[i]);
            maxSum = max(maxSum, cur);
        }
        return maxSum;
    }
};
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 54. 目标和 ⭐⭐⭐

**LeetCode 494 | Medium | 0-1 背包**

### 题目描述
给定一个整数数组和一个目标值，给每个数字添加 '+' 或 '-' 使表达式的结果为目标值，求方案数。

### 思路分析
- 设正数集合和为 P，负数集合和为 N，则 P - N = target，P + N = sum
- 得 P = (sum + target) / 2，转化为 0-1 背包求组合数
- 需要 (sum + target) 为偶数且非负

### 代码实现

```python
def findTargetSumWays(nums: list[int], target: int) -> int:
    total = sum(nums)
    if (total + target) % 2 != 0 or abs(target) > total:
        return 0
    P = (total + target) // 2
    dp = [0] * (P + 1)
    dp[0] = 1
    for num in nums:
        for j in range(P, num - 1, -1):
            dp[j] += dp[j - num]
    return dp[P]
```

```java
class Solution {
    public int findTargetSumWays(int[] nums, int target) {
        int total = 0;
        for (int n : nums) total += n;
        if ((total + target) % 2 != 0 || Math.abs(target) > total) return 0;
        int P = (total + target) / 2;
        int[] dp = new int[P + 1];
        dp[0] = 1;
        for (int num : nums)
            for (int j = P; j >= num; j--)
                dp[j] += dp[j - num];
        return dp[P];
    }
}
```

```cpp
class Solution {
public:
    int findTargetSumWays(vector<int>& nums, int target) {
        int total = 0;
        for (int n : nums) total += n;
        if ((total + target) % 2 != 0 || abs(target) > total) return 0;
        int P = (total + target) / 2;
        vector<int> dp(P + 1, 0);
        dp[0] = 1;
        for (int num : nums)
            for (int j = P; j >= num; j--)
                dp[j] += dp[j - num];
        return dp[P];
    }
};
```

### 复杂度
- 时间：O(n × P)，P = (sum + target) / 2
- 空间：O(P)

---

## 55. 最后一块石头的重量 II ⭐⭐⭐

**LeetCode 1049 | Medium | 0-1 背包**

### 题目描述
给定石头重量数组，每次选两块石头碰撞，求最后剩余石头的最小可能重量。

### 思路分析
- 等价于将石头分成两堆，使两堆重量差最小
- 转化为 0-1 背包：背包容量为 sum/2，求最多能装多少
- 答案 = sum - 2 × dp[sum/2]

### 代码实现

```python
def lastStoneWeightII(stones: list[int]) -> int:
    total = sum(stones)
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True
    for stone in stones:
        for j in range(target, stone - 1, -1):
            dp[j] = dp[j] or dp[j - stone]
    for j in range(target, -1, -1):
        if dp[j]:
            return total - 2 * j
    return total
```

```java
class Solution {
    public int lastStoneWeightII(int[] stones) {
        int total = 0;
        for (int s : stones) total += s;
        int target = total / 2;
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;
        for (int stone : stones)
            for (int j = target; j >= stone; j--)
                dp[j] = dp[j] || dp[j - stone];
        for (int j = target; j >= 0; j--)
            if (dp[j]) return total - 2 * j;
        return total;
    }
}
```

```cpp
class Solution {
public:
    int lastStoneWeightII(vector<int>& stones) {
        int total = 0;
        for (int s : stones) total += s;
        int target = total / 2;
        vector<bool> dp(target + 1, false);
        dp[0] = true;
        for (int stone : stones)
            for (int j = target; j >= stone; j--)
                dp[j] = dp[j] || dp[j - stone];
        for (int j = target; j >= 0; j--)
            if (dp[j]) return total - 2 * j;
        return total;
    }
};
```

### 复杂度
- 时间：O(n × sum/2)
- 空间：O(sum/2)

---

*专题 6 进阶补充共 42 道题目（第 14-55 题），覆盖二维 DP、背包、区间 DP、状态机、树形 DP 等全部 DP 类型。*
