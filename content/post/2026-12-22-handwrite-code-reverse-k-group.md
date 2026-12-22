---
title: "手撕代码：K 个一组翻转链表（LeetCode 25）"
date: 2026-12-22
draft: false
tags: ["算法", "LeetCode", "链表", "K 个一组翻转"]
categories: ["手撕代码"]
description: "手撕 LeetCode 25「K 个一组翻转链表」：如何用虚拟头节点 + 分组翻转，把链表每 k 个节点原地翻转，并处理好最后一组不足 k 个的情况。"
---

## 题目

给你链表的头节点 `head`，每 `k` 个节点一组进行翻转，请你返回修改后的链表。

`k` 是一个正整数，它的值小于或等于链表的长度。如果节点总数不是 `k` 的整数倍，那么请将**最后剩余的节点保持原有顺序**。

你不能只是单纯的改变节点内部的值，而是需要**实际进行节点交换**。

示例：

- 输入：`head = [1,2,3,4,5]`，`k = 2`，输出：`[2,1,4,3,5]`
- 输入：`head = [1,2,3,4,5]`，`k = 3`，输出：`[3,2,1,4,5]`

## 思路

这道题可以拆成两件事：

1. **怎么把链表按 `k` 个一组切出来**；
2. **怎么把切出来的这一组原地翻转，再重新接回主链**。

只要这两件事想清楚，整体逻辑就非常直白。

### 1. 用虚拟头节点解决「头会变」的问题

翻转第一组之后，链表的头节点就不再是原来的 `head` 了。为了不用特判这种情况，我们引入一个**虚拟头节点** `preHead`，让它指向真正的 `head`。最后返回 `preHead.next` 就行。

### 2. 维护两个指针：pre 和 head

- `pre`：**当前这一组的前一个节点**（用来把翻转后的组接回主链）；
- `head`：**当前这一组的第一个节点**。

每一轮循环，我们做三步：

1. **找尾**：从 `pre` 出发往后走 `k` 步，得到这一组的尾节点 `tail`。如果中途 `tail` 变成了 `null`，说明剩下的节点不足 `k` 个，直接返回 `preHead.next`（保持原顺序）。
2. **翻转**：把 `[head, tail]` 这一段原地翻转。
3. **接回并前移**：把翻转后的组接回主链，更新 `pre` 和 `head`，进入下一组。

### 3. 翻转一组 [head, tail]

翻转一段链表和翻转整个链表思路一样，只是「终点」不同——**这段链表的尾节点要指向 `tail.next`（组外第一个节点），而不是 `null`**。

所以翻转函数的写法是：

```java
ListNode pre = tail.next;   // 翻转后，段尾要接的位置
ListNode p = head;
while (pre != tail) {
    ListNode next = p.next;
    p.next = pre;           // 当前节点倒指向前一个
    pre = p;
    p = next;
}
```

这里的循环条件很巧妙：`pre` 一路向后推进，当 `pre == tail` 时，说明从 `head` 到 `tail` 的每个节点都已经翻转完毕。

一个容易绕晕的点是**返回值**：翻转完成后，**原来的 `head` 变成了新段的尾，原来的 `tail` 变成了新段的头**。所以我们返回一个数组，把这两个都带出去：

- `res[0]` = 原来的 `head` = 新段尾；
- `res[1]` = 原来的 `tail` = 新段头。

## 图解演示

以 `head = 1 → 2 → 3 → 4 → 5`，`k = 2` 为例：

**第一组 [1, 2]**：

- 从 `preHead` 走两步，`tail` 停在节点 `2`，不是 `null`，够一组 ✅
- 翻转 `[1, 2]`：段尾要接到 `tail.next = 3`

| 步骤 | 操作 | 链表状态 |
| --- | --- | --- |
| 初始 | `pre = 3`，`p = 1` | `1 → 2 → 3 → 4 → 5` |
| ① | `p=1` 指向 `3` | `1 → 3`（`2` 暂悬空） |
| ② | `p=2` 指向 `1` | `2 → 1 → 3 → 4 → 5` |

- 接回：`preHead.next = 2`，`pre` 移到 `1`，`head` 移到 `3`

**第二组 [3, 4]**：

- 从 `pre(1)` 走两步，`tail` 停在节点 `4`，够一组 ✅
- 翻转 `[3, 4]` 后：`4 → 3 → 5`
- 接回：`1.next = 4`，`pre` 移到 `3`，`head` 移到 `5`

**第三组 [5]**：

- 从 `pre(3)` 走一步到 `5`，再走一步 `tail = null` → 剩余不足 `k = 2`，返回 `preHead.next`

最终结果：`2 → 1 → 4 → 3 → 5` ✅

## 代码

```java
public ListNode reverseKGroup(ListNode head, int k) {
    // 空链表或只有一个节点，无需翻转
    if (head == null || head.next == null)
        return head;

    // 虚拟头节点，处理「第一组翻转后头节点改变」的边界
    ListNode preHead = new ListNode();
    preHead.next = head;

    ListNode pre = preHead;   // 当前组的前一个节点
    while (head != null) {
        // ① 从 pre 往后走 k 步，找这一组的尾节点 tail
        ListNode tail = pre;
        for (int i = 0; i < k; i++) {
            tail = tail.next;
            if (tail == null)        // 剩余不足 k 个，保持原顺序，直接返回
                return preHead.next;
        }

        // ② 翻转 [head, tail] 这一段
        ListNode[] res = reverseList(head, tail);
        head = res[1];   // 新段头 = 原来的 tail
        tail = res[0];   // 新段尾 = 原来的 head

        // ③ 把翻转后的段接回主链，并前移指针
        pre.next = head;   // 上一组的尾 → 新段头
        pre = tail;        // pre 移到新段尾，作为下一组的前驱
        head = tail.next;  // head 指向下一组的第一个节点
    }
    return preHead.next;
}

// 翻转 [head, tail] 这一段（含两端），返回 {新段尾, 新段头}
public ListNode[] reverseList(ListNode head, ListNode tail) {
    ListNode pre = tail.next;   // 翻转后，段尾要指向的节点
    ListNode p = head;
    while (pre != tail) {       // pre 一路推进到 tail 时，说明翻转完成
        ListNode next = p.next;
        p.next = pre;           // 当前节点倒指向前一个
        pre = p;
        p = next;
    }
    return new ListNode[] { head, tail };
}
```

## 复杂度分析

- **时间复杂度**：O(n)。每个节点都被「找尾」和「翻转」各遍历常数次，整体是线性的。
- **空间复杂度**：O(1)。除了 `preHead` 和几个指针变量外，没有额外开辟与链表规模相关的空间，翻转是在原链表上原地进行的。

## 小结

这道题是「翻转链表」的进阶版，考的是两件事：**一是把大问题拆成「分组 + 翻转」两步，二是把一段子链表接回主链时的边界处理。**

三个关键点值得记牢：

1. **虚拟头节点**：让「头会变」的问题统一成「接回上一组」的问题，省掉一堆特判。
2. **翻转的终点不是 `null`，而是 `tail.next`**：这是「翻转一段」和「翻转整个链表」唯一的区别。
3. **翻转后头尾互换**：原来的 `head` 变新尾、原来的 `tail` 变新头，返回值要把两个都带出来，接回主链时才不会接反。

类似的「分段操作链表」套路，还常见于「两两交换节点」（LeetCode 24）、「重排链表」（LeetCode 143）等题目，核心心法都一样：**用虚拟头稳住链头，用 `pre` 记住段前，一段一段拆、翻、接。**
