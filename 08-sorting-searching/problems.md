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

*专题 8 共 8 道核心题目...*
