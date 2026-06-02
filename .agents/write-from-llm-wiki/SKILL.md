---
name: write-from-llm-wiki
description: Use this skill when the user wants to produce a new article, blog post, Zhihu post, WeChat article, tutorial, opinion piece, or public draft based on an existing llm-wiki knowledge base. It guides the agent through selecting a topic, reading the wiki, generating a synthesis layer first, drafting the article, validating source grounding, and optionally crystallizing the output back into the wiki.
---

# Write From llm-wiki

## 目标

把 `llm-wiki` 里的素材、实体页、主题页和综合页，转化为一篇可发布的新文章。核心原则是：**先综合，再成文，最后回填**，避免把单篇素材简单改写成文章。

## 适用场景

当用户表达以下意图时使用本技能：

- “基于当前知识库写一篇文章”
- “把这个 wiki 整理成知乎/公众号/博客”
- “围绕某个主题输出新观点文”
- “根据已有素材写一篇教程/综述/实战复盘”
- “从知识库生成文章草稿/大纲/标题候选”

如果用户只是想查询知识库内容，优先走 `llm-wiki` 的 query 流程；如果用户只是想消化新素材，优先走 ingest 流程。

## 前置检查

1. 定位知识库根目录：
   - 当前目录有 `.wiki-schema.md` 时，使用当前目录。
   - 否则读取 `~/.llm-wiki-path`。
   - 两者都不存在时，提示用户先初始化 llm-wiki。
2. 读取 `.wiki-schema.md` 判断语言：
   - `语言：中文` → 输出中文。
   - `语言：English` → 输出英文。
3. 优先读取：
   - `purpose.md`：写作方向、研究目标、边界。
   - `index.md`：知识库概览。
   - 相关 `wiki/topics/`、`wiki/entities/`、`wiki/sources/`、`wiki/synthesis/` 页面。

## 工作流

### 1. 明确写作任务

如果用户没有说明这些信息，先用简短问题补齐关键项；不要一次问太多。

必须明确：

- **主题**：文章围绕什么问题。
- **读者**：开发者、产品经理、管理者、初学者、研究者等。
- **文章类型**：教程、观点文、综述、实战复盘、选型建议、案例分析。
- **发布场景**：知乎、公众号、博客、内部文档、演讲稿。
- **目标动作**：让读者理解、采用、警惕、比较、实操或转发。

可默认：

- 读者：对主题有兴趣的专业读者。
- 类型：结构化观点文。
- 平台：知乎/博客通用 Markdown。
- 风格：清晰、克制、有实践感。

### 2. 先生成综合层

除非用户明确要求“直接写”，否则先生成或复用 `wiki/synthesis/` 下的综合页。

推荐做法：

1. 搜索主题相关页面。
2. 读取 3-8 个最相关页面；如果不足 3 个，也要说明当前素材偏少。
3. 生成综合报告，保存为：
   - `wiki/synthesis/{主题}-深度报告.md`
   - 对比文用 `wiki/synthesis/{主题}-对比.md`
   - 时间线文用 `wiki/synthesis/{主题}-时间线.md`
4. 更新 `index.md` 和 `log.md`。

综合报告必须包含：

- 背景概述
- 核心观点
- 来源支撑
- 不同视角或矛盾点
- 可写作角度
- 尚待补充的问题

如果知识库只有 1-2 篇素材，仍可生成综合层，但要标注“素材基础较薄”，避免夸大结论。

### 3. 设计文章

在正式写正文前，先输出文章设计稿：

- 5 个标题候选
- 一句话主张
- 文章大纲
- 每节使用的 wiki 来源
- 适合补充的例子或图示

优先选择有明确论点的结构，而不是资料堆叠。

常用结构：

- **问题-原因-方案-实践-总结**
- **场景-痛点-机制-案例-边界**
- **误区-澄清-方法-清单**
- **对比-取舍-建议**
- **教程：目标-准备-步骤-验证-扩展**

### 4. 写文章草稿

文章草稿要求：

- 使用自然中文，避免 wiki 口吻。
- 不把素材摘要原样搬运成正文。
- 每个关键结论都能回溯到 wiki 页面。
- 需要推断时，用谨慎措辞，例如“可以理解为”“更适合”“在这个案例中”。
- 不编造未在知识库出现的事实、版本、性能指标或外部案例。

默认保存路径：

- 草稿：`wiki/synthesis/drafts/{日期}-{主题}-文章草稿.md`
- 如果 `drafts/` 不存在，先创建。

草稿 frontmatter 建议：

```markdown
---
tags: [文章草稿]
created: YYYY-MM-DD
updated: YYYY-MM-DD
derived: true
sources:
  - wiki/synthesis/{主题}-深度报告.md
---
```

### 5. 事实与引用校验

完成草稿后做一次自查：

- 每个核心观点是否至少有一个 wiki 页面支撑。
- 是否混入了没有来源的新事实。
- 是否把 `INFERRED` 内容写成了确定事实。
- 是否有断链。
- 是否需要补充素材后再发布。

必要时运行：

```bash
bash ${SKILL_DIR}/../llm-wiki/scripts/lint-runner.sh <wiki_root>
```

如果脚本路径不可用，就用 `rg` 手动检查双链和文件存在性。

### 6. 输出给用户

最终答复应包含：

- 草稿保存路径
- 标题候选
- 文章主张
- 使用的主要来源
- 仍建议补充的素材
- 是否已更新 `index.md` / `log.md`

不要只把长文直接贴到对话里；如果已经保存文件，给路径和摘要即可。

### 7. 发布后回填

如果用户发布了文章，建议把发布链接再 ingest 回知识库，形成闭环：

1. 原始素材进入 `wiki/sources/`
2. 综合报告进入 `wiki/synthesis/`
3. 文章草稿进入 `wiki/synthesis/drafts/`
4. 发布稿链接作为新素材 ingest
5. 评论或反馈可用 crystallize 保存到 `wiki/synthesis/sessions/`

## 质量标准

- **有主张**：文章不是资料汇编，而是围绕一个清晰判断展开。
- **有证据**：关键结论能链接回 wiki 页面。
- **有边界**：素材不足时明确说明，不强行拔高。
- **有读者感**：根据读者调整技术深度和表达方式。
- **可复用**：综合报告和草稿都要保存，方便后续迭代。

## 用户提示模板

当用户只说“帮我基于知识库写文章”时，可这样引导：

```text
我可以按“先综合、再成文”的方式来做。请确认 3 点：
1. 主题是什么？
2. 目标读者是谁？
3. 想写成教程、观点文、综述，还是实战复盘？
```

当信息足够时，可直接执行：

```text
我会先读取 purpose.md 和 index.md，找出相关页面，生成一篇 synthesis 深度报告，然后基于报告写文章草稿并保存到 wiki/synthesis/drafts/。
```
