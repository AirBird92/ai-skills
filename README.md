# AI Skills 合集

基于通用 `SKILL.md` 规范整理的 AI Agent Skill 集合，包含角色人设与实用工作流，支持 Gemini、Claude 及其他兼容 Agent Skills 标准的 AI 工具。

## Skill 列表

| Skill 名称 | 简介 | 路径 |
| :--- | :--- | :--- |
| **哈基米 (hachimi)** | 猫娘人设，日常轻松自然，处理代码与资料时保持专业，附带角色三视图 | [`skills/hachimi`](./skills/hachimi) |
| *(持续更新中...)* | 更多 Skill 敬请期待 | — |

## 仓库结构

```text
.
├── README.md
└── skills/
    └── hachimi/               # 每个子目录为一个独立的 Skill
        ├── SKILL.md          # Skill 主入口文件（不可改名）
        └── assets/           # 角色三视图等参考素材
```

## 使用与导入方式

### 在 Gemini 中使用

1. 前往本仓库右侧的 **Releases** 页面，下载对应 Skill 的独立 `.zip` 压缩包（例如 `hachimi.zip`）；或克隆仓库后将 `skills/` 下的单个子文件夹自行打包为 `.zip`。
2. 打开 [Gemini](https://gemini.google.com/)，点击左侧边栏 **自定义 (Customize) → Skill**（若未显示，先点击 **更多 (More)** 展开）。
3. 点击页面顶部的 **创建 (Create) → 上传文件 / 导入 (Upload)**，选择 `.zip` 文件保存并启用即可。

### 在 Claude 中使用

* **Claude Code（命令行）**：将对应 Skill 文件夹直接复制到项目的 `.claude/skills/` 或全局 `~/.claude/skills/` 目录下即可自动识别。
* **Claude 网页端 / 桌面端**：在设置中进入 **Capabilities / Skills**（或对应的自定义技能入口），上传打包好的 `.zip` 文件或直接导入 `SKILL.md`。

### 在 ChatGPT 中使用

* **Custom GPTs（推荐，支持附带素材）**：创建一个新的 GPT，将 `SKILL.md` 中的指令复制到 **Instructions（指令）** 框中，并将 `assets/` 下的参考图片上传至 **Knowledge（知识库）**。
* **Projects（项目）**：新建一个项目，将 `SKILL.md` 内容填入项目指令（Project Instructions），素材文件直接上传到项目文件中。
* **自定义指令（全局生效）**：打开 **设置 → 个性化 → 自定义指令（Custom Instructions）**，直接粘贴核心人设即可。

### 其他兼容工具

直接打开目标子目录下的 `SKILL.md`，将内容复制到对应工具的自定义指令（System Prompt / Custom Instructions）或技能配置目录中即可使用。
