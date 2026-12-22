---
title: "手撕代码：LRU 缓存（LeetCode 146）"
date: 2026-12-22
draft: false
tags: ["算法", "LeetCode", "LRU", "哈希表", "双向链表"]
categories: ["手撕代码"]
description: "手撕 LeetCode 146「LRU 缓存」：为什么必须哈希表 + 双向链表配合，才能让 get 和 put 都达到 O(1)，以及虚拟头尾节点、节点存 key 这两个关键细节。"
---

## 题目

请你设计并实现一个满足 **LRU（最近最少使用）缓存** 约束的数据结构。

实现 `LRUCache` 类：

- `LRUCache(int capacity)`：以正整数作为容量 `capacity` 初始化 LRU 缓存；
- `int get(int key)`：如果关键字 `key` 存在于缓存中，则返回关键字的值，否则返回 `-1`；
- `void put(int key, int value)`：如果关键字 `key` 已经存在，则变更其值；如果不存在，则向缓存中插入该组 `key-value`。如果插入操作导致关键字数量超过 `capacity`，则应该**逐出最久未使用的关键字**。

函数 `get` 和 `put` 必须以 **O(1)** 的平均时间复杂度运行。

## 思路

先理解 LRU 是什么：**Least Recently Used，最近最少使用**。缓存满了要淘汰时，优先淘汰那个「最久没有被访问过」的条目。

问题的难点全在「O(1)」三个字上：

- `get` 要 O(1)，意味着**查找**必须用哈希表；
- 但光有哈希表还不够——我们还需要随时知道「谁是最久未使用的」并且能在 O(1) 内**删除它、把刚访问的挪到最前**。

### 为什么是「哈希表 + 双向链表」

哈希表解决 O(1) 查找，双向链表维护访问顺序：

- **最近使用的**放在链表头部；
- **最久未使用的**放在链表尾部；
- 每次 `get`/`put` 命中，就把该节点**移到头部**；
- 缓存满了要淘汰，就**删掉尾部的节点**。

为什么必须用**双向**链表而不是单向？因为要「把中间某个节点移到头部」或「删除尾部节点」，都得先 O(1) 拿到它的**前驱**。双向链表每个节点都存了 `pre`，删除和移动都只改几个指针，无需从头遍历。

两个容易漏的细节：

1. **虚拟头尾节点**（`head`、`tail` 两个哨兵）：有了它们，插入、删除头尾时不用特判「链表为空」「只有一个节点」这些边界，代码统一成「在 head 后插入」「在 tail 前删除」。
2. **链表节点里要存 `key`**：淘汰尾部节点时，我们要把它的 `key` 从哈希表里一并删掉。如果节点只存 `val` 不存 `key`，到删表这步就无从下手了。

### 四个核心操作

- `addToHead(node)`：把节点插到 `head` 之后（最新位置）；
- `remove(node)`：把节点从链表中摘下来；
- `moveToHead(node)` = `remove` + `addToHead`，命中时「刷新」用；
- `removeLast()`：摘掉 `tail.pre`（最久未使用），并返回它供淘汰。

## 图解演示

以 `capacity = 2` 为例，链表顺序按「最新在前、最旧在后」记：

| 操作 | 说明 | 链表（头→尾） | 命中 |
| --- | --- | --- | --- |
| `put(1,1)` | 插入 1 | `[1]` | — |
| `put(2,2)` | 插入 2 | `[2, 1]` | — |
| `get(1)` | 命中，移到头 | `[1, 2]` | 1 |
| `put(3,3)` | 插入 3，超容量，淘汰最旧 `2` | `[3, 1]` | — |
| `get(2)` | 已被淘汰 | `[3, 1]` | -1 |
| `put(4,4)` | 插入 4，淘汰最旧 `1` | `[4, 3]` | — |
| `get(1)` | 已被淘汰 | `[4, 3]` | -1 |
| `get(3)` | 命中 | `[3, 4]` | 3 |
| `get(4)` | 命中 | `[4, 3]` | 4 |

可以看到：每次访问都会把该节点挪到最前；缓存满时，尾部（最久未用）被淘汰。

## 代码

```java
class LRUCache {
    // 双向链表节点：既存 val，也存 key（淘汰时要从 map 里删掉它）
    class DLinkedNode {
        private int key;
        private int val;
        private DLinkedNode pre;
        private DLinkedNode next;

        public DLinkedNode() {
        }

        public DLinkedNode(int key, int val) {
            this.key = key;
            this.val = val;
        }
    }

    int size;
    int capacity;
    HashMap<Integer, DLinkedNode> cache;   // key -> 节点，O(1) 查找
    DLinkedNode head;                      // 虚拟头（最新端）
    DLinkedNode tail;                      // 虚拟尾（最旧端）

    public LRUCache(int capacity) {
        this.size = 0;
        this.capacity = capacity;
        cache = new HashMap<>(capacity);
        head = new DLinkedNode();
        tail = new DLinkedNode();
        head.next = tail;   // 空链表：head <-> tail
        tail.pre = head;
    }

    public int get(int key) {
        DLinkedNode node = cache.get(key);
        if (node == null) {
            return -1;              // 不存在
        } else {
            moveToHead(node);       // 命中，刷新为最新
            return node.val;
        }
    }

    public void put(int key, int value) {
        DLinkedNode node = cache.get(key);
        if (node == null) {
            // 新 key：建节点、入表、加到头
            node = new DLinkedNode(key, value);
            cache.put(key, node);
            size++;
            addToHead(node);
            // 超容量：淘汰最久未使用的（尾部）
            if (size > capacity) {
                size--;
                DLinkedNode last = removeLast();
                cache.remove(last.key);
            }
        } else {
            // 已有 key：改值并刷新为最新
            moveToHead(node);
            node.val = value;
        }
    }

    // 命中后刷新：先摘下来，再加到头
    public void moveToHead(DLinkedNode node) {
        remove(node);
        addToHead(node);
    }

    // 把 node 从链表中摘下来
    public void remove(DLinkedNode node) {
        node.next.pre = node.pre;
        node.pre.next = node.next;
    }

    // 把 node 插到 head 之后（最新位置）
    public void addToHead(DLinkedNode node) {
        node.next = head.next;
        node.pre = head;
        head.next.pre = node;
        head.next = node;
    }

    // 摘掉 tail.pre（最久未使用）并返回
    public DLinkedNode removeLast() {
        DLinkedNode last = tail.pre;
        last.pre.next = tail;
        tail.pre = last.pre;
        return last;
    }
}
```

## 复杂度分析

- **时间复杂度**：`get` 和 `put` 都是 O(1)。哈希表保证查找/删除 O(1)，双向链表的插入、删除、移动到头部都只改常数个指针，也是 O(1)。
- **空间复杂度**：O(capacity)。哈希表和双向链表最多同时存 `capacity` 个节点。

## 小结

LRU 缓存是「数据结构组合」的经典考题，几乎必刷。它不考什么高深算法，考的是你能不能把两个数据结构的优势拼起来：

1. **哈希表管「查得快」**，双向链表管「顺序好维护」；
2. **双向**链表才能 O(1) 删中间节点、删尾部；
3. **虚拟头尾节点**统一了边界，省掉一堆空链表特判；
4. **节点存 `key`**，是为了淘汰尾部时能反向从哈希表删掉它。

这题还有个进阶问法：如果要求**线程安全**、或者用 **Java 自带的 `LinkedHashMap`** 几行搞定，也可以作为延伸。`LinkedHashMap` 内部其实就是「哈希表 + 双向链表」的现成实现，开启 `accessOrder = true` 后，`get` 也会把元素移到队尾，再配合 `removeEldestEntry` 就能手写出一份极简 LRU——不过面试时还是先把这个手动版讲透更稳。
