---
tags: [实体, 概念, AI-Agent, 安全审批]
created: 2026-06-01
updated: 2026-06-01
sources:
  - wiki/sources/2026-06-01-gohumanloop-langgraph.md
---

# AI Agent 安全审批

> 在 Agent 执行高风险动作前加入可记录、可分支的人类审批机制。

## 简介

AI Agent 安全审批关注的是：当 Agent 从“生成建议”进入“真实行动”阶段时，如何通过人工确认降低风险。

## 关键信息

- **类型**：概念
- **领域**：AI Agent 安全、人机协同、工作流治理
- **相关概念**：[[GoHumanLoop]]、[[Human-in-the-loop]]、[[LangGraph]]

## 详细内容

素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 使用金融投资作为示例：Agent 先给出投资建议，然后在实际转账投资前请求人工批准。

示例中，`@adapter.require_approval` 被用于两类位置：

- 包装 `human_review` 节点，审核 Agent 生成的投资方案。
- 包装 `execute_financial_transaction` 函数，在执行交易前确认审批状态。

<!-- confidence: INFERRED -->
这个模式适用于金融、采购、发布、权限变更等高风险 Agent 行动，因为这些场景需要把自动推理和人工责任边界区分清楚。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：安全审批不仅是“是否允许执行”，还可以通过 `execute_on_reject=True` 形成拒绝后的流程分支。

## 相关页面

- [[GoHumanLoop]]
- [[Human-in-the-loop]]
- [[LangGraph]]
- [[Agent 人机协同]]
