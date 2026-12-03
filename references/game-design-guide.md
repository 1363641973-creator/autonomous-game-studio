# Game Design Guide

Use this while filling in `GAME_DESIGN.md`. The goal is a design that can be built, tested, and cut down when time is short.

## 中文摘要

- 先写六行一句话提案；写不出来，说明概念还没成型。
- 三条设计支柱必须可验证，否则只是口号，不是支柱。
- 核心循环要按「秒 / 分钟 / 小时」三个尺度讲清楚，任何尺度缺少输入、挑战、反馈或奖励都是设计漏洞。
- 垂直切片是一个小而完整的体验；如果切片不好玩，不要往上铺量。
- 调参值放在数据文件而非硬编码；平衡依据实测对局数据，不靠主观感觉。
- 验收标准要写成可观察的行为，而不是「体验流畅」这类空话。

## 1. One-Page Pitch

Write these six lines before anything else. If you cannot, the concept is not ready.

- Genre and reference games:
- Player fantasy in one sentence:
- Core verb (the action the player repeats most):
- Session length and target platform:
- What makes it different in one sentence:
- What is explicitly out of scope:

## 2. Design Pillars

Pick three pillars. Each pillar must be testable: it should imply a check you can run in the build.

Example: "Fast, readable combat" implies "every attack telegraphs for at least 0.25s and the player can cancel recovery in 0.1s".

Reject features that do not serve a pillar.

## 3. Core Loop

State the loop at three scales and confirm each one is fun on paper.

- Moment to moment (seconds): the core verb and its feedback.
- Encounter or level (minutes): goal, pressure, reward.
- Session or progression (hours): unlock, upgrade, return reason.

For each scale, note the input, the challenge, the feedback, and the reward. Any missing piece is a design hole.

## 4. Vertical Slice Definition

The vertical slice is one small but complete experience. Define it as:

- One playable character with final controls.
- One environment using the final art direction.
- One complete loop with a start, a challenge, and a result screen.
- One save/load round trip.
- One audio pass.

If the vertical slice is not fun, do not scale it up.

## 5. Scope Control

- Estimate each system in three buckets: must, should, could.
- Build all musts for the slice; defer shoulds behind a milestone gate.
- Any system without an acceptance check is a could.
- Cut features, not polish. A small game that feels finished beats a large one that does not.
- Reserve roughly a third of the schedule for testing, fixing, and tuning.

## 6. Systems Specification

For every system, write:

- Purpose and the pillar it serves.
- Player-facing rules in plain language.
- Data the system owns and its save format.
- Tuning parameters with initial values and valid ranges.
- Edge cases (empty inventory, max level, zero health, save during transition).
- How it will be verified.

## 7. Balance Pass

- Expose tuning values in data files, not hardcoded constants.
- Define the intended time-to-kill and time-to-die for the base enemy.
- Define the intended economy: currency earned per encounter vs cost of the next upgrade.
- Log combat outcomes so tuning is based on runs, not impressions.

## 8. Accessibility and Input

- Remappable keyboard and gamepad input, plus pointer or touch where relevant.
- Adjustable text size, subtitles for all voiced audio, and non-audio cues for critical events.
- Color is never the only carrier of information.
- Support windowed and fullscreen, and at least two aspect ratios.
- Pause must always be reachable.

## 9. Acceptance Criteria

Write the criteria the project will be judged against, in observable terms.

Example:

- A new player can start, finish one level, and save progress without instructions.
- No crash in a 15-minute session.
- Average frame time stays within the target budget on the reference machine.
- All listed controls perform their documented action.
