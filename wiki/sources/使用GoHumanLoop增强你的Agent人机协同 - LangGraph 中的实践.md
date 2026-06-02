---
tags: [素材摘要, AI-Agent, LangGraph, 人机协同]
created: 2026-06-01
updated: 2026-06-01
sources:
  - raw/zhihu/2026-06-01-gohumanloop-langgraph.md
source_type: 知乎
source_path: raw/zhihu/2026-06-01-gohumanloop-langgraph.md
source_url: https://zhuanlan.zhihu.com/p/1927682387803891043
images: 6
image_paths:
  - raw/assets/2026-06-01-gohumanloop-langgraph-cover.jpg
  - raw/assets/2026-06-01-gohumanloop-langgraph-fig1.jpg
  - raw/assets/2026-06-01-gohumanloop-langgraph-fig2.jpg
  - raw/assets/2026-06-01-gohumanloop-langgraph-fig3.jpg
  - raw/assets/2026-06-01-gohumanloop-langgraph-fig4.jpg
  - raw/assets/2026-06-01-gohumanloop-langgraph-fig5.jpg
---

# 使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践

> 文章用一个金融投资审批场景演示 [[GoHumanLoop]] 如何把人工审批、反馈收集和敏感操作确认接入 [[LangGraph]] 工作流。

## 基本信息

- **来源类型**：知乎文章
- **原文位置**：raw/zhihu/2026-06-01-gohumanloop-langgraph.md
- **原始链接**：https://zhuanlan.zhihu.com/p/1927682387803891043
- **消化日期**：2026-06-01
- **图片引用**：6 张，已下载到 `raw/assets/`

## 核心观点

1. **GoHumanLoop 用装饰器把人工介入点嵌入 Agent 工作流**：文章展示了 `require_approval` 和 `require_info` 两类装饰器，分别用于人工审批和收集反馈。
2. **LangGraph 的普通中断需要额外交互流程**：作者认为仅用 LangGraph 的 `interrupt` 等机制时，还需要自行编写审批和输入交互，而 GoHumanLoop 可以把这部分封装为外部审批系统接口。
3. **高风险动作应在执行前显式审批**：示例把金融投资建议、转账执行和流程反馈拆成多个节点，并在人工审核和交易执行处加入审批控制。
4. **HumanLoopManager 和 Provider 分离了审批管理与交互渠道**：`DefaultHumanLoopManager` 负责管理审批方式，示例中的 `TerminalProvider` 负责通过终端收集审批信息。
5. **拒绝审批也可以成为流程分支的一部分**：`execute_on_reject=True` 允许拒绝后继续执行自定义逻辑，例如返回 Agent 重新生成方案，而不是直接让整个工作流异常终止。

## 关键概念

- [[GoHumanLoop]]
- [[LangGraph]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]

## 与其他素材的关联

- 这是当前知识库中第一篇关于 Agent 人机协同和 LangGraph 控制流的素材，可作为后续比较 LangGraph 原生中断、审批系统和外部人工反馈机制的基础资料。

## 原文精彩摘录

> `GoHumanLoop`：是一个Python库，使AI Agent能够在关键阶段动态请求人类输入（批准/反馈/对话）。

> 正常使用 `LangGraph` 一般只能通过 `interrupt` 来中断流程，**等待用户信息输入（需要额外编写各种交互流程）**，然后继续流程。

> `require_approval` 是专门用于审批的装饰器， `execute_on_reject`是即使拒绝了还能继续执行，方便让 Agent 继续执行拒绝操作的流程，否则直接抛出异常，停止整个工作流。

## 实现脉络

文章中的工作流可以概括为：

1. `agent` 节点生成投资建议。
2. `human_review` 节点通过人工审批决定进入交易还是返回 Agent 重写。
3. `process_transaction` 节点执行需要审批的金融交易。
4. `collect_feedback` 节点通过 `require_info` 收集用户反馈并结束流程。

<!-- confidence: INFERRED -->
这个示例体现的设计重点不是金融交易本身，而是把“建议生成、人工审核、敏感执行、反馈收集”拆成可审计的 Agent 工作流阶段。

## 相关页面

- [[GoHumanLoop]]
- [[LangGraph]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
