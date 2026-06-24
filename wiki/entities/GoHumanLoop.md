---
tags: [实体, 工具, AI-Agent, 人机协同]
created: 2026-06-01
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践.md
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# GoHumanLoop

> 一个用于让 AI Agent 在关键阶段动态请求人类输入的 Python 库。

## 简介

GoHumanLoop 面向 [[Human-in-the-loop]] 场景，帮助 Agent 在批准、反馈、对话等关键节点暂停并请求人类参与。已有素材展示了它和 [[LangGraph]]、[[CrewAI]] 的集成方式，以及通过 [[GoHumanLoop-WeWork]] 接入 [[企业微信]] 的企业系统路径。企业微信系列（二）进一步说明，Agent 端可以通过 [[API Provider]] 与 [[LangGraphAdapter]] 把信息获取和审批节点投递到企业微信。

## 关键信息

- **类型**：工具 / Python 库
- **领域**：AI Agent 工作流、人机协同、安全审批
- **相关概念**：[[LangGraph]]、[[CrewAI]]、[[GoHumanLoop-WeWork]]、[[企业微信]]、[[API Provider]]、[[Human-in-the-loop]]、[[Agent 人机协同]]、[[AI Agent 安全审批]]

## 详细内容

在素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 中，GoHumanLoop 的核心价值是把人工审批和反馈收集封装成可复用的工作流控制点。在素材 [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] 中，它进一步体现为对 CrewAI 工具函数的审批封装。

文章提到的能力包括：

- 人类在环控制：让 AI 代理系统暂停并升级决策，提升安全性和信任。
- 多渠道集成：支持终端、电子邮件、API 控制，并计划支持 LangGraph、CrewAI 等框架。
- 灵活工作流：把自动推理和人工监督组合起来，用于更可靠的 AI 操作。
- 跨框架适配：通过 `HumanloopAdapter` 输出审批能力，通过 `Provider` 抽象终端、邮件等交互渠道。
- 企业系统集成：通过 `API Provider` 让外部服务消费 HumanLoop 请求，再接入企业微信等组织协作系统。
- 企业微信运行时对接：在 LangGraph 中用 `APIProvider` 指向 GoHumanLoop-WeWork 服务，并通过 `require_info` / `require_approval` 装饰器把人工信息与审批接入状态图节点。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：把 GoHumanLoop 放在金融投资审批示例中，说明它可以用装饰器把审批、交易确认和反馈收集接入 LangGraph。
- [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]]：把 GoHumanLoop 放在 CrewAI 工具调用示例中，说明它可以通过邮件审批控制关键工具执行。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]]：把 GoHumanLoop 放在企业微信集成场景中，说明它可以通过 API Provider 连接企业审批系统。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]]：把 GoHumanLoop 放在 LangGraph + 企业微信的运行示例中，说明 Agent 工作流如何通过 APIProvider 和 LangGraphAdapter 触发企业微信中的信息获取与审批。

## 相关页面

- [[LangGraph]]
- [[CrewAI]]
- [[GoHumanLoop-WeWork]]
- [[企业微信]]
- [[API Provider]]
- [[LangGraphAdapter]]
- [[Human-in-the-loop]]
- [[Agent 人机协同]]
- [[AI Agent 安全审批]]
