# Solutions 题解

先按 LeetCode 75 的 22 类排列，之后加 NeetCode 150。每题：思路、易错点、复杂度、代码。每类的套路模板和我的思考过程见 [patterns.md](./patterns.md)。

---

## 1. Array / String 数组/字符串

### 1768. Merge Strings Alternately 交替合并字符串 (Easy)

[题目链接](https://leetcode.com/problems/merge-strings-alternately/)

- 套路：一个指针 i 从左往右，两个单词轮流放字母
- 易错：工具后面跟圆括号 ()，取第几个用方括号 [] —— `"".join(res)`、`res.append(word1[i])`
- 时间 O(m + n)，空间 O(m + n)

```python
class Solution:
    def mergeAlternately(self, word1: str, word2: str) -> str:
        res = []
        i = 0
        while i < len(word1) or i < len(word2):
            if i < len(word1):
                res.append(word1[i])
            if i < len(word2):
                res.append(word2[i])
            i = i + 1
        return "".join(res)
```

### 1071. Greatest Common Divisor of Strings 字符串的最大公因子 (Easy)

[题目链接](https://leetcode.com/problems/greatest-common-divisor-of-strings/)

- 思路：str1 + str2 != str2 + str1 → 没有共同单元；单元长度 = 两个长度的最大公约数 gcd
- 时间 O(m + n)，空间 O(m + n)

```python
from math import gcd


class Solution:
    def gcdOfStrings(self, str1: str, str2: str) -> str:
        if str1 + str2 != str2 + str1:
            return ""
        k = gcd(len(str1), len(str2))
        return str1[:k]
```

### 1431. Kids With the Greatest Number of Candies 拥有最多糖果的孩子 (Easy)

[题目链接](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/)

- 思路：先找最大值 m，每个孩子加上 extraCandies 后和 m 比；比较的结果本身就是 True / False
- 时间 O(n)，空间 O(n)

```python
from typing import List


class Solution:
    def kidsWithCandies(self, candies: List[int], extraCandies: int) -> List[bool]:
        m = max(candies)
        return [c + extraCandies >= m for c in candies]
```

### 605. Can Place Flowers 种花问题 (Easy)

[题目链接](https://leetcode.com/problems/can-place-flowers/)

- 思路：贪心，能种就种；左右都空才能种
- 易错：or 的顺序 —— 安全检查（是不是边上）放前面，挡住后面越界的取值
- 时间 O(n)，空间 O(1)

```python
from typing import List


class Solution:
    def canPlaceFlowers(self, flowerbed: List[int], n: int) -> bool:
        count = 0
        for i in range(len(flowerbed)):
            if flowerbed[i] == 0:
                left_empty = (i == 0) or (flowerbed[i - 1] == 0)
                right_empty = (i == len(flowerbed) - 1) or (flowerbed[i + 1] == 0)
                if left_empty and right_empty:
                    flowerbed[i] = 1
                    count = count + 1
        return count >= n
```

### 345. Reverse Vowels of a String 反转字符串中的元音字母 (Easy)

[题目链接](https://leetcode.com/problems/reverse-vowels-of-a-string/)

- 套路：双指针，相向而行（left 从左、right 从右，往中间走，碰头就停）
- 第一遍练写（2026-11-15）忘了 while → 只走一步就 return
- 时间 O(n)，空间 O(n)

```python
class Solution:
    def reverseVowels(self, s: str) -> str:
        vowels = set("aeiouAEIOU")
        chars = list(s)
        left = 0
        right = len(chars) - 1
        while left < right:
            if chars[left] not in vowels:
                left = left + 1
            elif chars[right] not in vowels:
                right = right - 1
            else:
                chars[left], chars[right] = chars[right], chars[left]
                left = left + 1
                right = right - 1
        return "".join(chars)
```

### 151. Reverse Words in a String 反转字符串中的单词 (Medium)

[题目链接](https://leetcode.com/problems/reverse-words-in-a-string/)

- 思路：split() 切成单词 → reversed() 倒过来 → " ".join() 用一个空格拼回
- 易错：split() 括号要空着（自动去掉首尾和多余空格）；split(" ") 会切出空字符串 ''
- 和 NLP 的关系：清理空格 = text normalization，split() = 最简单的 tokenization
- 时间 O(n)，空间 O(n)

```python
class Solution:
    def reverseWords(self, s: str) -> str:
        words = s.split()
        return " ".join(reversed(words))
```

### 238. Product of Array Except Self 除自身以外数组的乘积 (Medium)

[题目链接](https://leetcode.com/problems/product-of-array-except-self/)

- 题目：盖住一格，把剩下的数乘起来；不许用除法，要 O(n)
- 思路（三步，先学这个版本）：左边一排存每格的"左边乘积" → 右边一排存"右边乘积"（写法和左边对称）→ 逐格 左 × 右
- 套路：前缀积 / 后缀积（第 4 类前缀和的乘法版），见 patterns.md
- 易错：每格先抄、再乘（顺序反了会把自己算进去）；起点 left = 1、right = 1（乘法里"还没有数"是 1，写 0 会全变 0）
- 省空间版（Follow up，O(1) 额外空间）：不另开 right_products，把右边乘积直接乘进 answer，熟了再看
- 时间 O(n)，空间 O(n)

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        n = len(nums)

        left_products = [1] * n
        left = 1
        for i in range(n):
            left_products[i] = left
            left = left * nums[i]

        right_products = [1] * n
        right = 1
        for i in reversed(range(n)):
            right_products[i] = right
            right = right * nums[i]

        answer = []
        for i in range(n):
            answer.append(left_products[i] * right_products[i])
        return answer
```

### 334. Increasing Triplet Subsequence 递增的三元子序列 (Medium)

[题目链接](https://leetcode.com/problems/increasing-triplet-subsequence/)

- 题目：有没有三个数，位置从左到右、数字越来越大（严格变大，相等不算）；只问有没有，找到一组就 True
- 思路：first = 目前见过的最小；second = 在某个更小的数后面出现的第二小。来一个数：比 first 小 → 更新 first；否则比 second 小 → 更新 second；比两个都大 → 凑齐三个，True
- 起始值：first、second 都放 float("inf") 无穷大（找最小从最大的开始，第一个数一定能顶掉它）
- 易错：必须用 <=，不能用 <（第一遍提交写成 <，挂在全是 1 的测试：相等的数掉到下一档，1 < 1 < 1 被当成 True）
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def increasingTriplet(self, nums: List[int]) -> bool:
        first = float("inf")
        second = float("inf")
        for num in nums:
            if num <= first:
                first = num
            elif num <= second:
                second = num
            else:
                return True
        return False
```

### 443. String Compression 压缩字符串 (Medium)

[题目链接](https://leetcode.com/problems/string-compression/)

- 题目：连续重复的字母 → 字母 + 个数（1 个不写个数；10 个以上拆成多位，12 → '1' '2'）；直接写回 chars（覆盖着写），返回新长度；超出返回长度的格子不用管
- 思路：三根手指，每组做三步「数、写、跳」
  - 数：j 从 i 同一格出发往后走，停在重复的字母之后、新开始的字母那里 → 个数 = j - i（j 自己不算，不用 + 1）
  - 写：在 write 格写字母；个数 > 1 时 str(个数) 一位一位写进去；每写一格 write 走一步
  - 跳：i = j，去下一组
- 为什么覆盖不出错：写的格数不会比读的多，write 永远不会跑到 i 前面
- i 和 write 都从 0 开始但会分开：i 记读到哪（会跳），write 记写到哪；return 的是 write
- ch = chars[i] 只是为了好读，直接写 chars[i] 也对
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def compress(self, chars: List[str]) -> int:
        write = 0
        i = 0
        while i < len(chars):
            ch = chars[i]
            j = i
            while j < len(chars) and chars[j] == ch:
                j = j + 1
            chars[write] = ch
            write = write + 1
            if j - i > 1:
                for d in str(j - i):
                    chars[write] = d
                    write = write + 1
            i = j
        return write
```

## 2. Two Pointers 双指针

### 283. Move Zeroes 移动零 (Easy)

[题目链接](https://leetcode.com/problems/move-zeroes/)

- 题目：把所有 0 移到末尾，非零数保持原来的相对顺序（relative order）；必须原地改（in place），函数不 return
- 思路：快慢两根手指，同向走
  - slow = 下一个非零数该放第几格（不是“0 在哪”）；一开始还没放过，所以是 0
  - fast 从头扫到尾；遇到非零数 → 和 slow 那格交换，slow 往前一格
  - slow 落后 fast 时，slow 那格一定是 0 → 0 一个一个被换到后面
- 交换 `nums[slow], nums[fast] = nums[fast], nums[slow]`：先把右边两个值都拿到手，再放进左边
- 每一圈用的是交换后的 nums（原地改，只有一个 list）
- 易错：交换只看 slow 和 fast 的格子号，不是把数挪到“最近的 0”；卡住先在数字上面写出格子号 0 1 2 3 4
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def moveZeroes(self, nums: List[int]) -> None:
        slow = 0
        for fast in range(len(nums)):
            if nums[fast] != 0:
                nums[slow], nums[fast] = nums[fast], nums[slow]
                slow = slow + 1
```

### 392. Is Subsequence 判断子序列 (Easy)

[题目链接](https://leetcode.com/problems/is-subsequence/)

- 题目：s 是不是 t 的子序列：从 t 里删掉一些字母（可以一个都不删），不打乱剩下字母的相对位置，能不能得到 s（"ace" 是 "abcde" 的子序列，"aec" 不是）
- 思路：两根手指，同向走，各管一个字符串
  - ch 走 t：`for ch in t`，每圈一格
  - i 指着 s = 下一个要找的字母；每圈只和 `s[i]` 这一个比，匹配上才 i + 1
  - 隔开的字母：ch 照样走过去，i 原地等着
  - 顺序乱了找不到：两根手指都只往前、不回头，i 一次只找一个
- `i < len(s)` 每圈检查 i 还在不在 s 里（全找到后再读 s[i] 会 IndexError）；写在 and 前面：前面不成立就不看后面
- `return i == len(s)`：== 自己就给出 True / False
- 易错：第一次提交写成 `i = 1` → Wrong Answer 16 / 23，挂在 s = ""（应返回 True）。i = 1 跳过了 s[0]；从头开始的手指起点是 0。题目说 can be none → 想到空字符串
- 时间 O(len(t))，空间 O(1)

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = 0
        for ch in t:
            if i < len(s) and s[i] == ch:
                i = i + 1
        return i == len(s)
```

### 11. Container With Most Water 盛最多水的容器 (Medium)

[题目链接](https://leetcode.com/problems/container-with-most-water/)

- 题目：每个数 = 一根竖线，下标 = 位置，值 = 高度；挑两根线和 x 轴组成桶，求最多装多少水。may not slant = 不允许倾斜 → 水只能到矮的那根
- 水量 = 宽 × 高
  - 宽 = 两根线的**下标相减**（不是数中间夹了几根）
  - 高 = 两根里**矮的那根**（短板）
- 思路：两根手指，相向走
  - 先站两头（最宽），算水量，存进 best
  - 每次扔掉**矮的那根**：它对面已经是离它最远的线，以后再配谁都更窄、水高也超不过它自己 → 它已交出最好成绩
  - 高的留着；对面出现更高的线，它变成矮的一边，就轮到它走
- 直接遍历（两层 for，每两根都配）答案也对，但 10 万根线 ≈ 50 亿次会超时；双指针最多 n 次
- 易错 / 我卡住的地方：
  - 两根一样高的 8，靠下标分辨（我先算成第二个 8 配 7 = 14，第一个 8 配 7 才是 49）
  - 扔掉 7 不会丢 49：每圈**先算、先存进 best、最后才扔**
  - `if` 不是“小于才移动”，每圈一定动一边，`if` 只是挑动哪边；一样高走 else
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def maxArea(self, height: List[int]) -> int:
        left = 0
        right = len(height) - 1
        best = 0
        while left < right:
            width = right - left
            h = min(height[left], height[right])
            water = width * h
            best = max(best, water)
            if height[left] < height[right]:
                left = left + 1
            else:
                right = right - 1
        return best
```

### 1679. Max Number of K-Sum Pairs K 和数对的最大数目 (Medium)

[题目链接](https://leetcode.com/problems/max-number-of-k-sum-pairs/)

- 题目：一次操作 = 挑两个和等于 k 的数删掉（每个数只能用一次），最多能做几次（[3,1,3,4,3]，k = 6 → 三个 3 只能配一对 → 1）
- 思路：**先排序**，再两根手指相向走
  - 排序后最左 = 最小、最右 = 最大，下面三条才成立（原数组左右谁大谁小不一定）
  - 和 < k：太小 → left + 1 换大的；左边这个数跟最大的配都不够，跟谁配都不够 → 扔掉
  - 和 > k：太大 → right − 1 换小的；右边这个数跟最小的配都太大 → 扔掉
  - 和 = k：配成一对，count + 1，两个数用掉了 → 两边都往里走
- 和 11 同一个骨架：相向走、每步扔掉一个“已经没用”的数；11 扔矮的，这题看和比 k 小还是大
- 时间 O(n log n)（排序），空间 O(1)

```python
class Solution:
    def maxOperations(self, nums: List[int], k: int) -> int:
        nums.sort()
        left = 0
        right = len(nums) - 1
        count = 0
        while left < right:
            s = nums[left] + nums[right]
            if s == k:
                count = count + 1
                left = left + 1
                right = right - 1
            elif s < k:
                left = left + 1
            else:
                right = right - 1
        return count
```

## 3. Sliding Window 滑动窗口

### 643. Maximum Average Subarray I 子数组最大平均数 I (Easy)

[题目链接](https://leetcode.com/problems/maximum-average-subarray-i/)

- 题目：找长度正好是 k 的连续子数组（contiguous subarray），返回最大的平均值；误差小于 10^-5 算对（除法有小数，写代码不用管）
- 每段长度都是 k → 和最大的那段平均也最大 → 先找最大的和，最后除以 k
- 思路：长度 k 的框（窗口）每次往右挪一格
  - 第一个窗口：`sum(nums[:k])`，前 k 个（切片 [开始:结束] 顾头不顾尾）
  - 挪一格只变两个数：新的和 = 旧的和 + 进来的 − 出去的，不用重新加 k 个
  - 进来 `nums[i]`，出去 `nums[i - k]`：两个下标正好差 k（隔着一个窗口的长度）
- `for i in range(k, len(nums))`：i = 新进来的数；0～k−1 已经在第一个窗口里，所以从 k 开始
- 易错：
  - `range(k, len(nums))` 不要 −1：range 自己不取结尾；`right = len(nums) - 1` 是直接当门牌号才要 −1
  - `i - k` 搞不清就代 i = 4 进去算，不要在脑子里加 1 减 1
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def findMaxAverage(self, nums: List[int], k: int) -> float:
        window = sum(nums[:k])
        best = window
        for i in range(k, len(nums)):
            window = window + (nums[i] - nums[i - k])
            best = max(best, window)
        return best / k
```

### 1456. Maximum Number of Vowels in a Substring of Given Length 定长子串中元音的最大数目 (Medium)

[题目链接](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)

- 题目：s 里所有长度为 k 的子串（substring，连续的一段）中，元音字母（a、e、i、o、u）最多有几个
- 思路：和 643 同一个定长窗口，框里算的不是“和”，而是“元音有几个”
  - 第一段（还没滑）：数前 k 个字母里有几个元音 → count，也放进 best
  - 第二段（开始滑）：进来的 `s[i]` 是元音 +1，出去的 `s[i - k]` 是元音 −1
- `vowels = set("aeiou")`：set() 是 Python 自带函数，装成集合 {a, e, i, o, u}，只用来问“在不在”
- 用**两个 if**，不是 if / elif：进来、出去可能都是元音，两件事都要做
- 压缩写法（认识就行）：`sum(1 for ch in s[:k] if ch in vowels)`；`count + ((s[i] in vowels) - (s[i - k] in vowels))`（True 当 1、False 当 0）
- 易错：
  - `range(3, 9)` → 3, 4, 5, 6, 7, 8：**包含开头、不包含结尾**（我以为两头都不包含）；不确定就 `print(list(range(3, 9)))`
  - 下标 + 1 = 第几个：k = 3、i = 3（第 4 个）进来，i − k = 0（第 1 个）出去
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def maxVowels(self, s: str, k: int) -> int:
        vowels = set("aeiou")
        count = 0
        for ch in s[:k]:
            if ch in vowels:
                count = count + 1
        best = count
        for i in range(k, len(s)):
            if s[i] in vowels:
                count = count + 1
            if s[i - k] in vowels:
                count = count - 1
            best = max(best, count)
        return best
```

### 1004. Max Consecutive Ones III 最大连续 1 的个数 III (Medium)

[题目链接](https://leetcode.com/problems/max-consecutive-ones-iii/)

- 题目：只含 0 和 1 的数组，最多把 k 个 0 翻成 1，连续的 1 最多有几个（1's 的 's 是复数，不是“的”）
- 💡 换个说法（这题的关键）：找最长的一段，里面 0 不超过 k 个；不用真的去翻。不是找“1 多的地方”，是找“0 少的长区间”
- 思路：第一道**可变长窗口**（k 不是框长，是框里最多几个 0）
  - 右边：每步往右扩一格；拉进来的是 0 → zeros + 1
  - 左边：zeros > k 时往右缩，直到 0 不超过 k 个；扔出去的是 0 → zeros − 1
  - 每步记框长 `right - left + 1`，留最长的
  - 像吃东西：右边每步吃一个，吃撑了左边才吐，吐到不撑为止
- 缩用 `while`：可能连着缩好几格（挡在 0 前面的 1 也要扔，框必须连续）
- `left = left + 1` 在 if 外面：扔的是 1 也照样挪
- 框长 +1：两头都包含（left = 4、right = 9 → 6 个），又是差一
- 一样长的两段不用选：题目只要长度，best 只记成绩
- 时间 O(n)（left、right 各最多走 n 步），空间 O(1)

```python
class Solution:
    def longestOnes(self, nums: List[int], k: int) -> int:
        left = 0
        zeros = 0
        best = 0
        for right in range(len(nums)):
            if nums[right] == 0:
                zeros = zeros + 1
            while zeros > k:
                if nums[left] == 0:
                    zeros = zeros - 1
                left = left + 1
            best = max(best, right - left + 1)
        return best
```

### 1493. Longest Subarray of 1's After Deleting One Element 删掉一个元素以后全为 1 的最长子数组 (Medium)

[题目链接](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/)

- 题目：只含 0 和 1 的数组，**必须**删掉一个元素，删完后最长的全 1 连续段有多长；没有 1 返回 0
- 换个说法：就是 1004 的 k = 1——找最长的一段，里面 0 不超过 1 个；框里那个 0 就是要删的
- 和 1004 唯一不同：1004 是“翻”，翻完长度不变；这题是“删”，删完少一格 → 框长 `right - left + 1` 再减 1 = `right - left`
- 代码没真删任何东西：删 = 长度少 1；“翻”“删”都只在脑子里做，代码只算长度
- 全是 1 也对：[1,1,1] 框长 3，必须删一个 → 2
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def longestSubarray(self, nums: List[int]) -> int:
        left = 0
        zeros = 0
        best = 0
        for right in range(len(nums)):
            if nums[right] == 0:
                zeros = zeros + 1
            while zeros > 1:
                if nums[left] == 0:
                    zeros = zeros - 1
                left = left + 1
            best = max(best, right - left)
        return best
```

## 4. Prefix Sum 前缀和

### 1732. Find the Highest Altitude 找到最高海拔 (Easy)

[题目链接](https://leetcode.com/problems/find-the-highest-altitude/)

- 题目：骑车从海拔 0 出发，gain[i] = 第 i 段路的海拔变化（可正可负），求途中到达的最高海拔
- 思路：前缀和 = 从头一路加到这里
  - altitude 记当前海拔，每走一段加上这段的 gain
  - best 记见过的最高海拔
  - 注意：起点 0 也可能是最高的（例 2：gain 全是负数 → 最高就是 0）
- 为什么叫前缀和：每个点的海拔 = gain[0] + gain[1] + … + gain[i-1]，就是 gain 的前缀和
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def largestAltitude(self, gain: List[int]) -> int:
        altitude = 0
        best = 0
        for g in gain:
            altitude = altitude + g
            best = max(best, altitude)
        return best
```

### 724. Find Pivot Index 寻找数组的中心下标 (Easy)

[题目链接](https://leetcode.com/problems/find-pivot-index/)

- 题目：找一个位置（pivot index），使得它左边所有数的和 = 右边所有数的和；pivot 自己不算在任何一边。返回最左边的，没有返回 -1
- 思路：
  - 先算总和 total
  - 从左往右走，left_sum 记左边的和
  - 右边的和 = total - left_sum - nums[i]（总和 - 左边 - 自己）
  - 相等就返回 i；否则把 nums[i] 加进左边，继续下一格
- 易错：先比较，再把 nums[i] 加进左边（顺序不能换，否则会把 pivot 自己算进左边）
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def pivotIndex(self, nums: List[int]) -> int:
        total = sum(nums)
        left_sum = 0
        for i in range(len(nums)):
            right_sum = total - left_sum - nums[i]
            if left_sum == right_sum:
                return i
            left_sum += nums[i]
        return -1
```

## 5. Hash Map / Set 哈希表/集合

### 2215. Find the Difference of Two Arrays 找出两数组的不同 (Easy)

[题目链接](https://leetcode.com/problems/find-the-difference-of-two-arrays/)

- 题目：返回两个列表，分别是 nums1 独有的数 和 nums2 独有的数（去重）
- 思路：用 set
  - set() 自动去重
  - 集合减法 s1 - s2 = 在 s1 里但不在 s2 里
  - list() 把集合转回列表
- 如果没有独有的数，返回空列表 []
- 时间 O(n + m)，空间 O(n + m)

```python
class Solution:
    def findDifference(self, nums1: List[int], nums2: List[int]) -> List[List[int]]:
        s1, s2 = set(nums1), set(nums2)
        return [list(s1 - s2), list(s2 - s1)]
```

### 1207. Unique Number of Occurrences 独一无二的出现次数 (Easy)

[题目链接](https://leetcode.com/problems/unique-number-of-occurrences/)

- 题目：每个数字的出现次数是否都不一样
- 思路：
  - Counter(arr) 数每个数出现几次
  - count.values() 拿出所有次数
  - 放进 set 去重后数量不变 → 没有重复
- 时间 O(n)，空间 O(n)

```python
from collections import Counter

class Solution:
    def uniqueOccurrences(self, arr: List[int]) -> bool:
        count = Counter(arr)
        times = count.values()
        return len(times) == len(set(times))
```

### 1657. Determine if Two Strings Are Close 确定两个字符串是否接近 (Medium)

[题目链接](https://leetcode.com/problems/determine-if-two-strings-are-close/)

- 题目：两个字符串能否通过以下两种操作互相变换：
  - 操作 1：交换任意两个字符的位置
  - 操作 2：把所有的某个字母换成另一个字母（互换）
- 思路：
  - 操作 1 可以任意排列 → 只要字母种类和次数的"组合"相同就行
  - 操作 2 可以互换次数 → 次数可以重新分配，但总的次数组合不变
  - 条件：① 字母种类相同 ② 次数排序后相同
- 时间 O(n)，空间 O(1)（字母最多 26 种）

```python
from collections import Counter

class Solution:
    def closeStrings(self, word1: str, word2: str) -> bool:
        c1, c2 = Counter(word1), Counter(word2)
        same_letters = set(c1) == set(c2)
        same_counts = sorted(c1.values()) == sorted(c2.values())
        return same_letters and same_counts
```

### 2352. Equal Row and Column Pairs 相等行列对 (Medium)

[题目链接](https://leetcode.com/problems/equal-row-and-column-pairs/)

- 题目：给一个 n × n 矩阵，返回有多少对 (行, 列) 完全相同
- 思路：
  - 把每一行转成 tuple（list 不能当字典键），用 Counter 数每种行出现几次
  - zip(*grid) 转置矩阵，拿出每一列
  - 对每一列，查它在行的计数里出现几次，加起来就是答案
- 时间 O(n²)，空间 O(n²)

```python
from collections import Counter

class Solution:
    def equalPairs(self, grid: List[List[int]]) -> int:
        rows = Counter()
        for row in grid:
            tup = tuple(row)
            rows[tup] += 1
        count = 0
        for col in zip(*grid):
            count += rows[col]
        return count
```

## 6. Stack 栈

### 2390. Removing Stars From a String 从字符串中移除星号 (Medium)

[题目链接](https://leetcode.com/problems/removing-stars-from-a-string/)

- 题目：每个 `*` 删掉自己和左边最近的一个字母，返回处理后的字符串
- 思路：
  - "删掉左边最近的" = 删掉栈顶，所以用栈
  - 遇到字母就压栈（append），遇到 `*` 就弹栈（pop）
  - 最后栈里剩下的拼成字符串
- 时间 O(n)，空间 O(n)

```python
class Solution:
    def removeStars(self, s: str) -> str:
        stack = []
        for ch in s:
            if ch == "*":
                stack.pop()
            else:
                stack.append(ch)
        return "".join(stack)
```

### 735. Asteroid Collision 小行星碰撞 (Medium)

[题目链接](https://leetcode.com/problems/asteroid-collision/)

- 题目：小行星碰撞，绝对值是大小，正负是方向（正=右，负=左），小的爆炸，一样大都爆炸
- 思路：
  - 只有"栈顶向右、新来的向左"才会撞
  - 四个条件：`alive and a < 0 and stack and stack[-1] > 0`
  - 比大小用绝对值：`stack[-1]` vs `-a`
- 时间 O(n)，空间 O(n)

```python
class Solution:
    def asteroidCollision(self, asteroids: List[int]) -> List[int]:
        stack = []
        for a in asteroids:
            alive = True
            while alive and a < 0 and stack and stack[-1] > 0:
                if stack[-1] < -a:
                    stack.pop()
                elif stack[-1] == -a:
                    stack.pop()
                    alive = False
                else:
                    alive = False
            if alive:
                stack.append(a)
        return stack
```

### 394. Decode String 字符串解码 (Medium)

[题目链接](https://leetcode.com/problems/decode-string/)

- 题目：`k[encoded_string]` 表示括号里的内容重复 k 次，可嵌套
- 思路：
  - 遇到 `[`：把当前 (cur, num) 存进栈，清空重新开始
  - 遇到 `]`：从栈取回 (prev, k)，cur = prev + cur * k
  - 数字可能是多位：`num = num * 10 + int(ch)`
- 时间 O(输出长度)，空间 O(输出长度)

```python
class Solution:
    def decodeString(self, s: str) -> str:
        stack = []
        cur = ""
        num = 0
        for ch in s:
            if ch.isdigit():
                num = num * 10 + int(ch)
            elif ch == "[":
                stack.append((cur, num))
                cur, num = "", 0
            elif ch == "]":
                prev, k = stack.pop()
                cur = prev + cur * k
            else:
                cur += ch
        return cur
```

## 7. Queue 队列

### 933. Number of Recent Calls 最近的请求次数 (Easy)

[题目链接](https://leetcode.com/problems/number-of-recent-calls/)

- 题目：设计 RecentCounter 类，ping(t) 记录时间 t 的请求，返回最近 3000 毫秒内的请求数
- 思路：
  - 请求按时间顺序来，旧的先过期 → 先进先出，用队列
  - 每次 ping：把 t 放到队尾，从队头弹出所有 < t - 3000 的旧请求
  - 队列长度就是答案
- 为什么用 deque 不用 list：popleft() 是 O(1)，list.pop(0) 是 O(n)
- 时间 O(1) 均摊，空间 O(3000)

```python
from collections import deque

class RecentCounter:
    def __init__(self):
        self.q = deque()

    def ping(self, t: int) -> int:
        self.q.append(t)
        while self.q[0] < t - 3000:
            self.q.popleft()
        return len(self.q)
```

### 649. Dota2 Senate (Medium)

[题目链接](https://leetcode.com/problems/dota2-senate/)

- 题目：两党（R 和 D）轮流行动，轮到的人可以禁掉对方一人，被禁的人出局，最后剩哪队哪队赢
- 思路：
  - 用两个队列存两党的位置，位置小的先行动
  - 每次各取队头比大小，小的先动禁掉对方
  - 赢的人 +n 放回队尾（表示下一轮）
  - 哪个队列先空，对方赢
- 时间 O(n)，空间 O(n)

```python
from collections import deque

class Solution:
    def predictPartyVictory(self, senate: str) -> str:
        n = len(senate)
        radiant, dire = deque(), deque()
        for i, c in enumerate(senate):
            if c == "R":
                radiant.append(i)
            else:
                dire.append(i)
        while radiant and dire:
            r, d = radiant.popleft(), dire.popleft()
            if r < d:
                radiant.append(r + n)
            else:
                dire.append(d + n)
        if radiant:
            return "Radiant"
        else:
            return "Dire"
```

## 8. Linked List 链表

### 2095. Delete the Middle Node of a Linked List 删除链表的中间节点 (Medium)

[题目链接](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/)

- 题目：给你链表头节点，删除中间节点（下标 ⌊n/2⌋），返回修改后的头节点
- 思路：
  - 快慢指针：fast 每次走 2 步，slow 每次走 1 步
  - 要删中间，必须停在中间的前一个（链表不能回头）
  - 让 fast 提前 2 步开始（head.next.next），slow 就会少走 1 步，停在前一个
  - 删除：slow.next = slow.next.next
  - 返回 head = 返回整个链表
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def deleteMiddle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head.next:
            return None
        slow = head
        fast = head.next.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        slow.next = slow.next.next
        return head
```

### 328. Odd Even Linked List 奇偶链表 (Medium)

[题目链接](https://leetcode.com/problems/odd-even-linked-list/)

- 题目：把链表所有奇数位置的节点放前面，偶数位置的放后面，保持相对顺序，O(1) 空间
- 思路：
  - 用两条链：odd 串奇数位置，even 串偶数位置
  - even_head 记住偶数链的开头，最后接上
  - 循环里交替改箭头：odd.next 跳过偶数，even.next 跳过奇数
  - 最后 odd.next = even_head 把两条链接起来
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def oddEvenList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head:
            return None
        odd = head
        even_head = head.next
        even = head.next
        while even and even.next:
            odd.next = even.next
            odd = odd.next
            even.next = odd.next
            even = even.next
        odd.next = even_head
        return head
```

### 206. Reverse Linked List 反转链表 (Easy)

[题目链接](https://leetcode.com/problems/reverse-linked-list/)

- 题目：给你单链表的头节点，把链表反转，返回新的头节点
- 思路：
  - 三个变量：left（已反转部分的头）、cur（当前节点）、temp（存下一个）
  - 每轮把当前箭头掉头：cur.next = left
  - 然后 left 和 cur 都往前走
  - 手画一遍最清楚
- 时间 O(n)，空间 O(1)

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        left, cur = None, head
        while cur:
            temp = cur.next
            cur.next = left
            left = cur
            cur = temp
        return left
```

### 2130. Maximum Twin Sum of a Linked List 链表最大孪生和 (Medium)

[题目链接](https://leetcode.com/problems/maximum-twin-sum-of-a-linked-list/)

- 题目：链表长度 n 为偶数，第 i 个和第 n-1-i 个是孪生节点，返回最大的孪生和
- 思路：TODO
- 时间 O(n)，空间 O(n)

```python
# TODO
```
