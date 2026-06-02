---
tags: [实体, 概念, AI-Agent, 安全]
created: 2026-06-01
updated: 2026-06-01
sources:
  - wiki/sources/2026-06-01-gohumanloop-langgraph.md
---

# Human-in-the-loop

> 在自动化系统的关键节点引入人类判断、审批或反馈的设计模式。

## 简介

Human-in-the-loop 强调让人类参与 AI Agent 的关键决策环节，尤其适用于高风险、不可完全自动化或需要建立信任的流程。

## 关键信息

- **类型**：概念
- **领域**：AI Agent、安全控制、人机协同
- **相关概念**：[[GoHumanLoop]]、[[LangGraph]]、[[AI Agent 安全审批]]

## 详细内容

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 中，Human-in-the-loop 体现在三个位置：

1. Agent 生成投资建议后，需要人工审核。
2. 执行转账投资等敏感操作前，需要人工审批。
3. 操作完成后，需要收集用户反馈。

<!-- confidence: INFERRED -->
这种设计把人类判断从一次性确认扩展为贯穿工作流的控制机制，使 Agent 的输出、行动和改进反馈都能被纳入监督。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：Human-in-the-loop 是 GoHumanLoop 增强 LangGraph 的核心目标。

## 相关页面

- [[GoHumanLoop]]
- [[LangGraph]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
