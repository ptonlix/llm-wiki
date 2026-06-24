---
tags: [实体, 概念, API, 人机协同]
created: 2026-06-02
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# API Provider

> GoHumanLoop 对外提供 HumanLoop 能力的统一 API 接口层。

## 简介

在素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] 中，[[API Provider]] 是 [[GoHumanLoop]] 面向外部审批系统开放的接口层。[[GoHumanLoop-WeWork]] 通过消费这些接口获取审批和信息获取请求，再把它们转交给 [[企业微信]]。在企业微信系列（二）中，APIProvider 出现在 Agent 端代码里，负责把 [[LangGraph]] 节点触发的 HumanLoop 请求发往 GoHumanLoop-WeWork。

## 关键信息

- **类型**：概念 / 接口层
- **领域**：API 集成、人机协同、审批系统
- **相关概念**：[[GoHumanLoop]]、[[GoHumanLoop-WeWork]]、[[企业微信]]、[[Human-in-the-loop]]

## 详细内容

API Provider 的意义在于把 GoHumanLoop 内部的人机协同请求抽象为可被外部系统消费的接口。这样 Agent 框架不需要直接理解企业微信、邮件或其他协作系统，只需要通过统一 Provider 暴露请求，由外部 Consumer 负责具体渠道适配。

LangGraph 示例中，`APIProvider` 被传入 `DefaultHumanLoopManager`，并配置 `api_base_url`、`api_key` 与 `default_platform="wework"`。这说明 API Provider 不只是服务端抽象，也承担 Agent 运行时到企业微信服务的请求路由。

<!-- confidence: INFERRED -->
这个抽象把“审批点在哪里触发”和“审批请求通过什么企业系统完成”拆开，是 GoHumanLoop 从开发者本地工具走向企业系统集成的关键边界。

## 不同素材中的观点

- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]]：API Provider 让 GoHumanLoop-WeWork 可以作为 API Consumer 连接企业微信审批与信息获取。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]]：APIProvider 在 Agent 端配置企业微信服务地址和认证信息，把 LangGraph 节点中的 HumanLoop 请求发送到 GoHumanLoop-WeWork。

## 相关页面

- [[GoHumanLoop]]
- [[GoHumanLoop-WeWork]]
- [[企业微信]]
- [[LangGraph]]
- [[LangGraphAdapter]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
