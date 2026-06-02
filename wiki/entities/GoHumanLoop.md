---
tags: [实体, 工具, AI-Agent, 人机协同]
created: 2026-06-01
updated: 2026-06-01
sources:
  - wiki/sources/2026-06-01-gohumanloop-langgraph.md
---

# GoHumanLoop

> 一个用于让 AI Agent 在关键阶段动态请求人类输入的 Python 库。

## 简介

GoHumanLoop 面向 [[Human-in-the-loop]] 场景，帮助 Agent 在批准、反馈、对话等关键节点暂停并请求人类参与。文章展示了它和 [[LangGraph]] 的集成方式。

## 关键信息

- **类型**：工具 / Python 库
- **领域**：AI Agent 工作流、人机协同、安全审批
- **相关概念**：[[LangGraph]]、[[Human-in-the-loop]]、[[Agent 人机协同]]、[[AI Agent 安全审批]]

## 详细内容

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 中，GoHumanLoop 的核心价值是把人工审批和反馈收集封装成可复用的工作流控制点。

文章提到的能力包括：

- 人类在环控制：让 AI 代理系统暂停并升级决策，提升安全性和信任。
- 多渠道集成：支持终端、电子邮件、API 控制，并计划支持 LangGraph、CrewAI 等框架。
- 灵活工作流：把自动推理和人工监督组合起来，用于更可靠的 AI 操作。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：把 GoHumanLoop 放在金融投资审批示例中，说明它可以用装饰器把审批、交易确认和反馈收集接入 LangGraph。

## 相关页面

- [[LangGraph]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
