---
title: "手撕代码：单词拆分（LeetCode 139）"
date: 2026-12-30
draft: false
tags: ["算法", "LeetCode", "动态规划", "字符串", "单词拆分"]
categories: ["手撕代码"]
description: "手撕 LeetCode 139「单词拆分」：dp[r] 表示 s 的前 r 个字符能否被词典拆出，枚举切分点 l，看左半能否拆、右半是否在词典里，O(n²) 判定。"
---

## 题目

给你一个字符串 `s` 和一个字符串列表 `wordDict`，判断 `s` 是否**可以由 `wordDict` 中的单词拼接而成**。

注意：`wordDict` 中的每个单词可以重复使用，且词典里没有重复单词。

示例：

- 输入：`s = "leetcode"`，`wordDict = ["leet", "code"]`，输出：`true`（可拆为 `"leet" + "code"`）
- 输入：`s = "applepenapple"`，`wordDict = ["apple", "pen"]`，输出：`true`
- 输入：`s = "catsandog"`，`wordDict = ["cats", "dog", "sand", "and", "cat"]`，输出：`false`

## 思路

字符串能拆，本质是「**能否用若干段词典里的单词，恰好拼满整串**」。这类「前一段的结果决定后一段」的问题，天然适合动态规划。

### 定义 dp

设 `dp[r]` 表示：`s` 的前 `r` 个字符（即 `s.substring(0, r)`）**能否**被 `wordDict` 拆出。

- 边界：`dp[0] = true`——空串一定能拆（什么都不拼）。
- 目标：`dp[n]`，`n = s.length()`。

### 转移：枚举最后一个单词的起点

要判断 `dp[r]`，想象最后一段是 `s.substring(l, r)`，那么只要同时满足两件事：

1. 前面 `s.substring(0, l)` 能拆出，即 `dp[l] == true`；
2. 最后这段 `s.substring(l, r)` 本身是词典里的一个单词。

只要存在**任意一个** `l ∈ [0, r)` 同时满足这两条，`dp[r]` 就为 `true`：

```java
dp[r] = 存在 l ∈ [0, r)，使得 dp[l] && set.contains(s.substring(l, r))
```

代码里用双层循环实现：外层 `r` 从 1 到 `n`，内层 `l` 从 0 到 `r - 1`。找到就 `break`，因为一旦 `dp[r]` 成立就无需再找。

### 为什么要用 HashSet

词典查询 `wordDict.contains(...)` 是 O(m)（m 为词典长度）的线性查找，会被内层循环放大成 O(n²·m)。先 `new HashSet<>(wordDict)` 把查询压到**平均 O(1)**，整体才有 O(n²) 的复杂度。

## 图解演示

以 `s = "leetcode"`、`wordDict = ["leet", "code"]` 为例。

```
dp[0]=true（空串）
r=1 "l"      ：l=0 → dp[0]&&"l"∈set?  否 → dp[1]=false
r=2 "le"     ：l=0 → dp[0]&&"le"∈set? 否 → dp[2]=false
r=3 "lee"    ：l=0 → "lee"∈set? 否 → dp[3]=false
r=4 "leet"   ：l=0 → dp[0]&&"leet"∈set? ✅ → dp[4]=true
r=5 "leetc"  ：l=0 → "leetc"∈set? 否；l=4 → dp[4]&&"c"∈set? 否 → dp[5]=false
r=6 "leetco" ：l=0 → 否；l=4 → "co"∈set? 否 → dp[6]=false
r=7 "leetcod"：l=0 → 否；l=4 → "cod"∈set? 否 → dp[7]=false
r=8 "leetcode"：l=0 → "leetcode"∈set? 否
              l=4 → dp[4]=true && "code"∈set? ✅ → dp[8]=true
```

最终 `dp[8] = true` ✅。切分点是 `l=4`：左半 `"leet"` 能拆（`dp[4]=true`），右半 `"code"` 在词典里，整串可拆。

再看一个反例 `s = "catsandog"`、`wordDict = ["cats","dog","sand","and","cat"]`：虽然能拆成 `"cat"+"sand"+"og"` 或 `"cats"+"and"+"og"`，但无论怎么切，末尾总剩一个 `"og"` 不在词典里，所以 `dp[9]` 始终为 `false`，返回 `false`。

## 代码

```java
class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        HashSet<String> set = new HashSet<>(wordDict);   // 词典转 Set，查询 O(1)
        int n = s.length();
        boolean[] dp = new boolean[n + 1];
        dp[0] = true;                                    // 空串一定能拆

        for (int r = 1; r <= n; r++) {                   // 枚举子串右边界
            for (int l = 0; l < r; l++) {                // 枚举最后一段的起点
                if (dp[l] && set.contains(s.substring(l, r))) {
                    dp[r] = true;                        // 前面能拆 + 最后一段在词典里
                    break;                               // 找到一种切法即可
                }
            }
        }
        return dp[n];
    }
}
```

## 复杂度分析

- **时间复杂度**：O(n²)。两层循环 O(n²) 次，每次 `s.substring(l, r)` 与 HashSet 查询均为 O(1)（`substring` 底层拷贝字符，实际分摊仍是 O(n) 量级，很多题解记为 O(n²) 到 O(n³) 之间；主流口径记为 O(n²)）。
- **空间复杂度**：O(n + m)。`dp` 数组 O(n)，`HashSet` 存词典 O(m)，`m` 为词典总字符数。

## 小结

这道题是「区间划分类」动态规划的模板题，三个点记牢：

1. **定义 `dp[r]`**：前 `r` 个字符能否拆出，`dp[0] = true` 是边界。
2. **转移枚举切分点 `l`**：`dp[r] = ∃l, dp[l] && s.substring(l,r) ∈ 词典`——左半能拆、右半是词。
3. **词典转 HashSet**：把 `contains` 从 O(m) 压到 O(1)，否则会被内层循环放大。

延伸一下：这题和「**分割回文串 II**（LeetCode 132）」是同一个「切分」套路，只是后者把「右半在词典里」换成「右半是回文」。更进阶的是「**单词拆分 II**（LeetCode 140）」，要求**列出所有**拆分方案——判定用上面的 dp 提前筛掉不可能拆分的输入（否则超时），再 DFS + 回溯枚举每一条合法路径。把「判定」和「枚举」拆成两步，是这类题的常见优化。
