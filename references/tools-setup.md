# 5 款工具完整安装与配置手册

这份手册对应视频《给 Codex 长出手脚：我的 5 个外挂工具流》，逐一列出 5 款工具的官方地址、推荐配置、快捷键设置方法以及 Windows 同档替代方案。

---

## 01 · Typeless（动嘴输入 · 语音成稿）

- **解决什么痛点**：给 AI 提需求时，不用在键盘上死磕 `# Role / # Constraints` 这种死板 Prompt 模板，直接像在工位上给同事派活一样张嘴说出来。
- **官方地址**：https://www.typeless.com
- **支持平台**：macOS / Windows / Linux / 移动端
- **推荐配置步骤**：
  1. 前往官网下载对应系统客户端并安装。
  2. 在系统设置里开启「麦克风」与「辅助功能（Accessibility）」权限，确保可在 Codex、终端、编辑器等任意输入框直接上屏。
  3. 打开 Typeless 设置，选一个单手最顺手的**按住说话热键**（如 macOS 常用的 `Fn` 键或右侧 `Option` 键）。
  4. 开启「智能整理 / 去口水词」模式，允许语无伦次碎碎念，让它自动去除「嗯、那个、就是」并整理成通顺段落。
- **日常用法**：光标点进 Codex 输入框 → 按住热键口述「目标、背景、要求」→ 松手等待 1 秒自动上屏 → 直接回车派活。

---

## 02 · CleanShot X（截图补充 · 框选秒懂）

- **解决什么痛点**：让 AI 改网页布局、调文档排版时，敲 100 个字描述「把左边那个按钮往右挪一点」还对不准，不如直接截图画个圈加个箭头拖给它。
- **官方地址**：https://cleanshot.com
- **支持平台**：macOS（macOS 13.0+，支持独立买断或通过 Setapp 订阅）
- **推荐配置步骤**：
  1. 安装并授予「屏幕录制（Screen Recording）」权限。
  2. **设置顺手框选快捷键**：CleanShot X 默认区域截图为 `⌘ + ⇧ + 4`；如果你习惯视频里的单手热键，打开 *Settings → Shortcuts*，把 **Capture Area** 改为 **`Option + A`**（注意避开其他软件冲突）。
  3. **开启悬浮钉窗**：打开 *Settings → Quick Access*，启用截图后弹出右下角/左下角悬浮浮窗（Quick Access Overlay）；截图后按 **`⌘ + P`** 或点击图钉按钮即可把截图钉在桌面上浮于所有窗口之上。
  4. **快捷标注直拖**：点击浮窗上的画笔/标注图标，用醒目红色画圈 + 曲线箭头 + 简短批注，完成后直接按住浮窗拖进 Codex / Claude Code / Antigravity 对话框即可。
- **Windows 同档替代**：
  - **Snipaste**（https://www.snipaste.com，免费版即支持 `F1` 框选标注 + `F3` 一键贴图钉在桌面，体验最接近）
  - **PixPin**（https://pixpinapp.com，同样支持截图钉窗、标注与贴图）

---

## 03 · Raycast（批量投喂 · 连环剪贴板）

- **解决什么痛点**：把三四个网页资料、源码片段和终端报错日志一起喂给 AI 时，彻底告别 `Cmd + Tab` 来回切屏复制粘贴的烦躁。
- **官方地址**：https://www.raycast.com
- **支持平台**：macOS（核心功能含剪贴板历史免费）
- **推荐配置步骤**：
  1. 安装 Raycast（默认全局唤起键为 `Option + Space`，也可替换 Spotlight 的 `⌘ + Space`）。
  2. 打开 Raycast 后按 `⌘ + ,` 进入 **Settings → Extensions → Clipboard History**，确认已开启剪贴板历史记录。
  3. **给 Clipboard History 绑定独立全局快捷键（最关键！）**：在 *Hotkey* 栏录入你最顺手的组合键（例如 `Option + V`、`Option + ⌘ + V` 或视频演示中的快捷键），做到一键秒呼剪贴板面板，无需先唤起搜索框再打字。
- **高频快捷键（剪贴板历史面板内）**：
  - `Return ↵`：直接将选中记录粘贴到当前 AI 输入框
  - `⌘ + P`：按类型筛选（文本 / 图片 / 文件 / 链接）
  - `⌘ + K`：打开操作菜单（支持纯文本粘贴、图片 OCR 提字、编辑内容、置顶常用片段）
  - `⌘ + .`：置顶某条重要记录
- **日常用法**：留在浏览器/终端里一路 `Command + C` 连环复制需要的 3–5 段资料 → 切回 Codex → 一键呼出剪贴板历史 → 连续回车把所有片段一次性投喂给 AI。
- **Windows 同档替代**：
  - Windows 10/11 系统自带 **`Win + V`** 剪贴板历史（零安装，开启即用）
  - 进阶开源替代：**Ditto** 或 **CopyQ**

---

## 04 · FigJam（画布梳理 · 数字草稿纸）

- **解决什么痛点**：复杂需求直接在对话框里跟 AI 硬聊，聊着聊着上下文就乱了、自己都不知道做到哪一步。先用无限白板把碎片摊开理顺，再一次交给 AI，一次成型准确率翻倍。
- **官方地址**：https://www.figma.com/figjam
- **支持平台**：全平台（浏览器直接用，或下载 Figma 桌面客户端；提供免费 Starter 套餐）
- **推荐用法（3 步出蓝图）**：
  1. **先乱贴**：建一块空白画布，把灵感便利贴、参考截图、竞品页面、核心字段、界面草图统统往里贴，不求整齐。
  2. **再理顺**：按「输入 → 处理 → 输出」或「阶段 1 → 阶段 2 → 阶段 3」把便利贴对齐排成清晰拓扑，用连接箭头标出先后与分支。
  3. **喂给 AI**：
     - **轻量做法**：直接用 CleanShot X 框选整张理顺的架构图拖进 Codex，或把画布导出为 PNG / 复制文本节点粘贴进去。
     - **进阶自动化**：接入 Figma 官方 **Model Context Protocol (MCP) Server**（见 Figma 官方帮助文档 https://help.figma.com），让支持 MCP 的 AI 编程助手直接读取 FigJam 画布里的便利贴、分区与流程图结构，甚至反向把方案写回画布。

---

## 05 · 飞书 CLI / Lark CLI（自动归档 · 沉淀长期资产）

- **解决什么痛点**：和 AI 折腾半天终于跑通一个复杂流程，关掉终端过两天全忘光，复盘文档还得自己苦哈哈重写。接上官方飞书 CLI，一句自然语言直接把踩坑与流程沉淀成工整的飞书云文档/知识库。
- **官方仓库**：https://github.com/larksuite/cli（飞书/Lark 官方 MIT 开源）
- **官方文档**：https://feishucli.net
- **前置环境**：本机已安装 Node.js（支持 `npm` / `npx`）
- **安装与授权（3 种方式任选）**：

  **方式 A：直接让 AI 帮你装（最省事）**
  在 Codex / Claude Code / Antigravity 对话框里直接发送：
  ```text
  Help me install Lark CLI: https://github.com/larksuite/cli
  ```

  **方式 B：官方一键安装向导（推荐）**
  ```bash
  npx @larksuite/cli@latest install
  ```
  向导会引导完成 CLI 安装、官方 AI Agent Skills 注册、应用配置与 OAuth 授权。

  **方式 C：手动分步安装**
  ```bash
  # 1. 全局安装 CLI
  npm install -g @larksuite/cli@latest

  # 2. 注册飞书官方内置 AI Agent Skills（让 Codex / Claude Code 懂怎么调用飞书文档、知识库、多维表格等）
  npx skills add larksuite/cli -y -g
  # 国内飞书官方源备选：
  # npx skills add https://open.feishu.cn/lark-cli/skills/regular -y -g

  # 3. 初始化应用配置
  lark-cli config init

  # 4. 以个人身份登录授权推荐权限（读写云文档、知识库、消息、日程等）
  lark-cli auth login --recommend
  ```

- **验证是否接通**：
  ```bash
  lark-cli --version
  ```
  确认版本号正常输出且 OAuth 授权成功，即可在 Codex 中直接说：「把刚才的踩坑和流程推到飞书」。
