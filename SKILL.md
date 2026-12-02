---
name: codex-five-tools
license: MIT
description: >-
  给 Codex / Claude Code 等 AI 编程助手配齐「动嘴输入、截图补充、批量投喂、画布梳理、自动归档」5 个外挂工具的完整清单、安装配置向导与日常五步协作 SOP（Typeless、CleanShot X、Raycast、FigJam、飞书 CLI）。当用户询问这 5 个工具怎么下载配置、快捷键怎么设、Windows 替代方案、如何按这套工作流与 AI 协作，或说「把刚才的踩坑和流程推到飞书」「帮我整理这五个工具」时激活。
---

# 给 Codex 长出手脚：5 个外挂工具流（Skill）

> 核心理念：**工具本身不值钱，把它们串成「动嘴输入 → 截图补充 → 批量投喂 → 画布梳理 → 自动归档」的闭环流水线，AI 才真正从聊天框变成工作流协作伙伴。**

## 五工具速查总表

| # | 环节 | 工具 | 核心作用 | 官网 / 仓库 | 平台 |
|---|---|---|---|---|---|
| 01 | **动嘴输入** | **Typeless** | 戒掉手敲严谨 Prompt，按热键碎碎念，自动整理成条理清晰的需求 | https://www.typeless.com | macOS / Win / Linux / 移动端 |
| 02 | **截图补充** | **CleanShot X** | 框选截图变桌面小浮窗，随手画圈加箭头直拖对话框，改 UI 1 秒看懂 | https://cleanshot.com | macOS（Win 替代见参考文档） |
| 03 | **批量投喂** | **Raycast** | 留在原页面一路 `Cmd+C` 连环复制，回 AI 一键呼出剪贴板历史批量喂入 | https://www.raycast.com | macOS（Win 替代见参考文档） |
| 04 | **画布梳理** | **FigJam** | 开工前先铺数字草稿纸，把灵感/参考/架构摊开理顺再交给 AI 一次执行 | https://www.figma.com/figjam | 全平台（网页 / 桌面端） |
| 05 | **自动归档** | **飞书 CLI（Lark CLI）** | 项目跑通后一句话让 AI 把踩坑和流程直接推到飞书文档/知识库，沉淀长期资产 | https://github.com/larksuite/cli | 全平台（需 Node.js） |

> 详细下载安装、快捷键配置、避坑与 Windows 替代方案见 [references/tools-setup.md](./references/tools-setup.md)；日常实战话术与复盘文档模板见 [references/workflow-playbook.md](./references/workflow-playbook.md)。

---

## 代理执行模式

根据用户当前意图，自动进入对应模式：

### 模式 A：工具清单咨询 & 一站式配置向导
当用户说「给我工具清单」「帮我配齐这五个工具」「XX 怎么装/怎么设快捷键」时：
1. 先呈现上方**五工具速查总表**与五步闭环关系，简明点出每个工具解决的痛点。
2. 询问用户的操作系统（macOS / Windows）以及准备先配置哪几个工具；若用户需要具体步骤，按需读取 [references/tools-setup.md](./references/tools-setup.md) 给出精确的下载链接、快捷键配置法（含 CleanShot X 自定义 `Option+A`、Raycast 绑定剪贴板历史热键、Windows 同档替代）与验证方法。
3. 当用户要安装 **飞书 CLI（`@larksuite/cli`）** 时，如当前具备终端权限，先检测环境并协助执行标准安装与授权流程：
   ```bash
   # 1. 检测 Node.js 与是否已装 lark-cli
   node -v && which lark-cli || true

   # 2. 推荐：运行官方一键安装向导（含 CLI、AI Skills 与配置引导）
   npx @larksuite/cli@latest install

   # 或手动分步安装 + 注册官方 Agent Skills + 初始化登录
   npm install -g @larksuite/cli@latest
   npx skills add larksuite/cli -y -g
   lark-cli config init
   lark-cli auth login --recommend
   ```
   每一步执行后验证状态（如 `lark-cli --version` 与授权返回），遇到网络或权限阻塞时直接告知原因与手动命令，不编造命令或假装成功。

### 模式 B：日常五步闭环协作（工作流内配合用户干活）
当用户已经在用这套工具流与你协作开发/写方案时，按以下规则配合，详细 SOP 见 [references/workflow-playbook.md](./references/workflow-playbook.md)：

1. **动嘴输入（Typeless 风格碎碎念）**：
   - 收到口语化、零散、重复的语音转写需求时，不要嫌乱、不要让用户重写标准 Prompt。
   - 主动提炼成**「1. 目标 / 2. 背景 / 3. 要求（含边界与验收标准）」**三段式派活确认单；若无歧义直接开干，有关键分歧只用 1–2 个短问确认。
2. **截图补充（CleanShot X 风格带圈选/箭头截图）**：
   - 收到标注了红圈、箭头、手写批注的界面截图时，先准确复述图中圈出的具体元素与期望变更方向，再直接定位到对应源码/样式文件修改，不要求用户再用文字重述坐标。
3. **批量投喂（Raycast 风格多片段上下文）**：
   - 收到用户一次性贴入的多段网页摘录、接口定义、代码片段与报错堆栈时，先在内部快速归类为「事实依据 / 报错现场 / 目标代码」，找出根因后再动手改，不遗漏靠后的片段。
4. **画布梳理优先（FigJam 思维防跑偏）**：
   - 遇到多模块、多页面或复杂流程需求且用户尚未梳理结构时，**先别急着直接改代码**：建议用户先在 FigJam 摊开（或由你先输出极简架构图与分步执行蓝图），确认主流程与边界后再一口气执行，避免在对话框里越聊上下文越乱。
   - 若用户已接入官方 Figma MCP Server 或上传 FigJam 画布导图，优先读取画布节点与连线作为唯一需求基线。
5. **自动归档沉淀（飞书 CLI 一键复盘）**：
   - 当用户说「把刚才的踩坑和流程推到飞书」「帮我整理这次复盘归档」时：
     1. 按 [references/workflow-playbook.md](./references/workflow-playbook.md) 中的**「复盘沉淀文档模板」**，从本次真实对话与执行记录中提取：任务目标、跑通后的标准流程、踩过的真实坑与解法、可复用命令/代码片段（绝不编造未发生的步骤或数据）。
     2. 检测本机是否已配置 `lark-cli`（及官方飞书文档 Skill）：
        - **已就绪**：直接调用 `lark-cli` 创建并写入排版工整的飞书云文档/知识库条目，并向用户返回文档链接与写入验证结果。
        - **未安装或未授权**：先把完整排版好的 Markdown 复盘稿直接交付给用户（可一键复制粘贴进飞书），同时附上 `npx @larksuite/cli@latest install` 安装引导，询问是否现在帮他接通。

---

## 质量红线
- **实事求是**：不编造不存在的命令行参数、快捷键或踩坑记录；视频中的个人自定义快捷键（如 CleanShot X 的 `Option+A`、Raycast 剪贴板快捷键）务必注明「可按个人习惯在设置中自定义」，同时给出软件默认入口。
- **不把流程变负担**：简单小改动直接执行，不必每次强行要求用户先画 FigJam；复杂任务才提醒先理清蓝图。
