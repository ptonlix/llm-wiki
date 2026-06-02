---
tags: [主题, AI-Agent, 人机协同]
created: 2026-06-01
updated: 2026-06-01
sources:
  - wiki/sources/2026-06-01-gohumanloop-langgraph.md
---

# Agent 人机协同

> 研究 AI Agent 如何在自动推理之外引入人类审批、反馈和责任边界。

## 核心观点

- Agent 人机协同不只是让人“看一眼结果”，而是把人类输入设计成工作流中的明确节点。
- 在高风险场景中，人工审批应位于敏感动作执行前，而不只是事后反馈。
- 工具层封装可以降低把审批系统接入 Agent 框架的成本。

## 素材汇总

| 素材 | 核心贡献 | 详见 |
|------|----------|------|
| 使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践 | 用金融投资示例说明 GoHumanLoop 如何在 LangGraph 中接入人工审核、交易审批和反馈收集 | [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] |

## 关键概念

- [[GoHumanLoop]] — 用于在 Agent 关键阶段动态请求人类输入的 Python 库。
- [[LangGraph]] — 示例中的 Agent 工作流编排框架。
- [[Human-in-the-loop]] — 在关键决策点引入人类判断的设计模式。
- [[AI Agent 安全审批]] — 高风险动作执行前的人工确认机制。

## 未解决的问题

- GoHumanLoop 与 LangGraph 原生 `interrupt` 在复杂工作流中的边界如何划分？
- 多人审批、超时回退和审批审计日志在生产环境中如何设计？
- 终端 Provider 之外的邮件、API 或企业 IM 审批渠道如何接入？

## 相关页面

- [[GoHumanLoop]]
- [[LangGraph]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
