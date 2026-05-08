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

## 38. 多数元素 ⭐⭐

**LeetCode 169 | Easy | 摩尔投票**

### 题目描述

给定一个大小为 n 的数组 `nums`，返回其中的多数元素。多数元素是指在数组中出现次数大于 ⌊ n/2 ⌋ 的元素。

题目数据保证一定存在多数元素。

**示例**：
```
输入: nums = [3,2,3]
输出: 3

输入: nums = [2,2,1,1,1,2,2]
输出: 2
```

### 思路分析

**方法一：哈希表计数**
- 统计每个元素出现次数，返回超过 n/2 的元素
- 时间 O(n)，空间 O(n)

**方法二：摩尔投票算法（最优）**
- 维护一个候选者 `candidate` 和计数器 `count`
- 遍历数组：如果 `count == 0`，将当前元素设为候选者；如果当前元素等于候选者，`count++`，否则 `count--`
- 核心思想：多数元素的数量超过其他所有元素之和，所以最终候选者一定是多数元素
- 时间 O(n)，空间 O(1)
- ✅ 面试标准答案

### 代码实现

**Python**：
```python
def majorityElement(nums: list[int]) -> int:
    candidate = None
    count = 0
    for num in nums:
        if count == 0:
            candidate = num
        count += 1 if num == candidate else -1
    return candidate
```

**Java**：
```java
public int majorityElement(int[] nums) {
    int candidate = 0, count = 0;
    for (int num : nums) {
        if (count == 0) {
            candidate = num;
        }
        count += (num == candidate) ? 1 : -1;
    }
    return candidate;
}
```

**C++**：
```cpp
int majorityElement(vector<int>& nums) {
    int candidate = 0, count = 0;
    for (int num : nums) {
        if (count == 0) {
            candidate = num;
        }
        count += (num == candidate) ? 1 : -1;
    }
    return candidate;
}
```

### 复杂度
- 时间：O(n) — 一次遍历
- 空间：O(1) — 仅两个变量

### 面试追问
1. 如果存在多个众数（出现次数 > n/3）？→ 扩展摩尔投票，维护两个候选者
2. 如果数据不能保证一定存在多数元素？→ 第二次遍历验证候选者的出现次数

---

## 39. 缺失的第一个正数 ⭐⭐⭐

**LeetCode 41 | Hard | 桶排序/哈希**

### 题目描述

给你一个未排序的整数数组 `nums`，请你找出其中没有出现的最小的正整数。

请你实现时间复杂度为 O(n) 并且只使用常数级别额外空间的解决方案。

**示例**：
```
输入: nums = [1,2,0]
输出: 3

输入: nums = [3,4,-1,1]
输出: 2

输入: nums = [7,8,9,11,12]
输出: 1
```

### 思路分析

**核心观察**：长度为 n 的数组，缺失的第一个正数一定在 [1, n+1] 范围内。

**方法：原地哈希（桶排序思想）**
- 将每个正数 x 放到索引 x-1 的位置上（即 nums[x-1] = x）
- 遍历数组，如果 nums[i] != i+1，则 i+1 就是答案
- 如果全部匹配，答案是 n+1
- 关键：交换时确保目标位置的值正确，避免死循环
- 时间 O(n)，空间 O(1)

### 代码实现

**Python**：
```python
def firstMissingPositive(nums: list[int]) -> int:
    n = len(nums)
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            nums[nums[i] - 1], nums[i] = nums[i], nums[nums[i] - 1]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

**Java**：
```java
public int firstMissingPositive(int[] nums) {
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int temp = nums[nums[i] - 1];
            nums[nums[i] - 1] = nums[i];
            nums[i] = temp;
        }
    }
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) {
            return i + 1;
        }
    }
    return n + 1;
}
```

**C++**：
```cpp
int firstMissingPositive(vector<int>& nums) {
    int n = nums.size();
    for (int i = 0; i < n; i++) {
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            swap(nums[nums[i] - 1], nums[i]);
        }
    }
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) {
            return i + 1;
        }
    }
    return n + 1;
}
```

### 复杂度
- 时间：O(n) — 每个元素最多被交换一次到正确位置
- 空间：O(1) — 原地修改

### 面试追问
1. 如果不要求 O(1) 空间？→ 用哈希表或布尔数组标记
2. 为什么 while 条件需要 `nums[nums[i]-1] != nums[i]`？→ 防止相同元素导致死循环

---

## 40. 最长连续序列 ⭐⭐⭐

**LeetCode 128 | Medium | 哈希**

### 题目描述

给定一个未排序的整数数组 `nums`，找出数字连续的最长序列（不要求序列元素在原数组中连续）的长度。

请你设计并实现时间复杂度为 O(n) 的算法解决此问题。

**示例**：
```
输入: nums = [100,4,200,1,3,2]
输出: 4
解释: 最长数字连续序列是 [1, 2, 3, 4]，长度为 4。

输入: nums = [0,3,7,2,5,8,4,6,0,1]
输出: 9
```

### 思路分析

**方法：哈希集合 + 智能搜索**
- 将所有数字放入哈希集合，实现 O(1) 查找
- 对于每个数字 x，只有当 x-1 不在集合中时，才从 x 开始向后搜索连续序列
- 这样每个数字最多被访问两次（一次作为起点检查，一次作为序列成员）
- 时间 O(n)，空间 O(n)

**关键优化**：只从序列的起点（即 x-1 不存在）开始搜索，避免重复计算。

### 代码实现

**Python**：
```python
def longestConsecutive(nums: list[int]) -> int:
    num_set = set(nums)
    max_len = 0
    for num in num_set:
        if num - 1 not in num_set:
            current = num
            length = 1
            while current + 1 in num_set:
                current += 1
                length += 1
            max_len = max(max_len, length)
    return max_len
```

**Java**：
```java
public int longestConsecutive(int[] nums) {
    Set<Integer> numSet = new HashSet<>();
    for (int num : nums) {
        numSet.add(num);
    }
    int maxLen = 0;
    for (int num : numSet) {
        if (!numSet.contains(num - 1)) {
            int current = num;
            int length = 1;
            while (numSet.contains(current + 1)) {
                current++;
                length++;
            }
            maxLen = Math.max(maxLen, length);
        }
    }
    return maxLen;
}
```

**C++**：
```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> numSet(nums.begin(), nums.end());
    int maxLen = 0;
    for (int num : numSet) {
        if (numSet.find(num - 1) == numSet.end()) {
            int current = num;
            int length = 1;
            while (numSet.count(current + 1)) {
                current++;
                length++;
            }
            maxLen = max(maxLen, length);
        }
    }
    return maxLen;
}
```

### 复杂度
- 时间：O(n) — 每个元素最多被访问两次
- 空间：O(n) — 哈希集合存储

### 面试追问
1. 如果允许 O(n log n) 时间？→ 先排序再找最长连续段
2. 如何返回最长序列的具体元素？→ 记录最长序列的起点和长度

---

## 41. 旋转数组 ⭐⭐

**LeetCode 189 | Medium | 数组**

### 题目描述

给定一个整数数组 `nums`，将数组中的元素向右轮转 k 个位置，其中 k 是非负数。

**示例**：
```
输入: nums = [1,2,3,4,5,6,7], k = 3
输出: [5,6,7,1,2,3,7]

输入: nums = [-1,-107,3,99], k = 2
输出: [3,99,-1,-107]
```

### 思路分析

**方法一：额外数组**
- 创建新数组，将每个元素放到 `(i + k) % n` 的位置
- 时间 O(n)，空间 O(n)

**方法二：三次翻转（最优）**
- 整体翻转数组
- 翻转前 k 个元素
- 翻转后 n-k 个元素
- 例如：`[1,2,3,4,5,6,7]` k=3
  - 整体翻转 → `[7,6,5,4,3,2,1]`
  - 前3个翻转 → `[5,6,7,4,3,2,1]`
  - 后4个翻转 → `[5,6,7,1,2,3,4]` ✅
- 时间 O(n)，空间 O(1)
- ✅ 面试标准答案

**方法三：环状替换**
- 每个元素直接放到目标位置，用临时变量保存被覆盖的值
- 注意处理 gcd(n,k) > 1 的情况

### 代码实现

**Python**：
```python
def rotate(nums: list[int], k: int) -> None:
    n = len(nums)
    k %= n
    nums.reverse()
    nums[:k] = reversed(nums[:k])
    nums[k:] = reversed(nums[k:])
```

**Java**：
```java
public void rotate(int[] nums, int k) {
    int n = nums.length;
    k %= n;
    reverse(nums, 0, n - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, n - 1);
}

private void reverse(int[] nums, int start, int end) {
    while (start < end) {
        int temp = nums[start];
        nums[start] = nums[end];
        nums[end] = temp;
        start++;
        end--;
    }
}
```

**C++**：
```cpp
void rotate(vector<int>& nums, int k) {
    int n = nums.size();
    k %= n;
    reverse(nums.begin(), nums.end());
    reverse(nums.begin(), nums.begin() + k);
    reverse(nums.begin() + k, nums.end());
}
```

### 复杂度
- 时间：O(n) — 三次翻转共 n 次交换
- 空间：O(1) — 原地修改

### 面试追问
1. k 可能大于 n 怎么办？→ 先取模 `k %= n`
2. 环状替换如何实现？→ 从索引 0 开始，依次将元素放到目标位置，遇到已访问的起点时换下一个起点

---

## 42. 存在重复元素 ⭐⭐

**LeetCode 217 | Easy | 哈希/排序**

### 题目描述

给你一个整数数组 `nums`。如果任一值在数组中出现至少两次，返回 `true`；如果数组中每个元素互不相同，返回 `false`。

**示例**：
```
输入: nums = [1,2,3,1]
输出: true

输入: nums = [1,2,3,4]
输出: false

输入: nums = [1,1,1,3,3,4,3,2,4,2]
输出: true
```

### 思路分析

**方法一：哈希集合（最优）**
- 遍历数组，检查元素是否已在集合中
- 存在 → 返回 true；不存在 → 加入集合
- 时间 O(n)，空间 O(n)
- ✅ 面试推荐

**方法二：排序**
- 先排序，然后检查相邻元素是否相等
- 时间 O(n log n)，空间 O(1) 或 O(n)（取决于排序实现）

### 代码实现

**Python**：
```python
def containsDuplicate(nums: list[int]) -> bool:
    return len(nums) != len(set(nums))
```

**Java**：
```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int num : nums) {
        if (!seen.add(num)) {
            return true;
        }
    }
    return false;
}
```

**C++**：
```cpp
bool containsDuplicate(vector<int>& nums) {
    unordered_set<int> seen;
    for (int num : nums) {
        if (!seen.insert(num).second) {
            return true;
        }
    }
    return false;
}
```

### 复杂度
- 时间：O(n) — 一次遍历
- 空间：O(n) — 哈希集合

### 面试追问
1. 如果数组很大但内存有限？→ 先排序（外部排序），然后检查相邻元素
2. Python 一行解法 `len(set(nums)) != len(nums)` 的底层原理？→ set 去重，比较长度

---

## 43. Contains Duplicate II ⭐⭐

**LeetCode 219 | Easy | 滑动窗口**

### 题目描述

给你一个整数数组 `nums` 和一个整数 `k`，判断是否存在两个不同的索引 `i` 和 `j`，满足 `nums[i] == nums[j]` 且 `abs(i - j) <= k`。如果存在，返回 `true`；否则，返回 `false`。

**示例**：
```
输入: nums = [1,2,3,1], k = 3
输出: true

输入: nums = [1,0,1,1], k = 1
输出: true

输入: nums = [1,2,3,1,2,3], k = 2
输出: false
```

### 思路分析

**方法：滑动窗口 + 哈希集合**
- 维护一个大小为 k 的滑动窗口
- 遍历数组，检查当前元素是否在窗口集合中
- 如果存在 → 返回 true
- 将当前元素加入窗口，如果窗口大小超过 k，移除最左边的元素
- 时间 O(n)，空间 O(min(n, k))

### 代码实现

**Python**：
```python
def containsNearbyDuplicate(nums: list[int], k: int) -> bool:
    window = set()
    for i, num in enumerate(nums):
        if num in window:
            return True
        window.add(num)
        if len(window) > k:
            window.remove(nums[i - k])
    return False
```

**Java**：
```java
public boolean containsNearbyDuplicate(int[] nums, int k) {
    Set<Integer> window = new HashSet<>();
    for (int i = 0; i < nums.length; i++) {
        if (!window.add(nums[i])) {
            return true;
        }
        if (window.size() > k) {
            window.remove(nums[i - k]);
        }
    }
    return false;
}
```

**C++**：
```cpp
bool containsNearbyDuplicate(vector<int>& nums, int k) {
    unordered_set<int> window;
    for (int i = 0; i < nums.size(); i++) {
        if (!window.insert(nums[i]).second) {
            return true;
        }
        if (window.size() > k) {
            window.erase(nums[i - k]);
        }
    }
    return false;
}
```

### 复杂度
- 时间：O(n) — 一次遍历
- 空间：O(min(n, k)) — 滑动窗口最多 k 个元素

### 面试追问
1. 如果 k 很大（接近 n）？→ 退化为问题 42，用哈希表记录上次出现位置
2. 如何同时满足 abs(i-j) <= k 和 abs(nums[i]-nums[j]) <= t？→ 桶排序思想（Contains Duplicate III）

---

## 44. 最长公共前缀（Trie 树版本）⭐⭐

**LeetCode 14 | Easy | 字符串 | Trie**

### 题目描述

编写一个函数来查找字符串数组中的最长公共前缀。如果不存在公共前缀，返回空字符串 ""。

**示例**：
```
输入: strs = ["flower", "flow", "flight"]
输出: "fl"

输入: strs = ["dog", "racecar", "car"]
输出: ""
```

### 思路分析

**方法一：逐字符比较（已有，见问题 2）**
- 以第一个字符串为基准逐位比较
- 时间 O(S)，空间 O(1)，S 为所有字符总数

**方法二：排序法**
- 排序后只需比较首尾两个字符串
- 时间 O(n log n * m)，m 为字符串最大长度

**方法三：Trie 树（进阶）**
- 将所有字符串插入 Trie 树
- 从根节点开始，只要当前节点只有一个子节点且不是单词结尾，就继续向下
- 路径上的字符即为最长公共前缀
- 适合多次查询的场景
- 时间 O(S)，空间 O(S)

### 代码实现（Trie 版本）

**Python**：
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.count = 0

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
            node.count += 1

def longestCommonPrefix(strs: list[str]) -> str:
    if not strs:
        return ""
    trie = Trie()
    for s in strs:
        trie.insert(s)
    node = trie.root
    result = []
    while len(node.children) == 1 and node.count == len(strs):
        ch = next(iter(node.children))
        result.append(ch)
        node = node.children[ch]
    return "".join(result)
```

**Java**：
```java
class TrieNode {
    Map<Character, TrieNode> children = new HashMap<>();
    int count = 0;
}

public String longestCommonPrefix(String[] strs) {
    if (strs == null || strs.length == 0) return "";
    TrieNode root = new TrieNode();
    for (String s : strs) {
        TrieNode node = root;
        for (char c : s.toCharArray()) {
            node.children.putIfAbsent(c, new TrieNode());
            node = node.children.get(c);
            node.count++;
        }
    }
    StringBuilder sb = new StringBuilder();
    TrieNode node = root;
    while (node.children.size() == 1 && node.count == strs.length) {
        char c = node.children.keySet().iterator().next();
        sb.append(c);
        node = node.children.get(c);
    }
    return sb.toString();
}
```

**C++**：
```cpp
struct TrieNode {
    unordered_map<char, TrieNode*> children;
    int count = 0;
};

string longestCommonPrefix(vector<string>& strs) {
    if (strs.empty()) return "";
    TrieNode* root = new TrieNode();
    for (const string& s : strs) {
        TrieNode* node = root;
        for (char c : s) {
            if (!node->children.count(c)) {
                node->children[c] = new TrieNode();
            }
            node = node->children[c];
            node->count++;
        }
    }
    string result;
    TrieNode* node = root;
    while (node->children.size() == 1 && node->count == strs.size()) {
        auto it = node->children.begin();
        result += it->first;
        node = it->second;
    }
    return result;
}
```

### 复杂度
- 时间：O(S) — S 为所有字符总数（建树 + 遍历）
- 空间：O(S) — Trie 树节点存储

### 面试追问
1. Trie 方法相比逐字符比较有什么优势？→ 适合多次查询、支持前缀搜索扩展
2. 如果字符串数量极大但公共前缀很短？→ 逐字符比较更省空间

---

## 45. 字符串中的第一个唯一字符 ⭐⭐

**LeetCode 387 | Easy | 哈希**

### 题目描述

给定一个字符串 `s`，找到它的第一个不重复的字符，并返回它的索引。如果不存在，返回 -1。

**示例**：
```
输入: s = "leetcode"
输出: 0

输入: s = "loveleetcode"
输出: 2

输入: s = "aabb"
输出: -1
```

### 思路分析

**方法：两次遍历 + 哈希表/数组计数**
- 第一次遍历：统计每个字符的出现次数
- 第二次遍历：找到第一个次数为 1 的字符，返回其索引
- 由于只包含小写字母，可以用长度为 26 的数组代替哈希表，更高效
- 时间 O(n)，空间 O(1)（26 个字符的常数空间）

### 代码实现

**Python**：
```python
def firstUniqChar(s: str) -> int:
    from collections import Counter
    count = Counter(s)
    for i, ch in enumerate(s):
        if count[ch] == 1:
            return i
    return -1
```

**Java**：
```java
public int firstUniqChar(String s) {
    int[] count = new int[26];
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
    }
    for (int i = 0; i < s.length(); i++) {
        if (count[s.charAt(i) - 'a'] == 1) {
            return i;
        }
    }
    return -1;
}
```

**C++**：
```cpp
int firstUniqChar(string s) {
    int count[26] = {0};
    for (char c : s) {
        count[c - 'a']++;
    }
    for (int i = 0; i < s.size(); i++) {
        if (count[s[i] - 'a'] == 1) {
            return i;
        }
    }
    return -1;
}
```

### 复杂度
- 时间：O(n) — 两次遍历
- 空间：O(1) — 26 个字符的计数数组

### 面试追问
1. 如果字符集扩展到 Unicode？→ 改用哈希表
2. 能否只遍历一次？→ 用有序哈希表（Python OrderedDict）记录字符和首次出现位置

---

## 46. 反转字符串 ⭐⭐

**LeetCode 344 | Easy | 双指针**

### 题目描述

编写一个函数，其作用是将输入的字符串反转过来。输入字符串以字符数组 `s` 的形式给出。

你必须原地修改输入数组、使用 O(1) 的额外空间解决这一问题。

**示例**：
```
输入: s = ["h","e","l","l","o"]
输出: ["o","l","l","e","h"]

输入: s = ["H","a","n","n","a","h"]
输出: ["h","a","n","n","a","H"]
```

### 思路分析

**方法：双指针**
- 左指针指向开头，右指针指向末尾
- 交换两个指针指向的字符，然后左指针右移、右指针左移
- 直到两个指针相遇
- 时间 O(n)，空间 O(1)
- ✅ 面试标准答案

### 代码实现

**Python**：
```python
def reverseString(s: list[str]) -> None:
    left, right = 0, len(s) - 1
    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1
```

**Java**：
```java
public void reverseString(char[] s) {
    int left = 0, right = s.length - 1;
    while (left < right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}
```

**C++**：
```cpp
void reverseString(vector<char>& s) {
    int left = 0, right = s.size() - 1;
    while (left < right) {
        swap(s[left], s[right]);
        left++;
        right--;
    }
}
```

### 复杂度
- 时间：O(n) — n/2 次交换
- 空间：O(1) — 原地修改

### 面试追问
1. Python 中 `s[::-1]` 是否满足要求？→ 不满足，创建了新的数组
2. 如果字符串以链表形式存储？→ 递归反转或迭代反转链表

---

## 47. 反转字符串中的单词 III ⭐⭐

**LeetCode 557 | Easy | 字符串**

### 题目描述

给定一个字符串 `s`，你需要反转字符串中每个单词的字符顺序，同时仍保留空格和单词的初始顺序。

**示例**：
```
输入: s = "Let's take LeetCode contest"
输出: "s'teL ekat edoCteeL tsetnoc"

输入: s = "God Ding"
输出: "doG gniD"
```

### 思路分析

**方法一： split + 反转（简洁）**
- 按空格分割字符串
- 反转每个单词
- 用空格重新拼接
- 时间 O(n)，空间 O(n)

**方法二：双指针（原地）**
- 用双指针定位每个单词的起止位置
- 对每个单词内部使用双指针反转
- 时间 O(n)，空间 O(1)（字符数组级别）

### 代码实现

**Python**：
```python
def reverseWords(s: str) -> str:
    return " ".join(word[::-1] for word in s.split())
```

**Java**：
```java
public String reverseWords(String s) {
    String[] words = s.split(" ");
    StringBuilder result = new StringBuilder();
    for (int i = 0; i < words.length; i++) {
        if (i > 0) result.append(" ");
        result.append(new StringBuilder(words[i]).reverse());
    }
    return result.toString();
}
```

**C++**：
```cpp
string reverseWords(string s) {
    int start = 0;
    for (int i = 0; i <= s.size(); i++) {
        if (i == s.size() || s[i] == ' ') {
            reverse(s.begin() + start, s.begin() + i);
            start = i + 1;
        }
    }
    return s;
}
```

### 复杂度
- 时间：O(n) — 每个字符访问常数次
- 空间：O(n) — 存储结果（Python/Java）；O(1)（C++ 原地）

### 面试追问
1. 如果字符串中有多个连续空格？→ 需要保留原始空格（不能用 split）
2. 如何在不使用内置 reverse 的情况下实现？→ 双指针逐字符交换

---

## 48. 字符串转换整数 (atoi) ⭐⭐⭐

**LeetCode 8 | Medium | 模拟**

### 题目描述

请你来实现一个 `myAtoi(string s)` 函数，使其能将字符串转换成一个 32 位有符号整数。

算法步骤：
1. 读入字符串并丢弃无用的前导空格
2. 检查下一个字符为 `'+'` 还是 `'-'`，读取该字符（如果有）。确定最终结果的符号
3. 读入下一个字符，直到到达下一个非数字字符或到达输入的结尾
4. 将前面步骤读入的这些数字转换为整数
5. 如果整数超过 32 位有符号整数范围 [−2³¹, 2³¹ − 1]，需要截断这个整数

**示例**：
```
输入: s = "42"
输出: 42

输入: s = "   -42"
输出: -42

输入: s = "4193 with words"
输出: 4193

输入: s = "words and 987"
输出: 0
```

### 思路分析

**方法：状态机模拟**
- 按步骤依次处理：跳过空格 → 判断符号 → 读取数字 → 处理溢出
- 溢出判断：在累加前检查 `result > (INT_MAX - digit) / 10`
- 非数字字符直接停止
- 时间 O(n)，空间 O(1)

### 代码实现

**Python**：
```python
def myAtoi(s: str) -> int:
    s = s.lstrip()
    if not s:
        return 0
    sign = 1
    i = 0
    if s[0] in '+-':
        sign = -1 if s[0] == '-' else 1
        i = 1
    result = 0
    while i < len(s) and s[i].isdigit():
        digit = int(s[i])
        # 溢出检查
        if result > (2**31 - 1 - digit) // 10:
            return 2**31 - 1 if sign == 1 else -2**31
        result = result * 10 + digit
        i += 1
    return sign * result
```

**Java**：
```java
public int myAtoi(String s) {
    s = s.trim();
    if (s.isEmpty()) return 0;
    int i = 0, sign = 1, n = s.length();
    long result = 0;
    if (s.charAt(0) == '+' || s.charAt(0) == '-') {
        sign = (s.charAt(0) == '-') ? -1 : 1;
        i++;
    }
    while (i < n && Character.isDigit(s.charAt(i))) {
        int digit = s.charAt(i) - '0';
        result = result * 10 + digit;
        if (sign == 1 && result > Integer.MAX_VALUE) return Integer.MAX_VALUE;
        if (sign == -1 && -result < Integer.MIN_VALUE) return Integer.MIN_VALUE;
        i++;
    }
    return (int) (sign * result);
}
```

**C++**：
```cpp
int myAtoi(string s) {
    int i = 0, n = s.size(), sign = 1;
    long result = 0;
    while (i < n && s[i] == ' ') i++;
    if (i < n && (s[i] == '+' || s[i] == '-')) {
        sign = (s[i] == '-') ? -1 : 1;
        i++;
    }
    while (i < n && isdigit(s[i])) {
        result = result * 10 + (s[i] - '0');
        if (sign == 1 && result > INT_MAX) return INT_MAX;
        if (sign == -1 && -result < INT_MIN) return INT_MIN;
        i++;
    }
    return sign * result;
}
```

### 复杂度
- 时间：O(n) — 一次遍历
- 空间：O(1) — 常数变量

### 面试追问
1. 如何处理溢出？→ 用 long 暂存，或在累加前预判
2. 如果输入包含浮点数格式？→ 遇到小数点停止
3. 状态机有几种状态？→ 4 种：初始/空格 → 符号 → 数字 → 结束

---

## 49. 字符串压缩 ⭐⭐

**LeetCode 面试题 01.06 | Easy | 字符串**

### 题目描述

字符串压缩。利用字符重复出现的次数，实现基本的字符串压缩功能。例如，字符串 `aabcccccaaa` 会变为 `a2b1c5a3`。若"压缩"后的字符串没有变短，则返回原先的字符串。

**示例**：
```
输入: "aabcccccaaa"
输出: "a2b1c5a3"

输入: "abbccd"
输出: "abbccd"
解释: "abbccd" 压缩后为 "a1b2c2d1"，比原字符串长度更长。
```

### 思路分析

**方法：单次遍历计数**
- 遍历字符串，统计连续相同字符的个数
- 遇到不同字符时，将前一个字符和计数追加到结果中
- 最后比较压缩后和原字符串的长度，返回较短的
- 注意：在 Java/C++ 中使用 StringBuilder/StringBuffer 避免频繁字符串拼接
- 时间 O(n)，空间 O(n)

### 代码实现

**Python**：
```python
def compressString(s: str) -> str:
    if not s:
        return ""
    result = []
    count = 1
    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            result.append(s[i - 1] + str(count))
            count = 1
    result.append(s[-1] + str(count))
    compressed = "".join(result)
    return compressed if len(compressed) < len(s) else s
```

**Java**：
```java
public String compressString(String s) {
    if (s == null || s.isEmpty()) return s;
    StringBuilder sb = new StringBuilder();
    int count = 1;
    for (int i = 1; i < s.length(); i++) {
        if (s.charAt(i) == s.charAt(i - 1)) {
            count++;
        } else {
            sb.append(s.charAt(i - 1)).append(count);
            count = 1;
        }
    }
    sb.append(s.charAt(s.length() - 1)).append(count);
    return sb.length() < s.length() ? sb.toString() : s;
}
```

**C++**：
```cpp
string compressString(string s) {
    if (s.empty()) return s;
    string result;
    int count = 1;
    for (int i = 1; i < s.size(); i++) {
        if (s[i] == s[i - 1]) {
            count++;
        } else {
            result += s[i - 1] + to_string(count);
            count = 1;
        }
    }
    result += s.back() + to_string(count);
    return result.size() < s.size() ? result : s;
}
```

### 复杂度
- 时间：O(n) — 一次遍历
- 空间：O(n) — 存储压缩结果

### 面试追问
1. 如果字符重复次数超过 9？→ 正常追加多位数字（如 `a12`）
2. 如果要求原地压缩？→ 使用双指针，但需要处理数字可能比原字符长的情况

---

## 50. 最大子数组（分治版本）⭐⭐

**LeetCode 53 | Easy | 分治**

### 题目描述

给你一个整数数组 `nums`，请你找出一个具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。

**示例**：
```
输入: nums = [-2,1,-3,4,-1,2,1,-5,4]
输出: 6
解释: 连续子数组 [4,-1,2,1] 的和最大，为 6。

输入: nums = [1]
输出: 1
```

### 思路分析

**方法一：Kadane 算法（已有，见原问题）**
- 动态规划思想，维护当前子数组和
- 时间 O(n)，空间 O(1)

**方法二：分治法（进阶）**
- 将数组从中间分为左右两半
- 最大子数组和只可能出现在三个位置：
  1. 完全在左半部分 → 递归求解
  2. 完全在右半部分 → 递归求解
  3. 跨越中点 → 从中点向左/右分别求最大和，然后相加
- 返回三者中的最大值
- 时间 O(n log n)，空间 O(log n)（递归栈）
- 适合并行计算和扩展问题

### 代码实现（分治版本）

**Python**：
```python
def maxSubArray(nums: list[int]) -> int:
    def divide_conquer(left: int, right: int) -> int:
        if left == right:
            return nums[left]
        mid = (left + right) // 2
        # 左半部分最大和
        left_max = divide_conquer(left, mid)
        # 右半部分最大和
        right_max = divide_conquer(mid + 1, right)
        # 跨越中点的最大和
        left_sum = float('-inf')
        current = 0
        for i in range(mid, left - 1, -1):
            current += nums[i]
            left_sum = max(left_sum, current)
        right_sum = float('-inf')
        current = 0
        for i in range(mid + 1, right + 1):
            current += nums[i]
            right_sum = max(right_sum, current)
        cross_max = left_sum + right_sum
        return max(left_max, right_max, cross_max)

    return divide_conquer(0, len(nums) - 1)
```

**Java**：
```java
public int maxSubArray(int[] nums) {
    return divideConquer(nums, 0, nums.length - 1);
}

private int divideConquer(int[] nums, int left, int right) {
    if (left == right) return nums[left];
    int mid = (left + right) / 2;
    int leftMax = divideConquer(nums, left, mid);
    int rightMax = divideConquer(nums, mid + 1, right);
    int leftSum = Integer.MIN_VALUE, sum = 0;
    for (int i = mid; i >= left; i--) {
        sum += nums[i];
        leftSum = Math.max(leftSum, sum);
    }
    int rightSum = Integer.MIN_VALUE;
    sum = 0;
    for (int i = mid + 1; i <= right; i++) {
        sum += nums[i];
        rightSum = Math.max(rightSum, sum);
    }
    int crossMax = leftSum + rightSum;
    return Math.max(crossMax, Math.max(leftMax, rightMax));
}
```

**C++**：
```cpp
int maxSubArray(vector<int>& nums) {
    function<int(int, int)> divideConquer = [&](int left, int right) -> int {
        if (left == right) return nums[left];
        int mid = left + (right - left) / 2;
        int leftMax = divideConquer(left, mid);
        int rightMax = divideConquer(mid + 1, right);
        int leftSum = INT_MIN, sum = 0;
        for (int i = mid; i >= left; i--) {
            sum += nums[i];
            leftSum = max(leftSum, sum);
        }
        int rightSum = INT_MIN;
        sum = 0;
        for (int i = mid + 1; i <= right; i++) {
            sum += nums[i];
            rightSum = max(rightSum, sum);
        }
        int crossMax = leftSum + rightSum;
        return max(crossMax, max(leftMax, rightMax));
    };
    return divideConquer(0, nums.size() - 1);
}
```

### 复杂度
- 时间：O(n log n) — 递归树深度 log n，每层 O(n)
- 空间：O(log n) — 递归调用栈

### 面试追问
1. 分治 vs Kadane，哪个更好？→ Kadane 更优（O(n)），但分治有扩展价值
2. 分治法可以扩展到二维最大子矩阵问题
3. 如何同时返回最大子数组的起止索引？→ 在分治时记录跨越中点的最大和的起止位置

---
