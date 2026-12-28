---
title: "手撕代码：组合总和（LeetCode 39）"
date: 2026-12-28
draft: false
tags: ["算法", "LeetCode", "回溯", "DFS", "组合总和"]
categories: ["手撕代码"]
description: "手撕 LeetCode 39「组合总和」：用「选或不选」的回溯框架，每个数字可选 0 次到无限次，下标只前进不回头，天然去重、无需排序。"
---

## 题目

给定一个**无重复元素**的整数数组 `candidates` 和一个目标整数 `target`，找出 `candidates` 中所有可以使数字和为 `target` 的组合，并以列表形式返回。

规则：

- `candidates` 中的同一个数字可以**被无限制重复选取**；
- 如果至少一个数字的「被选数量」不同，就视为不同的组合；
- 返回顺序不限。

示例：

- 输入：`candidates = [2,3,6,7]`，`target = 7`，输出：`[[2,2,3],[7]]`
- 输入：`candidates = [2,3,5]`，`target = 8`，输出：`[[2,2,2,2],[2,3,3],[3,5]]`

## 思路

这是回溯的经典入门题。最直观的框架是「**选或不选**」：站在下标 `depth` 上，对于 `candidates[depth]` 这个数，我只有两种选择——**选它**，或者**不选它**。

### 选它：depth 不变

因为同一个数字可以**无限次**重复选取，所以「选了 `candidates[depth]` 之后，还能再选它一次」。递归时不前进下标，而是**原地再问一遍**：

```java
path.add(candidates[depth]);
dfs(depth, sum + candidates[depth], ...);   // 下标不动，下次还能再选
path.remove(path.size() - 1);               // 回溯
```

### 不选它：depth + 1

一旦决定「从今往后不再用 `candidates[depth]`」，就把下标前进到 `depth + 1`，去考虑下一个数：

```java
dfs(depth + 1, sum, ...);   // 跳过当前数，且永不再回头
```

这一步正是**去重的关键**。因为下标永远只往前走、绝不回头，所以每个数字的「使用次数」在递归路径上是单调决定的——同一种组合（比如 `[2,3]` 和 `[3,2]`）**只会被生成一次**，天然不重复，也因此**无需先排序**。

### 什么时候停

三个终止条件，对应代码里的三个分支：

1. `sum > target`：和已经超了，剪枝。因为题目保证 `1 <= candidates[i]`（全是正数），只会越加越大，绝无翻盘可能。
2. `depth == n`：所有数字都决定完了，没有更多可选。
3. `sum == target`：正好凑齐，把当前 `path` 存进结果（**要 new 一份拷贝**，因为 `path` 之后还会被修改）。

> 小细节：`sum == target` 命中后为什么直接 `return`，不再走「不选」分支？因为再「选」只会让和更大（全正数），必然超限；再「不选」则 `path` 不变、和也不变，只会重复记录同一条组合。直接返回既正确，又省掉了这些无效/重复分支。

## 图解演示

以 `candidates = [2,3,6,7]`、`target = 7` 为例，递归树如下（`①选` 表示「选它、下标不动」，`②不选` 表示「跳过、下标 +1」）：

```
dfs(0, 0)                       // depth=0，考虑 2
├─①选 2 → dfs(0, 2)
│   ├─①选 2 → dfs(0, 4)
│   │   ├─①选 2 → dfs(0, 6)
│   │   │   ├─①选 2 → dfs(0, 8)  → sum>target，剪枝 ✂
│   │   │   └─②不选 → dfs(1, 6) → ...（继续深挖，最终凑不出）
│   │   └─②不选 → dfs(1, 4)
│   │       ├─①选 3 → dfs(1, 7) → sum==target ✅ 记下 [2,2,3]
│   │       └─②不选 → dfs(2, 4) → ...（凑不出）
│   └─②不选 → dfs(1, 2) → ...（凑不出）
└─②不选 → dfs(1, 0)
    └─②不选 → dfs(2, 0)
        └─②不选 → dfs(3, 0)
            ├─①选 7 → dfs(3, 7) → sum==target ✅ 记下 [7]
            └─②不选 → dfs(4, 0) → depth==n，返回
```

两条成功路径，最终输出 `[[2,2,3],[7]]`。

## 代码

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        ArrayList<List<Integer>> res = new ArrayList<>();
        int n = candidates.length;
        ArrayList<Integer> path = new ArrayList<>();
        dfs(0, 0, n, target, candidates, res, path);
        return res;
    }

    public void dfs(int depth, int sum, int n, int target, int[] candidates,
                    List<List<Integer>> res, List<Integer> path) {
        if (sum > target || depth == n) {
            return;                                 // 剪枝 / 无更多可选
        } else if (sum == target) {
            res.add(new ArrayList<>(path));         // 命中，拷贝一份
            return;
        } else {
            // ① 选：下标不动，可无限复用
            path.add(candidates[depth]);
            dfs(depth, sum + candidates[depth], n, target, candidates, res, path);
            path.remove(path.size() - 1);           // 回溯
        }
        // ② 不选：跳过当前数，永不再用，天然去重
        dfs(depth + 1, sum, n, target, candidates, res, path);
    }
}
```

## 复杂度分析

- **时间复杂度**：指数级。每个数字 `candidates[i]` 的「被选次数」有 `floor(target / candidates[i]) + 1` 种可能（0 次到最多 `floor(target / M)` 次，`M` 为最小候选值），组合总数上界约 `O((target / M + 1)^n)`；`sum > target` 的剪枝会剪掉大量无效分支，实际远小于这个上界。
- **空间复杂度**：`O(target / M + n)`。`path` 最多存 `target / M` 个元素（一直加最小数）；递归栈最深约 `target / M + n`（「选」分支连加最小数，再叠加「不选」分支一路走到底）。

## 小结

这道题把「选或不选」的回溯框架讲得很清楚，三个点记牢：

1. **选 → 下标不动，不选 → 下标 +1**：前者支持无限复用，后者表示「从此不再用它」。
2. **下标只前进、不回头**：这是去重的本质——同一种组合只会被生成一次，因此无需排序。
3. **三个终止分支**：`sum > target` 剪枝（前提是全正数）、`depth == n` 无更多可选、`sum == target` 命中并拷贝。

延伸一下：回溯还有另一种等价写法——「**for 循环 + start 下标**」，从 `start` 开始枚举「下一个要选谁」，选了之后仍传当前 `i`（允许重复）。两种写法都能解这题，本文的「选或不选」更适合「每个数取多少份」的视角。这题还有两个姊妹题：**「组合总和 II」（LeetCode 40）** 每个数字只能用一次且数组可能重复，需要「排序 + 去重」；**「组合总和 III」（LeetCode 216）** 限定只能从 1~9 里选且最多 k 个。把三题连起来看，回溯里「去重」的套路会记得更牢。
