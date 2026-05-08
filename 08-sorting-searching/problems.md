# 专题 8: 排序与搜索

> 二分查找是面试最高频考点之一

## 📋 题目列表

### 🟢 Easy (8题)
### 🟡 Medium (14题)
### 🔴 Hard (6题)

---

## 二分查找通用模板

### 模板一：寻找目标值
```python
def binary_search(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

### 模板二：寻找左边界
```python
def find_left_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] < target:
            left = mid + 1
        elif nums[mid] > target:
            right = mid - 1
        else:
            right = mid - 1  # 继续向左找
    return left if left < len(nums) and nums[left] == target else -1
```

### 模板三：寻找右边界
```python
def find_right_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] < target:
            left = mid + 1
        elif nums[mid] > target:
            right = mid - 1
        else:
            left = mid + 1  # 继续向右找
    return right if right >= 0 and nums[right] == target else -1
```

---

## 1. 二分查找 ⭐⭐⭐

**LeetCode 704 | Easy**

（使用模板一即可）

---

## 2. 搜索旋转排序数组 ⭐⭐⭐

**LeetCode 33 | Medium**

### 题目描述
整数数组 nums 按升序排列，但在某个未知下标处旋转。搜索目标值，如果存在返回下标，否则返回 -1。

### 思路分析
- 旋转后，至少有一半是有序的
- 判断哪一半有序，再判断目标值是否在该范围内

### 代码实现

```python
def search(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        
        # 左半部分有序
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # 右半部分有序
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
    
    return -1
```

---

## 3. 寻找旋转排序数组中的最小值 ⭐⭐⭐

**LeetCode 153 | Medium**

### 代码实现

```python
def findMin(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < nums[right]:
            right = mid  # 最小值在左半部分（包括 mid）
        else:
            left = mid + 1  # 最小值在右半部分
    return nums[left]
```

---

## 4. 搜索二维矩阵 ⭐⭐⭐

**LeetCode 74 | Medium**

### 题目描述
给定一个每行从左到右递增、每行第一个元素大于上一行最后一个元素的矩阵，搜索目标值。

### 思路分析
- 将二维矩阵视为一维有序数组，直接二分
- 或者：从右上角开始搜索

### 代码实现

**二分法**：
```python
def searchMatrix(matrix: list[list[int]], target: int) -> bool:
    m, n = len(matrix), len(matrix[0])
    left, right = 0, m * n - 1
    
    while left <= right:
        mid = (left + right) // 2
        val = matrix[mid // n][mid % n]
        if val == target:
            return True
        elif val < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return False
```

**右上角搜索法**：
```python
def searchMatrix(matrix: list[list[int]], target: int) -> bool:
    m, n = len(matrix), len(matrix[0])
    i, j = 0, n - 1  # 从右上角开始
    
    while i < m and j >= 0:
        if matrix[i][j] == target:
            return True
        elif matrix[i][j] > target:
            j -= 1  # 当前值太大，向左
        else:
            i += 1  # 当前值太小，向下
    
    return False
```

---

## 5. 快速排序 ⭐⭐

```python
def quicksort(arr: list[int]) -> list[int]:
    if len(arr) <= 1: return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    mid = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quicksort(left) + mid + quicksort(right)
```

**原地排序**：
```python
def quicksort_inplace(arr: list[int], low: int, high: int) -> None:
    if low < high:
        pi = partition(arr, low, high)
        quicksort_inplace(arr, low, pi - 1)
        quicksort_inplace(arr, pi + 1, high)

def partition(arr: list[int], low: int, high: int) -> int:
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] < pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

---

## 6. 归并排序 ⭐⭐

```python
def merge_sort(arr: list[int]) -> list[int]:
    if len(arr) <= 1: return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

---

## 7. 数组中的第 K 个最大元素 ⭐⭐⭐

**LeetCode 215 | Medium | 快速选择**

### 题目描述
在未排序的数组中找到第 k 个最大的元素。

### 思路分析
- **最小堆**：维护大小为 k 的最小堆，O(n log k)
- **快速选择**：类似快排的 partition，平均 O(n)

### 代码实现

**快速选择**：
```python
import random

def findKthLargest(nums: list[int], k: int) -> int:
    def quick_select(left, right, k_smallest):
        if left == right:
            return nums[left]
        
        # 随机选择 pivot
        pivot_idx = random.randint(left, right)
        nums[pivot_idx], nums[right] = nums[right], nums[pivot_idx]
        
        # partition
        pivot = nums[right]
        store_idx = left
        for i in range(left, right):
            if nums[i] < pivot:
                nums[store_idx], nums[i] = nums[i], nums[store_idx]
                store_idx += 1
        nums[store_idx], nums[right] = nums[right], nums[store_idx]
        
        if k_smallest == store_idx:
            return nums[store_idx]
        elif k_smallest < store_idx:
            return quick_select(left, store_idx - 1, k_smallest)
        else:
            return quick_select(store_idx + 1, right, k_smallest)
    
    return quick_select(0, len(nums) - 1, len(nums) - k)
```

**堆方法**：
```python
import heapq

def findKthLargest(nums: list[int], k: int) -> int:
    return heapq.nlargest(k, nums)[-1]
```

---

## 8. 寻找峰值 ⭐⭐

**LeetCode 162 | Medium**

### 题目描述
找到数组中的一个峰值元素，返回其索引。峰值元素大于相邻元素。

### 代码实现

```python
def findPeakElement(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < nums[mid + 1]:
            left = mid + 1  # 峰值在右边
        else:
            right = mid  # 峰值在左边（包括 mid）
    return left
```

---

## 9. 搜索二维矩阵 II ⭐⭐⭐

**LeetCode 240 | Medium | 二分/搜索**

### 题目描述

编写一个高效的算法，在 m × n 矩阵中搜索目标值。矩阵具有以下性质：
- 每行的整数从左到右升序排列
- 每列的整数从上到下升序排列

### 思路分析

- **方法一（最优）**：从右上角（或左下角）开始搜索。若当前值等于目标值，返回 True；若当前值大于目标值，左移一列；若当前值小于目标值，下移一行。时间复杂度 O(m + n)。
- **方法二**：对每一行分别做二分查找。时间复杂度 O(m log n)。

### 代码实现

**Python**：
```python
def searchMatrix(matrix: list[list[int]], target: int) -> bool:
    if not matrix or not matrix[0]:
        return False
    m, n = len(matrix), len(matrix[0])
    i, j = 0, n - 1  # 从右上角开始
    while i < m and j >= 0:
        if matrix[i][j] == target:
            return True
        elif matrix[i][j] > target:
            j -= 1  # 当前值太大，向左
        else:
            i += 1  # 当前值太小，向下
    return False
```

**Java**：
```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        if (matrix == null || matrix.length == 0 || matrix[0].length == 0)
            return false;
        int m = matrix.length, n = matrix[0].length;
        int i = 0, j = n - 1;
        while (i < m && j >= 0) {
            if (matrix[i][j] == target) return true;
            else if (matrix[i][j] > target) j--;
            else i++;
        }
        return false;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        if (matrix.empty() || matrix[0].empty()) return false;
        int m = matrix.size(), n = matrix[0].size();
        int i = 0, j = n - 1;
        while (i < m && j >= 0) {
            if (matrix[i][j] == target) return true;
            else if (matrix[i][j] > target) j--;
            else i++;
        }
        return false;
    }
};
```

### 复杂度分析
- 时间复杂度：O(m + n)，每步排除一行或一列
- 空间复杂度：O(1)

---

## 10. 搜索旋转排序数组 II ⭐⭐⭐

**LeetCode 81 | Medium | 二分**

### 题目描述

已知一个按非降序排列的整数数组 nums，在某个下标处旋转。数组中可能包含重复元素。编写函数判断目标值是否存在。

### 思路分析

- 与 LeetCode 33 类似，但存在重复元素时需要特殊处理
- 当 `nums[left] == nums[mid] == nums[right]` 时，无法判断哪边有序，只能缩小范围
- 其余情况与旋转数组搜索一致

### 代码实现

**Python**：
```python
def search(nums: list[int], target: int) -> bool:
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return True
        # 无法判断哪边有序
        if nums[left] == nums[mid] == nums[right]:
            left += 1
            right -= 1
        elif nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
    return False
```

**Java**：
```java
class Solution {
    public boolean search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) return true;
            if (nums[left] == nums[mid] && nums[mid] == nums[right]) {
                left++;
                right--;
            } else if (nums[left] <= nums[mid]) {
                if (nums[left] <= target && target < nums[mid])
                    right = mid - 1;
                else
                    left = mid + 1;
            } else {
                if (nums[mid] < target && target <= nums[right])
                    left = mid + 1;
                else
                    right = mid - 1;
            }
        }
        return false;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    bool search(vector<int>& nums, int target) {
        int left = 0, right = nums.size() - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) return true;
            if (nums[left] == nums[mid] && nums[mid] == nums[right]) {
                left++;
                right--;
            } else if (nums[left] <= nums[mid]) {
                if (nums[left] <= target && target < nums[mid])
                    right = mid - 1;
                else
                    left = mid + 1;
            } else {
                if (nums[mid] < target && target <= nums[right])
                    left = mid + 1;
                else
                    right = mid - 1;
            }
        }
        return false;
    }
};
```

### 复杂度分析
- 时间复杂度：平均 O(log n)，最坏 O(n)（全相同元素）
- 空间复杂度：O(1)

---

## 11. 寻找旋转排序数组中的最小值 II ⭐⭐⭐

**LeetCode 154 | Hard | 二分**

### 题目描述

已知一个按升序排列的数组在某个未知下标处旋转，数组中可能包含重复元素。找出最小元素。

### 思路分析

- 与 LeetCode 153 类似，但存在重复元素
- 当 `nums[mid] == nums[right]` 时，无法确定最小值在左还是右，只能将 right 减 1
- 其余情况与无重复版本一致

### 代码实现

**Python**：
```python
def findMin(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < nums[right]:
            right = mid
        elif nums[mid] > nums[right]:
            left = mid + 1
        else:
            right -= 1  # 无法判断，缩小范围
    return nums[left]
```

**Java**：
```java
class Solution {
    public int findMin(int[] nums) {
        int left = 0, right = nums.length - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < nums[right]) {
                right = mid;
            } else if (nums[mid] > nums[right]) {
                left = mid + 1;
            } else {
                right--;
            }
        }
        return nums[left];
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int left = 0, right = nums.size() - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < nums[right]) {
                right = mid;
            } else if (nums[mid] > nums[right]) {
                left = mid + 1;
            } else {
                right--;
            }
        }
        return nums[left];
    }
};
```

### 复杂度分析
- 时间复杂度：平均 O(log n)，最坏 O(n)
- 空间复杂度：O(1)

---

## 12. 第一个错误版本 ⭐⭐

**LeetCode 278 | Easy | 二分**

### 题目描述

你是产品经理，正在领导团队开发新产品。共有 n 个版本 [1, 2, ..., n]，从某个版本开始后续都是错误版本。调用 `bool isBadVersion(version)` 判断版本是否错误。找出第一个错误版本。

### 思路分析

- 典型的寻找左边界二分查找
- 如果 mid 是错误版本，答案在 [left, mid] 中
- 如果 mid 不是错误版本，答案在 [mid+1, right] 中

### 代码实现

**Python**：
```python
def firstBadVersion(n: int) -> int:
    left, right = 1, n
    while left < right:
        mid = left + (right - left) // 2
        if isBadVersion(mid):
            right = mid  # mid 可能是第一个错误版本
        else:
            left = mid + 1
    return left
```

**Java**：
```java
public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        int left = 1, right = n;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (isBadVersion(mid)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        return left;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int firstBadVersion(int n) {
        int left = 1, right = n;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (isBadVersion(mid)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        return left;
    }
};
```

### 复杂度分析
- 时间复杂度：O(log n)
- 空间复杂度：O(1)

---

## 13. 寻找峰值 ⭐⭐

**LeetCode 162 | Medium | 二分**

### 题目描述

找到数组中的一个峰值元素，返回其索引。数组可能包含多个峰值，返回任意一个即可。假设 nums[-1] = nums[n] = -∞。

### 思路分析

- 比较 nums[mid] 和 nums[mid+1]：如果 nums[mid] < nums[mid+1]，说明在上升段，峰值在右边；否则在左边
- 每次可以排除一半

### 代码实现

**Python**：
```python
def findPeakElement(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < nums[mid + 1]:
            left = mid + 1
        else:
            right = mid
    return left
```

**Java**：
```java
class Solution {
    public int findPeakElement(int[] nums) {
        int left = 0, right = nums.length - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < nums[mid + 1]) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int findPeakElement(vector<int>& nums) {
        int left = 0, right = nums.size() - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < nums[mid + 1]) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }
};
```

### 复杂度分析
- 时间复杂度：O(log n)
- 空间复杂度：O(1)

---

## 14. 寻找两个正序数组的中位数 ⭐⭐⭐⭐

**LeetCode 4 | Hard | 二分**

### 题目描述

给定两个大小分别为 m 和 n 的正序数组 nums1 和 nums2，找出并返回这两个正序数组的中位数。要求时间复杂度 O(log(m+n))。

### 思路分析

- 核心思路：在两个数组中各切一刀，使得左半部分元素个数等于右半部分，且左半部分最大值 ≤ 右半部分最小值
- 对较短的数组做二分查找，确定切割位置
- 设 nums1 切在 i，nums2 切在 j，满足 i + j = (m + n + 1) / 2
- 检查条件：nums1[i-1] ≤ nums2[j] 且 nums2[j-1] ≤ nums1[i]

### 代码实现

**Python**：
```python
def findMedianSortedArrays(nums1: list[int], nums2: list[int]) -> float:
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    m, n = len(nums1), len(nums2)
    left, right = 0, m
    while left <= right:
        i = (left + right) // 2
        j = (m + n + 1) // 2 - i
        if i < m and nums2[j - 1] > nums1[i]:
            left = i + 1
        elif i > 0 and nums1[i - 1] > nums2[j]:
            right = i - 1
        else:
            if i == 0:
                max_left = nums2[j - 1]
            elif j == 0:
                max_left = nums1[i - 1]
            else:
                max_left = max(nums1[i - 1], nums2[j - 1])
            if (m + n) % 2 == 1:
                return float(max_left)
            if i == m:
                min_right = nums2[j]
            elif j == n:
                min_right = nums1[i]
            else:
                min_right = min(nums1[i], nums2[j])
            return (max_left + min_right) / 2.0
```

**Java**：
```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        if (nums1.length > nums2.length) {
            int[] temp = nums1; nums1 = nums2; nums2 = temp;
        }
        int m = nums1.length, n = nums2.length;
        int left = 0, right = m;
        while (left <= right) {
            int i = (left + right) / 2;
            int j = (m + n + 1) / 2 - i;
            if (i < m && nums2[j - 1] > nums1[i]) {
                left = i + 1;
            } else if (i > 0 && nums1[i - 1] > nums2[j]) {
                right = i - 1;
            } else {
                int maxLeft;
                if (i == 0) maxLeft = nums2[j - 1];
                else if (j == 0) maxLeft = nums1[i - 1];
                else maxLeft = Math.max(nums1[i - 1], nums2[j - 1]);
                if ((m + n) % 2 == 1) return maxLeft;
                int minRight;
                if (i == m) minRight = nums2[j];
                else if (j == n) minRight = nums1[i];
                else minRight = Math.min(nums1[i], nums2[j]);
                return (maxLeft + minRight) / 2.0;
            }
        }
        return 0;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        if (nums1.size() > nums2.size())
            return findMedianSortedArrays(nums2, nums1);
        int m = nums1.size(), n = nums2.size();
        int left = 0, right = m;
        while (left <= right) {
            int i = (left + right) / 2;
            int j = (m + n + 1) / 2 - i;
            if (i < m && nums2[j - 1] > nums1[i])
                left = i + 1;
            else if (i > 0 && nums1[i - 1] > nums2[j])
                right = i - 1;
            else {
                int maxLeft;
                if (i == 0) maxLeft = nums2[j - 1];
                else if (j == 0) maxLeft = nums1[i - 1];
                else maxLeft = max(nums1[i - 1], nums2[j - 1]);
                if ((m + n) % 2 == 1) return maxLeft;
                int minRight;
                if (i == m) minRight = nums2[j];
                else if (j == n) minRight = nums1[i];
                else minRight = min(nums1[i], nums2[j]);
                return (maxLeft + minRight) / 2.0;
            }
        }
        return 0;
    }
};
```

### 复杂度分析
- 时间复杂度：O(log(min(m, n)))
- 空间复杂度：O(1)

---

## 15. 数组中的第 K 个最大元素 ⭐⭐⭐

**LeetCode 215 | Medium | 快速选择/堆**

### 题目描述

在未排序的数组中找到第 k 个最大的元素。

### 思路分析

- **最小堆**：维护大小为 k 的最小堆，遍历数组，最终堆顶即为答案。O(n log k)
- **快速选择**：利用快排的 partition，平均每次排除一半，平均 O(n)

### 代码实现

**Python - 堆方法**：
```python
import heapq

def findKthLargest(nums: list[int], k: int) -> int:
    return heapq.nlargest(k, nums)[-1]
```

**Python - 快速选择**：
```python
import random

def findKthLargest(nums: list[int], k: int) -> int:
    def quick_select(left, right, k_smallest):
        if left == right:
            return nums[left]
        pivot_idx = random.randint(left, right)
        nums[pivot_idx], nums[right] = nums[right], nums[pivot_idx]
        pivot = nums[right]
        store_idx = left
        for i in range(left, right):
            if nums[i] < pivot:
                nums[store_idx], nums[i] = nums[i], nums[store_idx]
                store_idx += 1
        nums[store_idx], nums[right] = nums[right], nums[store_idx]
        if k_smallest == store_idx:
            return nums[store_idx]
        elif k_smallest < store_idx:
            return quick_select(left, store_idx - 1, k_smallest)
        else:
            return quick_select(store_idx + 1, right, k_smallest)
    return quick_select(0, len(nums) - 1, len(nums) - k)
```

**Java**：
```java
class Solution {
    // 最小堆方法
    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        for (int num : nums) {
            minHeap.offer(num);
            if (minHeap.size() > k) minHeap.poll();
        }
        return minHeap.peek();
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        priority_queue<int, vector<int>, greater<int>> minHeap;
        for (int num : nums) {
            minHeap.push(num);
            if (minHeap.size() > k) minHeap.pop();
        }
        return minHeap.top();
    }
};
```

### 复杂度分析
- 堆方法：时间 O(n log k)，空间 O(k)
- 快速选择：时间平均 O(n)，最坏 O(n²)，空间 O(log n) 递归栈

---

## 16. 前 K 个高频元素 ⭐⭐⭐

**LeetCode 347 | Medium | 堆/桶排序**

### 题目描述

给你一个整数数组 nums 和一个整数 k，返回出现频率前 k 高的元素。

### 思路分析

- **方法一（最小堆）**：统计频率后，维护大小为 k 的最小堆。O(n log k)
- **方法二（桶排序）**：频率作为桶的索引，从高到低遍历桶。O(n)

### 代码实现

**Python - 堆方法**：
```python
import heapq
from collections import Counter

def topKFrequent(nums: list[int], k: int) -> list[int]:
    count = Counter(nums)
    return [item[0] for item in heapq.nlargest(k, count.items(), key=lambda x: x[1])]
```

**Python - 桶排序**：
```python
from collections import Counter

def topKFrequent(nums: list[int], k: int) -> list[int]:
    count = Counter(nums)
    n = len(nums)
    buckets = [[] for _ in range(n + 1)]
    for num, freq in count.items():
        buckets[freq].append(num)
    result = []
    for i in range(n, 0, -1):
        result.extend(buckets[i])
        if len(result) >= k:
            return result[:k]
    return result
```

**Java**：
```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> count = new HashMap<>();
        for (int num : nums) count.put(num, count.getOrDefault(num, 0) + 1);
        
        PriorityQueue<Map.Entry<Integer, Integer>> heap =
            new PriorityQueue<>((a, b) -> a.getValue() - b.getValue());
        for (Map.Entry<Integer, Integer> entry : count.entrySet()) {
            heap.offer(entry);
            if (heap.size() > k) heap.poll();
        }
        
        int[] result = new int[k];
        for (int i = 0; i < k; i++)
            result[i] = heap.poll().getKey();
        return result;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> count;
        for (int num : nums) count[num]++;
        
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> minHeap;
        for (auto& [num, freq] : count) {
            minHeap.push({freq, num});
            if (minHeap.size() > k) minHeap.pop();
        }
        
        vector<int> result;
        while (!minHeap.empty()) {
            result.push_back(minHeap.top().second);
            minHeap.pop();
        }
        return result;
    }
};
```

### 复杂度分析
- 堆方法：时间 O(n log k)，空间 O(n)
- 桶排序：时间 O(n)，空间 O(n)

---

## 17. 排序数组 ⭐⭐⭐

**LeetCode 912 | Medium | 各种排序实现**

### 题目描述

给你一个整数数组 nums，请你将其升序排列。要求时间复杂度 O(n log n)。

### 思路分析

- 面试中常要求手写排序算法
- **归并排序**：稳定，O(n log n)，需要额外空间
- **快速排序**：原地，平均 O(n log n)，需随机化避免最坏情况
- **堆排序**：原地，O(n log n)，不稳定

### 代码实现

**Python - 归并排序**：
```python
def sortArray(nums: list[int]) -> list[int]:
    def merge_sort(arr):
        if len(arr) <= 1:
            return arr
        mid = len(arr) // 2
        left = merge_sort(arr[:mid])
        right = merge_sort(arr[mid:])
        return merge(left, right)
    
    def merge(left, right):
        result = []
        i = j = 0
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                result.append(left[i])
                i += 1
            else:
                result.append(right[j])
                j += 1
        result.extend(left[i:])
        result.extend(right[j:])
        return result
    
    return merge_sort(nums)
```

**Python - 快速排序（原地）**：
```python
import random

def sortArray(nums: list[int]) -> list[int]:
    def quick_sort(left, right):
        if left >= right:
            return
        pivot_idx = random.randint(left, right)
        nums[pivot_idx], nums[right] = nums[right], nums[pivot_idx]
        pivot = nums[right]
        store_idx = left
        for i in range(left, right):
            if nums[i] < pivot:
                nums[store_idx], nums[i] = nums[i], nums[store_idx]
                store_idx += 1
        nums[store_idx], nums[right] = nums[right], nums[store_idx]
        quick_sort(left, store_idx - 1)
        quick_sort(store_idx + 1, right)
    
    quick_sort(0, len(nums) - 1)
    return nums
```

**Java - 归并排序**：
```java
class Solution {
    public int[] sortArray(int[] nums) {
        mergeSort(nums, 0, nums.length - 1);
        return nums;
    }
    
    private void mergeSort(int[] nums, int left, int right) {
        if (left >= right) return;
        int mid = left + (right - left) / 2;
        mergeSort(nums, left, mid);
        mergeSort(nums, mid + 1, right);
        merge(nums, left, mid, right);
    }
    
    private void merge(int[] nums, int left, int mid, int right) {
        int[] temp = new int[right - left + 1];
        int i = left, j = mid + 1, k = 0;
        while (i <= mid && j <= right) {
            if (nums[i] <= nums[j]) temp[k++] = nums[i++];
            else temp[k++] = nums[j++];
        }
        while (i <= mid) temp[k++] = nums[i++];
        while (j <= right) temp[k++] = nums[j++];
        System.arraycopy(temp, 0, nums, left, temp.length);
    }
}
```

**C++ - 归并排序**：
```cpp
class Solution {
public:
    vector<int> sortArray(vector<int>& nums) {
        mergeSort(nums, 0, nums.size() - 1);
        return nums;
    }
    
    void mergeSort(vector<int>& nums, int left, int right) {
        if (left >= right) return;
        int mid = left + (right - left) / 2;
        mergeSort(nums, left, mid);
        mergeSort(nums, mid + 1, right);
        merge(nums, left, mid, right);
    }
    
    void merge(vector<int>& nums, int left, int mid, int right) {
        vector<int> temp;
        int i = left, j = mid + 1;
        while (i <= mid && j <= right) {
            if (nums[i] <= nums[j]) temp.push_back(nums[i++]);
            else temp.push_back(nums[j++]);
        }
        while (i <= mid) temp.push_back(nums[i++]);
        while (j <= right) temp.push_back(nums[j++]);
        for (int k = 0; k < temp.size(); k++)
            nums[left + k] = temp[k];
    }
};
```

### 复杂度分析
- 归并排序：时间 O(n log n)，空间 O(n)
- 快速排序：时间平均 O(n log n)，最坏 O(n²)，空间 O(log n) 递归栈

---

## 18. 颜色分类 ⭐⭐⭐

**LeetCode 75 | Medium | 三路快排**

### 题目描述

给定一个包含红色(0)、白色(1)、蓝色(2)元素的数组 nums，原地对它们进行排序，使得相同颜色的元素相邻，并按照红色、白色、蓝色顺序排列。

### 思路分析

- **荷兰国旗问题**：使用三指针（Dutch National Flag）
- `low` 指向 0 的右边界，`high` 指向 2 的左边界，`i` 为当前遍历指针
- nums[i] == 0：与 low 交换，low++，i++
- nums[i] == 1：i++
- nums[i] == 2：与 high 交换，high--（i 不增加，因为换过来的元素需要检查）

### 代码实现

**Python**：
```python
def sortColors(nums: list[int]) -> None:
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
```

**Java**：
```java
class Solution {
    public void sortColors(int[] nums) {
        int low = 0, mid = 0, high = nums.length - 1;
        while (mid <= high) {
            if (nums[mid] == 0) {
                int temp = nums[low];
                nums[low] = nums[mid];
                nums[mid] = temp;
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                int temp = nums[mid];
                nums[mid] = nums[high];
                nums[high] = temp;
                high--;
            }
        }
    }
}
```

**C++**：
```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low = 0, mid = 0, high = nums.size() - 1;
        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums[low++], nums[mid++]);
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                swap(nums[mid], nums[high--]);
            }
        }
    }
};
```

### 复杂度分析
- 时间复杂度：O(n)，一次遍历
- 空间复杂度：O(1)

---

## 19. 逆序对（翻转对） ⭐⭐⭐⭐

**LeetCode 315 | Hard | 归并排序/树状数组**

### 题目描述

给定一个整数数组 nums，返回一个新数组 counts，其中 counts[i] 是 nums[i] 右侧小于 nums[i] 的元素数量。

### 思路分析

- **归并排序法**：在归并过程中统计逆序对。合并时，若左半部分元素大于右半部分元素，说明左半部分剩余元素都大于该右半部分元素
- **树状数组/线段树**：从右向左遍历，查询已插入元素中比当前元素小的数量

### 代码实现

**Python - 归并排序**：
```python
def countSmaller(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [0] * n
    indexed = list(range(n))  # 维护原始索引
    
    def merge_sort(arr, left, right):
        if left >= right:
            return
        mid = (left + right) // 2
        merge_sort(arr, left, mid)
        merge_sort(arr, mid + 1, right)
        merge(arr, left, mid, right)
    
    def merge(arr, left, mid, right):
        # 统计逆序对
        j = mid + 1
        for i in range(left, mid + 1):
            while j <= right and nums[arr[i]] > nums[arr[j]]:
                j += 1
            result[arr[i]] += j - (mid + 1)
        
        # 标准归并
        temp = []
        i, j = left, mid + 1
        while i <= mid and j <= right:
            if nums[arr[i]] <= nums[arr[j]]:
                temp.append(arr[i])
                i += 1
            else:
                temp.append(arr[j])
                j += 1
        temp.extend(arr[i:mid + 1])
        temp.extend(arr[j:right + 1])
        arr[left:right + 1] = temp
    
    merge_sort(indexed, 0, n - 1)
    return result
```

**Java - 归并排序**：
```java
class Solution {
    private int[] result;
    private int[] indexes;
    
    public List<Integer> countSmaller(int[] nums) {
        int n = nums.length;
        result = new int[n];
        indexes = new int[n];
        for (int i = 0; i < n; i++) indexes[i] = i;
        
        mergeSort(nums, 0, n - 1);
        
        List<Integer> list = new ArrayList<>();
        for (int r : result) list.add(r);
        return list;
    }
    
    private void mergeSort(int[] nums, int left, int right) {
        if (left >= right) return;
        int mid = left + (right - left) / 2;
        mergeSort(nums, left, mid);
        mergeSort(nums, mid + 1, right);
        merge(nums, left, mid, right);
    }
    
    private void merge(int[] nums, int left, int mid, int right) {
        int j = mid + 1;
        for (int i = left; i <= mid; i++) {
            while (j <= right && nums[indexes[i]] > nums[indexes[j]]) j++;
            result[indexes[i]] += j - (mid + 1);
        }
        
        int[] temp = new int[right - left + 1];
        int i = left, k = 0;
        j = mid + 1;
        while (i <= mid && j <= right) {
            if (nums[indexes[i]] <= nums[indexes[j]])
                temp[k++] = indexes[i++];
            else
                temp[k++] = indexes[j++];
        }
        while (i <= mid) temp[k++] = indexes[i++];
        while (j <= right) temp[k++] = indexes[j++];
        System.arraycopy(temp, 0, indexes, left, temp.length);
    }
}
```

**C++ - 归并排序**：
```cpp
class Solution {
    vector<int> result, indexes;
public:
    vector<int> countSmaller(vector<int>& nums) {
        int n = nums.size();
        result.assign(n, 0);
        indexes.resize(n);
        iota(indexes.begin(), indexes.end(), 0);
        mergeSort(nums, 0, n - 1);
        return result;
    }
    
    void mergeSort(vector<int>& nums, int left, int right) {
        if (left >= right) return;
        int mid = left + (right - left) / 2;
        mergeSort(nums, left, mid);
        mergeSort(nums, mid + 1, right);
        merge(nums, left, mid, right);
    }
    
    void merge(vector<int>& nums, int left, int mid, int right) {
        int j = mid + 1;
        for (int i = left; i <= mid; i++) {
            while (j <= right && nums[indexes[i]] > nums[indexes[j]]) j++;
            result[indexes[i]] += j - (mid + 1);
        }
        
        vector<int> temp;
        int i = left;
        j = mid + 1;
        while (i <= mid && j <= right) {
            if (nums[indexes[i]] <= nums[indexes[j]])
                temp.push_back(indexes[i++]);
            else
                temp.push_back(indexes[j++]);
        }
        while (i <= mid) temp.push_back(indexes[i++]);
        while (j <= right) temp.push_back(indexes[j++]);
        for (int k = 0; k < temp.size(); k++)
            indexes[left + k] = temp[k];
    }
};
```

### 复杂度分析
- 时间复杂度：O(n log n)
- 空间复杂度：O(n)

---

## 20. 翻转对 ⭐⭐⭐⭐

**LeetCode 493 | Hard | 归并排序**

### 题目描述

给定一个数组 nums，如果 i < j 且 nums[i] > 2 * nums[j]，则 (i, j) 是一个翻转对。返回翻转对的数量。

### 思路分析

- 类似逆序对，使用归并排序
- 在合并前，先统计左半部分中满足 nums[i] > 2 * nums[j] 的对数
- 由于左右两半各自有序，可以用双指针高效统计

### 代码实现

**Python**：
```python
def reversePairs(nums: list[int]) -> int:
    def merge_sort(arr, left, right):
        if left >= right:
            return 0
        mid = (left + right) // 2
        count = merge_sort(arr, left, mid) + merge_sort(arr, mid + 1, right)
        
        # 统计翻转对
        j = mid + 1
        for i in range(left, mid + 1):
            while j <= right and arr[i] > 2 * arr[j]:
                j += 1
            count += j - (mid + 1)
        
        # 归并
        temp = sorted(arr[left:right + 1])
        arr[left:right + 1] = temp
        return count
    
    return merge_sort(nums, 0, len(nums) - 1)
```

**Java**：
```java
class Solution {
    public int reversePairs(int[] nums) {
        return mergeSort(nums, 0, nums.length - 1);
    }
    
    private int mergeSort(int[] nums, int left, int right) {
        if (left >= right) return 0;
        int mid = left + (right - left) / 2;
        int count = mergeSort(nums, left, mid) + mergeSort(nums, mid + 1, right);
        
        int j = mid + 1;
        for (int i = left; i <= mid; i++) {
            while (j <= right && (long) nums[i] > 2L * nums[j]) j++;
            count += j - (mid + 1);
        }
        
        Arrays.sort(nums, left, right + 1);
        return count;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int reversePairs(vector<int>& nums) {
        return mergeSort(nums, 0, nums.size() - 1);
    }
    
    int mergeSort(vector<int>& nums, int left, int right) {
        if (left >= right) return 0;
        int mid = left + (right - left) / 2;
        int count = mergeSort(nums, left, mid) + mergeSort(nums, mid + 1, right);
        
        int j = mid + 1;
        for (int i = left; i <= mid; i++) {
            while (j <= right && (long long) nums[i] > 2LL * nums[j]) j++;
            count += j - (mid + 1);
        }
        
        sort(nums.begin() + left, nums.begin() + right + 1);
        return count;
    }
};
```

### 复杂度分析
- 时间复杂度：O(n log n)
- 空间复杂度：O(n)

---

## 21. 计数质数 ⭐⭐

**LeetCode 204 | Easy | 埃氏筛**

### 题目描述

统计所有小于非负整数 n 的质数的数量。

### 思路分析

- **埃拉托斯特尼筛法**：从 2 开始，将每个质数的倍数标记为合数
- 优化：只需筛到 √n，且内层循环从 i² 开始

### 代码实现

**Python**：
```python
def countPrimes(n: int) -> int:
    if n <= 2:
        return 0
    is_prime = [True] * n
    is_prime[0] = is_prime[1] = False
    for i in range(2, int(n**0.5) + 1):
        if is_prime[i]:
            for j in range(i * i, n, i):
                is_prime[j] = False
    return sum(is_prime)
```

**Java**：
```java
class Solution {
    public int countPrimes(int n) {
        if (n <= 2) return 0;
        boolean[] isPrime = new boolean[n];
        Arrays.fill(isPrime, true);
        isPrime[0] = isPrime[1] = false;
        for (int i = 2; i * i < n; i++) {
            if (isPrime[i]) {
                for (int j = i * i; j < n; j += i)
                    isPrime[j] = false;
            }
        }
        int count = 0;
        for (boolean b : isPrime) if (b) count++;
        return count;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int countPrimes(int n) {
        if (n <= 2) return 0;
        vector<bool> isPrime(n, true);
        isPrime[0] = isPrime[1] = false;
        for (int i = 2; i * i < n; i++) {
            if (isPrime[i]) {
                for (int j = i * i; j < n; j += i)
                    isPrime[j] = false;
            }
        }
        return accumulate(isPrime.begin(), isPrime.end(), 0);
    }
};
```

### 复杂度分析
- 时间复杂度：O(n log log n)
- 空间复杂度：O(n)

---

## 22. 丑数 II ⭐⭐⭐

**LeetCode 264 | Medium | 堆/DP**

### 题目描述

编写一个程序，找出第 n 个丑数。丑数是只包含质因数 2、3、5 的正整数。

### 思路分析

- **方法一（最小堆）**：从 1 开始，每次弹出最小值，将其乘以 2、3、5 加入堆（去重）
- **方法二（三指针/DP）**：维护三个指针分别指向下一个要乘 2、3、5 的丑数位置，每次取最小值

### 代码实现

**Python - 三指针法**：
```python
def nthUglyNumber(n: int) -> int:
    dp = [0] * n
    dp[0] = 1
    p2 = p3 = p5 = 0
    for i in range(1, n):
        next_ugly = min(dp[p2] * 2, dp[p3] * 3, dp[p5] * 5)
        dp[i] = next_ugly
        if next_ugly == dp[p2] * 2: p2 += 1
        if next_ugly == dp[p3] * 3: p3 += 1
        if next_ugly == dp[p5] * 5: p5 += 1
    return dp[n - 1]
```

**Python - 堆方法**：
```python
import heapq

def nthUglyNumber(n: int) -> int:
    heap = [1]
    seen = {1}
    for _ in range(n - 1):
        curr = heapq.heappop(heap)
        for factor in [2, 3, 5]:
            new_val = curr * factor
            if new_val not in seen:
                seen.add(new_val)
                heapq.heappush(heap, new_val)
    return heapq.heappop(heap)
```

**Java - 三指针**：
```java
class Solution {
    public int nthUglyNumber(int n) {
        int[] dp = new int[n];
        dp[0] = 1;
        int p2 = 0, p3 = 0, p5 = 0;
        for (int i = 1; i < n; i++) {
            int next = Math.min(dp[p2] * 2, Math.min(dp[p3] * 3, dp[p5] * 5));
            dp[i] = next;
            if (next == dp[p2] * 2) p2++;
            if (next == dp[p3] * 3) p3++;
            if (next == dp[p5] * 5) p5++;
        }
        return dp[n - 1];
    }
}
```

**C++ - 三指针**：
```cpp
class Solution {
public:
    int nthUglyNumber(int n) {
        vector<int> dp(n);
        dp[0] = 1;
        int p2 = 0, p3 = 0, p5 = 0;
        for (int i = 1; i < n; i++) {
            int next = min({dp[p2] * 2, dp[p3] * 3, dp[p5] * 5});
            dp[i] = next;
            if (next == dp[p2] * 2) p2++;
            if (next == dp[p3] * 3) p3++;
            if (next == dp[p5] * 5) p5++;
        }
        return dp[n - 1];
    }
};
```

### 复杂度分析
- 三指针法：时间 O(n)，空间 O(n)
- 堆方法：时间 O(n log n)，空间 O(n)

---

## 23. 超级丑数 ⭐⭐⭐

**LeetCode 313 | Medium | 堆**

### 题目描述

超级丑数是一个正整数，其所有质因数都出现在给定的质数数组 primes 中。返回第 n 个超级丑数。

### 思路分析

- 与丑数 II 类似，但质因数不固定
- **多指针法**：为每个质数维护一个指针
- **最小堆**：类似丑数 II 的堆方法

### 代码实现

**Python - 多指针**：
```python
def nthSuperUglyNumber(n: int, primes: list[int]) -> int:
    dp = [0] * n
    dp[0] = 1
    m = len(primes)
    pointers = [0] * m  # 每个质数对应的指针
    
    for i in range(1, n):
        next_ugly = min(dp[pointers[j]] * primes[j] for j in range(m))
        dp[i] = next_ugly
        for j in range(m):
            if next_ugly == dp[pointers[j]] * primes[j]:
                pointers[j] += 1
    return dp[n - 1]
```

**Python - 堆方法**：
```python
import heapq

def nthSuperUglyNumber(n: int, primes: list[int]) -> int:
    heap = [1]
    seen = {1}
    for _ in range(n - 1):
        curr = heapq.heappop(heap)
        for p in primes:
            val = curr * p
            if val not in seen:
                seen.add(val)
                heapq.heappush(heap, val)
    return heapq.heappop(heap)
```

**Java - 多指针**：
```java
class Solution {
    public int nthSuperUglyNumber(int n, int[] primes) {
        int[] dp = new int[n];
        dp[0] = 1;
        int m = primes.length;
        int[] pointers = new int[m];
        
        for (int i = 1; i < n; i++) {
            int next = Integer.MAX_VALUE;
            for (int j = 0; j < m; j++) {
                next = Math.min(next, dp[pointers[j]] * primes[j]);
            }
            dp[i] = next;
            for (int j = 0; j < m; j++) {
                if (next == dp[pointers[j]] * primes[j])
                    pointers[j]++;
            }
        }
        return dp[n - 1];
    }
}
```

**C++ - 多指针**：
```cpp
class Solution {
public:
    int nthSuperUglyNumber(int n, vector<int>& primes) {
        vector<int> dp(n);
        dp[0] = 1;
        int m = primes.size();
        vector<int> pointers(m, 0);
        
        for (int i = 1; i < n; i++) {
            int next = INT_MAX;
            for (int j = 0; j < m; j++) {
                next = min(next, dp[pointers[j]] * primes[j]);
            }
            dp[i] = next;
            for (int j = 0; j < m; j++) {
                if (next == dp[pointers[j]] * primes[j])
                    pointers[j]++;
            }
        }
        return dp[n - 1];
    }
};
```

### 复杂度分析
- 多指针法：时间 O(n × m)，空间 O(n + m)
- 堆方法：时间 O(n × m × log(n × m))，空间 O(n × m)

---

## 24. 有序矩阵中第 K 小的元素 ⭐⭐⭐

**LeetCode 378 | Medium | 二分/堆**

### 题目描述

给定一个 n × n 矩阵，每行和每列均按升序排列，找到矩阵中第 k 小的元素。

### 思路分析

- **方法一（最小堆）**：将每行第一个元素加入最小堆，每次弹出最小值，并将该元素同行的下一个元素加入堆
- **方法二（二分查找）**：在值域 [matrix[0][0], matrix[n-1][n-1]] 上二分，统计 ≤ mid 的元素个数

### 代码实现

**Python - 二分法**：
```python
def kthSmallest(matrix: list[list[int]], k: int) -> int:
    n = len(matrix)
    left, right = matrix[0][0], matrix[n - 1][n - 1]
    
    while left < right:
        mid = (left + right) // 2
        # 统计 <= mid 的元素个数（从左下角开始）
        count = 0
        i, j = n - 1, 0
        while i >= 0 and j < n:
            if matrix[i][j] <= mid:
                count += i + 1
                j += 1
            else:
                i -= 1
        
        if count < k:
            left = mid + 1
        else:
            right = mid
    return left
```

**Python - 堆方法**：
```python
import heapq

def kthSmallest(matrix: list[list[int]], k: int) -> int:
    n = len(matrix)
    heap = [(matrix[i][0], i, 0) for i in range(n)]
    heapq.heapify(heap)
    
    for _ in range(k - 1):
        val, row, col = heapq.heappop(heap)
        if col + 1 < n:
            heapq.heappush(heap, (matrix[row][col + 1], row, col + 1))
    
    return heapq.heappop(heap)[0]
```

**Java - 二分法**：
```java
class Solution {
    public int kthSmallest(int[][] matrix, int k) {
        int n = matrix.length;
        int left = matrix[0][0], right = matrix[n - 1][n - 1];
        while (left < right) {
            int mid = left + (right - left) / 2;
            int count = 0, i = n - 1, j = 0;
            while (i >= 0 && j < n) {
                if (matrix[i][j] <= mid) {
                    count += i + 1;
                    j++;
                } else {
                    i--;
                }
            }
            if (count < k) left = mid + 1;
            else right = mid;
        }
        return left;
    }
}
```

**C++ - 二分法**：
```cpp
class Solution {
public:
    int kthSmallest(vector<vector<int>>& matrix, int k) {
        int n = matrix.size();
        int left = matrix[0][0], right = matrix[n - 1][n - 1];
        while (left < right) {
            int mid = left + (right - left) / 2;
            int count = 0, i = n - 1, j = 0;
            while (i >= 0 && j < n) {
                if (matrix[i][j] <= mid) {
                    count += i + 1;
                    j++;
                } else {
                    i--;
                }
            }
            if (count < k) left = mid + 1;
            else right = mid;
        }
        return left;
    }
};
```

### 复杂度分析
- 二分法：时间 O(n log(max - min))，空间 O(1)
- 堆方法：时间 O(k log n)，空间 O(n)

---

## 25. 寻找比目标字母大的最小字母 ⭐⭐

**LeetCode 744 | Easy | 二分**

### 题目描述

给你一个排序后的字符列表 letters 和一个字符 target，返回列表中大于 target 的最小字符。如果不存在，返回列表中的第一个字符。

### 思路分析

- 典型的二分查找上界问题
- 注意循环字母的特性：如果所有字符都不大于 target，返回第一个

### 代码实现

**Python**：
```python
def nextGreatestLetter(letters: list[str], target: str) -> str:
    left, right = 0, len(letters) - 1
    while left <= right:
        mid = (left + right) // 2
        if letters[mid] <= target:
            left = mid + 1
        else:
            right = mid - 1
    return letters[left % len(letters)]
```

**Java**：
```java
class Solution {
    public char nextGreatestLetter(char[] letters, char target) {
        int left = 0, right = letters.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (letters[mid] <= target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return letters[left % letters.length];
    }
}
```

**C++**：
```cpp
class Solution {
public:
    char nextGreatestLetter(vector<char>& letters, char target) {
        int left = 0, right = letters.size() - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (letters[mid] <= target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return letters[left % letters.size()];
    }
};
```

### 复杂度分析
- 时间复杂度：O(log n)
- 空间复杂度：O(1)

---

## 26. 找出第 N 个二进制字符串中的第 K 位 ⭐⭐⭐

**LeetCode 1942 | Medium | 模拟**

### 题目描述

给定一个正整数 n 和 k，按照以下规则生成二进制字符串序列：
- S₁ = "0"
- Sᵢ = Sᵢ₋₁ + "1" + reverse(invert(Sᵢ₋₁))

返回 Sₙ 的第 k 位（1-indexed）。

### 思路分析

- Sₙ 的长度为 2ⁿ - 1
- Sₙ 的中间位置是 2ⁿ⁻¹，该位永远是 '1'
- 如果 k 在左半部分，递归到 Sₙ₋₁
- 如果 k 在右半部分，对应左半部分的对称位置，结果取反

### 代码实现

**Python**：
```python
def findKthBit(n: int, k: int) -> str:
    if n == 1:
        return '0'
    mid = 1 << (n - 1)  # 2^(n-1)
    if k == mid:
        return '1'
    elif k < mid:
        return findKthBit(n - 1, k)
    else:
        # 右半部分是对称取反
        mirrored = mid - (k - mid)
        return '0' if findKthBit(n - 1, mirrored) == '1' else '1'
```

**Java**：
```java
class Solution {
    public char findKthBit(int n, int k) {
        if (n == 1) return '0';
        int mid = 1 << (n - 1);
        if (k == mid) return '1';
        else if (k < mid) return findKthBit(n - 1, k);
        else {
            char mirrored = findKthBit(n - 1, mid - (k - mid));
            return mirrored == '0' ? '1' : '0';
        }
    }
}
```

**C++**：
```cpp
class Solution {
public:
    char findKthBit(int n, int k) {
        if (n == 1) return '0';
        int mid = 1 << (n - 1);
        if (k == mid) return '1';
        else if (k < mid) return findKthBit(n - 1, k);
        else {
            char mirrored = findKthBit(n - 1, mid - (k - mid));
            return mirrored == '0' ? '1' : '0';
        }
    }
};
```

### 复杂度分析
- 时间复杂度：O(n)
- 空间复杂度：O(n) 递归栈

---

## 27. 寻找重复数 ⭐⭐⭐

**LeetCode 287 | Medium | 二分/快慢指针**

### 题目描述

给定一个包含 n + 1 个整数的数组 nums，其数字都在 [1, n] 范围内，证明至少存在一个重复元素。只使用 O(1) 额外空间，不修改数组，找出重复的数字。

### 思路分析

- **方法一（二分）**：在值域 [1, n] 上二分。统计 ≤ mid 的元素个数，如果 > mid，说明重复数在 [1, mid] 中
- **方法二（快慢指针）**：将数组视为链表（nums[i] 指向下一个节点），重复数即环的入口

### 代码实现

**Python - 二分法**：
```python
def findDuplicate(nums: list[int]) -> int:
    left, right = 1, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        count = sum(1 for x in nums if x <= mid)
        if count > mid:
            right = mid
        else:
            left = mid + 1
    return left
```

**Python - 快慢指针**：
```python
def findDuplicate(nums: list[int]) -> int:
    slow = fast = nums[0]
    # 找相遇点
    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break
    # 找环入口
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]
    return slow
```

**Java - 二分法**：
```java
class Solution {
    public int findDuplicate(int[] nums) {
        int left = 1, right = nums.length - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            int count = 0;
            for (int num : nums) {
                if (num <= mid) count++;
            }
            if (count > mid) right = mid;
            else left = mid + 1;
        }
        return left;
    }
}
```

**C++ - 快慢指针**：
```cpp
class Solution {
public:
    int findDuplicate(vector<int>& nums) {
        int slow = nums[0], fast = nums[0];
        while (true) {
            slow = nums[slow];
            fast = nums[nums[fast]];
            if (slow == fast) break;
        }
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }
        return slow;
    }
};
```

### 复杂度分析
- 二分法：时间 O(n log n)，空间 O(1)
- 快慢指针：时间 O(n)，空间 O(1)

---

## 28. 寻找缺失的正整数 ⭐⭐⭐⭐

**LeetCode 41 | Hard | 桶排序/哈希**

### 题目描述

给你一个未排序的整数数组 nums，找出其中没有出现的最小正整数。要求时间复杂度 O(n)，空间复杂度 O(1)。

### 思路分析

- 长度为 n 的数组，缺失的最小正整数一定在 [1, n+1] 范围内
- **原地哈希**：将每个正整数 x 放到索引 x-1 的位置上，然后遍历找到第一个不在正确位置的数

### 代码实现

**Python**：
```python
def firstMissingPositive(nums: list[int]) -> int:
    n = len(nums)
    for i in range(n):
        # 将 nums[i] 放到正确位置
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            correct_idx = nums[i] - 1
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
    
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

**Java**：
```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;
        for (int i = 0; i < n; i++) {
            while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                int correctIdx = nums[i] - 1;
                int temp = nums[i];
                nums[i] = nums[correctIdx];
                nums[correctIdx] = temp;
            }
        }
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) return i + 1;
        }
        return n + 1;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int n = nums.size();
        for (int i = 0; i < n; i++) {
            while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                swap(nums[i], nums[nums[i] - 1]);
            }
        }
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) return i + 1;
        }
        return n + 1;
    }
};
```

### 复杂度分析
- 时间复杂度：O(n)，每个元素最多被交换一次到正确位置
- 空间复杂度：O(1)

---

## 29. 最长连续序列 ⭐⭐⭐

**LeetCode 128 | Medium | 哈希/并查集**

### 题目描述

给定一个未排序的整数数组 nums，找出数字连续的最长序列（不要求原数组连续）的长度。要求时间复杂度 O(n)。

### 思路分析

- **哈希集合**：将所有元素放入 HashSet，只从序列的起点（即 x-1 不在集合中）开始向后扩展
- **并查集**：将相邻的数字合并到同一个集合中，最后找最大集合大小

### 代码实现

**Python - 哈希集合**：
```python
def longestConsecutive(nums: list[int]) -> int:
    num_set = set(nums)
    longest = 0
    for num in num_set:
        # 只从序列起点开始
        if num - 1 not in num_set:
            current = num
            length = 1
            while current + 1 in num_set:
                current += 1
                length += 1
            longest = max(longest, length)
    return longest
```

**Java - 哈希集合**：
```java
class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> numSet = new HashSet<>();
        for (int num : nums) numSet.add(num);
        
        int longest = 0;
        for (int num : numSet) {
            if (!numSet.contains(num - 1)) {
                int current = num;
                int length = 1;
                while (numSet.contains(current + 1)) {
                    current++;
                    length++;
                }
                longest = Math.max(longest, length);
            }
        }
        return longest;
    }
}
```

**C++ - 哈希集合**：
```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> numSet(nums.begin(), nums.end());
        int longest = 0;
        for (int num : numSet) {
            if (numSet.find(num - 1) == numSet.end()) {
                int current = num;
                int length = 1;
                while (numSet.count(current + 1)) {
                    current++;
                    length++;
                }
                longest = max(longest, length);
            }
        }
        return longest;
    }
};
```

### 复杂度分析
- 时间复杂度：O(n)，每个元素最多被访问两次
- 空间复杂度：O(n)

---

## 30. 数组嵌套 ⭐⭐

**LeetCode 565 | Medium | 遍历**

### 题目描述

索引从 0 到 n-1 的整数数组 nums，包含 0 到 n-1 的所有数字。按下规则组建数组 s：s[i] = {nums[i], nums[nums[i]], nums[nums[nums[i]]], ...}，直到出现重复元素。返回 s 的最大长度。

### 思路分析

- 数组构成若干环，每个环内的元素互相可达
- 遍历每个未访问的元素，沿着环走到底，记录环的长度
- 用 visited 数组标记已访问的元素

### 代码实现

**Python**：
```python
def arrayNesting(nums: list[int]) -> int:
    n = len(nums)
    visited = [False] * n
    max_len = 0
    
    for i in range(n):
        if not visited[i]:
            length = 0
            curr = i
            while not visited[curr]:
                visited[curr] = True
                curr = nums[curr]
                length += 1
            max_len = max(max_len, length)
    
    return max_len
```

**Java**：
```java
class Solution {
    public int arrayNesting(int[] nums) {
        int n = nums.length;
        boolean[] visited = new boolean[n];
        int maxLen = 0;
        
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                int length = 0;
                int curr = i;
                while (!visited[curr]) {
                    visited[curr] = true;
                    curr = nums[curr];
                    length++;
                }
                maxLen = Math.max(maxLen, length);
            }
        }
        return maxLen;
    }
}
```

**C++**：
```cpp
class Solution {
public:
    int arrayNesting(vector<int>& nums) {
        int n = nums.size();
        vector<bool> visited(n, false);
        int maxLen = 0;
        
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                int length = 0;
                int curr = i;
                while (!visited[curr]) {
                    visited[curr] = true;
                    curr = nums[curr];
                    length++;
                }
                maxLen = max(maxLen, length);
            }
        }
        return maxLen;
    }
};
```

### 复杂度分析
- 时间复杂度：O(n)，每个元素只被访问一次
- 空间复杂度：O(n)

---

*专题 8 进阶题目共 22 道，涵盖二分查找、排序算法、堆、哈希、归并等核心技巧。*
