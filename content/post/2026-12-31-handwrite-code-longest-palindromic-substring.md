---
title: "手撕代码：最长回文子串（LeetCode 5）"
date: 2026-12-31
draft: false
tags: ["算法", "LeetCode", "动态规划", "回文串", "最长回文子串"]
categories: ["手撕代码"]
description: "手撕 LeetCode 5「最长回文子串」：区间 DP，dp[i][j] 表示 s[i..j] 是否为回文，按子串长度 l 从小到大枚举，dp[i][j] = (s[i]==s[j] && dp[i+1][j-1])，O(n²) 求最长回文。"
---

## 题目

给你一个字符串 `s`，找出其中最长的**回文子串**（palindromic substring，正着读和倒着读一样的子串）。

示例：

- 输入：`s = "babad"`，输出：`"bab"`（`"aba"` 同样是合法答案）
- 输入：`s = "cbbd"`，输出：`"bb"`
- 输入：`s = "a"`，输出：`"a"`

## 思路

一个子串 `s[i..j]` 是回文串，当且仅当：

1. 首尾两个字符相等：`s[i] == s[j]`；
2. 去掉首尾后的**中间部分** `s[i+1..j-1]` 也是回文串（长度小于等于 2 时，中间为空或单字符，天然满足）。

这天然是一个「大问题依赖小问题」的递归结构，适合用**区间 DP** 求解：按子串长度从小到大，逐步判断每段是不是回文。

### 定义 dp

设 `dp[i][j]` 表示：子串 `s[i..j]`（下标 `i` 到 `j`）是否是一个**回文串**。

- 边界（长度为 1）：`dp[i][i] = true`——单个字符一定是回文。
- 转移（长度为 `l = j - i + 1`）：

```java
if (s[i] == s[j]) {
    dp[i][j] = (l <= 2) ? true : dp[i + 1][j - 1];
} else {
    dp[i][j] = false;
}
```

  - 首尾不等：直接 `false`；
  - 首尾相等且长度 ≤ 2（两个相同字符）：`true`；
  - 首尾相等且长度 > 2：取决于中间 `s[i+1..j-1]` 是否为回文。

### 遍历顺序：按长度递增

`dp[i][j]` 依赖它更短的内部区间 `dp[i+1][j-1]`，所以外层枚举**子串长度 `l`（从 2 到 n）**，内层枚举**起点 `i`**，终点 `j = i + l - 1`。这样算 `l` 时，所有更短的区间都已经被填好了。

遍历过程中用一个 `maxL` 记录「当前最长回文长度」、`begin` 记录它的起点，遇到更长的就更新；最后 `s.substring(begin, begin + maxL)` 就是答案。

## 图解演示

以 `s = "babad"` 为例，`dp` 表（只列上半三角，`i <= j`）：

```
l=1：dp[0][0]=dp[1][1]=...=dp[4][4]=true           // 单字符
l=2：比较 s[i] 与 s[i+1]
     dp[0][1]="ba"→false  dp[1][2]="ab"→false
     dp[2][3]="ba"→false  dp[3][4]="ad"→false
l=3：dp[i][j] = (s[i]==s[j]) && dp[i+1][j-1]
     dp[0][2]="bab"：b==b 且 dp[1][1]=true → true，maxL=3，begin=0 ✅
     dp[1][3]="aba"：a==a 且 dp[2][2]=true → true
     dp[2][4]="bad"：b!=d → false
l=4：dp[0][3]="baba"：b!=a → false
     dp[1][4]="abad"：a!=d → false
l=5：dp[0][4]="babad"：b==d 不等 → false
```

| 起点 \ 长度 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| i=0 | T(b) | F(ba) | **T(bab)** | F(baba) | F(babad) |
| i=1 | T(a) | F(ab) | T(aba) | F(abad) | |
| i=2 | T(b) | F(ba) | F(bad) | | |
| i=3 | T(a) | F(ad) | | | |
| i=4 | T(d) | | | | |

最早在长度 3 时命中 `dp[0][2] = true`，得到 `"bab"`（长度 3），返回 `"bab"` ✅。

再举一个偶数长度回文的例子 `s = "cbbd"`：

```
l=2：dp[1][2]="bb"：b==b 且 l<=2 → true，maxL=2，begin=1 ✅
其余长度均无回文，最终返回 "bb"。
```

## 代码

```java
class Solution {
    public String longestPalindrome(String s) {
        int n = s.length();
        if (n < 2) {
            return s;                                // 空串或单字符本身就是回文
        }
        boolean[][] dp = new boolean[n][n];
        for (int i = 0; i < n; i++) {
            dp[i][i] = true;                         // 长度为 1 的子串都是回文
        }
        int maxL = 1;                                // 当前最长回文长度
        int begin = 0;                               // 其起点
        for (int l = 2; l <= n; l++) {               // 枚举子串长度
            for (int i = 0; i < n; i++) {            // 枚举起点
                int j = i + l - 1;                   // 终点
                if (j >= n) {
                    break;                           // 越界，结束该长度
                }
                if (s.charAt(i) == s.charAt(j)) {    // 首尾相等
                    if (l <= 2) {
                        dp[i][j] = true;             // 两个相同字符
                    } else {
                        dp[i][j] = dp[i + 1][j - 1]; // 取决于内部子串
                    }
                } else {
                    dp[i][j] = false;                // 首尾不等
                }
                if (dp[i][j] && l > maxL) {          // 命中且更长
                    maxL = l;
                    begin = i;
                }
            }
        }
        return s.substring(begin, begin + maxL);
    }
}
```

## 复杂度分析

- **时间复杂度**：O(n²)。枚举长度和起点两重循环，共约 n²/2 个区间，每格 O(1) 转移。
- **空间复杂度**：O(n²)。`dp` 二维布尔表；可以只保留对角线上方，但量级不变。

## 小结

这道题是「区间 DP」判断回文的经典题，三个点记牢：

1. **状态 `dp[i][j]` = s[i..j] 是否为回文**，边界 `dp[i][i] = true`（单字符）。
2. **转移**：首尾相等时 `dp[i][j] = dp[i+1][j-1]`（长度 ≤2 直接 true），不等则为 false。
3. **按长度 `l` 递增枚举**：`dp[i][j]` 依赖更短的内部区间，先短后长才能保证被依赖的状态已算好。

延伸一下，这题最常见的另一种解法是**中心扩展**（Manacher 是它的最优解）：

- **中心扩展**：回文分「单字符中心」和「双字符中心」两种，对每个中心向两边扩展，空间从 O(n²) 降到 O(1)，时间复杂度同为 O(n²)。
- **Manacher 算法**：线性 O(n)，通过维护最右回文边界和对称性跳过重复比较，是这类题的最优解，但代码较难手写。

面试手写时，区间 DP（或中心扩展）足够；把「按长度枚举」的遍历顺序和「首尾相等看内部」的转移记牢，这道题就稳了。
