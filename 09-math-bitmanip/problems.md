# 专题 9: 数学与位运算

> 面试中常作为辅助考点或简单题

## 📋 题目列表

### 🟢 Easy (10题)
### 🟡 Medium (8题)
### 🔴 Hard (4题)

---

## 1. 位运算基础

### 常用技巧
```python
# 判断奇偶
x & 1 == 1  # 奇数
x & 1 == 0  # 偶数

# 乘以/除以 2
x << 1  # x * 2
x >> 1  # x // 2

# 交换两个数
a ^= b
b ^= a
a ^= b

# 取最后一个 1
x & (-x)

# 去掉最后一个 1
x & (x - 1)

# 判断是否是 2 的幂
x > 0 and (x & (x - 1)) == 0

# 统计 1 的个数（Brian Kernighan 算法）
def countBits(n: int) -> int:
    count = 0
    while n:
        n &= n - 1
        count += 1
    return count
```

---

## 2. 两数相除 ⭐⭐

**LeetCode 29 | Medium**

### 题目描述
给定两个整数 dividend 和 divisor，不使用乘法、除法和取模运算，计算商。

### 思路分析
- 用减法和位运算模拟除法
- 每次减去除数的 2^k 倍，加速过程

### 代码实现

```python
def divide(dividend: int, divisor: int) -> int:
    if dividend == -2**31 and divisor == -1:
        return 2**31 - 1
    
    negative = (dividend < 0) ^ (divisor < 0)
    dividend, divisor = abs(dividend), abs(divisor)
    quotient = 0
    
    while dividend >= divisor:
        temp, multiple = divisor, 1
        while dividend >= (temp << 1):
            temp <<= 1
            multiple <<= 1
        dividend -= temp
        quotient += multiple
    
    return -quotient if negative else quotient
```

---

## 3. 格雷编码 ⭐⭐

**LeetCode 89 | Medium**

### 题目描述
格雷编码是一个二进制数字系统，其中两个连续值只有一位不同。

### 代码实现

```python
def grayCode(n: int) -> list[int]:
    result = [0]
    for i in range(n):
        result += [x + (1 << i) for x in reversed(result)]
    return result
```

---

## 4. 反转整数 ⭐⭐

**LeetCode 7 | Easy**

### 代码实现

```python
def reverse(x: int) -> int:
    sign = 1 if x > 0 else -1
    x = abs(x)
    result = 0
    while x:
        result = result * 10 + x % 10
        x //= 10
    result *= sign
    return result if -2**31 <= result <= 2**31 - 1 else 0
```

---

## 5. 只出现一次的数字 ⭐⭐⭐

**LeetCode 136 | Easy**

### 题目描述
给定一个非空整数数组，除了某个元素只出现一次外，其余每个元素均出现两次。找出那个只出现一次的元素。

### 思路分析
- **异或运算**：a ^ a = 0, a ^ 0 = a
- 所有数字异或，成对的抵消，剩下单独的那个

### 代码实现

```python
def singleNumber(nums: list[int]) -> int:
    result = 0
    for num in nums:
        result ^= num
    return result
```

### 进阶：只有一个数出现一次，其余出现三次
```python
def singleNumber(nums: list[int]) -> int:
    ones, twos = 0, 0
    for num in nums:
        ones = (ones ^ num) & ~twos
        twos = (twos ^ num) & ~ones
    return ones
```

---

## 6. 汉明距离 ⭐

**LeetCode 461 | Easy**

### 代码实现

```python
def hammingDistance(x: int, y: int) -> int:
    return bin(x ^ y).count('1')
```

---

## 7. 数独 ⭐⭐⭐

**LeetCode 37 | Hard**

### 题目描述
编写一个程序，通过填充空格来解决数独问题。

### 代码实现

```python
def solveSudoku(board: list[list[str]]) -> None:
    def is_valid(row, col, c):
        for i in range(9):
            if board[row][i] == c: return False
            if board[i][col] == c: return False
            if board[3 * (row // 3) + i // 3][3 * (col // 3) + i % 3] == c: return False
        return True
    
    def backtrack():
        for i in range(9):
            for j in range(9):
                if board[i][j] != '.': continue
                for c in '123456789':
                    if is_valid(i, j, c):
                        board[i][j] = c
                        if backtrack(): return True
                        board[i][j] = '.'
                return False
        return True
    
    backtrack()
```

---

## 8. 最大公约数 ⭐

```python
def gcd(a: int, b: int) -> int:
    while b:
        a, b = b, a % b
    return a

# Python 内置
import math
math.gcd(a, b)
```

---

## 9. 快速幂 ⭐⭐

```python
def myPow(x: float, n: int) -> float:
    if n < 0:
        x = 1 / x
        n = -n
    
    result = 1
    while n:
        if n & 1:
            result *= x
        x *= x
        n >>= 1
    return result
```

---

*专题 9 共 9 道核心题目...*
