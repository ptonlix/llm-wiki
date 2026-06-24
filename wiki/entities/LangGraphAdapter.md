---
tags: [实体, 概念, LangGraph, 人机协同]
created: 2026-06-05
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# LangGraphAdapter

> GoHumanLoop 中用于把人工信息获取和人工审批能力封装进 LangGraph 节点的适配对象。

## 简介

LangGraphAdapter 是 [[GoHumanLoop]] 面向 [[LangGraph]] 场景的适配层。它把 [[Human-in-the-loop]] 能力包装成节点装饰器，让 Agent 工作流可以在指定节点触发人工信息获取或审批。

## 关键信息

- **类型**：概念 / 框架适配层
- **领域**：AI Agent 工作流、人机协同、LangGraph 集成
- **相关概念**：[[GoHumanLoop]]、[[LangGraph]]、[[API Provider]]、[[GoHumanLoop-WeWork]]、[[AI Agent 安全审批]]

## 详细内容

在素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]] 中，LangGraphAdapter 通过 `HumanloopAdapter` 实例体现，核心用法包括：

- `@adapter.require_info`：把“获取人工补充信息”封装成 LangGraph 节点行为。
- `@adapter.require_approval`：把“关键操作审批”封装成 LangGraph 节点行为。
- `default_timeout`：为人工响应设置默认等待时间。
- `with adapter`：在工作流运行期间管理 HumanLoop 生命周期。

<!-- confidence: INFERRED -->
它的作用是把 LangGraph 的状态图执行模型和 GoHumanLoop 的人工介入模型对齐，使人工参与不只是外部回调，而是可以被 Agent 状态流消费的节点结果。

## 不同素材中的观点

- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]]：LangGraphAdapter 让 `get_info` 和 `human_approval` 两类人工交互可以直接进入 LangGraph 工作流。

## 相关页面

- [[GoHumanLoop]]
- [[LangGraph]]
- [[GoHumanLoop-WeWork]]
- [[API Provider]]
- [[Human-in-the-loop]]
- [[AI Agent 安全审批]]
