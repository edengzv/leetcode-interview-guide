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

## 10. 位1的个数 ⭐

**LeetCode 191 | Easy | 位运算**

### 题目描述
编写一个函数，输入是一个无符号整数（以二进制串形式），返回其二进制表达式中数字位数为 '1' 的个数（也被称为汉明重量）。

### 思路分析
- **Brian Kernighan 算法**：`n & (n - 1)` 可以去掉 n 的最低位的 1，循环直到 n 为 0，循环次数即为 1 的个数
- 也可以逐位右移检查最低位
- Python 中整数无固定位数，需要注意负数的处理（但本题输入为无符号整数）

### 代码实现

```python
def hammingWeight(n: int) -> int:
    count = 0
    while n:
        n &= n - 1
        count += 1
    return count
```

```java
public int hammingWeight(int n) {
    int count = 0;
    while (n != 0) {
        count++;
        n &= (n - 1);
    }
    return count;
}
```

```cpp
int hammingWeight(uint32_t n) {
    int count = 0;
    while (n) {
        n &= (n - 1);
        count++;
    }
    return count;
}
```

### 复杂度分析
- **时间复杂度**：O(k)，k 为二进制中 1 的个数，最多 32 次
- **空间复杂度**：O(1)

---

## 11. 数字范围按位与 ⭐⭐

**LeetCode 201 | Medium | 位运算**

### 题目描述
给定范围 [m, n]，其中 0 <= m <= n <= 2147483647，返回此范围内所有数字的按位与（包含 m, n 两端）。

### 思路分析
- 范围 [m, n] 内所有数字按位与的结果，等于 m 和 n 的**公共前缀**，后面全部补 0
- 因为只要某一位在范围内有变化（0→1 或 1→0），该位最终与的结果必为 0
- 将 m 和 n 同时右移，直到相等，记录移位次数，再将结果左移回来

### 代码实现

```python
def rangeBitwiseAnd(m: int, n: int) -> int:
    shift = 0
    while m < n:
        m >>= 1
        n >>= 1
        shift += 1
    return m << shift
```

```java
public int rangeBitwiseAnd(int m, int n) {
    int shift = 0;
    while (m < n) {
        m >>= 1;
        n >>= 1;
        shift++;
    }
    return m << shift;
}
```

```cpp
int rangeBitwiseAnd(int m, int n) {
    int shift = 0;
    while (m < n) {
        m >>= 1;
        n >>= 1;
        shift++;
    }
    return m << shift;
}
```

### 复杂度分析
- **时间复杂度**：O(1)，最多 32 次移位
- **空间复杂度**：O(1)

---

## 12. 只出现一次的数字 II ⭐⭐

**LeetCode 137 | Medium | 位运算**

### 题目描述
给定一个非空整数数组，除了某个元素只出现一次外，其余每个元素均恰好出现三次。找出那个只出现一次的元素。

### 思路分析
- **方法一（状态机）**：用两个变量 `ones` 和 `twos` 分别记录出现 1 次和 2 次的位
  - `ones = (ones ^ num) & ~twos`：num 加入后，更新出现 1 次的位
  - `twos = (twos ^ num) & ~ones`：num 加入后，更新出现 2 次的位
  - 出现 3 次的位会被自动清零
- **方法二（位计数）**：统计每一位上 1 的总数，对 3 取余，余数即为答案的对应位

### 代码实现

```python
def singleNumber(nums: list[int]) -> int:
    ones, twos = 0, 0
    for num in nums:
        ones = (ones ^ num) & ~twos
        twos = (twos ^ num) & ~ones
    return ones
```

```java
public int singleNumber(int[] nums) {
    int ones = 0, twos = 0;
    for (int num : nums) {
        ones = (ones ^ num) & ~twos;
        twos = (twos ^ num) & ~ones;
    }
    return ones;
}
```

```cpp
int singleNumber(vector<int>& nums) {
    int ones = 0, twos = 0;
    for (int num : nums) {
        ones = (ones ^ num) & ~twos;
        twos = (twos ^ num) & ~ones;
    }
    return ones;
}
```

### 复杂度分析
- **时间复杂度**：O(n)，遍历一次数组
- **空间复杂度**：O(1)，仅用两个变量

---

## 13. 只出现一次的数字 III ⭐⭐

**LeetCode 260 | Medium | 位运算**

### 题目描述
给定一个整数数组 `nums`，其中恰好有两个元素只出现一次，其余所有元素均出现两次。找出只出现一次的那两个元素。

### 思路分析
- 所有数字异或的结果 = 两个目标数字的异或值（成对的出现两次抵消了）
- 这个异或结果中至少有一位为 1，说明两个目标数字在这一位不同
- 取最低位的 1 作为分组依据，将数组分为两组，分别异或得到两个答案
- `diff & (-diff)` 可以取到最低位的 1

### 代码实现

```python
def singleNumber(nums: list[int]) -> list[int]:
    diff = 0
    for num in nums:
        diff ^= num
    
    # 取最低位的 1
    diff &= -diff
    
    a, b = 0, 0
    for num in nums:
        if num & diff:
            a ^= num
        else:
            b ^= num
    
    return [a, b]
```

```java
public int[] singleNumber(int[] nums) {
    int diff = 0;
    for (int num : nums) {
        diff ^= num;
    }
    
    diff &= -diff;
    
    int[] result = new int[2];
    for (int num : nums) {
        if ((num & diff) != 0) {
            result[0] ^= num;
        } else {
            result[1] ^= num;
        }
    }
    return result;
}
```

```cpp
vector<int> singleNumber(vector<int>& nums) {
    int diff = 0;
    for (int num : nums) {
        diff ^= num;
    }
    
    diff &= -diff;
    
    vector<int> result(2);
    for (int num : nums) {
        if (num & diff) {
            result[0] ^= num;
        } else {
            result[1] ^= num;
        }
    }
    return result;
}
```

### 复杂度分析
- **时间复杂度**：O(n)，遍历两次数组
- **空间复杂度**：O(1)

---

## 14. 汉明距离总和 ⭐⭐

**LeetCode 477 | Medium | 位运算**

### 题目描述
两个整数的汉明距离是它们二进制表示中对应位不同的数量。计算数组中所有数对之间的汉明距离总和。

### 思路分析
- 暴力法：枚举所有数对，计算汉明距离，O(n²) 会超时
- **按位统计法**：对每一位，统计该位上 1 的个数 `c` 和 0 的个数 `n - c`
  - 该位对总距离的贡献 = `c * (n - c)`
  - 因为每个 1 和每个 0 都会产生一次距离
- 对所有 32 位求和即可

### 代码实现

```python
def totalHammingDistance(nums: list[int]) -> int:
    total = 0
    n = len(nums)
    for i in range(32):
        ones = 0
        for num in nums:
            ones += (num >> i) & 1
        total += ones * (n - ones)
    return total
```

```java
public int totalHammingDistance(int[] nums) {
    int total = 0, n = nums.length;
    for (int i = 0; i < 32; i++) {
        int ones = 0;
        for (int num : nums) {
            ones += (num >> i) & 1;
        }
        total += ones * (n - ones);
    }
    return total;
}
```

```cpp
int totalHammingDistance(vector<int>& nums) {
    int total = 0, n = nums.size();
    for (int i = 0; i < 32; i++) {
        int ones = 0;
        for (int num : nums) {
            ones += (num >> i) & 1;
        }
        total += ones * (n - ones);
    }
    return total;
}
```

### 复杂度分析
- **时间复杂度**：O(32n) = O(n)
- **空间复杂度**：O(1)

---

## 15. 反转比特位 ⭐

**LeetCode 190 | Easy | 位运算**

### 题目描述
颠倒给定的 32 位无符号整数的二进制位。

### 思路分析
- **方法一**：逐位取出最低位，左移累加到结果中，循环 32 次
- **方法二**：分治法（类似归并排序），先交换相邻 1 位、再交换相邻 2 位、4 位、8 位、16 位
- 方法一更直观，方法二更高效

### 代码实现

```python
def reverseBits(n: int) -> int:
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result
```

```java
public int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>>= 1;
    }
    return result;
}
```

```cpp
uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}
```

### 复杂度分析
- **时间复杂度**：O(1)，固定 32 次循环
- **空间复杂度**：O(1)

---

## 16. 计数质数 ⭐

**LeetCode 204 | Easy | 数学（埃氏筛）**

### 题目描述
给定整数 n，返回所有小于非负整数 n 的质数的数量。

### 思路分析
- **埃拉托斯特尼筛法（Sieve of Eratosthenes）**：
  - 从 2 开始，将每个质数的所有倍数标记为非质数
  - 优化：从 i² 开始标记（小于 i² 的倍数已被更小的质数筛过）
  - 外层循环只需到 √n
- 也可以用线性筛（欧拉筛），但埃氏筛在面试中足够

### 代码实现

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

```java
public int countPrimes(int n) {
    if (n <= 2) return 0;
    
    boolean[] isPrime = new boolean[n];
    java.util.Arrays.fill(isPrime, true);
    isPrime[0] = isPrime[1] = false;
    
    for (int i = 2; i * i < n; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j < n; j += i) {
                isPrime[j] = false;
            }
        }
    }
    
    int count = 0;
    for (boolean b : isPrime) {
        if (b) count++;
    }
    return count;
}
```

```cpp
int countPrimes(int n) {
    if (n <= 2) return 0;
    
    vector<bool> isPrime(n, true);
    isPrime[0] = isPrime[1] = false;
    
    for (int i = 2; i * i < n; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j < n; j += i) {
                isPrime[j] = false;
            }
        }
    }
    
    return accumulate(isPrime.begin(), isPrime.end(), 0);
}
```

### 复杂度分析
- **时间复杂度**：O(n log log n)，埃氏筛的经典复杂度
- **空间复杂度**：O(n)，布尔数组

---

## 17. 3的幂 ⭐

**LeetCode 326 | Easy | 数学**

### 题目描述
给定一个整数，写一个函数来判断它是否是 3 的幂次方。进阶：不使用循环或递归完成。

### 思路分析
- **方法一（循环）**：不断除以 3，直到不能整除，检查是否为 1
- **方法二（数学）**：32 位有符号整数范围内，3 的最大幂是 3¹⁹ = 1162261467
  - 如果 n 是 3 的幂，则 1162261467 % n == 0
  - 无需循环或递归

### 代码实现

```python
def isPowerOfThree(n: int) -> bool:
    # 方法一：循环
    if n <= 0:
        return False
    while n % 3 == 0:
        n //= 3
    return n == 1

# 方法二：数学（无需循环）
def isPowerOfThree(n: int) -> bool:
    return n > 0 and 1162261467 % n == 0
```

```java
public boolean isPowerOfThree(int n) {
    if (n <= 0) return false;
    while (n % 3 == 0) {
        n /= 3;
    }
    return n == 1;
}

// 方法二：数学
public boolean isPowerOfThreeMath(int n) {
    return n > 0 && 1162261467 % n == 0;
}
```

```cpp
bool isPowerOfThree(int n) {
    if (n <= 0) return false;
    while (n % 3 == 0) {
        n /= 3;
    }
    return n == 1;
}

// 方法二：数学
bool isPowerOfThreeMath(int n) {
    return n > 0 && 1162261467 % n == 0;
}
```

### 复杂度分析
- **时间复杂度**：方法一 O(log₃n)，方法二 O(1)
- **空间复杂度**：O(1)

---

## 18. 2的幂 ⭐

**LeetCode 231 | Easy | 位运算 / 数学**

### 题目描述
给定一个整数，写一个函数来判断它是否是 2 的幂次方。

### 思路分析
- **位运算法**：2 的幂的二进制表示有且仅有一个 1
  - `n > 0 and (n & (n - 1)) == 0`
  - 因为 n - 1 会把最低位的 1 变成 0，后面的 0 变成 1
- **数学法**：32 位范围内 2 的最大幂是 2³⁰ = 1073741824
  - `n > 0 and 1073741824 % n == 0`

### 代码实现

```python
def isPowerOfTwo(n: int) -> bool:
    # 位运算法
    return n > 0 and (n & (n - 1)) == 0

# 数学法
def isPowerOfTwoMath(n: int) -> bool:
    return n > 0 and 1073741824 % n == 0
```

```java
public boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

### 复杂度分析
- **时间复杂度**：O(1)
- **空间复杂度**：O(1)

---

## 19. 阶乘后的零 ⭐

**LeetCode 172 | Easy | 数学**

### 题目描述
给定一个整数 n，返回 n! 结果中尾随零的数量。

### 思路分析
- 尾随零来自因子 10 = 2 × 5
- 在阶乘中，因子 2 的数量远多于因子 5 的数量，所以只需统计因子 5 的个数
- 5 的倍数贡献一个 5，25 的倍数额外贡献一个 5，125 的倍数再额外贡献一个 5……
- 答案 = ⌊n/5⌋ + ⌊n/25⌋ + ⌊n/125⌋ + ...

### 代码实现

```python
def trailingZeroes(n: int) -> int:
    count = 0
    while n >= 5:
        n //= 5
        count += n
    return count
```

```java
public int trailingZeroes(int n) {
    int count = 0;
    while (n >= 5) {
        n /= 5;
        count += n;
    }
    return count;
}
```

```cpp
int trailingZeroes(int n) {
    int count = 0;
    while (n >= 5) {
        n /= 5;
        count += n;
    }
    return count;
}
```

### 复杂度分析
- **时间复杂度**：O(log₅n)
- **空间复杂度**：O(1)

---

## 20. 整数反转 ⭐

**LeetCode 7 | Easy | 数学**

### 题目描述
给你一个 32 位有符号整数 x，返回将 x 的数字部分反转后的结果。如果反转后整数超过 32 位有符号整数的范围 [−2³¹, 2³¹ − 1]，就返回 0。

### 思路分析
- 逐位取余，构建反转后的数字
- 关键：在每次 `result = result * 10 + digit` 之前检查是否溢出
- Python 中整数不会溢出，需要最后统一检查范围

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

```java
public int reverse(int x) {
    int result = 0;
    while (x != 0) {
        int digit = x % 10;
        // 溢出检查
        if (result > Integer.MAX_VALUE / 10 || 
            (result == Integer.MAX_VALUE / 10 && digit > 7)) return 0;
        if (result < Integer.MIN_VALUE / 10 || 
            (result == Integer.MIN_VALUE / 10 && digit < -8)) return 0;
        result = result * 10 + digit;
        x /= 10;
    }
    return result;
}
```

```cpp
int reverse(int x) {
    int result = 0;
    while (x != 0) {
        int digit = x % 10;
        if (result > INT_MAX / 10 || 
            (result == INT_MAX / 10 && digit > 7)) return 0;
        if (result < INT_MIN / 10 || 
            (result == INT_MIN / 10 && digit < -8)) return 0;
        result = result * 10 + digit;
        x /= 10;
    }
    return result;
}
```

### 复杂度分析
- **时间复杂度**：O(log₁₀|x|)，即数字的位数
- **空间复杂度**：O(1)

---

## 21. Pow(x, n) ⭐⭐

**LeetCode 50 | Medium | 快速幂**

### 题目描述
实现 pow(x, n)，即计算 x 的 n 次幂函数。

### 思路分析
- **快速幂（Binary Exponentiation）**：将指数 n 用二进制表示
  - 如果当前位为 1，将当前的 x 乘入结果
  - 每次 x 自乘（x = x²），n 右移一位
- 处理负指数：x⁻ⁿ = (1/x)ⁿ
- 注意 n = -2³¹ 时取负会溢出，先转为 long 处理

### 代码实现

```python
def myPow(x: float, n: int) -> float:
    def quick_pow(base: float, exp: int) -> float:
        result = 1.0
        while exp > 0:
            if exp & 1:
                result *= base
            base *= base
            exp >>= 1
        return result
    
    if n >= 0:
        return quick_pow(x, n)
    else:
        return 1.0 / quick_pow(x, -n)
```

```java
public double myPow(double x, int n) {
    long N = n; // 防止 n = -2^31 取负溢出
    if (N < 0) {
        x = 1 / x;
        N = -N;
    }
    
    double result = 1.0;
    while (N > 0) {
        if ((N & 1) == 1) {
            result *= x;
        }
        x *= x;
        N >>= 1;
    }
    return result;
}
```

```cpp
double myPow(double x, int n) {
    long long N = n;
    if (N < 0) {
        x = 1 / x;
        N = -N;
    }
    
    double result = 1.0;
    while (N > 0) {
        if (N & 1) {
            result *= x;
        }
        x *= x;
        N >>= 1;
    }
    return result;
}
```

### 复杂度分析
- **时间复杂度**：O(log n)，每次指数减半
- **空间复杂度**：O(1)

---

## 22. 分数到小数 ⭐⭐

**LeetCode 166 | Medium | 模拟 / 数学**

### 题目描述
给定两个整数，分别表示分数的分子 numerator 和分母 denominator，返回以字符串格式的小数结果。如果小数部分为循环小数，则将循环的部分括在括号中。

### 思路分析
- 先处理符号和整数部分
- 小数部分用**长除法**模拟：
  - 每次余数乘 10，除以分母得到下一位商
  - 用哈希表记录每个余数第一次出现的位置
  - 如果余数重复出现，说明找到了循环节
- 边界情况：分子为 0、溢出（-2³¹ / -1）、整除

### 代码实现

```python
def fractionToDecimal(numerator: int, denominator: int) -> str:
    if numerator == 0:
        return "0"
    
    result = []
    # 处理符号
    if (numerator < 0) ^ (denominator < 0):
        result.append("-")
    
    num, den = abs(numerator), abs(denominator)
    
    # 整数部分
    result.append(str(num // den))
    remainder = num % den
    
    if remainder == 0:
        return "".join(result)
    
    result.append(".")
    
    # 小数部分
    remainder_map = {}  # 余数 -> 在 result 中的位置
    while remainder != 0:
        if remainder in remainder_map:
            # 找到循环节
            idx = remainder_map[remainder]
            result.insert(idx, "(")
            result.append(")")
            break
        
        remainder_map[remainder] = len(result)
        remainder *= 10
        result.append(str(remainder // den))
        remainder %= den
    
    return "".join(result)
```

```java
public String fractionToDecimal(int numerator, int denominator) {
    if (numerator == 0) return "0";
    
    StringBuilder result = new StringBuilder();
    if ((numerator < 0) ^ (denominator < 0)) {
        result.append("-");
    }
    
    long num = Math.abs((long) numerator);
    long den = Math.abs((long) denominator);
    
    result.append(num / den);
    long remainder = num % den;
    
    if (remainder == 0) return result.toString();
    
    result.append(".");
    Map<Long, Integer> map = new HashMap<>();
    
    while (remainder != 0) {
        if (map.containsKey(remainder)) {
            int idx = map.get(remainder);
            result.insert(idx, "(");
            result.append(")");
            break;
        }
        map.put(remainder, result.length());
        remainder *= 10;
        result.append(remainder / den);
        remainder %= den;
    }
    
    return result.toString();
}
```

```cpp
string fractionToDecimal(int numerator, int denominator) {
    if (numerator == 0) return "0";
    
    string result;
    if ((numerator < 0) ^ (denominator < 0)) {
        result += "-";
    }
    
    long num = abs((long)numerator);
    long den = abs((long)denominator);
    
    result += to_string(num / den);
    long remainder = num % den;
    
    if (remainder == 0) return result;
    
    result += ".";
    unordered_map<long, int> map;
    
    while (remainder != 0) {
        if (map.count(remainder)) {
            result.insert(map[remainder], "(");
            result += ")";
            break;
        }
        map[remainder] = result.size();
        remainder *= 10;
        result += to_string(remainder / den);
        remainder %= den;
    }
    
    return result;
}
```

### 复杂度分析
- **时间复杂度**：O(den)，循环节长度最多为 den - 1
- **空间复杂度**：O(den)，哈希表存储余数

---

*专题 9 补充题目共 13 道，覆盖位运算核心技巧与数学经典算法。*
