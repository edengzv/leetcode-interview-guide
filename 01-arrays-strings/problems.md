# 专题 1: 数组与字符串

> 面试最高频专题，几乎每轮技术面试必考

---

## 1. 两数之和 ⭐⭐⭐

**LeetCode 1 | Easy | 哈希表**

### 题目描述
给定一个整数数组 `nums` 和一个目标值 `target`，请你在该数组中找出和为目标值的那两个整数，并返回他们的数组下标。

**示例**：
```
输入: nums = [2, 7, 11, 15], target = 9
输出: [0, 1]
解释: nums[0] + nums[1] = 2 + 7 = 9
```

### 思路分析

**方法一：暴力枚举**
- 两层循环，检查每对数字的和
- 时间复杂度 O(n²)，空间复杂度 O(1)
- ❌ 面试不推荐

**方法二：哈希表（最优）**
- 遍历数组，对每个元素 `nums[i]`，检查 `target - nums[i]` 是否已在哈希表中
- 如果存在，直接返回两个下标
- 如果不存在，将当前元素和下标存入哈希表
- 时间复杂度 O(n)，空间复杂度 O(n)
- ✅ 面试标准答案

**关键点**：边查边存，一次遍历即可

### 代码实现

**Python**：
```python
def twoSum(nums: list[int], target: int) -> list[int]:
    hash_map = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in hash_map:
            return [hash_map[complement], i]
        hash_map[num] = i
    return []
```

**Java**：
```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] { map.get(complement), i };
        }
        map.put(nums[i], i);
    }
    return new int[] {};
}
```

**C++**：
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> hash_map;
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (hash_map.count(complement)) {
            return {hash_map[complement], i};
        }
        hash_map[nums[i]] = i;
    }
    return {};
}
```

### 复杂度
- 时间：O(n) — 一次遍历
- 空间：O(n) — 哈希表存储

### 面试追问
1. 如果数组已排序怎么办？→ 双指针 O(n) 时间 O(1) 空间
2. 如果答案不唯一？→ 收集所有符合条件的对
3. 如果数组很大无法全部加载？→ 分块处理 + 哈希表

---

## 2. 最长公共前缀 ⭐⭐

**LeetCode 14 | Easy | 字符串**

### 题目描述
编写一个函数来查找字符串数组中的最长公共前缀。如果不存在公共前缀，返回空字符串 ""。

**示例**：
```
输入: strs = ["flower", "flow", "flight"]
输出: "fl"
```

### 思路分析
- 以第一个字符串为基准，逐字符比较所有字符串的对应位置
- 一旦发现不匹配，立即返回已匹配的前缀
- 也可以先排序，比较首尾两个字符串

### 代码实现

**Python**：
```python
def longestCommonPrefix(strs: list[str]) -> str:
    if not strs: return ""
    for i, c in enumerate(strs[0]):
        for s in strs[1:]:
            if i >= len(s) or s[i] != c:
                return strs[0][:i]
    return strs[0]
```

**Java**：
```java
public String longestCommonPrefix(String[] strs) {
    if (strs == null || strs.length == 0) return "";
    for (int i = 0; i < strs[0].length(); i++) {
        char c = strs[0].charAt(i);
        for (int j = 1; j < strs.length; j++) {
            if (i == strs[j].length() || strs[j].charAt(i) != c)
                return strs[0].substring(0, i);
        }
    }
    return strs[0];
}
```

**C++**：
```cpp
string longestCommonPrefix(vector<string>& strs) {
    if (strs.empty()) return "";
    for (int i = 0; i < strs[0].size(); i++) {
        char c = strs[0][i];
        for (int j = 1; j < strs.size(); j++) {
            if (i == strs[j].size() || strs[j][i] != c)
                return strs[0].substr(0, i);
        }
    }
    return strs[0];
}
```

### 复杂度
- 时间：O(S)，S 为所有字符总数
- 空间：O(1)

---

## 3. 删除排序数组中的重复项 ⭐⭐⭐

**LeetCode 26 | Easy | 双指针**

### 题目描述
给定一个排序数组，在原地删除重复出现的元素，使每个元素只出现一次，返回移除后数组的新长度。

**示例**：
```
输入: nums = [1,1,2]
输出: 2, nums = [1,2,_]
```

### 思路分析
- 快慢双指针：慢指针指向不重复部分的末尾，快指针遍历数组
- 快指针遇到新元素时，慢指针前进一位并赋值
- 关键：因为是排序数组，重复元素必然相邻

### 代码实现

**Python**：
```python
def removeDuplicates(nums: list[int]) -> int:
    if not nums: return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```

**Java**：
```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    int slow = 0;
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

**C++**：
```cpp
int removeDuplicates(vector<int>& nums) {
    if (nums.empty()) return 0;
    int slow = 0;
    for (int fast = 1; fast < nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1) — 原地修改

---

## 4. 移除元素 ⭐⭐

**LeetCode 27 | Easy | 双指针**

### 题目描述
给定数组 `nums` 和值 `val`，原地移除所有等于 `val` 的元素，返回新长度。

### 思路分析
- 快慢双指针：快指针遍历，慢指针只写入不等于 `val` 的元素
- 也可以优化：遇到等于 `val` 的元素时，用数组末尾元素替换（减少赋值次数）

### 代码实现

**Python**：
```python
def removeElement(nums: list[int], val: int) -> int:
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != val:
            nums[slow] = nums[fast]
            slow += 1
    return slow
```

**Java**：
```java
public int removeElement(int[] nums, int val) {
    int slow = 0;
    for (int fast = 0; fast < nums.length; fast++) {
        if (nums[fast] != val) {
            nums[slow++] = nums[fast];
        }
    }
    return slow;
}
```

**C++**：
```cpp
int removeElement(vector<int>& nums, int val) {
    int slow = 0;
    for (int fast = 0; fast < nums.size(); fast++) {
        if (nums[fast] != val) {
            nums[slow++] = nums[fast];
        }
    }
    return slow;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 5. 实现 strStr() ⭐⭐

**LeetCode 28 | Easy | 字符串匹配**

### 题目描述
实现 strStr() 函数，在 haystack 字符串中找出 needle 字符串出现的第一个位置。

### 思路分析
- 朴素匹配：逐位比较，O(m*n)
- KMP 算法：利用 next 数组避免重复比较，O(m+n)
- 面试掌握 KMP 是加分项

### KMP 代码实现

**Python**：
```python
def strStr(haystack: str, needle: str) -> int:
    if not needle: return 0
    m, n = len(haystack), len(needle)
    
    # 构建 next 数组
    next_arr = [0] * n
    j = 0
    for i in range(1, n):
        while j > 0 and needle[i] != needle[j]:
            j = next_arr[j - 1]
        if needle[i] == needle[j]:
            j += 1
        next_arr[i] = j
    
    # KMP 匹配
    j = 0
    for i in range(m):
        while j > 0 and haystack[i] != needle[j]:
            j = next_arr[j - 1]
        if haystack[i] == needle[j]:
            j += 1
        if j == n:
            return i - n + 1
    return -1
```

**Java**：
```java
public int strStr(String haystack, String needle) {
    if (needle.isEmpty()) return 0;
    int m = haystack.length(), n = needle.length();
    int[] next = new int[n];
    for (int i = 1, j = 0; i < n; i++) {
        while (j > 0 && needle.charAt(i) != needle.charAt(j)) j = next[j - 1];
        if (needle.charAt(i) == needle.charAt(j)) j++;
        next[i] = j;
    }
    for (int i = 0, j = 0; i < m; i++) {
        while (j > 0 && haystack.charAt(i) != needle.charAt(j)) j = next[j - 1];
        if (haystack.charAt(i) == needle.charAt(j)) j++;
        if (j == n) return i - n + 1;
    }
    return -1;
}
```

**C++**：
```cpp
int strStr(string haystack, string needle) {
    if (needle.empty()) return 0;
    int m = haystack.size(), n = needle.size();
    vector<int> next(n);
    for (int i = 1, j = 0; i < n; i++) {
        while (j > 0 && needle[i] != needle[j]) j = next[j - 1];
        if (needle[i] == needle[j]) j++;
        next[i] = j;
    }
    for (int i = 0, j = 0; i < m; i++) {
        while (j > 0 && haystack[i] != needle[j]) j = next[j - 1];
        if (haystack[i] == needle[j]) j++;
        if (j == n) return i - n + 1;
    }
    return -1;
}
```

### 复杂度
- 时间：O(m + n)
- 空间：O(n) — next 数组

---

## 6. 字母异位词分组 ⭐⭐⭐

**LeetCode 49 | Medium | 哈希表**

### 题目描述
给定一个字符串数组，将字母异位词组合在一起。

**示例**：
```
输入: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
输出: [["bat"], ["nat", "tan"], ["ate", "eat", "tea"]]
```

### 思路分析
- 字母异位词排序后相同，或用字符计数表示
- 方法一：排序作为 key — O(n * k log k)
- 方法二：字符计数作为 key — O(n * k)
- 方法二更优，面试推荐

### 代码实现

**Python**：
```python
from collections import defaultdict

def groupAnagrams(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)
    for s in strs:
        # 用字符计数作为 key
        count = [0] * 26
        for c in s:
            count[ord(c) - ord('a')] += 1
        groups[tuple(count)].append(s)
    return list(groups.values())
```

**Java**：
```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        int[] count = new int[26];
        for (char c : s.toCharArray()) count[c - 'a']++;
        String key = Arrays.toString(count);
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

**C++**：
```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    map<vector<int>, vector<string>> groups;
    for (string& s : strs) {
        vector<int> count(26, 0);
        for (char c : s) count[c - 'a']++;
        groups[count].push_back(s);
    }
    vector<vector<string>> result;
    for (auto& p : groups) result.push_back(p.second);
    return result;
}
```

### 复杂度
- 时间：O(n * k)，n 为字符串数量，k 为最大字符串长度
- 空间：O(n * k) — 存储结果

---

## 7. 最后一个单词的长度 ⭐

**LeetCode 58 | Easy | 字符串**

### 题目描述
给定一个字符串，包含大小写字母和空格，返回最后一个单词的长度。

### 思路分析
- 从后往前遍历，跳过末尾空格，然后统计单词长度
- 注意处理末尾有空格的情况

### 代码实现

**Python**：
```python
def lengthOfLastWord(s: str) -> int:
    i, length = len(s) - 1, 0
    while i >= 0 and s[i] == ' ':
        i -= 1
    while i >= 0 and s[i] != ' ':
        length += 1
        i -= 1
    return length
```

**Java**：
```java
public int lengthOfLastWord(String s) {
    int i = s.length() - 1, length = 0;
    while (i >= 0 && s.charAt(i) == ' ') i--;
    while (i >= 0 && s.charAt(i) != ' ') {
        length++;
        i--;
    }
    return length;
}
```

**C++**：
```cpp
int lengthOfLastWord(string s) {
    int i = s.size() - 1, length = 0;
    while (i >= 0 && s[i] == ' ') i--;
    while (i >= 0 && s[i] != ' ') {
        length++;
        i--;
    }
    return length;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 8. 加一 ⭐⭐

**LeetCode 66 | Easy | 数组模拟**

### 题目描述
给定一个由整数组成的非空数组，表示一个非负整数，在该数的基础上加一。

### 思路分析
- 从后往前遍历，遇到 9 就进位
- 如果最高位也进位了，需要在数组前面插入 1
- 关键：只有 9 需要进位，其他数字直接 +1 即可

### 代码实现

**Python**：
```python
def plusOne(digits: list[int]) -> list[int]:
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] != 9:
            digits[i] += 1
            return digits
        digits[i] = 0
    return [1] + digits
```

**Java**：
```java
public int[] plusOne(int[] digits) {
    for (int i = digits.length - 1; i >= 0; i--) {
        if (digits[i] != 9) {
            digits[i]++;
            return digits;
        }
        digits[i] = 0;
    }
    int[] result = new int[digits.length + 1];
    result[0] = 1;
    return result;
}
```

**C++**：
```cpp
vector<int> plusOne(vector<int>& digits) {
    for (int i = digits.size() - 1; i >= 0; i--) {
        if (digits[i] != 9) {
            digits[i]++;
            return digits;
        }
        digits[i] = 0;
    }
    digits.insert(digits.begin(), 1);
    return digits;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1) 或 O(n)（需要进位时）

---

## 9. 合并两个有序数组 ⭐⭐⭐

**LeetCode 88 | Easy | 双指针**

### 题目描述
给定两个有序整数数组 nums1 和 nums2，将 nums2 合并到 nums1 中，使 nums1 成为一个有序数组。

### 思路分析
- 从后往前合并，避免覆盖 nums1 的有效元素
- 双指针分别指向两个数组的末尾，取较大者放到 nums1 末尾
- 关键：逆序填充，不需要额外空间

### 代码实现

**Python**：
```python
def merge(nums1: list[int], m: int, nums2: list[int], n: int) -> None:
    i, j, k = m - 1, n - 1, m + n - 1
    while i >= 0 and j >= 0:
        if nums1[i] > nums2[j]:
            nums1[k] = nums1[i]
            i -= 1
        else:
            nums1[k] = nums2[j]
            j -= 1
        k -= 1
    while j >= 0:
        nums1[k] = nums2[j]
        j -= 1
        k -= 1
```

**Java**：
```java
public void merge(int[] nums1, int m, int[] nums2, int n) {
    int i = m - 1, j = n - 1, k = m + n - 1;
    while (i >= 0 && j >= 0) {
        nums1[k--] = nums1[i--] > nums2[j--] ? nums1[i + 1] : nums2[j + 1];
    }
    while (j >= 0) {
        nums1[k--] = nums2[j--];
    }
}
```

**C++**：
```cpp
void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
    int i = m - 1, j = n - 1, k = m + n - 1;
    while (i >= 0 && j >= 0) {
        nums1[k--] = nums1[i] > nums2[j] ? nums1[i--] : nums2[j--];
    }
    while (j >= 0) {
        nums1[k--] = nums2[j--];
    }
}
```

### 复杂度
- 时间：O(m + n)
- 空间：O(1)

---

## 10. 验证回文串 ⭐⭐⭐

**LeetCode 125 | Easy | 双指针**

### 题目描述
给定一个字符串，验证它是否是回文串，只考虑字母和数字字符，忽略大小写。

### 思路分析
- 双指针从两端向中间移动
- 跳过非字母数字字符
- 比较时统一转为小写

### 代码实现

**Python**：
```python
def isPalindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

**Java**：
```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
        if (Character.toLowerCase(s.charAt(left++)) != Character.toLowerCase(s.charAt(right--)))
            return false;
    }
    return true;
}
```

**C++**：
```cpp
bool isPalindrome(string s) {
    int left = 0, right = s.size() - 1;
    while (left < right) {
        while (left < right && !isalnum(s[left])) left++;
        while (left < right && !isalnum(s[right])) right--;
        if (tolower(s[left++]) != tolower(s[right--])) return false;
    }
    return true;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 11. 翻转字符串里的单词 ⭐⭐

**LeetCode 151 | Medium | 字符串**

### 题目描述
给定一个字符串，逐个翻转字符串中的每个单词。单词由非空格字符组成，单词间可能有多个空格。

### 思路分析
- 去除多余空格 → 整体反转 → 逐个单词反转
- 或者：从后往前遍历，提取每个单词

### 代码实现

**Python**：
```python
def reverseWords(s: str) -> str:
    return " ".join(s.split()[::-1])
```

**Java**：
```java
public String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]).append(i > 0 ? " " : "");
    }
    return sb.toString();
}
```

**C++**：
```cpp
string reverseWords(string s) {
    reverse(s.begin(), s.end());
    int n = s.size(), i = 0, j = 0;
    while (i < n) {
        while (i < n && s[i] == ' ') i++;
        if (i == n) break;
        int end = i;
        while (end < n && s[end] != ' ') end++;
        reverse(s.begin() + i, s.begin() + end);
        while (i < end) s[j++] = s[i++];
        s[j++] = ' ';
    }
    s.resize(j - 1);
    return s;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(n)（Python split 会创建新数组）

---

## 12. 有效的字母异位词 ⭐⭐

**LeetCode 242 | Easy | 哈希表**

### 题目描述
给定两个字符串 s 和 t，判断 t 是否是 s 的字母异位词。

### 代码实现

**Python**：
```python
def isAnagram(s: str, t: str) -> bool:
    if len(s) != len(t): return False
    count = [0] * 26
    for i in range(len(s)):
        count[ord(s[i]) - ord('a')] += 1
        count[ord(t[i]) - ord('a')] -= 1
    return all(c == 0 for c in count)
```

**Java**：
```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
```

**C++**：
```cpp
bool isAnagram(string s, string t) {
    if (s.size() != t.size()) return false;
    int count[26] = {0};
    for (int i = 0; i < s.size(); i++) {
        count[s[i] - 'a']++;
        count[t[i] - 'a']--;
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1) — 固定 26 个字母

---

## 13. 无重复字符的最长子串 ⭐⭐⭐

**LeetCode 3 | Medium | 滑动窗口**

### 题目描述
给定一个字符串，找出不含重复字符的最长子串的长度。

**示例**：
```
输入: "abcabcbb"
输出: 3
解释: 无重复字符的最长子串是 "abc"
```

### 思路分析
- 滑动窗口 + 哈希表记录字符最后出现的位置
- 右指针不断扩展窗口，遇到重复字符时左指针跳到重复字符上次出现位置的下一位
- 关键：左指针只向右移动，不会回退

### 代码实现

**Python**：
```python
def lengthOfLongestSubstring(s: str) -> int:
    char_index = {}
    left = max_len = 0
    for right, c in enumerate(s):
        if c in char_index and char_index[c] >= left:
            left = char_index[c] + 1
        char_index[c] = right
        max_len = max(max_len, right - left + 1)
    return max_len
```

**Java**：
```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> map = new HashMap<>();
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (map.containsKey(c) && map.get(c) >= left) {
            left = map.get(c) + 1;
        }
        map.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

**C++**：
```cpp
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> charIndex;
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.size(); right++) {
        if (charIndex.count(s[right]) && charIndex[s[right]] >= left) {
            left = charIndex[s[right]] + 1;
        }
        charIndex[s[right]] = right;
        maxLen = max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(min(n, m))，m 为字符集大小

### 面试追问
1. 如果要求返回最长子串本身？→ 记录起始位置
2. 如果允许最多 k 个重复字符？→ 扩展滑动窗口条件

---

## 14. 最长回文子串 ⭐⭐⭐

**LeetCode 5 | Medium | 中心扩展**

### 题目描述
给定一个字符串 s，找到其中最长的回文子串。

**示例**：
```
输入: "babad"
输出: "bab" 或 "aba"
```

### 思路分析
- **中心扩展法**：每个位置（或两个位置之间）作为中心，向两边扩展
- 回文中心可能是 1 个字符（奇数长度）或 2 个字符（偶数长度）
- 共 2n-1 个中心，每个中心最多扩展 n 次
- Manacher 算法可以 O(n)，但面试不常要求

### 代码实现

**Python**：
```python
def longestPalindrome(s: str) -> str:
    if not s: return ""
    
    def expand_around_center(left: int, right: int) -> str:
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return s[left + 1:right]
    
    result = ""
    for i in range(len(s)):
        # 奇数长度
        s1 = expand_around_center(i, i)
        # 偶数长度
        s2 = expand_around_center(i, i + 1)
        # 取较长的
        longer = s1 if len(s1) > len(s2) else s2
        if len(longer) > len(result):
            result = longer
    return result
```

**Java**：
```java
public String longestPalindrome(String s) {
    if (s == null || s.isEmpty()) return "";
    int start = 0, end = 0;
    for (int i = 0; i < s.length(); i++) {
        int len1 = expand(s, i, i);
        int len2 = expand(s, i, i + 1);
        int len = Math.max(len1, len2);
        if (len > end - start) {
            start = i - (len - 1) / 2;
            end = i + len / 2;
        }
    }
    return s.substring(start, end + 1);
}

private int expand(String s, int left, int right) {
    while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
        left--;
        right++;
    }
    return right - left - 1;
}
```

**C++**：
```cpp
string longestPalindrome(string s) {
    int start = 0, maxLen = 0;
    for (int i = 0; i < s.size(); i++) {
        // 奇数长度
        int l = i, r = i;
        while (l >= 0 && r < s.size() && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; }
        // 偶数长度
        l = i; r = i + 1;
        while (l >= 0 && r < s.size() && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > maxLen) { maxLen = r - l - 1; start = l + 1; }
    }
    return s.substr(start, maxLen);
}
```

### 复杂度
- 时间：O(n²)
- 空间：O(1)

---

## 15. 盛最多水的容器 ⭐⭐⭐

**LeetCode 11 | Medium | 双指针**

### 题目描述
给定 n 个非负整数 a1, a2, ..., an，每个数代表坐标中的一个点 (i, ai)。找出两条线，使得它们与 x 轴形成的容器能容纳最多的水。

### 思路分析
- 双指针从两端开始，面积 = 宽度 × 较短的板
- 关键：移动较短的板才可能获得更大面积
- 为什么移动短板？因为面积由短板决定，移动长板面积只会减小

### 代码实现

**Python**：
```python
def maxArea(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    max_area = 0
    while left < right:
        area = (right - left) * min(height[left], height[right])
        max_area = max(max_area, area)
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return max_area
```

**Java**：
```java
public int maxArea(int[] height) {
    int left = 0, right = height.length - 1, maxArea = 0;
    while (left < right) {
        int area = (right - left) * Math.min(height[left], height[right]);
        maxArea = Math.max(maxArea, area);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxArea;
}
```

**C++**：
```cpp
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1, maxArea = 0;
    while (left < right) {
        int area = (right - left) * min(height[left], height[right]);
        maxArea = max(maxArea, area);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxArea;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 16. 三数之和 ⭐⭐⭐

**LeetCode 15 | Medium | 双指针**

### 题目描述
给定一个包含 n 个整数的数组 nums，判断 nums 中是否存在三个元素 a, b, c，使得 a + b + c = 0。找出所有不重复的三元组。

### 思路分析
- 排序 + 固定一个数 + 双指针找另外两个数
- 关键：去重！固定数和双指针都需要跳过重复值
- 时间复杂度 O(n²)

### 代码实现

**Python**：
```python
def threeSum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []
    for i in range(len(nums) - 2):
        # 去重：跳过相同的固定数
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        # 优化：如果最小值都大于0，后面不可能有解
        if nums[i] > 0:
            break
        left, right = i + 1, len(nums) - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if s == 0:
                result.append([nums[i], nums[left], nums[right]])
                # 去重
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1
                left += 1
                right -= 1
            elif s < 0:
                left += 1
            else:
                right -= 1
    return result
```

**Java**：
```java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        if (nums[i] > 0) break;
        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left + 1]) left++;
                while (left < right && nums[right] == nums[right - 1]) right--;
                left++;
                right--;
            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    return result;
}
```

**C++**：
```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    for (int i = 0; i < nums.size() - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        if (nums[i] > 0) break;
        int left = i + 1, right = nums.size() - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.push_back({nums[i], nums[left], nums[right]});
                while (left < right && nums[left] == nums[left + 1]) left++;
                while (left < right && nums[right] == nums[right - 1]) right--;
                left++;
                right--;
            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    return result;
}
```

### 复杂度
- 时间：O(n²)
- 空间：O(1)（不计结果存储）

### 面试追问
1. 扩展到 n 数之和？→ 递归 + 剪枝
2. 如果允许重复的三元组？→ 去掉去重逻辑

---

## 17. 旋转图像 ⭐⭐⭐

**LeetCode 48 | Medium | 矩阵**

### 题目描述
给定一个 n × n 的二维矩阵表示一个图像，将图像顺时针旋转 90 度。必须在原地旋转。

### 思路分析
- 方法：先转置（沿主对角线翻转），再水平翻转
- 或者：从外向内逐层旋转，每层四个角同时旋转
- 转置 + 翻转 更容易实现

### 代码实现

**Python**：
```python
def rotate(matrix: list[list[int]]) -> None:
    n = len(matrix)
    # 转置
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    # 水平翻转
    for i in range(n):
        matrix[i].reverse()
```

**Java**：
```java
public void rotate(int[][] matrix) {
    int n = matrix.length;
    // 转置
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int temp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = temp;
        }
    }
    // 水平翻转
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n / 2; j++) {
            int temp = matrix[i][j];
            matrix[i][j] = matrix[i][n - 1 - j];
            matrix[i][n - 1 - j] = temp;
        }
    }
}
```

**C++**：
```cpp
void rotate(vector<vector<int>>& matrix) {
    int n = matrix.size();
    // 转置
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            swap(matrix[i][j], matrix[j][i]);
    // 水平翻转
    for (int i = 0; i < n; i++)
        reverse(matrix[i].begin(), matrix[i].end());
}
```

### 复杂度
- 时间：O(n²)
- 空间：O(1)

---

## 18. 螺旋矩阵 ⭐⭐⭐

**LeetCode 54 | Medium | 矩阵**

### 题目描述
给定一个 m × n 的矩阵，按照顺时针螺旋顺序返回所有元素。

### 思路分析
- 设定上下左右四个边界，按右→下→左→上的顺序遍历
- 每遍历完一条边，对应边界收缩
- 关键：注意边界条件和遍历方向的切换

### 代码实现

**Python**：
```python
def spiralOrder(matrix: list[list[int]]) -> list[int]:
    if not matrix: return []
    result = []
    top, bottom, left, right = 0, len(matrix) - 1, 0, len(matrix[0]) - 1
    
    while top <= bottom and left <= right:
        # 从左到右
        for i in range(left, right + 1):
            result.append(matrix[top][i])
        top += 1
        # 从上到下
        for i in range(top, bottom + 1):
            result.append(matrix[i][right])
        right -= 1
        # 从右到左
        if top <= bottom:
            for i in range(right, left - 1, -1):
                result.append(matrix[bottom][i])
            bottom -= 1
        # 从下到上
        if left <= right:
            for i in range(bottom, top - 1, -1):
                result.append(matrix[i][left])
            left += 1
    return result
```

**Java**：
```java
public List<Integer> spiralOrder(int[][] matrix) {
    List<Integer> result = new ArrayList<>();
    if (matrix.length == 0) return result;
    int top = 0, bottom = matrix.length - 1;
    int left = 0, right = matrix[0].length - 1;
    
    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; i++) result.add(matrix[top][i]);
        top++;
        for (int i = top; i <= bottom; i++) result.add(matrix[i][right]);
        right--;
        if (top <= bottom) {
            for (int i = right; i >= left; i--) result.add(matrix[bottom][i]);
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom; i >= top; i--) result.add(matrix[i][left]);
            left++;
        }
    }
    return result;
}
```

**C++**：
```cpp
vector<int> spiralOrder(vector<vector<int>>& matrix) {
    vector<int> result;
    if (matrix.empty()) return result;
    int top = 0, bottom = matrix.size() - 1;
    int left = 0, right = matrix[0].size() - 1;
    
    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; i++) result.push_back(matrix[top][i]);
        top++;
        for (int i = top; i <= bottom; i++) result.push_back(matrix[i][right]);
        right--;
        if (top <= bottom) {
            for (int i = right; i >= left; i--) result.push_back(matrix[bottom][i]);
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom; i >= top; i--) result.push_back(matrix[i][left]);
            left++;
        }
    }
    return result;
}
```

### 复杂度
- 时间：O(m × n)
- 空间：O(1)（不计结果）

---

## 19. 跳跃游戏 ⭐⭐⭐

**LeetCode 55 | Medium | 贪心**

### 题目描述
给定一个非负整数数组，你最初位于数组的第一个位置。数组中的每个元素代表你在该位置可以跳跃的最大长度。判断你是否能够到达最后一个位置。

### 思路分析
- 维护一个变量 `max_reach`，表示当前能到达的最远位置
- 遍历数组，不断更新 `max_reach`
- 如果 `max_reach >= 最后一个位置`，返回 true
- 如果遍历到某个位置 `i > max_reach`，说明无法到达，返回 false

### 代码实现

**Python**：
```python
def canJump(nums: list[int]) -> bool:
    max_reach = 0
    for i in range(len(nums)):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + nums[i])
        if max_reach >= len(nums) - 1:
            return True
    return True
```

**Java**：
```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + nums[i]);
        if (maxReach >= nums.length - 1) return true;
    }
    return true;
}
```

**C++**：
```cpp
bool canJump(vector<int>& nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (i > maxReach) return false;
        maxReach = max(maxReach, i + nums[i]);
        if (maxReach >= nums.size() - 1) return true;
    }
    return true;
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 20. 合并区间 ⭐⭐⭐

**LeetCode 56 | Medium | 排序**

### 题目描述
给出一个区间的集合，请合并所有重叠的区间。

**示例**：
```
输入: [[1,3],[2,6],[8,10],[15,18]]
输出: [[1,6],[8,10],[15,18]]
```

### 思路分析
- 先按区间起点排序
- 遍历区间，如果当前区间与前一个区间重叠，合并它们
- 重叠条件：`当前区间.start <= 前一个区间.end`

### 代码实现

**Python**：
```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    if not intervals: return []
    intervals.sort(key=lambda x: x[0])
    result = [intervals[0]]
    
    for current in intervals[1:]:
        last = result[-1]
        if current[0] <= last[1]:  # 重叠
            last[1] = max(last[1], current[1])
        else:
            result.append(current)
    return result
```

**Java**：
```java
public int[][] merge(int[][] intervals) {
    if (intervals.length == 0) return new int[0][0];
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> result = new ArrayList<>();
    result.add(intervals[0]);
    
    for (int i = 1; i < intervals.length; i++) {
        int[] last = result.get(result.size() - 1);
        if (intervals[i][0] <= last[1]) {
            last[1] = Math.max(last[1], intervals[i][1]);
        } else {
            result.add(intervals[i]);
        }
    }
    return result.toArray(new int[result.size()][]);
}
```

**C++**：
```cpp
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    if (intervals.empty()) return {};
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> result = {intervals[0]};
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] <= result.back()[1]) {
            result.back()[1] = max(result.back()[1], intervals[i][1]);
        } else {
            result.push_back(intervals[i]);
        }
    }
    return result;
}
```

### 复杂度
- 时间：O(n log n) — 排序
- 空间：O(n) — 结果存储

---

## 21. 最小覆盖子串 ⭐⭐⭐

**LeetCode 76 | Hard | 滑动窗口**

### 题目描述
给定字符串 s 和 t，找到 s 中包含 t 所有字符的最小子串。

**示例**：
```
输入: s = "ADOBECODEBANC", t = "ABC"
输出: "BANC"
```

### 思路分析
- 滑动窗口 + 字符计数
- 右指针扩展窗口直到包含所有字符
- 左指针收缩窗口直到不再包含所有字符
- 记录最小窗口

### 代码实现

**Python**：
```python
def minWindow(s: str, t: str) -> str:
    from collections import Counter
    need = Counter(t)
    missing = len(t)
    left = start = 0
    min_len = float('inf')
    
    for right, c in enumerate(s):
        if need[c] > 0:
            missing -= 1
        need[c] -= 1
        
        if missing == 0:
            # 收缩窗口
            while left <= right and need[s[left]] < 0:
                need[s[left]] += 1
                left += 1
            # 更新最小窗口
            if right - left + 1 < min_len:
                min_len = right - left + 1
                start = left
            # 左指针右移，继续寻找
            need[s[left]] += 1
            missing += 1
            left += 1
    
    return s[start:start + min_len] if min_len != float('inf') else ""
```

**Java**：
```java
public String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length(), left = 0, start = 0, minLen = Integer.MAX_VALUE;
    
    for (int right = 0; right < s.length(); right++) {
        if (need[s.charAt(right)] > 0) missing--;
        need[s.charAt(right)]--;
        
        if (missing == 0) {
            while (left <= right && need[s.charAt(left)] < 0) {
                need[s.charAt(left)]++;
                left++;
            }
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                start = left;
            }
            need[s.charAt(left)]++;
            missing++;
            left++;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
}
```

**C++**：
```cpp
string minWindow(string s, string t) {
    int need[128] = {0};
    for (char c : t) need[c]++;
    int missing = t.size(), left = 0, start = 0, minLen = INT_MAX;
    
    for (int right = 0; right < s.size(); right++) {
        if (need[s[right]] > 0) missing--;
        need[s[right]]--;
        
        if (missing == 0) {
            while (left <= right && need[s[left]] < 0) {
                need[s[left]]++;
                left++;
            }
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                start = left;
            }
            need[s[left]]++;
            missing++;
            left++;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(start, minLen);
}
```

### 复杂度
- 时间：O(n) — 每个字符最多被访问两次
- 空间：O(1) — 字符集大小固定

---

## 22. 接雨水 ⭐⭐⭐

**LeetCode 42 | Hard | 单调栈**

### 题目描述
给定 n 个非负整数表示每个宽度为 1 的柱子的高度，计算按此排列的柱子，下雨之后能接多少雨水。

### 思路分析
- **方法一：单调栈** — 维护一个递减栈，遇到高于栈顶的元素时，计算凹槽能接的水
- **方法二：双指针** — 左右两端向中间，维护左右最大高度
- **方法三：动态规划** — 预处理每个位置的左右最大高度
- 面试推荐单调栈或双指针

### 代码实现（单调栈）

**Python**：
```python
def trap(height: list[int]) -> int:
    stack, water = [], 0
    for i, h in enumerate(height):
        while stack and h > height[stack[-1]]:
            top = stack.pop()
            if not stack:
                break
            distance = i - stack[-1] - 1
            bounded_height = min(h, height[stack[-1]]) - height[top]
            water += distance * bounded_height
        stack.append(i)
    return water
```

**双指针版本**：
```python
def trap(height: list[int]) -> int:
    if not height: return 0
    left, right = 0, len(height) - 1
    left_max, right_max = 0, 0
    water = 0
    while left < right:
        if height[left] < height[right]:
            if height[left] >= left_max:
                left_max = height[left]
            else:
                water += left_max - height[left]
            left += 1
        else:
            if height[right] >= right_max:
                right_max = height[right]
            else:
                water += right_max - height[right]
            right -= 1
    return water
```

### 复杂度
- 时间：O(n)
- 空间：O(1)（双指针）或 O(n)（单调栈）

---

## 23. 编辑距离 ⭐⭐⭐

**LeetCode 72 | Hard | DP**

### 题目描述
给定两个单词 word1 和 word2，计算将 word1 转换成 word2 所使用的最少操作数。允许三种操作：插入、删除、替换。

### 思路分析
- 经典 DP：`dp[i][j]` 表示 word1 前 i 个字符变成 word2 前 j 个字符的最少操作数
- 状态转移：
  - 如果 `word1[i-1] == word2[j-1]`：`dp[i][j] = dp[i-1][j-1]`
  - 否则：`dp[i][j] = min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1`
    - 删除、插入、替换

### 代码实现

**Python**：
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
                dp[i][j] = min(dp[i - 1][j],      # 删除
                              dp[i][j - 1],      # 插入
                              dp[i - 1][j - 1]) + 1  # 替换
    return dp[m][n]
```

**Java**：
```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = Math.min(Math.min(dp[i - 1][j], dp[i][j - 1]), dp[i - 1][j - 1]) + 1;
            }
        }
    }
    return dp[m][n];
}
```

**C++**：
```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]}) + 1;
            }
        }
    }
    return dp[m][n];
}
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)，可优化到 O(min(m, n))

---

## 24. 寻找两个正序数组的中位数 ⭐⭐⭐

**LeetCode 4 | Hard | 二分**

### 题目描述
给定两个大小分别为 m 和 n 的正序数组 nums1 和 nums2，找出这两个正序数组的中位数。要求时间复杂度 O(log(m+n))。

### 思路分析
- 二分查找：在较短的数组上进行二分，找到合适的分割点
- 分割条件：左半部分元素个数 = 右半部分，且左半部分最大值 ≤ 右半部分最小值
- 关键：通过分割点直接计算中位数，不需要合并数组

### 代码实现

**Python**：
```python
def findMedianSortedArrays(nums1: list[int], nums2: list[int]) -> float:
    # 确保 nums1 是较短的数组
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    
    m, n = len(nums1), len(nums2)
    left, right = 0, m
    
    while left <= right:
        # nums1 的分割点
        i = (left + right) // 2
        # nums2 的分割点
        j = (m + n + 1) // 2 - i
        
        # 边界值
        max_left1 = nums1[i - 1] if i > 0 else float('-inf')
        min_right1 = nums1[i] if i < m else float('inf')
        max_left2 = nums2[j - 1] if j > 0 else float('-inf')
        min_right2 = nums2[j] if j < n else float('inf')
        
        if max_left1 <= min_right2 and max_left2 <= min_right1:
            # 找到正确分割
            if (m + n) % 2 == 1:
                return float(max(max_left1, max_left2))
            else:
                return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2.0
        elif max_left1 > min_right2:
            right = i - 1
        else:
            left = i + 1
    return 0.0
```

### 复杂度
- 时间：O(log(min(m, n)))
- 空间：O(1)

---

## 25. 最长有效括号 ⭐⭐⭐

**LeetCode 32 | Hard | DP/栈**

### 题目描述
给定一个只包含 '(' 和 ')' 的字符串，找出最长有效（格式正确且连续）括号子串的长度。

### 思路分析
- **DP 方法**：`dp[i]` 表示以 i 结尾的最长有效括号长度
- 如果 `s[i] == ')'` 且 `s[i-1] == '('`：`dp[i] = dp[i-2] + 2`
- 如果 `s[i] == ')'` 且 `s[i-1] == ')'` 且 `s[i-dp[i-1]-1] == '('`：`dp[i] = dp[i-1] + dp[i-dp[i-1]-2] + 2`

### 代码实现

**Python**：
```python
def longestValidParentheses(s: str) -> int:
    dp = [0] * len(s)
    max_len = 0
    for i in range(1, len(s)):
        if s[i] == ')':
            if s[i - 1] == '(':
                dp[i] = (dp[i - 2] if i >= 2 else 0) + 2
            elif i - dp[i - 1] > 0 and s[i - dp[i - 1] - 1] == '(':
                dp[i] = dp[i - 1] + (dp[i - dp[i - 1] - 2] if i - dp[i - 1] >= 2 else 0) + 2
            max_len = max(max_len, dp[i])
    return max_len
```

### 复杂度
- 时间：O(n)
- 空间：O(n)

---

## 26. 最接近的三数之和 ⭐⭐

**LeetCode 16 | Medium | 双指针**

### 题目描述
给定一个包括 n 个整数的数组 nums 和 一个目标值 target。找出 nums 中的三个整数，使得它们的和与 target 最接近。返回这三个数的和。

### 思路分析
- 排序 + 固定一个数 + 双指针
- 每次计算三数之和，更新最接近的值
- 根据和与 target 的大小关系移动指针

### 代码实现

**Python**：
```python
def threeSumClosest(nums: list[int], target: int) -> int:
    nums.sort()
    closest = float('inf')
    
    for i in range(len(nums) - 2):
        left, right = i + 1, len(nums) - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if abs(s - target) < abs(closest - target):
                closest = s
            if s < target:
                left += 1
            elif s > target:
                right -= 1
            else:
                return target  # 精确匹配
    return closest
```

**Java**：
```java
public int threeSumClosest(int[] nums, int target) {
    Arrays.sort(nums);
    int closest = nums[0] + nums[1] + nums[2];
    for (int i = 0; i < nums.length - 2; i++) {
        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (Math.abs(sum - target) < Math.abs(closest - target)) {
                closest = sum;
            }
            if (sum < target) left++;
            else if (sum > target) right--;
            else return sum;
        }
    }
    return closest;
}
```

**C++**：
```cpp
int threeSumClosest(vector<int>& nums, int target) {
    sort(nums.begin(), nums.end());
    int closest = nums[0] + nums[1] + nums[2];
    for (int i = 0; i < nums.size() - 2; i++) {
        int left = i + 1, right = nums.size() - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (abs(sum - target) < abs(closest - target)) {
                closest = sum;
            }
            if (sum < target) left++;
            else if (sum > target) right--;
            else return sum;
        }
    }
    return closest;
}
```

### 复杂度
- 时间：O(n²)
- 空间：O(1)

---

## 27. 四数之和 ⭐⭐

**LeetCode 18 | Medium | 双指针**

### 题目描述
给定一个包含 n 个整数的数组 nums 和一个目标值 target，判断 nums 中是否存在四个元素 a, b, c, d，使得 a + b + c + d = target。找出所有不重复的四元组。

### 思路分析
- 排序 + 固定两个数 + 双指针
- 和三数之和类似，多一层循环
- 注意去重和剪枝优化

### 代码实现

**Python**：
```python
def fourSum(nums: list[int], target: int) -> list[list[int]]:
    nums.sort()
    result = []
    n = len(nums)
    
    for i in range(n - 3):
        # 去重
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        # 剪枝
        if nums[i] + nums[i+1] + nums[i+2] + nums[i+3] > target:
            break
        if nums[i] + nums[n-3] + nums[n-2] + nums[n-1] < target:
            continue
        
        for j in range(i + 1, n - 2):
            if j > i + 1 and nums[j] == nums[j - 1]:
                continue
            if nums[i] + nums[j] + nums[j+1] + nums[j+2] > target:
                break
            if nums[i] + nums[j] + nums[n-2] + nums[n-1] < target:
                continue
            
            left, right = j + 1, n - 1
            while left < right:
                s = nums[i] + nums[j] + nums[left] + nums[right]
                if s == target:
                    result.append([nums[i], nums[j], nums[left], nums[right]])
                    while left < right and nums[left] == nums[left + 1]:
                        left += 1
                    while left < right and nums[right] == nums[right - 1]:
                        right -= 1
                    left += 1
                    right -= 1
                elif s < target:
                    left += 1
                else:
                    right -= 1
    return result
```

### 复杂度
- 时间：O(n³)
- 空间：O(1)

---

## 28. 下一个排列 ⭐⭐⭐

**LeetCode 31 | Medium | 数组**

### 题目描述
实现下一个排列，将数字重新排列成字典序中更大的下一个排列。如果不存在更大的排列，则重新排列为最小的排列（升序）。

### 思路分析
1. 从后往前找第一个下降的位置 i（nums[i] < nums[i+1]）
2. 从后往前找第一个大于 nums[i] 的位置 j
3. 交换 nums[i] 和 nums[j]
4. 反转 i+1 到末尾的部分

### 代码实现

**Python**：
```python
def nextPermutation(nums: list[int]) -> None:
    n = len(nums)
    # 1. 找第一个下降的位置
    i = n - 2
    while i >= 0 and nums[i] >= nums[i + 1]:
        i -= 1
    
    if i >= 0:
        # 2. 找第一个大于 nums[i] 的位置
        j = n - 1
        while nums[j] <= nums[i]:
            j -= 1
        # 3. 交换
        nums[i], nums[j] = nums[j], nums[i]
    
    # 4. 反转 i+1 到末尾
    left, right = i + 1, n - 1
    while left < right:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1
```

**Java**：
```java
public void nextPermutation(int[] nums) {
    int n = nums.length;
    int i = n - 2;
    while (i >= 0 && nums[i] >= nums[i + 1]) i--;
    
    if (i >= 0) {
        int j = n - 1;
        while (nums[j] <= nums[i]) j--;
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
    
    int left = i + 1, right = n - 1;
    while (left < right) {
        int temp = nums[left];
        nums[left] = nums[right];
        nums[right] = temp;
        left++;
        right--;
    }
}
```

**C++**：
```cpp
void nextPermutation(vector<int>& nums) {
    int n = nums.size();
    int i = n - 2;
    while (i >= 0 && nums[i] >= nums[i + 1]) i--;
    
    if (i >= 0) {
        int j = n - 1;
        while (nums[j] <= nums[i]) j--;
        swap(nums[i], nums[j]);
    }
    
    reverse(nums.begin() + i + 1, nums.end());
}
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 29. 外观数列 ⭐

**LeetCode 38 | Medium | 字符串**

### 题目描述
外观数列是一个整数序列，其中每一项都是对前一项的描述。1, 11, 21, 1211, 111221, ...

### 思路分析
- 递归/迭代生成
- 对前一项进行"计数+数字"的描述

### 代码实现

**Python**：
```python
def countAndSay(n: int) -> str:
    def say(s: str) -> str:
        result = []
        i = 0
        while i < len(s):
            count = 1
            while i + 1 < len(s) and s[i] == s[i + 1]:
                count += 1
                i += 1
            result.append(str(count) + s[i])
            i += 1
        return ''.join(result)
    
    result = "1"
    for _ in range(n - 1):
        result = say(result)
    return result
```

### 复杂度
- 时间：O(n × m)，m 为字符串平均长度
- 空间：O(m)

---

## 30. 组合总和 II ⭐⭐

**LeetCode 40 | Medium | 回溯**

### 题目描述
给定一个数组 candidates 和一个目标数 target，找出所有可以使数字和为 target 的组合。candidates 中的每个数字在每个组合中只能使用一次。

### 思路分析
- 回溯 + 排序去重
- 同一层跳过相同数字

### 代码实现

**Python**：
```python
def combinationSum2(candidates: list[int], target: int) -> list[list[int]]:
    candidates.sort()
    result = []
    
    def backtrack(start, path, remaining):
        if remaining == 0:
            result.append(path[:])
            return
        for i in range(start, len(candidates)):
            # 去重：同一层跳过相同数字
            if i > start and candidates[i] == candidates[i - 1]:
                continue
            if candidates[i] > remaining:
                break
            path.append(candidates[i])
            backtrack(i + 1, path, remaining - candidates[i])
            path.pop()
    
    backtrack(0, [], target)
    return result
```

### 复杂度
- 时间：O(2^n)
- 空间：O(n) — 递归栈

---

## 31. 字符串相乘 ⭐⭐

**LeetCode 43 | Medium | 大数模拟**

### 题目描述
给定两个以字符串形式表示的非负整数 num1 和 num2，返回它们的乘积。

### 思路分析
- 模拟竖式乘法
- num1[i] × num2[j] 的结果放在 result[i+j+1] 位置
- 进位加到 result[i+j]

### 代码实现

**Python**：
```python
def multiply(num1: str, num2: str) -> str:
    if num1 == "0" or num2 == "0":
        return "0"
    
    m, n = len(num1), len(num2)
    result = [0] * (m + n)
    
    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            mul = int(num1[i]) * int(num2[j])
            p1, p2 = i + j, i + j + 1
            total = mul + result[p2]
            result[p2] = total % 10
            result[p1] += total // 10
    
    # 转字符串，跳过前导0
    result_str = ''.join(map(str, result)).lstrip('0')
    return result_str if result_str else "0"
```

**Java**：
```java
public String multiply(String num1, String num2) {
    if (num1.equals("0") || num2.equals("0")) return "0";
    int m = num1.length(), n = num2.length();
    int[] result = new int[m + n];
    
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            int mul = (num1.charAt(i) - '0') * (num2.charAt(j) - '0');
            int p1 = i + j, p2 = i + j + 1;
            int total = mul + result[p2];
            result[p2] = total % 10;
            result[p1] += total / 10;
        }
    }
    
    StringBuilder sb = new StringBuilder();
    for (int num : result) {
        if (!(sb.length() == 0 && num == 0)) {
            sb.append(num);
        }
    }
    return sb.length() == 0 ? "0" : sb.toString();
}
```

**C++**：
```cpp
string multiply(string num1, string num2) {
    if (num1 == "0" || num2 == "0") return "0";
    int m = num1.size(), n = num2.size();
    vector<int> result(m + n, 0);
    
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            int mul = (num1[i] - '0') * (num2[j] - '0');
            int p1 = i + j, p2 = i + j + 1;
            int total = mul + result[p2];
            result[p2] = total % 10;
            result[p1] += total / 10;
        }
    }
    
    string result_str;
    for (int num : result) {
        if (!(result_str.empty() && num == 0)) {
            result_str += to_string(num);
        }
    }
    return result_str.empty() ? "0" : result_str;
}
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m + n)

---

## 32. 矩阵置零 ⭐⭐

**LeetCode 73 | Medium | 矩阵**

### 题目描述
给定一个 m × n 的矩阵，如果一个元素为 0，则将其所在行和列的所有元素都设为 0。使用原地算法。

### 思路分析
- 用第一行和第一列作为标记数组
- 先用两个变量记录第一行和第一列是否需要置零
- 然后遍历剩余部分，遇到 0 就在对应第一行/列标记

### 代码实现

**Python**：
```python
def setZeroes(matrix: list[list[int]]) -> None:
    m, n = len(matrix), len(matrix[0])
    first_row_has_zero = any(matrix[0][j] == 0 for j in range(n))
    first_col_has_zero = any(matrix[i][0] == 0 for i in range(m))
    
    # 用第一行和第一列标记
    for i in range(1, m):
        for j in range(1, n):
            if matrix[i][j] == 0:
                matrix[i][0] = 0
                matrix[0][j] = 0
    
    # 根据标记置零
    for i in range(1, m):
        for j in range(1, n):
            if matrix[i][0] == 0 or matrix[0][j] == 0:
                matrix[i][j] = 0
    
    # 处理第一行
    if first_row_has_zero:
        for j in range(n):
            matrix[0][j] = 0
    
    # 处理第一列
    if first_col_has_zero:
        for i in range(m):
            matrix[i][0] = 0
```

### 复杂度
- 时间：O(m × n)
- 空间：O(1)

---

## 33. 正则表达式匹配 ⭐⭐⭐

**LeetCode 10 | Hard | DP**

### 题目描述
实现支持 '.' 和 '*' 的正则表达式匹配。'.' 匹配任意单个字符，'*' 匹配零个或多个前面的元素。

### 思路分析
- dp[i][j] 表示 s 前 i 个字符和 p 前 j 个字符是否匹配
- 如果 p[j-1] == '*'：匹配 0 次 dp[i][j-2] 或匹配多次（s[i-1]==p[j-2] 且 dp[i-1][j]）

### 代码实现

**Python**：
```python
def isMatch(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    
    # 初始化第一行（s 为空）
    for j in range(2, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '*':
                # 匹配 0 次
                dp[i][j] = dp[i][j - 2]
                # 匹配多次
                if p[j - 2] == '.' or p[j - 2] == s[i - 1]:
                    dp[i][j] = dp[i][j] or dp[i - 1][j]
            else:
                if p[j - 1] == '.' or p[j - 1] == s[i - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
    
    return dp[m][n]
```

**Java**：
```java
public boolean isMatch(String s, String p) {
    int m = s.length(), n = p.length();
    boolean[][] dp = new boolean[m + 1][n + 1];
    dp[0][0] = true;
    
    for (int j = 2; j <= n; j++) {
        if (p.charAt(j - 1) == '*') {
            dp[0][j] = dp[0][j - 2];
        }
    }
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (p.charAt(j - 1) == '*') {
                dp[i][j] = dp[i][j - 2];
                if (p.charAt(j - 2) == '.' || p.charAt(j - 2) == s.charAt(i - 1)) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j];
                }
            } else {
                if (p.charAt(j - 1) == '.' || p.charAt(j - 1) == s.charAt(i - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }
    }
    return dp[m][n];
}
```

**C++**：
```cpp
bool isMatch(string s, string p) {
    int m = s.size(), n = p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;
    
    for (int j = 2; j <= n; j++) {
        if (p[j - 1] == '*') dp[0][j] = dp[0][j - 2];
    }
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (p[j - 1] == '*') {
                dp[i][j] = dp[i][j - 2];
                if (p[j - 2] == '.' || p[j - 2] == s[i - 1]) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j];
                }
            } else {
                if (p[j - 1] == '.' || p[j - 1] == s[i - 1]) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }
    }
    return dp[m][n];
}
```

### 复杂度
- 时间：O(m × n)
- 空间：O(m × n)

---

## 34. 解数独 ⭐⭐

**LeetCode 37 | Hard | 回溯**

### 题目描述
编写一个程序，通过填充空格来解决数独问题。

### 思路分析
- 回溯 + 位运算优化
- 用三个数组记录每行、每列、每宫的已用数字

### 代码实现

**Python**：
```python
def solveSudoku(board: list[list[str]]) -> None:
    rows = [0] * 9
    cols = [0] * 9
    boxes = [0] * 9
    
    # 初始化
    for i in range(9):
        for j in range(9):
            if board[i][j] != '.':
                num = int(board[i][j])
                mask = 1 << num
                rows[i] |= mask
                cols[j] |= mask
                boxes[(i // 3) * 3 + j // 3] |= mask
    
    def backtrack(pos: int) -> bool:
        if pos == 81:
            return True
        i, j = pos // 9, pos % 9
        if board[i][j] != '.':
            return backtrack(pos + 1)
        
        box_idx = (i // 3) * 3 + j // 3
        used = rows[i] | cols[j] | boxes[box_idx]
        
        for num in range(1, 10):
            mask = 1 << num
            if not (used & mask):
                board[i][j] = str(num)
                rows[i] |= mask
                cols[j] |= mask
                boxes[box_idx] |= mask
                if backtrack(pos + 1):
                    return True
                board[i][j] = '.'
                rows[i] ^= mask
                cols[j] ^= mask
                boxes[box_idx] ^= mask
        return False
    
    backtrack(0)
```

### 复杂度
- 时间：O(9^m)，m 为空格数
- 空间：O(1) — 固定 9×9

---

## 35. 有效数字 ⭐

**LeetCode 65 | Hard | 状态机**

### 题目描述
验证给定字符串是否是有效数字。

### 思路分析
- 状态机：定义各种状态和转移规则
- 或者：Python 直接用 float() 尝试转换（面试不推荐）

### 代码实现（状态机）

**Python**：
```python
def isNumber(s: str) -> bool:
    # 状态定义：
    # 0: 初始空格
    # 1: 符号
    # 2: 数字（整数部分）
    # 3: 小数点（前面有数字）
    # 4: 小数点（前面无数字）
    # 5: 小数部分数字
    # 6: 指数符号 e/E
    # 7: 指数符号后的符号
    # 8: 指数部分数字
    # 9: 末尾空格
    
    transitions = {
        0: {' ': 0, 's': 1, 'd': 2, '.': 4},
        1: {'d': 2, '.': 4},
        2: {'d': 2, '.': 3, 'e': 6, ' ': 9},
        3: {'d': 5, 'e': 6, ' ': 9},
        4: {'d': 5},
        5: {'d': 5, 'e': 6, ' ': 9},
        6: {'s': 7, 'd': 8},
        7: {'d': 8},
        8: {'d': 8, ' ': 9},
        9: {' ': 9},
    }
    
    state = 0
    for c in s:
        if c.isdigit():
            key = 'd'
        elif c in '+-':
            key = 's'
        elif c in 'eE':
            key = 'e'
        elif c in ' .':
            key = c
        else:
            return False
        
        if key not in transitions[state]:
            return False
        state = transitions[state][key]
    
    return state in (2, 3, 5, 8, 9)
```

### 复杂度
- 时间：O(n)
- 空间：O(1)

---

## 36. 文本左右对齐 ⭐

**LeetCode 68 | Hard | 模拟**

### 题目描述
给定一个单词数组和一个长度 maxWidth，重新排版单词，使其成为每行恰好有 maxWidth 个字符，且左右两端对齐的文本。

### 思路分析
- 贪心：每行尽可能放更多单词
- 计算需要填充的空格数，均匀分配到单词之间
- 最后一行左对齐

### 代码实现

**Python**：
```python
def fullJustify(words: list[str], maxWidth: int) -> list[str]:
    result = []
    i = 0
    n = len(words)
    
    while i < n:
        # 计算一行能放多少单词
        j = i
        line_length = 0
        while j < n and line_length + len(words[j]) + (j - i) <= maxWidth:
            line_length += len(words[j])
            j += 1
        
        # 计算空格数
        num_words = j - i
        num_spaces = maxWidth - line_length
        
        if j == n or num_words == 1:
            # 最后一行或只有一个单词：左对齐
            line = ' '.join(words[i:j])
            line += ' ' * (maxWidth - len(line))
        else:
            # 均匀分配空格
            space_between = num_spaces // (num_words - 1)
            extra_spaces = num_spaces % (num_words - 1)
            
            line = words[i]
            for k in range(1, num_words):
                spaces = space_between + (1 if k <= extra_spaces else 0)
                line += ' ' * spaces + words[i + k]
        
        result.append(line)
        i = j
    
    return result
```

### 复杂度
- 时间：O(N)，N 为所有字符总数
- 空间：O(N) — 结果存储

---

## 37. 扰乱字符串 ⭐

**LeetCode 87 | Hard | DP**

### 题目描述
判断 s2 是否是 s1 的扰乱字符串。

### 思路分析
- 区间DP：dp[i][j][len] 表示 s1[i:i+len] 是否能变换为 s2[j:j+len]
- 枚举分割点，检查两种情况（不交换/交换）

### 代码实现

**Python**：
```python
def isScramble(s1: str, s2: str) -> bool:
    if s1 == s2: return True
    if sorted(s1) != sorted(s2): return False
    
    n = len(s1)
    # dp[i][j][k] 表示 s1[i:i+k] 是否能变换为 s2[j:j+k]
    dp = [[[False] * (n + 1) for _ in range(n)] for _ in range(n)]
    
    # 初始化长度为 1 的情况
    for i in range(n):
        for j in range(n):
            dp[i][j][1] = (s1[i] == s2[j])
    
    # 枚举长度
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            for j in range(n - length + 1):
                for k in range(1, length):
                    # 不交换
                    if dp[i][j][k] and dp[i + k][j + k][length - k]:
                        dp[i][j][length] = True
                        break
                    # 交换
                    if dp[i][j + length - k][k] and dp[i + k][j][length - k]:
                        dp[i][j][length] = True
                        break
    
    return dp[0][0][n]
```

### 复杂度
- 时间：O(n⁴)
- 空间：O(n³)

---

*专题 1 补充完成，共 42 题*
