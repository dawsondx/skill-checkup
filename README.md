<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="skill-checkup — AI Agent 技能深度体检工作台，常驻上下文从 26,085 tokens 降至 4,239 tokens（-84%）">
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#界面实拍与核心能力">界面实拍</a> ·
  <a href="#为什么需要-skill-checkup">解决什么痛点</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#兼容性与安全机制">兼容性与安全</a>
</p>

---

**装了几十上百个 Agent Skill 后，上下文不断报超标、AI 越用越笨，甚至有些 Skill 在对话框里输 `/` 怎么都找不到？**

`skill-checkup` 是一个**跨平台、零第三方依赖**的通用 Agent Skill。它能在几秒内扫描你电脑里全部用户级与工作区 Skill，结合**真实历史调用日志**与**隐藏配置文件**生成一份可离线打开的交互式 HTML 体检工作台；你在网页上点选去留与恢复项后，**一键复制自然语言指令粘贴回对话框**，由 AI 自动完成备份、瘦身、路径修复与前后验收——全程无需自己敲一行终端命令。

---

## 界面实拍与核心能力

### 1. 体检总览：实时 Token 仪表盘 + 四种大白话处置 + 膨胀源解剖

告别让人摸不着头脑的术语，首页直接用左侧实时半圆仪表盘展示常驻 Token 变化，并把所有 Skill 清晰归入四种处置方式，点击任意膨胀源卡片可直接跳转批量清理：

<p align="center">
  <img src="./assets/readme/screen-overview.png" width="100%" alt="Skill Checkup 第 1 步体检总览：实时常驻上下文仪表盘、4 种处置说明、膨胀源解剖与历史高频 TOP 10">
</p>

| 处置方式 | 一句话解释 | 常驻 Token 占用 | 适用场景 |
| :--- | :--- | :---: | :--- |
| **全局常驻** | 每天高频主力，所有项目对话默认加载 | 计入预算（建议 &lt; 5K） | 15–30 个跨项目核心技能，每条赛道只留 1–2 个冠军 |
| **暂存停用** | 保留文件但先暂停加载（写入 `.skillignore` / 停用目录） | **0** | 偶尔才用的好工具，像换季衣服收进衣柜，要用随时秒开 |
| **移入单项目** | 放进指定项目的 `.agents/skills/`，离开该项目零负担 | **0（全局）** | 强场景绑定技能（如某项目的宣传片、面试助手、公众号套件） |
| **卸载清理** | 长期 0 使用、同类撞车或 `node_modules` / `examples` 污染 | **0** | 优先移入 7 天回收站或备份快照，随时可反悔恢复 |

---

### 2. 隐藏关闭与排障：揪出「偷关配置」，逐个挑选重新启用

很多时候并不是 Skill 坏了，而是被 `~/.claude/settings.json`（`skillOverrides: "off"`）、`~/.codex/config.toml`、`.skillignore` 悄悄关掉，或是 Antigravity 同步到了旧路径（`~/.gemini/skills` 而非真实的 `~/.gemini/config/skills`）。

第 2 步不仅把隐藏问题翻译成大白话并写明**「修完后会怎样」**，还提供专属恢复台——**把「仍在电脑里但被关掉的 Skill」与「已卸载技能的僵尸配置残留」分开**，你可以逐个点击 `保持关闭 · 点此启用`，精准恢复你真正想要的技能：

<p align="center">
  <img src="./assets/readme/screen-reenable.png" width="100%" alt="Skill Checkup 第 2 步隐藏关闭与排障：逐个勾选重新启用被配置关闭的 Skill，并一键清理僵尸残留记录">
</p>

---

### 3. 逐项决策工作台：按 9 大功能赛道横向对比，告别同类内战

所有 Skill 统一按**功能赛道**（`办公与数据`、`视觉与演示`、`前端与设计`、`写作与内容`、`资讯与调研`、`效率与思维`、`办公套件集成`、`开发与元技能`、`异常与污染项`）归类，并附带独立的体检诊断徽章（如 `高频实证`、`同类撞车`、`套件碎片`）。

筛选「视觉与演示」时，所有 PPT、流程图、生图技能并排呈现，真用过几次、烧多少 Token 一目了然；点一下右侧四段开关即可切换去留，切到「移入单项目」还会自动展开目标文件夹输入框：

<p align="center">
  <img src="./assets/readme/screen-triage.png" width="100%" alt="Skill Checkup 第 3 步逐项决策工作台：按功能赛道筛选对比同类 Skill，支持实时切换 4 种处置方式">
</p>

---

### 4. 零命令行交付：自动记录操作账本 + 一键复制给 AI 的执行指令

网页上的每一次点击（重新启用、去留微调、配置修复开关）都会自动存入本地 `localStorage` 并生成可逐条撤销的**操作账本**。

第 4 步不再让你去终端敲一长串危险命令，而是自动编译为一段结构严谨的自然语言执行指令——**一键复制，粘贴回你的 AI 对话框发送**，AI 就会按内置安全手册自动先备份、再清理、最后跑前后对比验收：

<p align="center">
  <img src="./assets/readme/screen-handoff.png" width="100%" alt="Skill Checkup 第 4 步零命令行交付：自动记录操作账本并生成自然语言执行指令，一键复制粘贴给 AI 代劳">
</p>

---

## 为什么需要 skill-checkup？

- **不是猜“谁没用”，而是挖真实调用证据**：扫描 Antigravity、Claude Code、Codex 的本地历史会话与命令记录，并**精准剔除系统提示词（System Prompt）里的全量列表干扰**，真实统计每个 Skill 到底用过几次。
- **专治“寄生膨胀源”**：一眼识别被递归平铺成几十个顶层 Skill 的原子套件（如多子目录工作流）、自带十几份示例文件的 `examples/`、误提交的 `node_modules` 与测试占位 Skill。
- **跨工具隐藏开关全透视**：同时排查 Claude `skillOverrides`、Codex `config.toml`、Skillshare `.skillignore` / `exclude`、Antigravity 2.0 路径错位与 Windows 软链兼容坑、Codex 双重加载冲突。
- **纯标准库 + 离线单文件**：扫描脚本仅用 Python 3 标准库，生成的 HTML 不依赖任何外部 CDN，断网在任何浏览器都能秒开（支持深浅色主题切换）。

---

## 工作原理

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="skill-checkup 四步闭环工作流：全量扫描、交互决策、复制指令、安全落地">
</p>

---

## 快速开始

### 安装方式（任选其一）

**方式 1：使用 Skillshare（推荐）**

```bash
skillshare install dawsondx/skill-checkup
skillshare sync
```

**方式 2：使用 Vercel `skills` CLI**

```bash
npx skills add dawsondx/skill-checkup
```

**方式 3：手动克隆到任意 Agent 的全局 Skills 目录**

```bash
# Antigravity 2.0（Windows / macOS / Linux）
git clone https://github.com/dawsondx/skill-checkup.git ~/.gemini/config/skills/skill-checkup

# 或 Claude Code
git clone https://github.com/dawsondx/skill-checkup.git ~/.claude/skills/skill-checkup
```

### 第一次使用

安装完成并新开一个对话窗口后，直接对你的 AI 说：

```text
帮我用 skill-checkup 给本机所有 Skill 做一次全面体检，看看哪些被隐藏关掉了、哪些长期没用，生成交互式 HTML 报告给我。
```

拿到 HTML 后：
1. 在浏览器里按 **第 1 步 → 第 2 步 → 第 3 步** 查看诊断、勾选想重新启用的 Skill 并微调去留；
2. 进入 **第 4 步**，点击 **「一键复制给 AI 的执行指令」**；
3. 直接粘贴回刚才的 AI 对话框发送，等待 AI 完成备份、整理与前后对比验收即可。

### 也可以独立运行本地扫描脚本（仅需 Python 3.9+）

```bash
python scripts/scan_audit.py --out audit_raw.json
python scripts/render_report.py --input audit_raw.json --out skill-checkup-report.html
```

---

## 兼容性与安全机制

- **支持工具**：Skillshare（自动识别 `config.yaml` 与 `.skillignore`）、Antigravity 2.0、Claude Code、Codex、Cursor、Trae / Trae CN、Kiro、通用 `~/.agents/skills` 与项目级 `.agents/skills`。
- **支持平台**：Windows 10/11、macOS、Linux（仅需 Python 3.9+ 标准库，无需 `pip install`）。
- **安全底线**（内置于 `references/execution-playbook.md`）：
  1. **先备份再改动**：强制先做 `skillshare backup`（或时间戳备份目录）以及配置文件 `.bak` 快照；
  2. **清理嵌套污染绝不误删父技能**：清理 `examples/` 或 `node_modules/` 时只删子目录，不波及保留的本体；
  3. **下沉项目先验证再移除全局**：先复制到目标项目的 `.agents/skills/` 并校验 `SKILL.md` 存在；
  4. **保护外部软链/联接**：同步前记录 `ego-browser` 等第三方工具自带的软链/Windows Junction，如被覆盖自动恢复。

---

## 目录结构

```text
skill-checkup/
├── SKILL.md                          # Agent 双模式主协议（Phase 1 体检生成 / Phase 2 接指令安全执行）
├── scripts/
│   ├── scan_audit.py                 # 跨平台零依赖扫描器（9 大赛道 + 隐藏关闭 + 真实使用频次）
│   └── render_report.py              # 离线单文件 HTML 渲染器
├── assets/
│   ├── report_template.html          # 零 CDN 交互式 4 步体检工作台模板
│   └── readme/                       # README 专属矢量图与界面实拍
└── references/
    └── execution-playbook.md         # Phase 2 安全备份、执行与回滚手册
```

---

## License

[MIT](./LICENSE) © 2026 [Dawson (dawsondx)](https://github.com/dawsondx)
