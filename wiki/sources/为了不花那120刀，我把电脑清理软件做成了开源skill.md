---
tags: [素材摘要, 微博, AI-Agent, Skill, 工具型软件]
created: 2026-06-02
updated: 2026-06-02
sources:
  - raw/weibo/2026-06-02-agent-cleaner-skill.md
source_type: 微博
source_path: raw/weibo/2026-06-02-agent-cleaner-skill.md
source_url: https://weibo.com/5700099573/R2g1CoX6c
images: 18
image_paths:
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig1.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig2.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig3.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig4.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig5.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig6.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig7.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig8.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig9.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig10.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig11.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig12.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig13.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig14.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig15.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig16.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig17.jpg
  - raw/assets/2026-06-02-weibo-agent-cleaner-fig18.jpg
---

# 为了不花那120刀，我把电脑清理软件做成了开源skill

> 作者用一个电脑清理 [[Agent Skill]] 的案例说明，[[Codex]] 这类 Agent 可以把传统工具型软件的“扫描、解释、建议、执行”能力拆成可审计、可定制的人机协同流程。

## 基本信息

- **来源类型**：微博
- **作者**：数字生命卡兹克
- **原文位置**：raw/weibo/2026-06-02-agent-cleaner-skill.md
- **原始链接**：https://weibo.com/5700099573/R2g1CoX6c
- **消化日期**：2026-06-02
- **图片引用**：18 张，已下载到 `raw/assets/`
- **相关仓库**：https://github.com/KKKKhazix/khazix-skills

## 核心观点

1. **Agent Skill 可以把明确任务型软件变成可生成、可定制的能力模块**：作者把 Mac / Windows 电脑清理需求做成开源 skill，用 Agent 完成扫描、解释和清理建议。
2. **Agent 的优势不只是执行命令，而是解释上下文**：相比传统清理软件只显示“用户缓存文件”，Agent 报告会给出具体路径、大小、类型、用途、删除影响和建议操作。
3. **安全边界需要内置到交互设计里**：该 skill 扫描阶段只读；真正删除必须由用户在报告页面主动点击，并经过二次确认。
4. **三色分级是人机协同的关键产品化设计**：绿灯可放心清理，黄灯需要用户判断，红灯明确跳过，降低普通用户面对系统文件时的不确定感。
5. **传统工具型软件会被 Agent + Skill 冲击**：作者认为很多执行明确任务的软件，本质是人与机器之间的翻译层，而 Agent 正在填平这道沟通鸿沟。

## 关键概念

- [[Agent Skill]]
- [[Codex]]
- [[CleanMyMac]]
- [[AI Agent 安全审批]]
- [[Agent 替代工具型软件]]

## 与其他素材的关联

- 与 GoHumanLoop 系列素材的共同点：都强调 AI Agent 不能只追求自动化，还要把人类确认、审批或判断设计进关键步骤。
- 差异在于：GoHumanLoop 系列关注 Agent 工作流中的外部审批和企业协同；本素材关注个人电脑工具场景中，Agent Skill 如何替代传统工具型软件。

## 原文精彩摘录

> AI时代，Agent对于传统应用的冲击。

> 整个skill全程只读，扫描阶段禁止任何写操作。只有你在报告页面上主动点了删除之类按钮，浏览器弹出确认框，你再点一次确认，才会真正执行清理操作。

> 那些曾经靠一个明确功能养活团队的软件公司，它们面对的竞争对手已经不是另一家软件公司了，而是用户手里的一条prompt，是Agent的一个skill。

## 实现脉络

文章中的电脑清理 skill 可以概括为：

1. 用户用自然语言触发存储分析。
2. Agent 请求权限并进行只读扫描。
3. 系统生成可交互 HTML 报告，包括磁盘总览、占用排行和执行建议。
4. 报告按绿灯、黄灯、红灯区分清理风险。
5. 绿灯项支持移到废纸篓或直接删除，且需要二次确认。
6. 黄灯项要求用户自行查看后判断。
7. 红灯项解释为什么不能动，并跳过清理。

<!-- confidence: INFERRED -->
这篇素材的关键启发是：Agent Skill 的产品价值不在于“替用户点删除”，而在于把系统底层状态解释成用户可理解、可确认、可回滚的行动界面。

## 相关页面

- [[Agent Skill]]
- [[Codex]]
- [[CleanMyMac]]
- [[AI Agent 安全审批]]
- [[Agent 替代工具型软件]]
