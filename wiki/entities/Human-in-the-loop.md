---
tags: [实体, 概念, AI-Agent, 安全]
created: 2026-06-01
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践.md
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# Human-in-the-loop

> 在自动化系统的关键节点引入人类判断、审批或反馈的设计模式。

## 简介

Human-in-the-loop 强调让人类参与 AI Agent 的关键决策环节，尤其适用于高风险、不可完全自动化或需要建立信任的流程。

## 关键信息

- **类型**：概念
- **领域**：AI Agent、安全控制、人机协同
- **相关概念**：[[GoHumanLoop]]、[[LangGraph]]、[[CrewAI]]、[[企业微信]]、[[GoHumanLoop-WeWork]]、[[AI Agent 安全审批]]

## 详细内容

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 中，Human-in-the-loop 体现在三个位置：

1. Agent 生成投资建议后，需要人工审核。
2. 执行转账投资等敏感操作前，需要人工审批。
3. 操作完成后，需要收集用户反馈。

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] 中，Human-in-the-loop 体现在工具函数执行前的人工审批：审批人通过邮件收到请求，并通过回复邮件决定关键步骤是否继续。

在素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] 中，Human-in-the-loop 被扩展到企业微信审批和信息获取流程，重点不再只是插入审批函数，而是把审批请求放进企业协作系统。

在素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]] 中，Human-in-the-loop 被进一步落到 LangGraph 运行时：`require_info` 获取人工补充信息，`require_approval` 获取审批结果，并把这些结果写回 Agent 状态。

<!-- confidence: INFERRED -->
这种设计把人类判断从一次性确认扩展为贯穿工作流的控制机制，使 Agent 的输出、行动和改进反馈都能被纳入监督。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：Human-in-the-loop 是 GoHumanLoop 增强 LangGraph 的核心目标。
- [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]]：Human-in-the-loop 被落到 CrewAI 工具调用层，重点是通过邮件完成异步审批。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]]：Human-in-the-loop 进入企业微信审批模板、信息模板和回调流程，体现企业级落地要求。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]]：Human-in-the-loop 通过 LangGraphAdapter 进入 LangGraph 节点，把企业微信中的人工输入和审批结果变成工作流状态。

## 相关页面

- [[GoHumanLoop]]
- [[LangGraph]]
- [[CrewAI]]
- [[企业微信]]
- [[GoHumanLoop-WeWork]]
- [[LangGraphAdapter]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
