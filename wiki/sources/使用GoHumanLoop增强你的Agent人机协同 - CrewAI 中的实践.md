---
tags: [素材摘要, AI-Agent, CrewAI, 人机协同]
created: 2026-06-02
updated: 2026-06-02
sources:
  - raw/zhihu/2026-06-02-gohumanloop-crewai.md
source_type: 知乎
source_path: raw/zhihu/2026-06-02-gohumanloop-crewai.md
source_url: https://zhuanlan.zhihu.com/p/1928959362552014309
images: 5
image_paths:
  - raw/assets/2026-06-02-gohumanloop-crewai-cover.jpg
  - raw/assets/2026-06-02-gohumanloop-crewai-fig1.jpg
  - raw/assets/2026-06-02-gohumanloop-crewai-fig2.jpg
  - raw/assets/2026-06-02-gohumanloop-crewai-fig3.jpg
  - raw/assets/2026-06-02-gohumanloop-crewai-fig4.jpg
---

# 使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践

> 文章用一个 [[CrewAI]] 数学工具调用示例演示 [[GoHumanLoop]] 如何通过邮件审批，把人工批准接入 Agent 的关键工具执行步骤。

## 基本信息

- **来源类型**：知乎文章
- **原文位置**：raw/zhihu/2026-06-02-gohumanloop-crewai.md
- **原始链接**：https://zhuanlan.zhihu.com/p/1928959362552014309
- **消化日期**：2026-06-02
- **图片引用**：5 张，已下载到 `raw/assets/`

## 核心观点

1. **GoHumanLoop 可以把 CrewAI 工具调用改造成审批节点**：文章把 `multiply` 视为关键步骤，审批通过后才继续执行，说明人工介入可以落到具体工具函数层面。
2. **CrewAI 原生 Human-in-the-loop 能力存在场景限制**：作者提到 CrewAI 支持终端输入和 webhook，但认为这两种方式不够灵活，难以满足邮件审批场景。
3. **EmailProvider 把审批渠道从 Agent 框架中解耦出来**：审批人通过邮件接收请求，并按固定格式回复 `approve` 或拒绝理由，由 GoHumanLoop 负责把外部回复带回执行流程。
4. **HumanloopAdapter 是跨框架适配层**：文章说明 `HumanloopAdapter` 可适配 LangGraph、CrewAI 等不同 Agent 框架，负责对外输出 GoHumanLoop 的审批能力。
5. **这篇文章补齐了 GoHumanLoop 的 CrewAI 侧实践**：与 LangGraph 示例相比，本篇更强调工具函数级审批和邮件 Provider 的落地方式。

## 关键概念

- [[GoHumanLoop]]
- [[CrewAI]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]

## 与其他素材的关联

- 与 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 形成对照：前者展示状态图节点中的人工审批与反馈收集，本篇展示 CrewAI 工具调用中的邮件审批。
- 两篇文章共同说明 [[GoHumanLoop]] 的设计目标不是替代 Agent 框架，而是通过 Provider 和 Adapter 把人工审批能力接入不同框架。

## 原文精彩摘录

> `GoHumanLoop`：是一个Python库，使AI Agent能够在关键阶段动态请求人类输入（批准/反馈/对话）。

> 目前 CrewAI 框架中，支持两种方式：终端输入、webhook。

> `EmailProvider` 是`GoHumanLoop`提供的对外审批、请求等的服务，专门用于邮件场景。

## 实现脉络

文章中的示例可以概括为：

1. 定义一个 CrewAI Agent，并注册 `add`、`multiply` 两个工具。
2. 将 `multiply` 设为需要审批的关键步骤。
3. 使用 `EmailProvider` 发出审批邮件。
4. 审批人在邮件中按格式回复 `Decision: approve` 和理由。
5. GoHumanLoop 接收审批结果后，把结果带回 CrewAI 工具执行流程。

<!-- confidence: INFERRED -->
这个示例的重点不是数学计算，而是展示“关键工具调用前审批”的 Agent 安全模式：当工具调用可能产生真实后果时，审批渠道、审批格式和执行继续条件都应被显式设计。

## 相关页面

- [[GoHumanLoop]]
- [[CrewAI]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
