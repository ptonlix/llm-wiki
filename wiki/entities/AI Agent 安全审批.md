---
tags: [实体, 概念, AI-Agent, 安全审批]
created: 2026-06-01
updated: 2026-06-05
sources:
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践.md
  - wiki/sources/使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）.md
  - wiki/sources/为了不花那120刀，我把电脑清理软件做成了开源skill.md
  - wiki/sources/使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）.md
---

# AI Agent 安全审批

> 在 Agent 执行高风险动作前加入可记录、可分支的人类审批机制。

## 简介

AI Agent 安全审批关注的是：当 Agent 从“生成建议”进入“真实行动”阶段时，如何通过人工确认降低风险。

## 关键信息

- **类型**：概念
- **领域**：AI Agent 安全、人机协同、工作流治理
- **相关概念**：[[GoHumanLoop]]、[[Human-in-the-loop]]、[[LangGraph]]、[[CrewAI]]、[[企业微信]]、[[GoHumanLoop-WeWork]]

## 详细内容

素材 [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]] 使用金融投资作为示例：Agent 先给出投资建议，然后在实际转账投资前请求人工批准。

示例中，`@adapter.require_approval` 被用于两类位置：

- 包装 `human_review` 节点，审核 Agent 生成的投资方案。
- 包装 `execute_financial_transaction` 函数，在执行交易前确认审批状态。

<!-- confidence: INFERRED -->
这个模式适用于金融、采购、发布、权限变更等高风险 Agent 行动，因为这些场景需要把自动推理和人工责任边界区分清楚。

素材 [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]] 则把审批点放在 `multiply` 工具函数上，并使用邮件作为审批渠道。审批人按固定格式回复 `Decision: approve` 和理由后，流程继续执行。

素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]] 进一步展示了企业审批系统接入：审批模板、信息模板、审批人、API 回调和反向代理等部署要素共同构成外部审批闭环。

素材 [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]] 补充了运行时路径：LangGraph 节点触发审批后，审批详情进入企业微信，用户异步批准或拒绝，Agent 再根据 `HumanLoopStatus.APPROVED` / `REJECTED` 写回状态。

素材 [[为了不花那120刀，我把电脑清理软件做成了开源skill]] 则展示了个人工具场景中的安全审批：扫描阶段只读，删除动作必须由用户在网页报告中主动点击，并通过二次确认后才执行。

## 不同素材中的观点

- [[使用GoHumanLoop增强你的Agent人机协同 - LangGraph 中的实践]]：安全审批不仅是“是否允许执行”，还可以通过 `execute_on_reject=True` 形成拒绝后的流程分支。
- [[使用GoHumanLoop增强你的Agent人机协同 - CrewAI 中的实践]]：安全审批可以独立于终端交互，通过邮件 Provider 接入外部审批人。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（一）]]：安全审批可以进入企业微信这样的组织审批系统，但需要处理模板、身份、回调和部署约束。
- [[为了不花那120刀，我把电脑清理软件做成了开源skill]]：安全审批也适用于个人电脑自动化，核心是只读扫描、风险分级、可逆操作和二次确认。
- [[使用GoHumanLoop将你的AI Agent在企业微信建立人机协同（二）]]：LangGraph 示例把企业微信审批结果写回 Agent 状态，用于控制后续流程。

## 相关页面

- [[GoHumanLoop]]
- [[Human-in-the-loop]]
- [[LangGraph]]
- [[CrewAI]]
- [[企业微信]]
- [[GoHumanLoop-WeWork]]
- [[LangGraphAdapter]]
- [[Agent Skill]]
- [[Agent 替代工具型软件]]
- [[Agent 人机协同]]
