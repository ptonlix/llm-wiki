---
tags: [实体, 服务, 企业微信, 人机协同]
created: 2026-06-02
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# GoHumanLoop-WeWork

> 一个把 GoHumanLoop 审批和信息获取请求接入企业微信的示例 API Service。

## 简介

GoHumanLoop-WeWork 面向 [[企业微信]] 场景，作为 [[GoHumanLoop]] 的外部 API Consumer，负责获取 HumanLoop 请求，并通过企业微信审批和消息回调完成 [[Human-in-the-loop]] 交互。在企业微信系列（二）中，它进一步成为 [[LangGraph]] Agent 通过 [[API Provider]] 调用的服务端通道。

## 关键信息

- **类型**：服务 / API Consumer
- **领域**：AI Agent 人机协同、企业微信、审批系统集成
- **相关概念**：[[GoHumanLoop]]、[[企业微信]]、[[API Provider]]、[[AI Agent 安全审批]]

## 详细内容

素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] 中，GoHumanLoop-WeWork 的架构位置是：

- [[GoHumanLoop]] 通过 [[API Provider]] 提供统一 HumanLoop API。
- GoHumanLoop-WeWork 消费这些 API，获取审批和信息获取请求。
- 服务通过企业微信 WeWork API 与用户的企业微信应用交互。
- 企业微信回调审批事件后，服务再把结果返回给 HumanLoop 流程。

文章提到 GoHumanLoop-WeWork 使用 Beego 作为 Web 框架，sqlite 作为简单数据存储，go-workwx 作为企业微信 API 实现。

在素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]] 中，GoHumanLoop-WeWork 的角色从“待部署的企业微信服务”延伸为“Agent 运行时的 API 目标”。LangGraph 示例通过 `APIProvider(api_base_url=..., default_platform="wework")` 指向该服务，用来发送人工信息获取和审批请求，并接收企业微信侧的处理结果。

## 不同素材中的观点

- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]]：GoHumanLoop-WeWork 是把 Agent 人机协同从本地终端、邮件等轻量通道推进到企业微信审批系统的示例服务。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]]：GoHumanLoop-WeWork 是 LangGraph Agent 端通过 APIProvider 调用的企业微信审批服务。

## 相关页面

- [[GoHumanLoop]]
- [[企业微信]]
- [[API Provider]]
- [[LangGraph]]
- [[LangGraphAdapter]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
- [[企业 IM 人机协同]]
