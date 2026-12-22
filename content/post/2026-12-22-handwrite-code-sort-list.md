---
title: "手撕代码：排序链表（LeetCode 148）"
date: 2026-12-22
draft: false
tags: ["算法", "LeetCode", "链表", "归并排序"]
categories: ["手撕代码"]
description: "手撕 LeetCode 148「排序链表」：为什么链表排序首选归并排序，以及如何用半开区间 [head, tail) + 快慢指针找中点，在 O(n log n) 时间内把链表排好序。"
---

## 题目

给你链表的头节点 `head`，请将其按**升序**排列并返回排序后的链表。

进阶：你可以在 O(n log n) 时间复杂度和常数级空间复杂度下，对链表进行排序吗？

示例：

- 输入：`head = [4,2,1,3]`，输出：`[1,2,3,4]`
- 输入：`head = [-1,5,3,4,0]`，输出：`[-1,0,3,4,5]`

## 思路

链表排序，首选**归并排序（merge sort）**。

为什么不是快排、堆排？因为链表不能随机访问：快排的 partition 需要频繁按下标交换，堆排需要建堆随机访问，放在链表上都很别扭。而归并排序的核心操作——**把两个有序链表合并成一个**——在链表上恰好最自然：只改指针，不需要额外数组，也不需要按下标跳来跳去。

自顶向下的归并排序分三步：

1. **找中点**：用快慢指针把链表一分为二；
2. **递归排序**：左右两半各自排好；
3. **合并**：把两个有序链表合并成一个。

下面拆解三个关键技巧。

### 关键技巧 1：用半开区间 [head, tail) 表示一段链表

这段代码最巧妙的地方，是用**左闭右开区间 `[head, tail)`** 表示「从 `head` 开始、到 `tail` 之前结束」的一段链表——**`tail` 本身不属于这段**。

好处有两点：

- 不用每次算长度、手动切指针，区间天然表达了「这一段的范围」；
- 递归终止条件非常干净：**当 `head.next == tail` 时，说明区间内只剩一个节点**。此时把 `head.next` 置 `null` 断开，直接返回这一个节点。

### 关键技巧 2：快慢指针找中点

`slow` 每次走一步，`fast` 每次走两步。当 `fast` 走到 `tail`（或 `tail` 前）时，`slow` 正好落在中点 `mid`。

注意循环条件是 `fast != tail && fast.next != tail`——因为 `tail` 是开区间边界，不属于这段，`fast` 最多只能走到 `tail` 之前一步。

于是 `[head, mid)` 和 `[mid, tail)` 就把这段精确地分成两半。

### 关键技巧 3：合并两个有序链表

这是「合并两个有序链表」（LeetCode 21）的经典写法：**虚拟头 + 双指针**。逐个比较两个链表当前节点的值，把较小的接到结果链上；一个走完后，把另一个剩余的部分整体接上。

## 图解演示

以 `head = 4 → 2 → 1 → 3` 为例，先自顶向下拆分，再自底向上合并。

**拆分**（快慢指针找中点）：

```
4 → 2 → 1 → 3
   │  mid = 1
   ├── [4, 2, 1) = 4 → 2
   │      │  mid = 2
   │      ├── [4, 2) = 4（单节点）
   │      └── [2, 1) = 2（单节点）
   └── [1, null) = 1 → 3
          │  mid = 3
          ├── [1, 3) = 1（单节点）
          └── [3, null) = 3（单节点）
```

**合并**（自底向上）：

```
merge(4, 2) = 2 → 4
merge(1, 3) = 1 → 3
merge(2 → 4, 1 → 3) = 1 → 2 → 3 → 4
```

最终返回 `1 → 2 → 3 → 4` ✅

## 代码

```java
public ListNode sortList(ListNode head) {
    // 整条链表看作区间 [head, null)
    return mergeSort(head, null);
}

// 对区间 [head, tail) 进行归并排序，tail 不属于这段
public ListNode mergeSort(ListNode head, ListNode tail) {
    if (head == null)
        return head;
    // 区间内只剩一个节点：断开并返回
    if (head.next == tail) {
        head.next = null;
        return head;
    }

    // 快慢指针找中点 mid
    ListNode slow = head;
    ListNode fast = head;
    while (fast != tail && fast.next != tail) {
        fast = fast.next.next;
        slow = slow.next;
    }
    ListNode mid = slow;

    // 递归排序左右两半 [head, mid) 和 [mid, tail)
    ListNode l = mergeSort(head, mid);
    ListNode r = mergeSort(mid, tail);

    // 合并两个有序链表
    return merge(l, r);
}

// 合并两个有序链表
public ListNode merge(ListNode l, ListNode r) {
    ListNode preHead = new ListNode();
    ListNode cur = preHead;
    while (l != null && r != null) {
        if (l.val <= r.val) {
            cur.next = l;
            l = l.next;
        } else {
            cur.next = r;
            r = r.next;
        }
        cur = cur.next;
    }
    // 一个走完了，把另一个剩余部分整体接上
    cur.next = l == null ? r : l;
    return preHead.next;
}
```

## 复杂度分析

- **时间复杂度**：O(n log n)。每一层递归都要遍历整个链表（找中点 O(n) + 合并 O(n)），一共 log n 层。
- **空间复杂度**：O(log n)。这是自顶向下递归的调用栈深度。如果严格按进阶要求做到 O(1)，需要把归并改成**自底向上**的迭代写法——按块大小 `1、2、4、8…` 两两合并，不借助递归。

## 小结

这道题的考点是把「归并排序」从数组迁移到链表上。三个关键点值得记牢：

1. **链表排序首选归并**：合并两个有序链表在链表上只改指针，天然高效。
2. **半开区间 `[head, tail)`**：用「`tail` 不属于这段」来表达一段链表，省掉算长度、切指针的麻烦，也让递归终止条件变成简单的 `head.next == tail`。
3. **快慢指针找中点**：`slow` 一步、`fast` 两步，`fast` 到边界时 `slow` 就在中点。

衍生一下：如果面试官追问「怎么做到严格 O(1) 空间」，答案就是**把自顶向下改成自底向上**——从单个节点开始，按 `1、2、4、8…` 的块大小两两合并，不断翻倍，直到整条链表有序。思路和数组的迭代版归并一样，只是操作对象换成了指针。
