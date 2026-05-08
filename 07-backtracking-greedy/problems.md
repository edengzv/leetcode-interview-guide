# 专题 7: 回溯与贪心

> 面试中高频出现，回溯是 DFS 的扩展，贪心需要证明正确性

## 📋 题目列表

### 🟢 Easy (5题)
### 🟡 Medium (18题)
### 🔴 Hard (7题)

---

## 回溯算法通用模板

```python
def backtrack(路径, 选择列表):
    if 满足结束条件:
        result.append(路径)
        return
    
    for 选择 in 选择列表:
        做选择
        backtrack(新路径, 新选择列表)
        撤销选择
```

---

## 1. 全排列 ⭐⭐⭐

**LeetCode 46 | Medium**

### 题目描述
给定一个不含重复数字的数组，返回其所有可能的全排列。

### 代码实现

```python
def permute(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(path, remaining):
        if not remaining:
            result.append(path[:])
            return
        for i in range(len(remaining)):
            path.append(remaining[i])
            backtrack(path, remaining[:i] + remaining[i+1:])
            path.pop()
    
    backtrack([], nums)
    return result
```

**交换法（更高效）**：
```python
def permute(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(start):
        if start == len(nums):
            result.append(nums[:])
            return
        for i in range(start, len(nums)):
            nums[start], nums[i] = nums[i], nums[start]
            backtrack(start + 1)
            nums[start], nums[i] = nums[i], nums[start]
    
    backtrack(0)
    return result
```

---

## 2. 子集 ⭐⭐⭐

**LeetCode 78 | Medium**

### 题目描述
给定一个整数数组，返回所有可能的子集。

### 代码实现

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []
    
    def backtrack(start, path):
        result.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(0, [])
    return result
```

**迭代法**：
```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = [[]]
    for num in nums:
        result += [curr + [num] for curr in result]
    return result
```

---

## 3. 组合总和 ⭐⭐⭐

**LeetCode 39 | Medium**

### 题目描述
给定一个无重复元素的数组和一个目标数，找出所有可以使数字和为目标数的组合。

### 代码实现

```python
def combinationSum(candidates: list[int], target: int) -> list[list[int]]:
    result = []
    
    def backtrack(start, path, remaining):
        if remaining == 0:
            result.append(path[:])
            return
        if remaining < 0:
            return
        for i in range(start, len(candidates)):
            path.append(candidates[i])
            backtrack(i, path, remaining - candidates[i])  # i 不是 i+1，因为可以重复使用
            path.pop()
    
    backtrack(0, [], target)
    return result
```

---

## 4. N皇后 ⭐⭐⭐

**LeetCode 51 | Hard**

### 题目描述
在 n × n 的棋盘上放置 n 个皇后，使得它们彼此不受攻击。返回所有不同的解法。

### 代码实现

```python
def solveNQueens(n: int) -> list[list[str]]:
    result = []
    cols = set()      # 已占用的列
    diag1 = set()     # 主对角线 (row - col)
    diag2 = set()     # 副对角线 (row + col)
    board = []
    
    def backtrack(row):
        if row == n:
            result.append(['.' * c + 'Q' + '.' * (n - c - 1) for c in board])
            return
        for col in range(n):
            if col in cols or row - col in diag1 or row + col in diag2:
                continue
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)
            board.append(col)
            
            backtrack(row + 1)
            
            board.pop()
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)
    
    backtrack(0)
    return result
```

---

## 5. 贪心算法经典题目

### 跳跃游戏 ⭐⭐⭐
（已在专题 1 中讲解）

### 分发糖果 ⭐⭐⭐
**LeetCode 135 | Hard**

```python
def candy(ratings: list[int]) -> int:
    n = len(ratings)
    candies = [1] * n
    
    # 从左到右，比左边高的加 1
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1
    
    # 从右到左，比右边高的加 1
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(candies[i], candies[i + 1] + 1)
    
    return sum(candies)
```

### 无重叠区间 ⭐⭐⭐
**LeetCode 435 | Medium**

```python
def eraseOverlapIntervals(intervals: list[list[int]]) -> int:
    if not intervals: return 0
    intervals.sort(key=lambda x: x[1])  # 按结束时间排序
    count = 0
    end = intervals[0][1]
    
    for i in range(1, len(intervals)):
        if intervals[i][0] < end:
            count += 1  # 需要移除
        else:
            end = intervals[i][1]
    
    return count
```

---

## 6. 单词搜索 ⭐⭐⭐

**LeetCode 79 | Medium**

### 题目描述
给定一个二维网格和一个单词，找出网格中是否存在该单词。

### 代码实现

```python
def exist(board: list[list[str]], word: str) -> bool:
    m, n = len(board), len(board[0])
    
    def dfs(i, j, k):
        if k == len(word):
            return True
        if not (0 <= i < m and 0 <= j < n):
            return False
        if board[i][j] != word[k]:
            return False
        
        temp = board[i][j]
        board[i][j] = '#'  # 标记已访问
        found = (dfs(i+1, j, k+1) or dfs(i-1, j, k+1) or 
                 dfs(i, j+1, k+1) or dfs(i, j-1, k+1))
        board[i][j] = temp  # 恢复
        return found
    
    for i in range(m):
        for j in range(n):
            if dfs(i, j, 0):
                return True
    return False
```

---

## 7. 组合 ⭐⭐

**LeetCode 77 | Medium**

### 题目描述
从 1 到 n 中选出 k 个数的所有组合。

### 代码实现

```python
def combine(n: int, k: int) -> list[list[int]]:
    result = []
    
    def backtrack(start, path):
        if len(path) == k:
            result.append(path[:])
            return
        # 剪枝：剩余可选数字不够 k 个时提前返回
        for i in range(start, n - (k - len(path)) + 2):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(1, [])
    return result
```

---

## 8. 子集 II ⭐⭐

**LeetCode 90 | Medium**

### 题目描述
给定一个可能包含重复数字的整数数组 `nums`，返回其所有可能的不重复子集。解集不能包含重复的子集。

**示例：**
```
输入: nums = [1,2,2]
输出: [[],[1],[1,2],[1,2,2],[2],[2,2]]
```

### 思路分析
与「子集」问题类似，但需要处理重复元素。核心思路：
1. **先排序**：让相同元素相邻
2. **同层去重**：在同一层递归中，如果当前元素与前一个元素相同，则跳过（避免产生重复子集）
3. 使用 `start` 索引控制每层从哪个位置开始选择

### 代码实现

**Python:**
```python
def subsetsWithDup(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []
    
    def backtrack(start, path):
        result.append(path[:])
        for i in range(start, len(nums)):
            # 同层去重：同一层中跳过重复元素
            if i > start and nums[i] == nums[i - 1]:
                continue
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(0, [])
    return result
```

**Java:**
```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
        result.add(new ArrayList<>(path));
        for (int i = start; i < nums.length; i++) {
            if (i > start && nums[i] == nums[i - 1]) continue;
            path.add(nums[i]);
            backtrack(nums, i + 1, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<vector<int>> subsetsWithDup(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        vector<vector<int>> result;
        vector<int> path;
        backtrack(nums, 0, path, result);
        return result;
    }
    
    void backtrack(vector<int>& nums, int start, vector<int>& path, vector<vector<int>>& result) {
        result.push_back(path);
        for (int i = start; i < nums.size(); i++) {
            if (i > start && nums[i] == nums[i - 1]) continue;
            path.push_back(nums[i]);
            backtrack(nums, i + 1, path, result);
            path.pop_back();
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(2^n × n)，共 2^n 个子集，每个子集复制需要 O(n)
- **空间复杂度：** O(n)，递归栈深度 + 路径数组

---

## 9. 组合（剪枝优化版） ⭐⭐

**LeetCode 77 | Medium**

### 题目描述
从 1 到 n 中选出 k 个数的所有组合。

**示例：**
```
输入: n = 4, k = 2
输出: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
```

### 思路分析
基础回溯 + **剪枝优化**：
- 当剩余可选数字数量不足 `k - len(path)` 时，无需继续搜索
- 循环上界从 `n` 缩减为 `n - (k - len(path)) + 1`

### 代码实现

**Python:**
```python
def combine(n: int, k: int) -> list[list[int]]:
    result = []
    
    def backtrack(start, path):
        if len(path) == k:
            result.append(path[:])
            return
        # 剪枝：i 最大到 n - (k - len(path)) + 1
        for i in range(start, n - (k - len(path)) + 2):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(1, [])
    return result
```

**Java:**
```java
class Solution {
    public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(n, k, 1, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int n, int k, int start, List<Integer> path, List<List<Integer>> result) {
        if (path.size() == k) {
            result.add(new ArrayList<>(path));
            return;
        }
        for (int i = start; i <= n - (k - path.size()) + 1; i++) {
            path.add(i);
            backtrack(n, k, i + 1, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<vector<int>> combine(int n, int k) {
        vector<vector<int>> result;
        vector<int> path;
        backtrack(n, k, 1, path, result);
        return result;
    }
    
    void backtrack(int n, int k, int start, vector<int>& path, vector<vector<int>>& result) {
        if (path.size() == k) {
            result.push_back(path);
            return;
        }
        for (int i = start; i <= n - (k - path.size()) + 1; i++) {
            path.push_back(i);
            backtrack(n, k, i + 1, path, result);
            path.pop_back();
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(C(n,k) × k)，剪枝后减少无效搜索
- **空间复杂度：** O(k)，递归栈深度

---

## 10. 组合总和 III ⭐⭐

**LeetCode 216 | Medium**

### 题目描述
找出所有相加之和为 `n` 的 `k` 个数的组合。组合中只允许含有 1 ~ 9 的正整数，且每种组合中不存在重复数字。

**示例：**
```
输入: k = 3, n = 7
输出: [[1,2,4]]
```

### 思路分析
回溯 + 剪枝：
1. 从 1~9 中选择 k 个数
2. 当路径长度达到 k 且和为 n 时，加入结果集
3. 和超过 n 或剩余数字不够时剪枝

### 代码实现

**Python:**
```python
def combinationSum3(k: int, n: int) -> list[list[int]]:
    result = []
    
    def backtrack(start, path, target):
        if len(path) == k:
            if target == 0:
                result.append(path[:])
            return
        for i in range(start, 10):
            if i > target:  # 剪枝
                break
            path.append(i)
            backtrack(i + 1, path, target - i)
            path.pop()
    
    backtrack(1, [], n)
    return result
```

**Java:**
```java
class Solution {
    public List<List<Integer>> combinationSum3(int k, int n) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(k, n, 1, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int k, int target, int start, List<Integer> path, List<List<Integer>> result) {
        if (path.size() == k) {
            if (target == 0) result.add(new ArrayList<>(path));
            return;
        }
        for (int i = start; i <= 9; i++) {
            if (i > target) break;
            path.add(i);
            backtrack(k, target - i, i + 1, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<vector<int>> combinationSum3(int k, int n) {
        vector<vector<int>> result;
        vector<int> path;
        backtrack(k, n, 1, path, result);
        return result;
    }
    
    void backtrack(int k, int target, int start, vector<int>& path, vector<vector<int>>& result) {
        if (path.size() == k) {
            if (target == 0) result.push_back(path);
            return;
        }
        for (int i = start; i <= 9; i++) {
            if (i > target) break;
            path.push_back(i);
            backtrack(k, target - i, i + 1, path, result);
            path.pop_back();
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(C(9,k) × k)，最多从 9 个数中选 k 个
- **空间复杂度：** O(k)，递归栈深度

---

## 11. 全排列 II ⭐⭐

**LeetCode 47 | Medium**

### 题目描述
给定一个可包含重复数字的序列 `nums`，按任意顺序返回所有不重复的全排列。

**示例：**
```
输入: nums = [1,1,2]
输出: [[1,1,2],[1,2,1],[2,1,1]]
```

### 思路分析
与「全排列」类似，但需要去重：
1. **排序**使相同元素相邻
2. 使用 `used` 数组标记元素是否已使用
3. **同层去重**：`i > 0 && nums[i] == nums[i-1] && !used[i-1]` 时跳过（同一树层中前一个相同元素未使用，说明已处理过）

### 代码实现

**Python:**
```python
def permuteUnique(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []
    used = [False] * len(nums)
    
    def backtrack(path):
        if len(path) == len(nums):
            result.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            # 同层去重
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack(path)
            path.pop()
            used[i] = False
    
    backtrack([])
    return result
```

**Java:**
```java
class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        boolean[] used = new boolean[nums.length];
        backtrack(nums, used, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> result) {
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
            used[i] = true;
            path.add(nums[i]);
            backtrack(nums, used, path, result);
            path.remove(path.size() - 1);
            used[i] = false;
        }
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<vector<int>> permuteUnique(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        vector<vector<int>> result;
        vector<bool> used(nums.size(), false);
        vector<int> path;
        backtrack(nums, used, path, result);
        return result;
    }
    
    void backtrack(vector<int>& nums, vector<bool>& used, vector<int>& path, vector<vector<int>>& result) {
        if (path.size() == nums.size()) {
            result.push_back(path);
            return;
        }
        for (int i = 0; i < nums.size(); i++) {
            if (used[i]) continue;
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
            used[i] = true;
            path.push_back(nums[i]);
            backtrack(nums, used, path, result);
            path.pop_back();
            used[i] = false;
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n! × n)，去重后实际更少
- **空间复杂度：** O(n)，递归栈 + used 数组

---

## 12. 单词拆分 ⭐⭐

**LeetCode 139 | Medium**

### 题目描述
给定一个非空字符串 `s` 和一个包含非空单词的列表 `wordDict`，判定 `s` 是否可以被空格拆分为一个或多个在字典中出现的单词。

**示例：**
```
输入: s = "leetcode", wordDict = ["leet", "code"]
输出: true
```

### 思路分析
**动态规划 + 回溯记忆化**：
1. DP 方法：`dp[i]` 表示 `s[:i]` 是否可拆分。遍历所有 `j < i`，若 `dp[j]` 为真且 `s[j:i]` 在字典中，则 `dp[i]` 为真
2. 回溯 + 记忆化：从索引 0 开始，尝试所有可能的单词匹配，用 memo 缓存结果

### 代码实现

**Python (DP):**
```python
def wordBreak(s: str, wordDict: list[str]) -> bool:
    word_set = set(wordDict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True  # 空串可拆分
    
    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break
    return dp[n]
```

**Python (回溯+记忆化):**
```python
def wordBreak(s: str, wordDict: list[str]) -> bool:
    word_set = set(wordDict)
    memo = {}
    
    def backtrack(start):
        if start in memo:
            return memo[start]
        if start == len(s):
            return True
        for end in range(start + 1, len(s) + 1):
            if s[start:end] in word_set and backtrack(end):
                memo[start] = True
                return True
        memo[start] = False
        return False
    
    return backtrack(0)
```

**Java (DP):**
```java
class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> wordSet = new HashSet<>(wordDict);
        boolean[] dp = new boolean[s.length() + 1];
        dp[0] = true;
        
        for (int i = 1; i <= s.length(); i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && wordSet.contains(s.substring(j, i))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[s.length()];
    }
}
```

**C++ (DP):**
```cpp
class Solution {
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> wordSet(wordDict.begin(), wordDict.end());
        vector<bool> dp(s.size() + 1, false);
        dp[0] = true;
        
        for (int i = 1; i <= s.size(); i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && wordSet.count(s.substr(j, i - j))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[s.size()];
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n² × m)，n 为字符串长度，m 为字典中单词的平均长度
- **空间复杂度：** O(n)，dp 数组 + 集合

---

## 13. 单词拆分 II ⭐⭐⭐

**LeetCode 140 | Hard**

### 题目描述
给定一个非空字符串 `s` 和一个包含非空单词列表的字典 `wordDict`，在字符串中增加空格来构建一个句子，使得句子中所有的单词都在词典中。返回所有这些可能的句子。

**示例：**
```
输入: s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]
输出: ["cats and dog","cat sand dog"]
```

### 思路分析
**DP 可行性 + 回溯构建结果**：
1. 先用 DP 判断每个位置是否可达（避免无效回溯）
2. 从索引 0 开始回溯，尝试所有匹配的单词，递归构建句子
3. 使用 memo 缓存每个位置的可行结果，避免重复计算

### 代码实现

**Python:**
```python
def wordBreak(s: str, wordDict: list[str]) -> list[str]:
    word_set = set(wordDict)
    memo = {}
    
    def backtrack(start):
        if start in memo:
            return memo[start]
        if start == len(s):
            return [""]
        
        results = []
        for end in range(start + 1, len(s) + 1):
            word = s[start:end]
            if word in word_set:
                rest = backtrack(end)
                for sentence in rest:
                    if sentence:
                        results.append(word + " " + sentence)
                    else:
                        results.append(word)
        
        memo[start] = results
        return results
    
    return backtrack(0)
```

**Java:**
```java
class Solution {
    Map<Integer, List<String>> memo = new HashMap<>();
    
    public List<String> wordBreak(String s, List<String> wordDict) {
        Set<String> wordSet = new HashSet<>(wordDict);
        return backtrack(s, wordSet, 0);
    }
    
    private List<String> backtrack(String s, Set<String> wordSet, int start) {
        if (memo.containsKey(start)) return memo.get(start);
        
        List<String> results = new ArrayList<>();
        if (start == s.length()) {
            results.add("");
            return results;
        }
        
        for (int end = start + 1; end <= s.length(); end++) {
            String word = s.substring(start, end);
            if (wordSet.contains(word)) {
                List<String> rest = backtrack(s, wordSet, end);
                for (String sentence : rest) {
                    if (sentence.isEmpty()) {
                        results.add(word);
                    } else {
                        results.add(word + " " + sentence);
                    }
                }
            }
        }
        memo.put(start, results);
        return results;
    }
}
```

**C++:**
```cpp
class Solution {
    unordered_map<int, vector<string>> memo;
public:
    vector<string> wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> wordSet(wordDict.begin(), wordDict.end());
        return backtrack(s, wordSet, 0);
    }
    
    vector<string> backtrack(const string& s, const unordered_set<string>& wordSet, int start) {
        if (memo.count(start)) return memo[start];
        
        vector<string> results;
        if (start == s.size()) {
            results.push_back("");
            return results;
        }
        
        for (int end = start + 1; end <= s.size(); end++) {
            string word = s.substr(start, end - start);
            if (wordSet.count(word)) {
                vector<string> rest = backtrack(s, wordSet, end);
                for (const string& sentence : rest) {
                    if (sentence.empty()) {
                        results.push_back(word);
                    } else {
                        results.push_back(word + " " + sentence);
                    }
                }
            }
        }
        memo[start] = results;
        return results;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n × 2^n) 最坏情况，n 为字符串长度
- **空间复杂度：** O(n × 2^n)，memo 缓存所有可能的拆分结果

---

## 14. 括号生成 ⭐⭐

**LeetCode 22 | Medium**

### 题目描述
数字 `n` 代表生成括号的对数，请你设计一个函数，用于生成所有可能的并且有效的括号组合。

**示例：**
```
输入: n = 3
输出: ["((()))","(()())","(())()","()(())","()()()"]
```

### 思路分析
回溯 + 剪枝：
1. 维护左括号数 `left` 和右括号数 `right`
2. **左括号**：只要 `left < n` 就可以放
3. **右括号**：只有 `right < left` 时才能放（保证括号有效）
4. 当路径长度达到 `2n` 时，加入结果集

### 代码实现

**Python:**
```python
def generateParenthesis(n: int) -> list[str]:
    result = []
    
    def backtrack(path, left, right):
        if len(path) == 2 * n:
            result.append(''.join(path))
            return
        if left < n:
            path.append('(')
            backtrack(path, left + 1, right)
            path.pop()
        if right < left:
            path.append(')')
            backtrack(path, left, right + 1)
            path.pop()
    
    backtrack([], 0, 0)
    return result
```

**Java:**
```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(result, new StringBuilder(), 0, 0, n);
        return result;
    }
    
    private void backtrack(List<String> result, StringBuilder sb, int left, int right, int n) {
        if (sb.length() == 2 * n) {
            result.add(sb.toString());
            return;
        }
        if (left < n) {
            sb.append('(');
            backtrack(result, sb, left + 1, right, n);
            sb.deleteCharAt(sb.length() - 1);
        }
        if (right < left) {
            sb.append(')');
            backtrack(result, sb, left, right + 1, n);
            sb.deleteCharAt(sb.length() - 1);
        }
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string path;
        backtrack(result, path, 0, 0, n);
        return result;
    }
    
    void backtrack(vector<string>& result, string& path, int left, int right, int n) {
        if (path.size() == 2 * n) {
            result.push_back(path);
            return;
        }
        if (left < n) {
            path.push_back('('');
            backtrack(result, path, left + 1, right, n);
            path.pop_back();
        }
        if (right < left) {
            path.push_back(')');
            backtrack(result, path, left, right + 1, n);
            path.pop_back();
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(4^n / √n)，第 n 个卡特兰数
- **空间复杂度：** O(n)，递归栈深度

---

## 15. 电话号码的字母组合 ⭐⭐

**LeetCode 17 | Medium**

### 题目描述
给定一个仅包含数字 `2-9` 的字符串，返回所有它能表示的字母组合。答案可以按任意顺序返回。

数字到字母的映射与电话按键相同（注意 1 不对应任何字母）。

**示例：**
```
输入: digits = "23"
输出: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

### 思路分析
回溯 + 映射表：
1. 建立数字到字母的映射表
2. 对每个数字，遍历其对应的所有字母
3. 递归处理下一个数字，回溯时弹出当前字母

### 代码实现

**Python:**
```python
def letterCombinations(digits: str) -> list[str]:
    if not digits:
        return []
    
    phone = {
        '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
        '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
    }
    result = []
    
    def backtrack(index, path):
        if index == len(digits):
            result.append(''.join(path))
            return
        for char in phone[digits[index]]:
            path.append(char)
            backtrack(index + 1, path)
            path.pop()
    
    backtrack(0, [])
    return result
```

**Java:**
```java
class Solution {
    private static final String[] PHONE = {
        "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"
    };
    
    public List<String> letterCombinations(String digits) {
        List<String> result = new ArrayList<>();
        if (digits.isEmpty()) return result;
        backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }
    
    private void backtrack(String digits, int index, StringBuilder sb, List<String> result) {
        if (index == digits.length()) {
            result.add(sb.toString());
            return;
        }
        String letters = PHONE[digits.charAt(index) - '0'];
        for (char c : letters.toCharArray()) {
            sb.append(c);
            backtrack(digits, index + 1, sb, result);
            sb.deleteCharAt(sb.length() - 1);
        }
    }
}
```

**C++:**
```cpp
class Solution {
    const vector<string> phone = {
        "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"
    };
public:
    vector<string> letterCombinations(string digits) {
        vector<string> result;
        if (digits.empty()) return result;
        string path;
        backtrack(digits, 0, path, result);
        return result;
    }
    
    void backtrack(const string& digits, int index, string& path, vector<string>& result) {
        if (index == digits.size()) {
            result.push_back(path);
            return;
        }
        const string& letters = phone[digits[index] - '0'];
        for (char c : letters) {
            path.push_back(c);
            backtrack(digits, index + 1, path, result);
            path.pop_back();
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(3^n × 4^m)，n 为对应 3 个字母的数字个数，m 为对应 4 个字母的数字个数
- **空间复杂度：** O(n + m)，递归栈深度

---

## 16. 复原IP地址 ⭐⭐

**LeetCode 93 | Medium**

### 题目描述
给定一个只包含数字的字符串 `s`，用以表示一个 IP 地址，返回所有可能的有效 IP 地址。

**示例：**
```
输入: s = "25525511135"
输出: ["255.255.11.135","255.255.111.35"]
```

### 思路分析
回溯 + 剪枝：
1. IP 地址由 4 段组成，每段 1~3 位数字
2. 每段必须在 0~255 范围内
3. 不能有前导零（除非就是 "0"）
4. 递归 4 段，每段尝试 1~3 位

### 代码实现

**Python:**
```python
def restoreIpAddresses(s: str) -> list[str]:
    result = []
    
    def backtrack(start, segments):
        if len(segments) == 4:
            if start == len(s):
                result.append('.'.join(segments))
            return
        
        for length in range(1, 4):
            if start + length > len(s):
                break
            segment = s[start:start + length]
            # 剪枝：前导零
            if len(segment) > 1 and segment[0] == '0':
                break
            # 剪枝：超出范围
            if int(segment) > 255:
                break
            segments.append(segment)
            backtrack(start + length, segments)
            segments.pop()
    
    backtrack(0, [])
    return result
```

**Java:**
```java
class Solution {
    public List<String> restoreIpAddresses(String s) {
        List<String> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(String s, int start, List<String> segments, List<String> result) {
        if (segments.size() == 4) {
            if (start == s.length()) {
                result.add(String.join(".", segments));
            }
            return;
        }
        for (int length = 1; length <= 3; length++) {
            if (start + length > s.length()) break;
            String segment = s.substring(start, start + length);
            if (segment.length() > 1 && segment.charAt(0) == '0') break;
            if (Integer.parseInt(segment) > 255) break;
            segments.add(segment);
            backtrack(s, start + length, segments, result);
            segments.remove(segments.size() - 1);
        }
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<string> restoreIpAddresses(string s) {
        vector<string> result;
        vector<string> segments;
        backtrack(s, 0, segments, result);
        return result;
    }
    
    void backtrack(const string& s, int start, vector<string>& segments, vector<string>& result) {
        if (segments.size() == 4) {
            if (start == s.size()) {
                string ip = segments[0];
                for (int i = 1; i < 4; i++) ip += "." + segments[i];
                result.push_back(ip);
            }
            return;
        }
        for (int length = 1; length <= 3; length++) {
            if (start + length > s.size()) break;
            string segment = s.substr(start, length);
            if (segment.length() > 1 && segment[0] == '0') break;
            if (stoi(segment) > 255) break;
            segments.push_back(segment);
            backtrack(s, start + length, segments, result);
            segments.pop_back();
        }
    }
};
```

### 复杂度分析
- **时间复杂度：** O(3^4) = O(81)，最多 4 段每段 3 种选择
- **空间复杂度：** O(1)，常数级（最多 4 段）

---

## 17. 排列序列 ⭐⭐⭐

**LeetCode 60 | Hard**

### 题目描述
给出集合 `[1,2,3,…,n]`，其所有元素共有 `n!` 种排列。按大小顺序列出所有排列情况并标记。给定 `n` 和 `k`，返回第 `k` 个排列。

**示例：**
```
输入: n = 3, k = 3
输出: "213"
```

### 思路分析
**数学方法（最优）** + 回溯备选：
1. 第 1 位确定后，剩余 (n-1)! 种排列
2. 用 `k-1` 除以 `(n-1)!` 得到第 1 位在剩余数字中的索引
3. 依次确定每一位，更新 k 和阶乘
4. 回溯法可以生成所有排列但效率低，数学法 O(n²)

### 代码实现

**Python (数学法):**
```python
def getPermutation(n: int, k: int) -> str:
    # 预计算阶乘
    factorial = [1] * (n + 1)
    for i in range(1, n + 1):
        factorial[i] = factorial[i - 1] * i
    
    numbers = list(range(1, n + 1))
    k -= 1  # 转为 0-indexed
    result = []
    
    for i in range(n, 0, -1):
        # 确定当前位
        idx = k // factorial[i - 1]
        k %= factorial[i - 1]
        result.append(str(numbers.pop(idx)))
    
    return ''.join(result)
```

**Python (回溯法 - 会超时但思路清晰):**
```python
def getPermutationBacktrack(n: int, k: int) -> str:
    nums = list(range(1, n + 1))
    count = [0]
    result = ['']
    
    def backtrack(path, used):
        if len(path) == n:
            count[0] += 1
            if count[0] == k:
                result[0] = ''.join(map(str, path))
            return
        for i in range(n):
            if used[i]:
                continue
            if count[0] >= k:  # 剪枝
                return
            used[i] = True
            path.append(nums[i])
            backtrack(path, used)
            path.pop()
            used[i] = False
    
    backtrack([], [False] * n)
    return result[0]
```

**Java (数学法):**
```java
class Solution {
    public String getPermutation(int n, int k) {
        int[] factorial = new int[n + 1];
        factorial[0] = 1;
        List<Integer> numbers = new ArrayList<>();
        for (int i = 1; i <= n; i++) {
            factorial[i] = factorial[i - 1] * i;
            numbers.add(i);
        }
        
        k--; // 0-indexed
        StringBuilder sb = new StringBuilder();
        for (int i = n; i > 0; i--) {
            int idx = k / factorial[i - 1];
            k %= factorial[i - 1];
            sb.append(numbers.remove(idx));
        }
        return sb.toString();
    }
}
```

**C++ (数学法):**
```cpp
class Solution {
public:
    string getPermutation(int n, int k) {
        vector<int> factorial(n + 1, 1);
        vector<int> numbers(n);
        for (int i = 1; i <= n; i++) {
            factorial[i] = factorial[i - 1] * i;
            numbers[i - 1] = i;
        }
        
        k--; // 0-indexed
        string result;
        for (int i = n; i > 0; i--) {
            int idx = k / factorial[i - 1];
            k %= factorial[i - 1];
            result += to_string(numbers[idx]);
            numbers.erase(numbers.begin() + idx);
        }
        return result;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n²)，每次 pop/remove 操作 O(n)
- **空间复杂度：** O(n)，存储数字列表

---

## 18. 分发糖果 ⭐⭐

**LeetCode 135 | Hard**

### 题目描述
`n` 个孩子站成一排，每个孩子有一个评分 `ratings[i]`。按照以下要求给每个孩子分发糖果：
- 每个孩子至少分配到 1 个糖果
- 评分更高的孩子必须比他两侧的邻位孩子获得更多的糖果

求最少需要多少糖果。

**示例：**
```
输入: ratings = [1,0,2]
输出: 5
解释: 分发 [2,1,2] 颗糖果
```

### 思路分析
**两次遍历贪心**：
1. 从左到右：如果 `ratings[i] > ratings[i-1]`，则 `candies[i] = candies[i-1] + 1`
2. 从右到左：如果 `ratings[i] > ratings[i+1]`，则 `candies[i] = max(candies[i], candies[i+1] + 1)`
3. 两次遍历确保左右两侧约束都满足

### 代码实现

**Python:**
```python
def candy(ratings: list[int]) -> int:
    n = len(ratings)
    candies = [1] * n
    
    # 从左到右
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1
    
    # 从右到左
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(candies[i], candies[i + 1] + 1)
    
    return sum(candies)
```

**Java:**
```java
class Solution {
    public int candy(int[] ratings) {
        int n = ratings.length;
        int[] candies = new int[n];
        Arrays.fill(candies, 1);
        
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }
        
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = Math.max(candies[i], candies[i + 1] + 1);
            }
        }
        
        return Arrays.stream(candies).sum();
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();
        vector<int> candies(n, 1);
        
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }
        
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = max(candies[i], candies[i + 1] + 1);
            }
        }
        
        return accumulate(candies.begin(), candies.end(), 0);
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，两次线性遍历
- **空间复杂度：** O(n)，candies 数组

---

## 19. 无重叠区间 ⭐⭐

**LeetCode 435 | Medium**

### 题目描述
给定一个区间的集合 `intervals`，其中 `intervals[i] = [start_i, end_i]`。返回需要移除区间的最小数量，使剩余区间互不重叠。

**示例：**
```
输入: intervals = [[1,2],[2,3],[3,4],[1,3]]
输出: 1
解释: 移除 [1,3] 后，剩余区间互不重叠
```

### 思路分析
**贪心策略：按结束时间排序**：
1. 按区间结束时间升序排序
2. 贪心选择结束最早的区间，为后续留出更多空间
3. 如果当前区间与已选区间重叠，则移除当前区间（计数+1）

### 代码实现

**Python:**
```python
def eraseOverlapIntervals(intervals: list[list[int]]) -> int:
    if not intervals:
        return 0
    intervals.sort(key=lambda x: x[1])  # 按结束时间排序
    count = 0
    end = intervals[0][1]
    
    for i in range(1, len(intervals)):
        if intervals[i][0] < end:
            count += 1  # 重叠，需要移除
        else:
            end = intervals[i][1]
    
    return count
```

**Java:**
```java
class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        if (intervals.length == 0) return 0;
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));
        int count = 0;
        int end = intervals[0][1];
        
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < end) {
                count++;
            } else {
                end = intervals[i][1];
            }
        }
        return count;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        if (intervals.empty()) return 0;
        sort(intervals.begin(), intervals.end(), [](const auto& a, const auto& b) {
            return a[1] < b[1];
        });
        int count = 0;
        int end = intervals[0][1];
        
        for (int i = 1; i < intervals.size(); i++) {
            if (intervals[i][0] < end) {
                count++;
            } else {
                end = intervals[i][1];
            }
        }
        return count;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n log n)，排序占主导
- **空间复杂度：** O(1) 或 O(log n)，取决于排序实现

---

## 20. 跳跃游戏 II ⭐⭐

**LeetCode 45 | Medium**

### 题目描述
给定一个非负整数数组 `nums`，你最初位于数组的第一个位置。数组中的每个元素代表你在该位置可以跳跃的最大长度。你的目标是使用最少的跳跃次数到达数组的最后一个位置。

**示例：**
```
输入: nums = [2,3,1,1,4]
输出: 2
解释: 跳到最后一个位置的最小跳跃数是 2。从下标 0 跳到 1，再跳到 4。
```

### 思路分析
**贪心策略**：
1. 维护当前跳跃能到达的最远位置 `current_end`
2. 维护所有可选位置中能到达的最远位置 `farthest`
3. 当遍历到 `current_end` 时，必须跳跃一次，更新 `current_end = farthest`
4. 不需要回退，每次在必须跳跃时才跳

### 代码实现

**Python:**
```python
def jump(nums: list[int]) -> int:
    n = len(nums)
    if n <= 1:
        return 0
    
    jumps = 0
    current_end = 0
    farthest = 0
    
    for i in range(n - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
    
    return jumps
```

**Java:**
```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        if (n <= 1) return 0;
        
        int jumps = 0;
        int currentEnd = 0;
        int farthest = 0;
        
        for (int i = 0; i < n - 1; i++) {
            farthest = Math.max(farthest, i + nums[i]);
            if (i == currentEnd) {
                jumps++;
                currentEnd = farthest;
            }
        }
        return jumps;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int jump(vector<int>& nums) {
        int n = nums.size();
        if (n <= 1) return 0;
        
        int jumps = 0;
        int currentEnd = 0;
        int farthest = 0;
        
        for (int i = 0; i < n - 1; i++) {
            farthest = max(farthest, i + nums[i]);
            if (i == currentEnd) {
                jumps++;
                currentEnd = farthest;
            }
        }
        return jumps;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，一次遍历
- **空间复杂度：** O(1)

---

## 21. 加油站 ⭐⭐

**LeetCode 134 | Medium**

### 题目描述
在一条环路上有 `n` 个加油站，其中第 `i` 个加油站有汽油 `gas[i]` 升。你有一辆油箱容量无限的汽车，从第 `i` 个加油站开往第 `i+1` 个需要消耗 `cost[i]` 升汽油。返回可以从哪个加油站出发环绕一圈，若不存在则返回 -1。

**示例：**
```
输入: gas = [1,2,3,4,5], cost = [3,4,5,1,2]
输出: 3
```

### 思路分析
**贪心策略**：
1. 如果总油量 < 总消耗，不可能环绕一圈
2. 从某一站出发，如果中途油量变为负数，说明起点到该站之间的任何一站都不能作为起点
3. 将起点设为该站的下一站，继续尝试

### 代码实现

**Python:**
```python
def canCompleteCircuit(gas: list[int], cost: list[int]) -> int:
    total_surplus = 0
    current_surplus = 0
    start = 0
    
    for i in range(len(gas)):
        surplus = gas[i] - cost[i]
        total_surplus += surplus
        current_surplus += surplus
        
        if current_surplus < 0:
            start = i + 1
            current_surplus = 0
    
    return start if total_surplus >= 0 else -1
```

**Java:**
```java
class Solution {
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int totalSurplus = 0;
        int currentSurplus = 0;
        int start = 0;
        
        for (int i = 0; i < gas.length; i++) {
            int surplus = gas[i] - cost[i];
            totalSurplus += surplus;
            currentSurplus += surplus;
            
            if (currentSurplus < 0) {
                start = i + 1;
                currentSurplus = 0;
            }
        }
        
        return totalSurplus >= 0 ? start : -1;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int totalSurplus = 0;
        int currentSurplus = 0;
        int start = 0;
        
        for (int i = 0; i < gas.size(); i++) {
            int surplus = gas[i] - cost[i];
            totalSurplus += surplus;
            currentSurplus += surplus;
            
            if (currentSurplus < 0) {
                start = i + 1;
                currentSurplus = 0;
            }
        }
        
        return totalSurplus >= 0 ? start : -1;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，一次遍历
- **空间复杂度：** O(1)

---

## 22. 分发饼干 ⭐

**LeetCode 455 | Easy**

### 题目描述
假设你是一位很棒的家长，想要给你的孩子们一些小饼干。每个孩子 `i` 有一个胃口值 `g[i]`，每块饼干 `j` 有一个尺寸 `s[j]`。如果 `s[j] >= g[i]`，可以将饼干 `j` 分配给孩子 `i`。每个孩子最多只能拥有一块饼干。求最多能满足多少个孩子。

**示例：**
```
输入: g = [1,2,3], s = [1,1]
输出: 1
```

### 思路分析
**贪心策略**：
1. 将孩子胃口和饼干尺寸都排序
2. 用最小的能满足孩子胃口的饼干去满足他（留大饼干给胃口大的孩子）
3. 双指针遍历

### 代码实现

**Python:**
```python
def findContentChildren(g: list[int], s: list[int]) -> int:
    g.sort()
    s.sort()
    child = 0
    cookie = 0
    
    while child < len(g) and cookie < len(s):
        if s[cookie] >= g[child]:
            child += 1
        cookie += 1
    
    return child
```

**Java:**
```java
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        Arrays.sort(g);
        Arrays.sort(s);
        int child = 0, cookie = 0;
        
        while (child < g.length && cookie < s.length) {
            if (s[cookie] >= g[child]) {
                child++;
            }
            cookie++;
        }
        return child;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int findContentChildren(vector<int>& g, vector<int>& s) {
        sort(g.begin(), g.end());
        sort(s.begin(), s.end());
        int child = 0, cookie = 0;
        
        while (child < g.size() && cookie < s.size()) {
            if (s[cookie] >= g[child]) {
                child++;
            }
            cookie++;
        }
        return child;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n log n + m log m)，n 为孩子数，m 为饼干数
- **空间复杂度：** O(1) 或 O(log n)，取决于排序

---

## 23. 摇摆序列 ⭐⭐

**LeetCode 376 | Medium**

### 题目描述
如果连续数字之间的差严格地在正数和负数之间交替，则称为摇摆序列。返回给定序列中最长摇摆子序列的长度。

**示例：**
```
输入: nums = [1,7,4,9,2,5]
输出: 6
解释: 整个序列是摇摆序列，差值为 [6,-3,5,-7,3]
```

### 思路分析
**贪心策略**：
1. 只需要统计「坡度变化」的次数
2. 计算相邻元素的差值，如果差值符号交替变化，则计数+1
3. 忽略差值为 0 的情况
4. 等价于：统计局部极大值和极小值的个数

### 代码实现

**Python:**
```python
def wiggleMaxLength(nums: list[int]) -> int:
    if len(nums) < 2:
        return len(nums)
    
    prev_diff = nums[1] - nums[0]
    count = 2 if prev_diff != 0 else 1
    
    for i in range(2, len(nums)):
        diff = nums[i] - nums[i - 1]
        if (diff > 0 and prev_diff <= 0) or (diff < 0 and prev_diff >= 0):
            count += 1
            prev_diff = diff
    
    return count
```

**Java:**
```java
class Solution {
    public int wiggleMaxLength(int[] nums) {
        if (nums.length < 2) return nums.length;
        
        int prevDiff = nums[1] - nums[0];
        int count = prevDiff != 0 ? 2 : 1;
        
        for (int i = 2; i < nums.length; i++) {
            int diff = nums[i] - nums[i - 1];
            if ((diff > 0 && prevDiff <= 0) || (diff < 0 && prevDiff >= 0)) {
                count++;
                prevDiff = diff;
            }
        }
        return count;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int wiggleMaxLength(vector<int>& nums) {
        if (nums.size() < 2) return nums.size();
        
        int prevDiff = nums[1] - nums[0];
        int count = prevDiff != 0 ? 2 : 1;
        
        for (int i = 2; i < nums.size(); i++) {
            int diff = nums[i] - nums[i - 1];
            if ((diff > 0 && prevDiff <= 0) || (diff < 0 && prevDiff >= 0)) {
                count++;
                prevDiff = diff;
            }
        }
        return count;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，一次遍历
- **空间复杂度：** O(1)

---

## 24. 买卖股票的最佳时机含手续费 ⭐⭐

**LeetCode 714 | Medium**

### 题目描述
给定一个整数数组 `prices`，其中 `prices[i]` 表示第 `i` 天的股票价格；整数 `fee` 代表了交易股票的手续费用。你可以无限次地完成交易，但每笔交易都需要付手续费。返回获得利润的最大值。

**示例：**
```
输入: prices = [1,3,2,8,4,9], fee = 2
输出: 8
解释: 买入-卖出-买入-卖出，总利润 = ((8-1)-2) + ((9-4)-2) = 8
```

### 思路分析
**贪心策略**：
1. 维护最低买入价 `min_price`
2. 如果 `prices[i] < min_price`，更新最低买入价
3. 如果 `prices[i] > min_price + fee`，则卖出并更新 `min_price = prices[i] - fee`（允许反悔：如果后续价格更高，可以视为在更高价卖出）
4. 否则不操作

### 代码实现

**Python:**
```python
def maxProfit(prices: list[int], fee: int) -> int:
    profit = 0
    min_price = prices[0]
    
    for i in range(1, len(prices)):
        if prices[i] < min_price:
            min_price = prices[i]
        elif prices[i] > min_price + fee:
            profit += prices[i] - min_price - fee
            min_price = prices[i] - fee  # 允许反悔
    
    return profit
```

**Java:**
```java
class Solution {
    public int maxProfit(int[] prices, int fee) {
        int profit = 0;
        int minPrice = prices[0];
        
        for (int i = 1; i < prices.length; i++) {
            if (prices[i] < minPrice) {
                minPrice = prices[i];
            } else if (prices[i] > minPrice + fee) {
                profit += prices[i] - minPrice - fee;
                minPrice = prices[i] - fee;
            }
        }
        return profit;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices, int fee) {
        int profit = 0;
        int minPrice = prices[0];
        
        for (int i = 1; i < prices.size(); i++) {
            if (prices[i] < minPrice) {
                minPrice = prices[i];
            } else if (prices[i] > minPrice + fee) {
                profit += prices[i] - minPrice - fee;
                minPrice = prices[i] - fee;
            }
        }
        return profit;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，一次遍历
- **空间复杂度：** O(1)

---

## 25. 根据身高重建队列 ⭐⭐

**LeetCode 406 | Medium**

### 题目描述
假设有打乱顺序的一群人站成一个队列 `people`，其中 `people[i] = [h_i, k_i]` 表示第 `i` 个人的身高为 `h_i`，前面正好有 `k_i` 个身高大于或等于 `h_i` 的人。请你重新构造并返回输入数组 `people` 所表示的队列。

**示例：**
```
输入: people = [[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]
输出: [[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]
```

### 思路分析
**贪心策略**：
1. **先按身高降序排序**，身高相同则按 k 值升序
2. 依次将每个人插入到结果列表的 `k` 位置
3. 因为高个子先插入，矮个子插入时不会影响高个子的 k 值

### 代码实现

**Python:**
```python
def reconstructQueue(people: list[list[int]]) -> list[list[int]]:
    # 身高降序，k 值升序
    people.sort(key=lambda x: (-x[0], x[1]))
    result = []
    
    for p in people:
        result.insert(p[1], p)
    
    return result
```

**Java:**
```java
class Solution {
    public int[][] reconstructQueue(int[][] people) {
        Arrays.sort(people, (a, b) -> {
            if (a[0] != b[0]) return b[0] - a[0];  // 身高降序
            return a[1] - b[1];                      // k 值升序
        });
        
        List<int[]> result = new ArrayList<>();
        for (int[] p : people) {
            result.add(p[1], p);
        }
        
        return result.toArray(new int[people.length][]);
    }
}
```

**C++:**
```cpp
class Solution {
public:
    vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
        sort(people.begin(), people.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[0] > b[0] || (a[0] == b[0] && a[1] < b[1]);
        });
        
        vector<vector<int>> result;
        for (const auto& p : people) {
            result.insert(result.begin() + p[1], p);
        }
        return result;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n²)，排序 O(n log n)，insert 操作 O(n²)
- **空间复杂度：** O(n)，结果数组

---

## 26. 柠檬水找零 ⭐

**LeetCode 860 | Easy**

### 题目描述
在柠檬水摊上，每一杯柠檬水卖 5 美元。顾客排队购买，每次只买一杯。顾客会给你 5、10 或 20 美元。你必须给每个顾客正确找零。开始时你手头没有任何零钱。

**示例：**
```
输入: bills = [5,5,5,10,20]
输出: true
```

### 思路分析
**贪心策略**：
1. 维护 5 美元和 10 美元的数量
2. 收到 5 美元：直接收下
3. 收到 10 美元：找一张 5 美元
4. 收到 20 美元：优先找一张 10 + 一张 5，否则找三张 5
5. 任何时候无法找零则返回 false

### 代码实现

**Python:**
```python
def lemonadeChange(bills: list[int]) -> bool:
    five = 0
    ten = 0
    
    for bill in bills:
        if bill == 5:
            five += 1
        elif bill == 10:
            if five == 0:
                return False
            five -= 1
            ten += 1
        else:  # bill == 20
            if ten > 0 and five > 0:
                ten -= 1
                five -= 1
            elif five >= 3:
                five -= 3
            else:
                return False
    
    return True
```

**Java:**
```java
class Solution {
    public boolean lemonadeChange(int[] bills) {
        int five = 0, ten = 0;
        
        for (int bill : bills) {
            if (bill == 5) {
                five++;
            } else if (bill == 10) {
                if (five == 0) return false;
                five--;
                ten++;
            } else {
                if (ten > 0 && five > 0) {
                    ten--;
                    five--;
                } else if (five >= 3) {
                    five -= 3;
                } else {
                    return false;
                }
            }
        }
        return true;
    }
}
```

**C++:**
```cpp
class Solution {
public:
    bool lemonadeChange(vector<int>& bills) {
        int five = 0, ten = 0;
        
        for (int bill : bills) {
            if (bill == 5) {
                five++;
            } else if (bill == 10) {
                if (five == 0) return false;
                five--;
                ten++;
            } else {
                if (ten > 0 && five > 0) {
                    ten--;
                    five--;
                } else if (five >= 3) {
                    five -= 3;
                } else {
                    return false;
                }
            }
        }
        return true;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，一次遍历
- **空间复杂度：** O(1)

---

## 27. 根据数字按权重排序 ⭐⭐

**LeetCode 1387 | Medium**

### 题目描述
我们将整数 `x` 的「权重」定义为按照下述规则将 `x` 变成 1 所需要的步数：
- 如果 `x` 是偶数，`x = x / 2`
- 如果 `x` 是奇数，`x = 3 * x + 1`

给你三个整数 `lo`、`hi`、`k`，将区间 `[lo, hi]` 之间的整数按权重升序排序。如果权重相同，按数值升序排序。返回排序后第 `k` 个数字。

**示例：**
```
输入: lo = 12, hi = 15, k = 2
输出: 13
```

### 思路分析
**贪心 + 排序**：
1. 计算每个数字的权重（递归/迭代模拟）
2. 按 (权重, 数值) 二元组排序
3. 返回第 k 个

### 代码实现

**Python:**
```python
def getKth(lo: int, hi: int, k: int) -> int:
    memo = {1: 0}
    
    def get_weight(n):
        if n in memo:
            return memo[n]
        if n % 2 == 0:
            memo[n] = 1 + get_weight(n // 2)
        else:
            memo[n] = 1 + get_weight(3 * n + 1)
        return memo[n]
    
    nums = list(range(lo, hi + 1))
    nums.sort(key=lambda x: (get_weight(x), x))
    return nums[k - 1]
```

**Java:**
```java
class Solution {
    Map<Integer, Integer> memo = new HashMap<>();
    
    public int getKth(int lo, int hi, int k) {
        memo.put(1, 0);
        int[][] arr = new int[hi - lo + 1][2];
        
        for (int i = lo; i <= hi; i++) {
            arr[i - lo][0] = getWeight(i);
            arr[i - lo][1] = i;
        }
        
        Arrays.sort(arr, (a, b) -> {
            if (a[0] != b[0]) return a[0] - b[0];
            return a[1] - b[1];
        });
        
        return arr[k - 1][1];
    }
    
    private int getWeight(int n) {
        if (memo.containsKey(n)) return memo.get(n);
        int weight;
        if (n % 2 == 0) {
            weight = 1 + getWeight(n / 2);
        } else {
            weight = 1 + getWeight(3 * n + 1);
        }
        memo.put(n, weight);
        return weight;
    }
}
```

**C++:**
```cpp
class Solution {
    unordered_map<int, int> memo;
public:
    int getKth(int lo, int hi, int k) {
        memo[1] = 0;
        vector<pair<int, int>> arr;
        
        for (int i = lo; i <= hi; i++) {
            arr.push_back({getWeight(i), i});
        }
        
        sort(arr.begin(), arr.end());
        return arr[k - 1].second;
    }
    
    int getWeight(int n) {
        if (memo.count(n)) return memo[n];
        int weight = (n % 2 == 0) ? 1 + getWeight(n / 2) : 1 + getWeight(3 * n + 1);
        memo[n] = weight;
        return weight;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n log n)，n = hi - lo + 1，排序占主导
- **空间复杂度：** O(n + m)，m 为 memo 缓存大小

---

## 28. 最大数 ⭐⭐

**LeetCode 179 | Medium**

### 题目描述
给定一组非负整数 `nums`，重新排列每个数的顺序（每个数不可拆分）使之组成一个最大的整数。

**示例：**
```
输入: nums = [10,2]
输出: "210"

输入: nums = [3,30,34,5,9]
输出: "9534330"
```

### 思路分析
**贪心 + 自定义排序**：
1. 将数字转为字符串
2. 自定义比较规则：对于字符串 `a` 和 `b`，如果 `a + b > b + a`，则 `a` 排在 `b` 前面
3. 拼接所有字符串
4. 处理全 0 的特殊情况

### 代码实现

**Python:**
```python
from functools import cmp_to_key

def largestNumber(nums: list[int]) -> str:
    def compare(a, b):
        if a + b > b + a:
            return -1  # a 排在前面
        elif a + b < b + a:
            return 1   # b 排在前面
        return 0
    
    strs = [str(num) for num in nums]
    strs.sort(key=cmp_to_key(compare))
    
    result = ''.join(strs)
    return '0' if result[0] == '0' else result
```

**Java:**
```java
class Solution {
    public String largestNumber(int[] nums) {
        String[] strs = new String[nums.length];
        for (int i = 0; i < nums.length; i++) {
            strs[i] = String.valueOf(nums[i]);
        }
        
        Arrays.sort(strs, (a, b) -> (b + a).compareTo(a + b));
        
        StringBuilder sb = new StringBuilder();
        for (String s : strs) {
            sb.append(s);
        }
        
        return sb.charAt(0) == '0' ? "0" : sb.toString();
    }
}
```

**C++:**
```cpp
class Solution {
public:
    string largestNumber(vector<int>& nums) {
        vector<string> strs;
        for (int num : nums) {
            strs.push_back(to_string(num));
        }
        
        sort(strs.begin(), strs.end(), [](const string& a, const string& b) {
            return a + b > b + a;
        });
        
        string result;
        for (const string& s : strs) {
            result += s;
        }
        
        return result[0] == '0' ? "0" : result;
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n log n × m)，n 为数字个数，m 为数字字符串的平均长度
- **空间复杂度：** O(n × m)，存储字符串数组

---

## 29. 可被三整除的最大和 ⭐⭐⭐

**LeetCode 1262 | Hard**

### 题目描述
给你一个整数数组 `nums`，请你找出并返回能被三整除的元素最大和。

**示例：**
```
输入: nums = [3,6,5,1,8]
输出: 18
解释: 选出 3, 6, 1, 8，和为 18，能被 3 整除
```

### 思路分析
**DP + 贪心**：
1. 方法一（DP）：`dp[i][j]` 表示前 `i` 个数中模 3 余 `j` 的最大和
2. 方法二（贪心+排序）：计算总和，根据总和模 3 的余数，移除最小的 1~2 个数
   - 余 0：不需要移除
   - 余 1：移除最小的余 1 的数，或移除两个最小的余 2 的数
   - 余 2：移除最小的余 2 的数，或移除两个最小的余 1 的数

### 代码实现

**Python (贪心+排序):**
```python
def maxSumDivThree(nums: list[int]) -> int:
    total = sum(nums)
    remainder1 = sorted([x for x in nums if x % 3 == 1])
    remainder2 = sorted([x for x in nums if x % 3 == 2])
    mod = total % 3
    
    if mod == 0:
        return total
    elif mod == 1:
        # 移除一个余1，或两个余2
        option1 = total - remainder1[0] if remainder1 else 0
        option2 = total - remainder2[0] - remainder2[1] if len(remainder2) >= 2 else 0
        return max(option1, option2)
    else:  # mod == 2
        # 移除一个余2，或两个余1
        option1 = total - remainder2[0] if remainder2 else 0
        option2 = total - remainder1[0] - remainder1[1] if len(remainder1) >= 2 else 0
        return max(option1, option2)
```

**Python (DP):**
```python
def maxSumDivThree(nums: list[int]) -> int:
    dp = [0, float('-inf'), float('-inf')]  # dp[0], dp[1], dp[2]
    
    for num in nums:
        new_dp = dp[:]
        for i in range(3):
            new_dp[(i + num) % 3] = max(new_dp[(i + num) % 3], dp[i] + num)
        dp = new_dp
    
    return dp[0]
```

**Java (DP):**
```java
class Solution {
    public int maxSumDivThree(int[] nums) {
        int[] dp = new int[3];
        dp[0] = 0;
        dp[1] = Integer.MIN_VALUE;
        dp[2] = Integer.MIN_VALUE;
        
        for (int num : nums) {
            int[] newDp = dp.clone();
            for (int i = 0; i < 3; i++) {
                if (dp[i] != Integer.MIN_VALUE) {
                    newDp[(i + num) % 3] = Math.max(newDp[(i + num) % 3], dp[i] + num);
                }
            }
            dp = newDp;
        }
        return dp[0];
    }
}
```

**C++ (DP):**
```cpp
class Solution {
public:
    int maxSumDivThree(vector<int>& nums) {
        int dp[3] = {0, INT_MIN, INT_MIN};
        
        for (int num : nums) {
            int newDp[3];
            copy(dp, dp + 3, newDp);
            for (int i = 0; i < 3; i++) {
                if (dp[i] != INT_MIN) {
                    newDp[(i + num) % 3] = max(newDp[(i + num) % 3], dp[i] + num);
                }
            }
            copy(newDp, newDp + 3, dp);
        }
        return dp[0];
    }
};
```

### 复杂度分析
- **贪心法：** 时间 O(n log n)，空间 O(n)
- **DP法：** 时间 O(n)，空间 O(1)

---

## 30. 移除K位数字 ⭐⭐

**LeetCode 402 | Medium**

### 题目描述
给你一个以字符串表示的非负整数 `num` 和一个整数 `k`，移除这个数中的 `k` 位数字，使得剩下的数字最小。请你以字符串形式返回这个最小的数字。

**示例：**
```
输入: num = "1432219", k = 3
输出: "1219"

输入: num = "10200", k = 1
输出: "200"
```

### 思路分析
**贪心 + 单调栈**：
1. 从左到右遍历数字，维护一个单调递增栈
2. 如果当前数字小于栈顶，且还有移除名额 (k > 0)，则弹出栈顶（贪心：去掉高位的大数字）
3. 遍历结束后如果 k 还有剩余，从末尾移除
4. 去除前导零

### 代码实现

**Python:**
```python
def removeKdigits(num: str, k: int) -> str:
    stack = []
    remain = len(num) - k  # 最终保留的位数
    
    for digit in num:
        while k > 0 and stack and stack[-1] > digit:
            stack.pop()
            k -= 1
        stack.append(digit)
    
    # 如果 k 还有剩余，从末尾移除
    result = stack[:remain]
    
    # 去除前导零
    return ''.join(result).lstrip('0') or '0'
```

**Java:**
```java
class Solution {
    public String removeKdigits(String num, int k) {
        if (k >= num.length()) return "0";
        
        StringBuilder stack = new StringBuilder();
        int remain = num.length() - k;
        
        for (char digit : num.toCharArray()) {
            while (k > 0 && stack.length() > 0 && stack.charAt(stack.length() - 1) > digit) {
                stack.deleteCharAt(stack.length() - 1);
                k--;
            }
            stack.append(digit);
        }
        
        // 截取保留位数
        String result = stack.substring(0, remain);
        
        // 去除前导零
        return result.replaceFirst("^0+", "") .isEmpty() ? "0" : result.replaceFirst("^0+", "");
    }
}
```

**C++:**
```cpp
class Solution {
public:
    string removeKdigits(string num, int k) {
        if (k >= num.size()) return "0";
        
        string stack;
        int remain = num.size() - k;
        
        for (char digit : num) {
            while (k > 0 && !stack.empty() && stack.back() > digit) {
                stack.pop_back();
                k--;
            }
            stack.push_back(digit);
        }
        
        stack = stack.substr(0, remain);
        
        // 去除前导零
        size_t first_nonzero = stack.find_first_not_of('0');
        if (first_nonzero == string::npos) return "0";
        return stack.substr(first_nonzero);
    }
};
```

### 复杂度分析
- **时间复杂度：** O(n)，每个数字最多入栈和出栈一次
- **空间复杂度：** O(n)，栈的空间

---

*专题 7 补充题目共 23 道，涵盖回溯去重、DP+回溯、各类贪心策略。*
