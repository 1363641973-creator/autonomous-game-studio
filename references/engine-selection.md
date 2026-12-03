# Engine Selection

Choose the engine from requirements, constraints, and verifiable facts. Record the decision and its reasons in `TECHNICAL_DESIGN.md`.

## 中文摘要

- 选型前必须核实：版本、官方文档地址、许可、导出目标、测试路径，不能凭记忆宣称引擎能力。
- 默认路线只是待验证的假设：2D 优先 Godot 或 Unity；浏览器 3D 用 Three.js 或 Babylon.js；轻量网页游戏用 Canvas；大型 3D 才评估 Unreal。
- 决策必须写进 `TECHNICAL_DESIGN.md`，同时记录被否决的方案和唯一否决理由。
- 引擎没安装且装不上时，明确说明限制，改选一个当前环境真正能运行的方案。

## 1. Evaluation Criteria

Score each candidate on these, and note the evidence source (official docs, release page, issue tracker).

| Criterion | Question |
|---|---|
| Target platforms | Does it export to every required platform with one codebase? |
| Dimension and genre fit | Does it have first-class support for the 2D/3D and genre features required? |
| Runtime performance | Can it meet the frame budget on the reference hardware? |
| Iteration speed | How fast is edit, run, and inspect? |
| Asset pipeline | Does it import the formats the artists will produce? |
| Language and codebase fit | Is the primary language one the team can maintain? |
| Ecosystem | Are the needed plugins maintained and compatible with the pinned version? |
| License and cost | Is the license compatible with distribution and revenue plans? |
| Testing support | Can gameplay logic run in automated or headless tests? |
| Build and deploy | Is a scripted, repeatable build possible? |
| Project size | Does the runtime and export size fit the delivery target? |

## 2. Default Routes

Treat these as starting hypotheses to verify, not conclusions.

- 2D desktop or console: Godot 4, Unity, or a custom framework if the game is simple.
- 2D mobile or web: Godot, Unity, Cocos, or Phaser for browser-first 2D.
- Browser 3D: Three.js, Babylon.js, or PlayCanvas with a bundler such as Vite.
- Lightweight browser games: HTML5 canvas or DOM plus a small render loop.
- Large 3D with heavy cinematics and high-end rendering: Unreal Engine 5, only if the hardware and team can support it.
- Custom engines: only when an existing engine demonstrably blocks a core requirement.

## 3. Verification Before Committing

Do not adopt an engine until you have verified:

- The exact version you will pin, and that it is installed or installable.
- The documentation URL for that version.
- Export or build targets actually producing a runnable artifact.
- The test path you will use, even if it is only a smoke script.
- Plugin and asset compatibility with the pinned version.

## 4. Decision Record Format

Copy this into `TECHNICAL_DESIGN.md` and fill it.

| Item | Decision | Reason |
|---|---|---|
| Engine and version | | |
| Language | | |
| Rendering pipeline | | |
| Physics | | |
| Animation | | |
| AI architecture | | |
| UI framework | | |
| Audio system | | |
| Asset pipeline | | |
| Save format | | |
| Build command | | |
| Run command | | |
| Test command | | |

Also record rejected alternatives and the single reason each was rejected.

## 5. Honesty Rules

- If an engine is not installed and cannot be installed, say so and choose a stack you can actually run.
- Do not describe engine capabilities from memory as verified facts; check the docs for the pinned version.
- If the chosen stack cannot satisfy a requirement, state the gap explicitly and propose the closest achievable scope.
