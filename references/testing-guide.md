# Testing Guide

Testing means running the game and observing results. A feature is only reported as tested when it was executed in a build.

## 中文摘要

- 「测试」= 真的运行并观察到结果；没执行过的内容一律标注为未验证。
- 测试矩阵覆盖：启动、加载、移动、镜头、交互、战斗、NPC 行为、任务、背包成长、存档、UI、输入设备、音频、性能、稳定性。
- 自动化优先使用各引擎自带入口（Playwright / Unity Test Framework / GUT 或 gdUnit4 / Unreal Automation Spec），或使用确定性输入回放。
- BUG 处理闭环：从干净状态复现 → 定位原因 → 修复 → 回归验证 → 记录证据。
- 性能先定预算再优化，报告实测数字；测不了就明说测不了。

## 1. Test Matrix

Cover every row before calling a milestone done.

| Area | Check |
|---|---|
| Startup | Launches from a clean state with no missing assets or errors in the log |
| Loading | New game, continue, and level transitions complete |
| Movement | Walk, run, jump, fall, collide, and boundaries behave as documented |
| Camera | No clipping through geometry, no unreadable angles at extremes |
| Interactions | Every visible control performs its documented action |
| Combat | Damage, hit reaction, death, and respawn are correct |
| NPC behavior | Idle, patrol, detect, chase, attack, and return states work |
| Quests | Accept, progress, complete, and fail paths all reachable |
| Inventory and progression | Acquire, equip, use, and upgrade persist correctly |
| Save and load | Round trip preserves position, state, and progression |
| UI | Menus open, close, and do not block input; text fits every supported resolution |
| Input | Keyboard, gamepad, and pointer or touch where promised |
| Audio | Music and effects play, loop, and stop at the right moments |
| Performance | Frame budget met in the heaviest scene |
| Stability | No crash in an extended session |

## 2. Automation Entry Points

Use the lightest path that gives real evidence.

- Web: Playwright or a headless browser smoke run; assert canvas renders, no console errors, and key flows respond.
- Unity: Unity Test Framework for EditMode logic and PlayMode scene tests.
- Godot: GUT or gdUnit4 for logic; a headless run for scene boot.
- Unreal: Automation Spec for logic; a packaged build smoke test for boot.
- Custom engines: a headless simulation of the core loop with assertions.
- Always available: a screenshot check and a deterministic replay of a scripted input sequence.

Separate pure logic from rendering so it can be unit tested without a window.

## 3. Manual Smoke Script

Write a five-minute script a person can follow: launch, start, perform each control once, play one full loop, save, quit, relaunch, continue. Record the result with build time and machine.

## 4. Bug Protocol

1. Reproduce from a clean state and record exact steps.
2. Identify the cause, or state that the cause is unknown and list what was ruled out.
3. Fix, then re-run the reproduction steps and the related test.
4. Record severity, status, and the verification evidence.

Severity levels:

- Blocker: cannot start, cannot progress, or crashes.
- Critical: core loop or save data broken.
- Major: a documented feature is wrong but playable.
- Minor: cosmetic or usability issue.

## 5. Performance Budgets

Set a target before optimizing and measure after each significant change.

- Frame time target for the reference machine, with the heaviest scene.
- Load time target for first load and for a level transition.
- Memory ceiling.
- Draw calls or object count ceiling where relevant.

Report measured numbers, not impressions. If you cannot measure, say so.

## 6. Reporting Rules

- Distinguish verified, tested without issues observed, and unverified.
- Include the build identifier or commit for every reported result.
- Never mark a test passed unless it ran in this session against this build.
