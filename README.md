# Autonomous Game Studio · AI 自主游戏开发工作室

一个可移植的 Agent Skill：把一句话的游戏想法，变成可运行、可测试、可维护的游戏项目。
A portable Agent Skill that turns a game idea into a playable, tested, and maintainable game project.

---

## 中文说明

### 这是什么

这不是「生成策划案」或「贴几段代码」的提示词集合，而是一套自主开发协议：调研工具与已有 Skills → 选择引擎 → 建立项目文档 → 做出可玩的垂直切片 → 扩展系统 → 测试并修复 → 打磨交付。技能在工具和权限允许的范围内真正执行开发，而不是停在计划阶段。

### 核心能力

- 自主搜索技术资料、Agent Skills 与开源项目
- 阅读官方文档并学习新工具
- 自主完成游戏策划与制作
- 寻找或制作游戏资源，并校验授权
- 自动测试、复现并修复 BUG
- 持续迭代与性能优化
- 输出完整游戏项目：源码、资源、可运行版本、设计文档与测试报告

### 目录结构

```text
autonomous-game-studio/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── game-design-guide.md
│   ├── engine-selection.md
│   └── testing-guide.md
├── templates/
│   ├── GAME_DESIGN.md
│   ├── TASKS.md
│   └── TEST_REPORT.md
└── assets/
    └── README.md
```

### 安装

采用通用 Agent Skills 目录格式，把整个 `autonomous-game-studio/` 放进对应工具的技能目录即可：

| 工具 | 建议位置 |
|---|---|
| Codex | `.agents/skills/autonomous-game-studio/` |
| Claude Code | `.claude/skills/autonomous-game-studio/` |
| Cursor | `.cursor/skills/autonomous-game-studio/` |
| Trae | `~/.trae-cn/skills/autonomous-game-studio/` 或项目内 `.trae/skills/autonomous-game-studio/` |

```bash
cp -r autonomous-game-studio <工具技能目录>/
```

具体加载方式以各工具版本与官方文档为准。

### 使用

```text
使用 autonomous-game-studio Skill。

帮我制作一款 <类型> 游戏：
请自主调研需要的 Skills，选择合适的引擎与素材，
制定开发计划，完成开发、测试、修复与优化，
直到交付一个真正可以游玩的游戏。
```

### 工作方式

循环：Research → Plan → Develop → Run → Test → Evaluate → Fix → Improve

项目内必须维护这七份文档：`GAME_DESIGN.md`、`TECHNICAL_DESIGN.md`、`TASKS.md`、`ASSET_MANIFEST.md`、`BUGS.md`、`TEST_REPORT.md`、`CHANGELOG.md`。

范围原则：先做可玩的垂直切片，再按里程碑铺量；砍功能，不砍打磨。

### 诚实边界

- 不会把未安装、未执行、未验证的内容说成已完成
- 缺少搜索或安装能力时，明确说明限制并降级执行
- 付费采购、对外发布、破坏性操作、敏感账号操作会先征求同意
- 素材必须具有可合法分发的授权，并记录来源与署名要求

### 适用与不适用

- 适用：从零开发完整游戏；明确要求「自主做到可玩」；需要完整交付文档的项目
- 不适用：只要一段示例代码；非游戏类软件；只需要策划文案或美术设定

---

## English

### What it is

This is not a prompt collection for producing design documents or pasting code snippets. It is an autonomous development protocol: research tools and existing skills, choose an engine, set up project documents, ship a playable vertical slice, expand systems, test and fix, polish, and deliver. The skill actually builds within the limits of the available tools and permissions instead of stopping at a plan.

### Capabilities

- Autonomously research technologies, Agent Skills, and open-source projects
- Read documentation and learn new tools
- Design and build games independently
- Source or create game assets with license verification
- Test automatically, reproduce, and fix bugs
- Iterate continuously and optimize performance
- Deliver a complete project: source, assets, runnable build, design docs, and test report

### Install

The package follows the common Agent Skills layout. Copy the whole `autonomous-game-studio/` folder into your tool's skills directory.

| Tool | Suggested location |
|---|---|
| Codex | `.agents/skills/autonomous-game-studio/` |
| Claude Code | `.claude/skills/autonomous-game-studio/` |
| Cursor | `.cursor/skills/autonomous-game-studio/` |
| Trae | `~/.trae-cn/skills/autonomous-game-studio/` or `.trae/skills/autonomous-game-studio/` in a project |

```bash
cp -r autonomous-game-studio <tool skills directory>/
```

Loading behavior depends on the tool version; check its official documentation.

### Usage

```text
Use the autonomous-game-studio skill.

Build a <genre> game:
research the skills and tools required, pick an engine and assets,
plan, then develop, test, fix, and optimize
until a genuinely playable game is delivered.
```

### Operating loop

Research → Plan → Develop → Run → Test → Evaluate → Fix → Improve

Every project maintains seven documents: `GAME_DESIGN.md`, `TECHNICAL_DESIGN.md`, `TASKS.md`, `ASSET_MANIFEST.md`, `BUGS.md`, `TEST_REPORT.md`, `CHANGELOG.md`.

Scope rule: build a playable vertical slice first, then scale by milestone. Cut features, not polish.

### Honesty rules

- Nothing uninstalled, unexecuted, or unverified is reported as done
- Missing search or install capability is disclosed, then work continues with what is available
- Paid purchases, publishing, destructive actions, and sensitive account operations require consent first
- Assets must be legally distributable, with source and attribution recorded

### When to use and when not to

- Use for building a complete game from scratch, for work that must be driven autonomously to a playable state, or when full delivery documentation is required
- Do not use for a single code snippet, non-game software, or a design-only writing task

---

## 许可证 / License

本项目采用 MIT License，详见 [LICENSE](LICENSE)。
Released under the MIT License. See [LICENSE](LICENSE).
