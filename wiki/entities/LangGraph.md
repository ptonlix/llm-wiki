---
tags: [实体, 框架, AI-Agent, 工作流]
created: 2026-06-01
updated: 2026-06-01
sources:
  - wiki/sources/2026-06-01-gohumanloop-langgraph.md
---

# LangGraph

> 一个用于构建 Agent 状态图和工作流的框架。

## 简介

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 中，LangGraph 被用来实现投资建议、人工审核、交易处理和反馈收集组成的 Agent Workflow。

## 关键信息

- **类型**：框架
- **领域**：AI Agent、状态图、工作流编排
- **相关概念**：[[GoHumanLoop]]、[[Human-in-the-loop]]、[[Agent 人机协同]]

## 详细内容

文章中的 LangGraph 工作流包含四个节点：

- `agent`：调用 LLM 生成投资建议。
- `human_review`：人工审核投资方案。
- `process_transaction`：执行转账投资等高风险操作。
- `collect_feedback`：收集整个流程的意见反馈。

作者指出，普通 LangGraph 工作流通常可以用 `interrupt` 中断等待用户输入，但审批、反馈和外部系统集成仍需要额外交互流程；GoHumanLoop 的作用就是封装这些人工介入点。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：LangGraph 提供工作流骨架，GoHumanLoop 负责增强其中的人类审批和反馈能力。

## 相关页面

- [[GoHumanLoop]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
