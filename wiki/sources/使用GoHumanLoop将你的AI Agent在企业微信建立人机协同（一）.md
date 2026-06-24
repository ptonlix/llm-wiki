---
tags: [素材摘要, AI-Agent, 企业微信, 人机协同]
created: 2026-06-02
updated: 2026-06-02
sources:
  - raw/zhihu/2026-06-02-gohumanloop-wework.md
source_type: 知乎
source_path: raw/zhihu/2026-06-02-gohumanloop-wework.md
source_url: https://zhuanlan.zhihu.com/p/1929835908267480384
images: 11
image_paths:
  - raw/assets/2026-06-02-gohumanloop-wework-cover.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig1.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig2.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig3.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig4.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig5.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig6.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig7.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig8.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig9.jpg
  - raw/assets/2026-06-02-gohumanloop-wework-fig10.jpg
---

# 使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）

> 文章介绍 [[GoHumanLoop-WeWork]] 如何作为 [[GoHumanLoop]] 的企业微信 API Service，把 AI Agent 的审批和信息获取请求接入 [[企业微信]]。

## 基本信息

- **来源类型**：知乎文章
- **原文位置**：raw/zhihu/2026-06-02-gohumanloop-wework.md
- **原始链接**：https://zhuanlan.zhihu.com/p/1929835908267480384
- **消化日期**：2026-06-02
- **图片引用**：11 张，已下载到 `raw/assets/`

## 核心观点

1. **GoHumanLoop-WeWork 是企业微信场景的外部审批服务**：它不是新的 Agent 框架，而是对接 GoHumanLoop API Provider 的 API Consumer，用企业微信完成审批和信息获取。
2. **API Provider / API Consumer 分离了 Agent 框架与企业系统**：GoHumanLoop 提供统一 API，GoHumanLoop-WeWork 消费审批请求，再通过企业微信 API 与用户应用交互。
3. **企业微信审批接入需要组织与应用配置前置准备**：文章列出企业 ID、应用 ID、应用 Secret、Token、EncodingAESKey、审批模板 ID、信息模板 ID、审批人等配置项。
4. **审批模板和信息获取模板承担不同 Human-in-the-loop 任务**：审批模板用于同意/拒绝类控制，信息获取模板用于收集补充信息。
5. **部署约束体现企业级集成复杂度**：服务支持手动部署和 Docker 部署，但企业微信 API 接收消息还涉及同主体服务器、备案域名和反向代理配置。

## 关键概念

- [[GoHumanLoop]]
- [[GoHumanLoop-WeWork]]
- [[企业微信]]
- [[API Provider]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
- [[Agent 人机协同]]
- [[企业 IM 人机协同]]

## 与其他素材的关联

- 与 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]、[[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] 相比，本篇关注点从“框架内如何插入审批点”转向“审批请求如何进入企业协作系统”。
- 三篇素材共同形成 GoHumanLoop 的能力链条：框架适配（LangGraph / CrewAI）→ 通道抽象（Provider / Adapter）→ 企业系统集成（企业微信）。

## 原文精彩摘录

> `GoHumanLoop`：是一个Python库，使AI Agent能够在关键阶段动态请求人类输入（批准/反馈/对话）。

> `gohumanloop-wework`实现了`API Consumer`的功能，通过`API Provider`来获取审批相关的信息。

> `gohumanloop-wework`提供两大类接口，一个对接`GoHumanLoop`的 API Provider 的`HumanLoop`接口。另一个是获取 API Key 的接口，方便安全认证。

## 实现脉络

文章中的部署准备可以概括为：

1. 准备企业微信和企业微信应用。
2. 在应用中开启 API 接收消息，获取 Token 和 EncodingAESKey。
3. 创建审批模板和信息获取模板，记录模板 ID。
4. 配置 GoHumanLoop-WeWork 的企业 ID、应用 ID、Secret、模板 ID、审批人等参数。
5. 通过手动编译或 Docker 部署服务。
6. 配置 Nginx 反向代理，把企业微信回调和 API 路由转发到服务。

<!-- confidence: INFERRED -->
这篇文章的关键价值在于把 Human-in-the-loop 从“开发者本地交互”推进到“企业协作系统中的可操作审批流”，也暴露了企业级 Agent 审批落地时必须处理的身份、模板、回调和部署约束。

## 相关页面

- [[GoHumanLoop]]
- [[GoHumanLoop-WeWork]]
- [[企业微信]]
- [[API Provider]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
- [[Agent 人机协同]]
- [[企业 IM 人机协同]]
