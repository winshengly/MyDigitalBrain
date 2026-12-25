1. ppt master:生成ppt,强
> 可选配置（生图）复制 :`.env.example` 为 `.env`，填入你要用的图像模型 API Key，配置 IMAGE_BACKEND，否则默认不自动调用生图。
2. presentation:更倾向于写大纲
3. mcp-server-git
4. `obsidian-mcp`：如果你习惯把文献笔记存入 Obsidian，打通知识库；
5. `semantic-scholar MCP`：自动查引用、相关工作，适合需要横向对比多篇文献的汇报。

---
>宿主：Agents
>MCP：zotero-mcp + pdf-reader 
>Skill：paper-reading-skill + academic-pptx-skill + ppt-master 
>流程：Zotero 选论文 → Agent 读取 PDF + 注释，输出带引用的汇报大纲 + 讲稿 → 交给 PPT Master，传入课题组模板 → 输出可编辑 pptx，备注区自带讲稿 → PowerPoint 微调
___

提示词：
1. “帮我安装 ppt-master，仓库：[https://github.com/hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)，克隆 / 解压、安装 Python 依赖，加载技能。”
2. 
3. 使用 zotero-mcp 读取这篇论文，按组会文献汇报标准梳理：研究问题、方法、关键实验、局限、对我们课题的启发，每一条带上原文页码；然后用 academic-pptx-skill 生成汇报大纲和逐页讲稿，再调用 ppt-master，使用目录下的 group-template.potx，输出可编辑 pptx，讲稿全部写入幻灯片备注。