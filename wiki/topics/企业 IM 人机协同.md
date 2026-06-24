---
tags: [主题, AI-Agent, 企业协作, 人机协同]
created: 2026-06-02
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# 企业 IM 人机协同

> 研究如何把 AI Agent 的审批、反馈和信息获取请求接入企业 IM 与审批系统。

## 核心观点

- 企业 IM 接入让 Human-in-the-loop 从开发者终端走向真实组织流程。
- Agent 审批请求需要映射到企业系统中的应用、模板、审批人、回调和权限配置。
- API Provider / API Consumer 分层有助于把 Agent 框架和企业协作平台解耦。
- Agent 端还需要适配器把企业 IM 的异步反馈转换成工作流状态，例如 LangGraph 节点中的人工信息和审批结果。

## 素材汇总

| 素材 | 核心贡献 | 详见 |
|------|----------|------|
| 使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一） | 介绍 GoHumanLoop-WeWork 如何连接 GoHumanLoop API Provider 与企业微信审批/信息获取流程 | [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] |
| 使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二） | 介绍 LangGraph Agent 如何通过 APIProvider 和 LangGraphAdapter 调用 GoHumanLoop-WeWork，在企业微信中完成信息输入和审批 | [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]] |

## 关键概念

- [[GoHumanLoop-WeWork]] — 企业微信场景下的 GoHumanLoop API Consumer。
- [[企业微信]] — 承载审批模板、信息模板和事件回调的企业协作平台。
- [[API Provider]] — GoHumanLoop 对外提供 HumanLoop 请求的接口层。
- [[LangGraphAdapter]] — 把企业微信侧的人工反馈接回 LangGraph 节点状态。
- [[AI Agent 安全审批]] — Agent 高风险动作前的人工确认机制。

## 未解决的问题

- 企业微信审批结果如何回写到 Agent 执行状态，并保证幂等和审计？
- 多审批人、超时、撤回和拒绝分支在 Agent 工作流中如何建模？
- 企业 IM 审批与邮件、终端、API 等通道如何统一治理？
- Agent 工作流中的节点超时与企业 IM 审批超时是否应该共用同一套策略？

## 相关页面

- [[Agent 人机协同]]
- [[GoHumanLoop]]
- [[GoHumanLoop-WeWork]]
- [[企业微信]]
- [[API Provider]]
- [[LangGraph]]
- [[LangGraphAdapter]]
- [[AI Agent 安全审批]]
