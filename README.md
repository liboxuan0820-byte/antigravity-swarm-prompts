# Antigravity /swarm 启动提示词模板

给 Google Antigravity 的 `/swarm` 多智能体模式准备的三套提示词：只读审计、动手改代码、日常默认。整理自《Gemini 4 Neon AI Agents Swarms》实战笔记（Flavio Copes），实测背景是 Gemini 4 Neon 团队（Neon 规划 + Hydrogen 执行 + Carbon 验收）。

直接复制进 Antigravity，用 `/swarm` 开头，方括号里按你的任务改。

## 先看一眼再跑

- 跑之前先看 Antigravity 里 View Usage 的剩余额度：swarm 一次花的额度约是单个智能体的 **4–5 倍**。Pro 额度 5 小时一刷、还有周上限，别跑一半被配额卡住。
- 只在任务**又宽、又能干净拆开**时上 swarm；一个难 bug 用 `/boost`，跨几天、多里程碑的项目用 `/teamwork`，重复固定流程用 workflow，其他日常就用 Orchestrator（Neon 规划 + Hydrogen 执行）。
- 分工固定：**Neon 规划、Hydrogen 干活、Carbon 验收**。验证员必须跟工人用不同模型，不然会有盲点；每 2–4 个工人配 1 个验证员。

## 模板

- **模板 A：只读审计**（最安全的第一次 swarm）——见 [`swarm-starter-prompt.md`](swarm-starter-prompt.md#模板-a只读审计最安全的第一次-swarm照抄改任务就行)
- **模板 B：动手改代码**（多文件、能拆干净时用）——见 [`swarm-starter-prompt.md`](swarm-starter-prompt.md#模板-b动手改代码多文件能拆干净时用)
- **模板 C：日常默认**（不用 swarm 时）——见 [`swarm-starter-prompt.md`](swarm-starter-prompt.md#模板-c日常默认不用-swarm-时)

模板全文都在 [`swarm-starter-prompt.md`](swarm-starter-prompt.md) 里。

## 容易踩的坑

- 两个工人同时改同一份代码，成功率会掉约 30%——拆线时先保证文件不重叠，重叠的改用各自的 git worktree。
- 别让验证员和工人用同一个模型；也别让工人自己说“做完了”就算数，签字权在验证员。
- 任务是按顺序一步接一步的（后一步依赖前一步结果），别上 swarm，会比单 agent 更差；这种用 Orchestrator 或单 agent。
- 成员没活干时待机是 0 token；额度用完的成员会暂停，不会自动重试，等你发新消息、换模型或等额度刷新。
