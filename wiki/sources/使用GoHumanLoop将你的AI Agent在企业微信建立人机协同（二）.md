---
tags: [素材摘要, AI-Agent, 企业微信, LangGraph, 人机协同]
created: 2026-06-05
updated: 2026-06-05
sources:
  - raw/zhihu/2026-06-05-gohumanloop-wework-langgraph.md
source_type: 知乎
source_path: raw/zhihu/2026-06-05-gohumanloop-wework-langgraph.md
source_url: https://zhuanlan.zhihu.com/p/1930600292367466591
images: 6
image_paths:
  - raw/assets/2026-06-05-gohumanloop-wework-langgraph-cover.jpg
  - raw/assets/2026-06-05-gohumanloop-wework-langgraph-fig1.png
  - raw/assets/2026-06-05-gohumanloop-wework-langgraph-fig2.jpg
  - raw/assets/2026-06-05-gohumanloop-wework-langgraph-fig3.jpg
  - raw/assets/2026-06-05-gohumanloop-wework-langgraph-fig4.jpg
  - raw/assets/2026-06-05-gohumanloop-wework-langgraph-fig5.jpg
---

# 使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）

> 文章用一个最小化 [[LangGraph]] 示例说明，[[GoHumanLoop]] 可以通过 [[API Provider]] 对接 [[GoHumanLoop-WeWork]]，把 Agent 的信息获取和人工审批流程接入 [[企业微信]]。

## 基本信息

- **来源类型**：知乎文章
- **原文位置**：raw/zhihu/2026-06-05-gohumanloop-wework-langgraph.md
- **原始链接**：https://zhuanlan.zhihu.com/p/1930600292367466591
- **消化日期**：2026-06-05
- **图片引用**：6 张，已下载到 `raw/assets/`
- **备注**：原文示例中出现的 API Key 已在 raw 素材中脱敏。

## 核心观点

1. **企业微信集成需要同时打通服务端和 Agent 端**：上一篇素材介绍 [[GoHumanLoop-WeWork]] 的服务端配置，本篇补上 [[LangGraph]] Agent 内如何使用 [[GoHumanLoop]] 调用该服务。
2. **APIProvider 是 Agent 与企业微信服务之间的桥**：示例通过 `DefaultHumanLoopManager(APIProvider(...))` 把 HumanLoop 请求发送到企业微信侧部署的 GoHumanLoop-WeWork 服务，并接收审批结果。
3. **LangGraphAdapter 把人工信息和审批封装为节点装饰器**：`require_info` 负责获取人工补充信息，`require_approval` 负责审批关键操作，让人工参与成为工作流节点行为的一部分。
4. **企业微信让 Human-in-the-loop 从同步交互走向异步组织流程**：审批人可以在企业微信中补充信息、批准或拒绝 Agent 操作，Agent 再把结果写回状态继续执行。
5. **示例说明 GoHumanLoop 的跨层抽象正在成形**：框架层是 LangGraph，协同层是 GoHumanLoop，企业通道层是 GoHumanLoop-WeWork 与企业微信。

## 关键概念

- [[GoHumanLoop]]
- [[GoHumanLoop-WeWork]]
- [[LangGraph]]
- [[LangGraphAdapter]]
- [[API Provider]]
- [[企业微信]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
- [[Agent 人机协同]]
- [[企业 IM 人机协同]]

## 与其他素材的关联

- 与 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] 是上下篇关系：前者关注企业微信应用、模板、回调和服务部署，本篇关注 Agent 框架代码如何调用这个企业微信服务。
- 与 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 同属 LangGraph 场景，但本篇把 Provider 从较通用的审批通道推进到企业微信 API 服务。
- 与 [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] 形成对照：CrewAI 示例偏工具调用审批，本篇偏状态图节点中的信息获取和审批。

## 原文精彩摘录

> 今天我们就一起看一下在 AI Agent 框架中如何使用`GoHumanLoop`库与`GoHumanLoop-WeWork`对接，彻底打通 AI Agent 到企业微信的审批流程！

> 这个`APIProvider`就是对接到企业微信中部署的`GoHumanLoop-WeWork`服务。用来发送请求和接收审批结果

> `LangGraphAdapter`定义了适配`LangGraph`框架的适配对象，该对象的两个装饰器方法分别来封装到各自的节点中来说实现控制节点获取信息和审批操作。

## 实现脉络

文章中的最小化流程可以概括为：

1. 在 LangGraph 中定义包含 `messages` 的状态。
2. 用 `APIProvider` 指向已部署的 GoHumanLoop-WeWork API，并设置默认平台为 `wework`。
3. 创建 `HumanloopAdapter`，设置默认超时时间。
4. 用 `@adapter.require_info` 包装获取人工信息的节点。
5. 用 `@adapter.require_approval` 包装需要人工审批的节点。
6. 构建 `get_info -> human_approval -> final` 的状态图。
7. 运行工作流后，在企业微信中补充信息并完成审批。

<!-- confidence: INFERRED -->
这篇文章的关键价值在于把「企业微信服务端集成」和「Agent 工作流节点」闭合起来：GoHumanLoop 不只负责暂停 Agent，还通过 Provider/Adapter 抽象把暂停点投递到企业 IM 审批流程中。

## 相关页面

- [[GoHumanLoop]]
- [[GoHumanLoop-WeWork]]
- [[LangGraph]]
- [[LangGraphAdapter]]
- [[API Provider]]
- [[企业微信]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
- [[Agent 人机协同]]
- [[企业 IM 人机协同]]
