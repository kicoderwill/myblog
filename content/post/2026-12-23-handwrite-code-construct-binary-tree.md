---
title: "手撕代码：从前序与中序遍历序列构造二叉树（LeetCode 105）"
date: 2026-12-23
draft: false
tags: ["算法", "LeetCode", "二叉树", "递归", "哈希表"]
categories: ["手撕代码"]
description: "手撕 LeetCode 105「从前序与中序遍历序列构造二叉树」：前序的根 + 中序的分割，如何把「先确定根、再切左右子树」的递归思路，用区间下标干净地写出来。"
---

## 题目

给定两个整数数组 `preorder` 和 `inorder`，其中 `preorder` 是二叉树的前序遍历，`inorder` 是同一棵树的中序遍历，请构造二叉树并返回其根节点。

题目保证：两个数组**无重复元素**，且长度相等。

示例：

- 输入：`preorder = [3,9,20,15,7]`，`inorder = [9,3,15,20,7]`，输出：`[3,9,20,null,null,15,7]`

## 思路

先回忆两种遍历的顺序：

- **前序**：根 → 左 → 右
- **中序**：左 → 根 → 右

它们的「配合」给了我们两条关键信息：

1. **前序的第一个元素一定是根节点**——因为前序总是先访问根；
2. **在中序里，根节点左边全是左子树、右边全是右子树**——因为中序是「左 → 根 → 右」，根天然把左右子树切成了两段。

于是整棵树的构造就是一句递归：

> 前序第一个元素当根 → 在中序里找到它，把数组切成「左子树部分」和「右子树部分」→ 对这两部分递归建树。

### 为什么要用 HashMap

递归的每一步都要「在中序里找到根的位置」。如果每次都用线性扫描找，每层 O(n)，总复杂度会退化成 O(n²)。由于题目保证**元素不重复**，我们先用一个 `HashMap` 把「中序里的值 → 下标」存下来，之后每次查找根的位置都是 **O(1)**，总复杂度降到 O(n)。

### 区间下标的切分（最易错的地方）

递归函数接收**前序区间 `[pre_l, pre_r]`** 和**中序区间 `[in_l, in_r]`**，表示「当前子树在这两个数组里对应的那一段」。

假设：

- `pre_root = pre_l`——前序区间的第一个元素，就是当前子树的根；
- `in_root_pos = map.get(preorder[pre_root])`——根在中序里的下标；
- `left_size = in_root_pos - in_l`——左子树的节点个数（中序里根左边那一段的长度）。

那么左右子树的区间分别是：

| 子树 | 前序区间 | 中序区间 |
| --- | --- | --- |
| 左子树 | `[pre_l + 1, pre_l + left_size]` | `[in_l, in_root_pos - 1]` |
| 右子树 | `[pre_l + left_size + 1, pre_r]` | `[in_root_pos + 1, in_r]` |

理解的关键是**`left_size`**：前序里根之后紧跟着 `left_size` 个元素是左子树，中序里根左边 `left_size` 个元素也是左子树。两组区间虽然画在不同的数组上，但**长度完全一致**，所以用同一个 `left_size` 就能对齐切分。

递归终止条件是 `pre_l > pre_r`——区间为空，说明没有子树，返回 `null`。

## 图解演示

以 `preorder = [3,9,20,15,7]`、`inorder = [9,3,15,20,7]` 为例：

```
前序：[3 | 9 | 20,15,7]       根 = 3
中序：[9 | 3 | 15,20,7]       3 左边 [9] 是左子树，右边 [15,20,7] 是右子树

        3
      /   \
    [9]   [20,15,7]   ← 左子树 1 个节点，右子树 3 个节点
```

对右子树递归（`pre = [20,15,7]`，`in = [15,20,7]`）：

```
前序：[20 | 15 | 7]           根 = 20
中序：[15 | 20 | 7]           20 左边 [15] 是左子树，右边 [7] 是右子树

        20
      /    \
    [15]   [7]
```

最终得到：

```
      3
     / \
    9   20
       /  \
      15   7
```

## 代码

```java
HashMap<Integer, Integer> map = new HashMap<>();

public TreeNode buildTree(int[] preorder, int[] inorder) {
    int n = preorder.length;
    // 记录「中序里的值 → 下标」，后续 O(1) 查找根的位置
    for (int i = 0; i < n; i++) {
        map.put(inorder[i], i);
    }
    return buildTree(preorder, inorder, 0, n - 1, 0, n - 1);
}

public TreeNode buildTree(int[] preorder, int[] inorder, int pre_l, int pre_r, int in_l, int in_r) {
    if (pre_l > pre_r)
        return null;                          // 区间为空，没有子树

    int pre_root = pre_l;                     // 前序第一个元素是根
    int in_root_pos = map.get(preorder[pre_root]); // 根在中序中的位置
    int left_size = in_root_pos - in_l;       // 左子树的节点个数

    TreeNode root = new TreeNode(inorder[in_root_pos]); // 创建根节点
    // 左子树：前序 [pre_l+1, pre_l+left_size]，中序 [in_l, in_root_pos-1]
    root.left = buildTree(preorder, inorder, pre_l + 1, pre_l + left_size, in_l, in_root_pos - 1);
    // 右子树：前序 [pre_l+left_size+1, pre_r]，中序 [in_root_pos+1, in_r]
    root.right = buildTree(preorder, inorder, pre_l + left_size + 1, pre_r, in_root_pos + 1, in_r);
    return root;
}
```

## 复杂度分析

- **时间复杂度**：O(n)。建 `HashMap` 是 O(n)；递归过程中每个节点只创建一次，且每次查找根位置都是 O(1)，总 O(n)。
- **空间复杂度**：O(n)。`HashMap` 存 n 个元素；递归调用栈最坏 O(n)（退化成链时）。

## 小结

这道题的考点是把「先序定根、中序分左右」这个直觉，落成一份**区间下标对得严丝合缝**的递归。三个点记牢：

1. **前序第一个元素是根**，中序里它左边是左子树、右边是右子树；
2. **用 `HashMap` 把「值 → 中序下标」存起来**，避免每层线性扫描，是 O(n²) 降到 O(n) 的关键；
3. **`left_size = in_root_pos - in_l` 是切分的枢纽**：前序、中序的左右子树区间虽然画在不同数组上，但长度一致，靠同一个 `left_size` 对齐。

延伸一下：**「从中序与后序遍历序列构造二叉树」（LeetCode 106）** 是它的镜像题——后序的**最后一个**元素是根，其余切分思路完全一致。如果把两道题都写一遍，你对「遍历序列还原二叉树」的区间切分会彻底吃透。
