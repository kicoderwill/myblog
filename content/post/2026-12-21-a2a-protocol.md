---
title: "一文读懂 A2A：让 AI Agent 学会「互相打电话」的协议"
date: 2026-12-21
draft: false
tags: ["A2A", "Agent", "协议", "MCP"]
categories: ["技术思考"]
description: "A2A（Agent2Agent）协议是什么、解决了什么问题、核心概念有哪些，以及它和 MCP 到底是什么关系。用打电话、名片、工单这些生活化比喻，把 Agent 之间的协作协议一次讲清楚。"
---

## 从「孤岛」说起

过去两年，各种 AI Agent 如雨后春笋般冒出来：有的会写代码，有的会订机票，有的能分析财报，有的擅长客服。它们单个拿出来都很能打。

但一个尴尬的问题越来越明显：**它们彼此之间，打不了交道。**

你让「订票 Agent」和「日历 Agent」配合着"订一张票，顺便写进日程"，结果发现订票的接口是 A 公司定义的，日历的是 B 公司定义的，两边格式对不上、发现不了对方、也没法把活委托过去。最后你只能自己当"人肉胶水"，把结果在两个 Agent 之间手动搬来搬去。

这就是 Agent 世界的「孤岛困境」——**每个 Agent 都有一部电话，但大家的号码本不通用，谁也拨不通谁。**

A2A 协议，就是来解决这件事的。

## A2A 是什么

A2A 全称 **Agent2Agent**，是 Google 在 2025 年 4 月发布的一套**开放、厂商中立**的协议，专门用来让**不同的 AI Agent 之间能够互相通信、发现彼此、委派任务、协同干活**。

它有几个关键词值得划重点：

- **开放**：不绑定任何一家公司的产品，谁都能实现、谁都能接入。
- **厂商中立**：不关心你的 Agent 是 Google 造的、OpenAI 造的、还是你自己搭的，只要遵循协议就能对话。
- **不共享内部**：Agent 之间**不共享内部状态、提示词或工具**——你只需要告诉对方"帮我干什么"，不用知道对方"怎么干的"。这既保护了各家的商业逻辑，也天然适配跨组织协作。

如果非要打个比方：**A2A 之于 Agent，就像 HTTP 之于网页、TCP 之于网络。** 它不规定"内容"是什么，只规定"怎么通信"，于是千千万万个彼此独立的系统，就能在一个共同的语言下连成一张大网。

## 核心概念拆解

A2A 的概念其实不多，抓住下面这几个，就抓住了它的全部骨架。

### Agent Card：Agent 的「名片」

每个想被发现的 Agent，都要在约定的位置挂一张"名片"——一份 JSON 文件，通常放在 `/.well-known/agent-card.json`。

这张名片上写着：

- **我是谁**：名字、描述、版本；
- **我在哪**：服务端点（endpoint）、支持的传输方式；
- **我会什么**：能力（capabilities）和技能（skills）；
- **我怎么接**：支持的输入/输出格式、认证要求。

别的 Agent 只要拿到这张名片，就知道"对面是谁、能干啥、怎么联系"。**发现（discovery）这一步，全靠这张名片。**

### Task：一次「工单」

A2A 里最基本的协作单元是 **Task（任务）**。每个任务有唯一的 ID，并且会经历一个完整的生命周期状态机，比如：

> `submitted`（已提交）→ `working`（处理中）→ `completed`（完成）

中间还可能进入 `input-required`（需要补充输入）、`auth-required`（需要认证）等状态，也可能 `failed`（失败）、`canceled`（取消）。

这套状态机之所以重要，是因为**真实世界的任务往往不是一问一答就完事**的：可能要等很久（异步）、要你中途补材料、要你授权。有了明确的状态，协作才不会乱套。

### Message / Part / Artifact：消息、单元、产物

- **Message（消息）**：客户端和远端 Agent 之间的一轮通信，带角色（`user` / `agent`）和内容。
- **Part（单元）**：消息里最小的内容块，比如文本（TextPart）、文件（FilePart）、结构化数据（DataPart）。一条消息可以由多个 Part 拼成。
- **Artifact（产物）**：任务最终交付的东西——一份报告、一张图、一段结构化数据，**和对话消息分开返回**，专门用来装"成果"。

### contextId：会话的「通话记录号」

一次协作往往是多轮的。`contextId` 把同一个会话里的多轮交互串在一起，让双方保持上下文，不至于每句话都像第一次见面。

### 几个核心操作

协议层真正暴露的方法就那几个，非常克制：

- `message/send`：发一条消息（一次性）
- `message/stream`：流式发消息（边生成边回）
- `tasks/get`：查询任务进度
- `tasks/cancel`：取消任务
- `tasks/resubscribe` / `tasks/pushNotificationConfig/set`：订阅推送 / 配置通知

底层传输基于 **JSON-RPC 2.0**，跑在 HTTP 上（也支持 SSE 流式，v1.0 起还支持 gRPC、HTTP+JSON 多种绑定）。

## 一次任务是怎么流转的

光看概念有点干，我们用一个「订机票」的场景走一遍：

1. **发现**：你的「助理 Agent」需要订票，它去读「订票 Agent」挂在 `/.well-known/agent-card.json` 的名片，确认对方确实能订票、知道怎么连。
2. **建立连接**：按名片上的 endpoint 和传输方式建立连接（Client-Server 模式，你的助理是客户端，订票 Agent 是服务端）。
3. **发送任务**：助理通过 `message/send` 发出请求——"帮我订一张明天中午前飞北京的票"，同时带上一个 `contextId` 标记这次会话。
4. **等待 / 流式**：如果订票要查半天，助理可以用 `tasks/get` 轮询进度，或者用 `message/stream` 边收边看。
5. **拿到产物**：订票完成后，任务状态变成 `completed`，并通过 **Artifact** 把订票结果（订单号、行程单）作为"成果"交回来。

整个过程中，助理**不需要知道**订票 Agent 内部怎么实现的、用了什么工具、提示词长什么样——它只管"下工单、收成果"。这就是 A2A 想要的样子。

## A2A vs MCP：别再搞混了

聊 A2A 的人，几乎一定会把它和 **MCP（Model Context Protocol）** 放在一起。很多人问：这俩是不是竞争关系？我该选哪个？

答案是：**不是竞争，是互补，作用在完全不同的层次。**

| 维度 | MCP | A2A |
| --- | --- | --- |
| 核心定位 | Agent 如何**连接工具** | Agent 如何**互相委托** |
| 发起方 | Anthropic（2024.11） | Google（2025.04） |
| 编排模式 | 中心辐射（LLM 是"大脑"，选工具调用） | 对等网络（Agent 直接通信） |
| 服务发现 | 无（工具提前配好） | Agent Card 动态发现 |
| 多轮会话 | 有限（上下文由编排者管） | 完整（contextId 跨 Agent 维持） |
| 典型场景 | 检索数据、调用工具 | 跨平台/跨组织多 Agent 协作 |

一句话记住：**MCP 在「Agent 的内部」，A2A 在「Agent 之间」。**

生产级的架构里，两者常常同时出现：

> 编排器接到用户请求 → 通过 **A2A** 把子任务委派给各个专业 Agent → 每个 Agent 再通过 **MCP** 调用自己需要的工具和数据 → 结果通过 **A2A** 汇总回来。

用硬件打个比方：**MCP 像「USB-C 接口」**，解决单个设备怎么接外设；**A2A 像「HTTP」**，解决设备之间怎么互相通信。

## 现状与生态（2026 更新）

A2A 从发布到现在一年多，发展速度相当快：

- **v1.0 正式发布**（2026 年 3 月 12 日）：成为首个稳定、生产就绪的开放标准，由 Google 主导、Linux 基金会托管，技术指导委员会由 8 家主要科技公司组成。
- **生态爆发**：支持组织从 50+ 增长到 **150+**，包括 AWS、Cisco、Google、IBM、Microsoft、Salesforce、SAP、ServiceNow 等；GitHub 星标超过 22,000。
- **云平台深度集成**：微软把它接进了 Azure AI Foundry 和 Copilot Studio；AWS 通过 Amazon Bedrock AgentCore Runtime 支持。
- **SDK 多语言**：从单一 Python 扩展到 **6 种语言**（Python、Go、JS、Java、.NET、Rust）。
- **新方向**：新增 Agent Payments Protocol（AP2）支付扩展，瞄准"智能体经济"里的自主交易。
- **国内也在动**：中国信通院已启动相关标准编制，腾讯微信、阿里千问等也在推进 Agent 交互能力的开放。

## 小结与展望

A2A 想做的事，本质上是给 Agent 世界铺一条"通用电话线"：**让一个个孤立的智能体，第一次可以真正地互相发现、互相委托、协同成一张网。**

它的意义不在协议本身多复杂——恰恰相反，它刻意保持克制，概念就那么几个——而在于它**尊重了现实世界的碎片化**：不强求所有 Agent 都长一个样，只约定"怎么对话"，于是各厂商可以继续做自己，又能连成一体。

如果你对 Agent 感兴趣，A2A 是绕不开的一块拼图。接下来的看点包括：双向流式传输（BiDi Streaming）、更完善的治理与验证工具，以及类似 cA2A（机密 A2A）这样面向安全与隐私的演进方向。也许再过一两年，"Agent 之间如何协作"会像今天"网页之间如何链接"一样，成为理所当然的基础设施。

## 参考

- [A2A Protocol 官方文档](https://a2a-protocol.org/)
- [A2A Protocol Ships v1.0（官方公告）](https://a2a-protocol.org/latest/blog/2026/03/12/a2a-protocol-ships-v10-production-ready-standard-for-agent-to-agent-communication/)
- [A2A protocol — Google Cloud Agent Registry 文档](https://docs.cloud.google.com/agent-registry/a2a-protocol)
- [How A2A is Building a World of Collaborative Agents — Google Developers Blog](https://developers.googleblog.com/en/how-a2a-is-building-a-world-of-collaborative-agents/)
- [A2A Protocol Surpasses 150 Organizations — Linux Foundation](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)
