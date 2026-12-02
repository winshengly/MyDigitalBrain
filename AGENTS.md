# AGENTS.md

This file provides guidance to Codex (claude.ai/code) when working with code in this repository.

## 仓库性质

这是一个**中文 Obsidian 个人知识库（Vault）**，按 PARA 方法组织，不是软件项目。仓库里只有 Markdown 笔记和 Obsidian 配置，**没有**源码、包管理器、构建脚本、Lint 或测试。不要为本仓库创建 `package.json`、运行构建/测试命令，也不要引入代码工程结构；需要自动化时，依赖 Obsidian 插件。

## 常用命令

日常只有版本备份（Obsidian Git 会高频自动提交）：

```bash
git status
git add .
git commit -m "vault backup: $(date '+%Y-%m-%d %H:%M:%S')"
git push
```

- 历史提交格式固定为 `vault backup: YYYY-MM-DD HH:MM:SS`，保持这一格式。
- `.Codex/settings.local.json` 已允许 `git add *` 和 `git commit *`；`git push` 仍需确认。
- 不要 amend、rebase 或重写已有提交——外部 Obsidian Git 会自动提交，重写会冲突。
- 路径包含中文和**全角括号**，在 shell 中务必加引号，例如 `"01-Daily（日记）"`。

## 目录与归属规则

```
00-Inbox（收集箱）   唯一入口；未分类的想法、剪藏、待读资料
01-Daily（日记）     按天记录，文件名 YYYY-MM-DD.md
02-Projects（项目）  有明确目标和完成时间的短期工作
03-Areas（领域）     长期维护、无终点的关注领域
04-Resources（资源） 可复用知识：读书/课程/文献笔记
05-Archive（归档）   已完成或失效的内容
06-Templates（模板） 笔记模板
```

判断标准：还没想好放哪 → Inbox；有终点 → Projects；需要长期关注 → Areas；未来会回来查 → Resources；已结束 → Archive。Inbox 的价值在于**清空**，整理时应把内容移出而不是长期囤积。

## 知识组织约定（2026-11-12 起）

- `04-Resources（资源）` 按主题建子目录：`科研方法/`、`科研方向/`、`机器学习/`、`工具与效率/`；新增主题时开新子目录，不要把资源堆在 Resources 根目录。
- `科研方向/` 下按具体研究方向建子目录（如 `对称破缺/`）；方向内部再按知识点建数字前缀子目录（`01-对称性与群/`、`02-群表示论/`、`03-张量积与CG/`…）。每个主题子目录保留一个与主题同名的索引笔记，只放摘要和分节链接。
- 聊天记录、长问答和长文不要整篇归档：按问题/主题拆成独立知识笔记；原文件名保留为索引，确保旧 `[[双链]]` 继续解析。
- `机器学习/` 同样按主题建子目录（如 `基础概念/`、`图神经网络/`）；长篇聊天笔记拆成章节笔记，索引笔记保留原文件名。
- 大清单 PDF 可同时保留原始 PDF 和提取后的 Markdown 索引。
- `04-Resources（资源）/科研方法/课题组培训/` 存放课题组培训材料，图片等附件放同目录的 `附件/` 子目录；笔记中用 `![[文件名]]` 引用，重命名附件时注意同步。
- 单篇论文的精读笔记统一放 `04-Resources（资源）/文献笔记/`（已启用）。短笔记用 `年份-venue-短标题.md`；长篇精读/综述用同名子目录，目录内放索引笔记与 `01-`、`02-` 分节笔记，并在 `03-Areas（领域）/科研/科研.md` 的“当前重点”中汇总。
- `03-Areas（领域）/科研/科研.md` 是科研领域的入口（MOC）。新的方法笔记、项目、待办都应从该入口链接出去；后续可按同样方式为其他长期领域建入口。
- 科研方法系列以 `04-Resources（资源）/科研方法/如何做科研？.md` 为**全流程总览（父级）**，各阶段方法笔记为子级；MOC 中不要把总览绑定到单一阶段（例如 Concrete Work）。每篇子笔记开头用“所属流程：[[如何做科研？]] → 阶段”标明层级。
- 标签采用「主题 + 方法」：`科研`、`科研方法`、`文献检索`、`文献阅读`、`论文管理`、`选题`、`学术汇报`、`协作`、`效率`、`工具`、`机器学习`、`深度学习`、`优化`、`对称破缺`、`文献清单`、`课题组培训`、`流形几何`、`机器人`、`强化学习`、`AI4Science`、`ROS`、`等变神经网络`、`群表示论`、`图神经网络`、`工业检测`、`数学基础`、`线性代数`、`大模型`、`小模型`、`早期预警`、`Codex`。
- 网页剪藏保留 `title/source/author/published/created/description/tags` 结构；补齐 `description` 和主题标签，正文加 H1，清理飞书 UI 噪声（评论、字数、帮助中心等），并把指向其他本地笔记的外部链接改成 `[[双链]]`。
- AI 对话剪藏（DeepSeek/ChatGPT/Gemini）保留 `title/source/author/published/created/description/tags`；正文加 H1 与来源 blockquote，删除 `You/Gemini/ChatGPT 说` 标记、`已思考（用时…）` 内部推理和重复引用后缀。整理时按问题/主题拆成独立笔记，不要整篇放在一个文件里；索引保留原文件名。
- 剪藏内容不完整时，在截断处加 `> [!warning] 原文剪藏不完整`，并在对应 Area/MOC 的“待补充”中登记。
- 空目录用 `.gitkeep` 占位，保证 clone 后 PARA 骨架不丢失。

## 笔记约定

- **语言**：现有笔记全部为中文，新建/改写笔记也用中文。
- **命名**：使用能独立看懂的名词短语（如 `梯度下降原理.md`），不用 `笔记1.md`；文件名避免 `/ \ : * ? " < > |`。
- **链接**：优先使用 Obsidian 双链 `[[笔记名]]`，链接文字必须与目标文件名（不含 `.md`）完全一致。
- **通用笔记模板**（`06-Templates（模板）/通用笔记模板.md`）的 YAML：

  ```yaml
  ---
  created: {{date}} {{time}}
  updated: {{date}} {{time}}
  tags: []
  ---
  ```

  正文固定四段：`## ✨ 核心摘要` → `## 📝 主要内容` → `## 🔗 相关链接` → `## 🎯 行动项`。行动项使用 `- [ ]` / `- [x]`。
- **网页剪藏**（如 Inbox 中的飞书文档）使用另一套属性：`title`、`source`、`author`、`published`、`created`、`description`、`tags`。不要把剪藏属性改成模板格式。
- **标签**用中文，形式为 YAML 列表（`tags: [机器学习, 深度学习]` 或缩进列表）。
- **日记**目前是无 frontmatter 的纯 Markdown，用短段落、引用块和任务列表记录，不要强行补属性。
- 参考 README.md 中的工作流：收集 → 整理 → 执行/沉淀 → 归档。

## Obsidian 配置（只读）

- `.obsidian/`、`.Codex/` 和 `AGENTS.md` 已被 `.gitignore` 忽略，**不要修改或提交**这些内容（注意：本文件也因此不会被 Git 跟踪）。
- 日记目录为 `01-Daily（日记）`，模板目录为 `06-Templates（模板）`。
- 已启用的社区插件（`community-plugins.json`）：`quickadd`、`calendar`、`dataview`、`obsidian-git`。`templater-obsidian` 和 `obsidian-kanban` 虽已安装但未在启用列表中；模板中的 `{{date}} {{time}}` 依赖 Templater 变量，若模板未展开，先检查该插件是否启用。
- 不要手动编辑 `.obsidian/workspace.json`、`graph.json` 等 UI 状态文件。
