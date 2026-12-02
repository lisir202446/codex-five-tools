# 给 Codex 长出手脚：5 个外挂工具流（Agent Skill）

> 视频《给 Codex 长出手脚：我的 5 个外挂工具流》官方配套 Skill。
> 把 **Typeless、CleanShot X、Raycast、FigJam、飞书 CLI** 串成「动嘴输入 → 截图补充 → 批量投喂 → 画布梳理 → 自动归档」闭环流水线，让你的 AI 编程助手从聊天框真正变成工作流协作伙伴。

---

## 方式一：一句话让 AI 自动安装（最推荐，直接复制发给 Codex / Claude Code / Antigravity / Cursor）

```text
帮我安装这个 skill：https://github.com/lisir202446/codex-five-tools
装好之后激活 codex-five-tools，先给我展示 5 个工具的速查清单，再问我用的是 macOS 还是 Windows，带我一步步配齐。
```

---

## 方式二：终端一行命令安装

```bash
# 通用一键安装（支持 Codex / Claude Code / Antigravity / Cursor 等所有遵循 Agent Skills 标准的工具）
npx skills add lisir202446/codex-five-tools -y -g
```

或者手动克隆到你对应工具的全局 Skills 目录：

```bash
# Codex CLI
git clone https://github.com/lisir202446/codex-five-tools.git ~/.codex/skills/codex-five-tools

# Claude Code
git clone https://github.com/lisir202446/codex-five-tools.git ~/.claude/skills/codex-five-tools

# Antigravity
git clone https://github.com/lisir202446/codex-five-tools.git ~/.gemini/config/skills/codex-five-tools

# Cursor
git clone https://github.com/lisir202446/codex-five-tools.git ~/.cursor/skills/codex-five-tools
```

---

## 五工具速查一览

| # | 环节 | 工具 | 解决的痛点 | 官方地址 |
|---|---|---|---|---|
| 01 | **动嘴输入** | **Typeless** | 戒掉手敲死板 Prompt，张嘴碎碎念自动整理成清晰需求 | https://www.typeless.com |
| 02 | **截图补充** | **CleanShot X** | 改网页/文档排版不用文字比划，框选钉窗 + 画圈加箭头直接拖给 AI | https://cleanshot.com |
| 03 | **批量投喂** | **Raycast** | 告别 `Cmd+Tab` 来回切屏，一路 `Cmd+C` 连环攒，一键呼出剪贴板历史批量喂入 | https://www.raycast.com |
| 04 | **画布梳理** | **FigJam** | 开工前先铺数字草稿纸，把灵感/参考/架构摊开理顺，一次成型准确率翻倍 | https://www.figma.com/figjam |
| 05 | **自动归档** | **飞书 CLI（Lark CLI）** | 流程跑通后一句话让 AI 把踩坑和流程推到飞书知识库，沉淀长期资产 | https://github.com/larksuite/cli |

*(Windows 用户在 [references/tools-setup.md](./references/tools-setup.md) 中同样配有同档替代方案。)*

---

## 装完之后怎么调用？

在你的 AI 编程工具里直接说：
- 「用 `codex-five-tools` 带我配齐这 5 个工具，并帮我装好飞书 CLI」
- 「上面是我语音碎碎念的想法，按 `codex-five-tools` 帮我整理成目标/背景/要求再动手」
- 「把刚才跑通的踩坑和流程推到我的飞书知识库」

---

## 仓库结构

```text
codex-five-tools/
├── SKILL.md                         # Skill 主指令文件（AI 按需加载）
├── README.md                        # 安装与使用说明
├── LICENSE                          # MIT 开源协议
└── references/
    ├── tools-setup.md               # 5 款工具下载、快捷键设置、飞书 CLI 安装与 Windows 替代
    └── workflow-playbook.md         # 五步闭环实战 SOP、发给 AI 的现成话术、飞书复盘模板
```
