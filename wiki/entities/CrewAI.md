---
tags: [实体, 框架, AI-Agent, Multi-Agent]
created: 2026-06-02
updated: 2026-06-02
sources:
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践.md
---

# CrewAI

> 一个用于构建 Multi-Agent 应用的 AI Agent 框架。

## 简介

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] 中，CrewAI 被用来构建一个数学任务 Agent，并通过 [[GoHumanLoop]] 在关键工具调用前加入邮件审批。

## 关键信息

- **类型**：框架
- **领域**：AI Agent、Multi-Agent、工作流编排
- **相关概念**：[[GoHumanLoop]]、[[Human-in-the-loop]]、[[Agent 人机协同]]、[[AI Agent 安全审批]]

## 详细内容

文章中的 CrewAI 示例包含：

- `Agent`：定义数学教授角色、目标和工具。
- `Task`：描述需要完成的数学问题。
- `Crew`：组织 Agent 与任务，并通过 `kickoff()` 启动流程。
- `@tool`：把 `add` 和 `multiply` 暴露为 Agent 可调用工具。

作者把 `multiply` 视为需要审批的关键步骤，再通过 GoHumanLoop 的邮件 Provider 把审批请求发送给指定审批人。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]]：CrewAI 提供 Agent 与工具调用骨架，GoHumanLoop 用于补足更灵活的人工审批能力，尤其是邮件审批渠道。

## 相关页面

- [[GoHumanLoop]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
