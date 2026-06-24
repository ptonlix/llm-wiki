---
tags: [主题, AI-Agent, 人机协同]
created: 2026-06-01
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践.md
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# Agent 人机协同

> 研究 AI Agent 如何在自动推理之外引入人类审批、反馈和责任边界。

## 核心观点

- Agent 人机协同不只是让人“看一眼结果”，而是把人类输入设计成工作流中的明确节点。
- 在高风险场景中，人工审批应位于敏感动作执行前，而不只是事后反馈。
- 工具层封装可以降低把审批系统接入 Agent 框架的成本。
- Provider / Adapter 分层可以把审批渠道和 Agent 框架解耦，让同一套人机协同能力迁移到不同框架。
- 企业 IM 和审批系统接入让 Agent 人机协同进入组织流程，但也引入身份、模板、回调和部署治理问题。
- 企业微信系列（二）把“服务端通道”和“Agent 工作流节点”闭合起来，说明人工信息与审批结果可以作为状态图节点结果被后续流程消费。

## 素材汇总

| 素材 | 核心贡献 | 详见 |
|------|----------|------|
| 使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践 | 用金融投资示例说明 GoHumanLoop 如何在 LangGraph 中接入人工审核、交易审批和反馈收集 | [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] |
| 使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践 | 用 CrewAI 工具调用示例说明 GoHumanLoop 如何通过邮件 Provider 接入关键步骤审批 | [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] |
| 使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一） | 用企业微信示例说明 GoHumanLoop 如何通过 API Provider 接入企业审批和信息获取流程 | [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] |
| 使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二） | 用 LangGraph 示例说明 Agent 端如何通过 APIProvider 和 LangGraphAdapter 调用企业微信审批服务 | [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]] |

## 关键概念

- [[GoHumanLoop]] — 用于在 Agent 关键阶段动态请求人类输入的 Python 库。
- [[LangGraph]] — 示例中的 Agent 工作流编排框架。
- [[CrewAI]] — 示例中的 Multi-Agent 框架。
- [[GoHumanLoop-WeWork]] — 企业微信场景下的 GoHumanLoop API Consumer。
- [[企业微信]] — 示例中的企业审批和信息获取通道。
- [[API Provider]] — GoHumanLoop 对外暴露 HumanLoop 请求的接口层。
- [[LangGraphAdapter]] — 把人工信息获取和审批能力封装进 LangGraph 节点的适配对象。
- [[Human-in-the-loop]] — 在关键决策点引入人类判断的设计模式。
- [[AI Agent 安全审批]] — 高风险动作执行前的人工确认机制。

## 未解决的问题

- GoHumanLoop 与 LangGraph 原生 `interrupt` 在复杂工作流中的边界如何划分？
- GoHumanLoop 与 CrewAI 原生终端输入、webhook 的边界如何划分？
- 多人审批、超时回退和审批审计日志在生产环境中如何设计？
- 终端 Provider 之外的邮件、API 或企业 IM 审批渠道如何接入？
- 企业微信这类组织审批系统中的权限、回调、幂等和审计如何与 Agent 状态机对齐？
- 企业微信异步审批结果回到 LangGraph 状态后，如何处理超时、重试和并发审批？

## 相关页面

- [[GoHumanLoop]]
- [[LangGraph]]
- [[CrewAI]]
- [[企业 IM 人机协同]]
- [[GoHumanLoop-WeWork]]
- [[企业微信]]
- [[API Provider]]
- [[LangGraphAdapter]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
