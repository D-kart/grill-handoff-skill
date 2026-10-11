# Changelog

本 skill 遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/) 与 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 规范。

---

## [1.0.0] - 2026-10-11

首个版本。理论来源为 ToWow 两条独立研究线的公共材料：

- 论文《主权智能主体的共同现实形成》v1.1-public.1（作者「通爻研究计划」，2026-07-27 正式版 / 2026-08-20 公开版）
- Flowness 项目（`github.com/Towow-ai/Flowness`，work-centered runtime for agentic software engineering）

### Added

- **Grill 五问机制**：`SKILL.md` 定义固定追问顺序——身份权限 → 完成条件 → 动作边界 → 依据材料，身份先于任务。一次最多 4 题，用 AskUserQuestion 以选项形式提问。
- **禁止代填硬规则**：用户未回答的判断项必须标 `UNKNOWN` 并按五类标记（`UNKNOWN-EPISTEMIC` / `-AUTHORITY` / `-PREFERENCE` / `-CAPABILITY` / `-RIGHTS`），每类绑定不同的处置动作。`-AUTHORITY` 要求执行者停下问委托方，`-RIGHTS` 要求不开始。
- **双读者一页纸**：`templates/handoff-sheet.md` 将交接单分为执行者段（第 1-6 节）与委托方段（第 7-9 节），中间以 STOP 标记硬隔离。执行者段**不含验收细则**，避免执行者迎合标准而非解决问题。
- **四态完成判定**：`Built` → `Integrated` → `Activated` → `Accepted`。执行者最多只能声明到 Integrated；Activated 需读回证据；Accepted 只能由委托方或指定责任人做出。执行者自述「已全部完成」一律不成立。
- **Finding 六层回流规则**：按根因而非现象退回 `L6 重跑 → L5 修补 → L4 重规划 → L3 重做方案 → L2 重设计 → L1 重新采访`。判断规则：失败若源于「前提不成立」，退回前提所在层；仅「手滑」才用 L6。
- **场景化追问库**：`references/grill-questions.md` 覆盖委托他人、跨 Agent 交接、开发任务、对外发布、调研分析、商务谈判、资金预留七类场景，另含偏好未知时的可比选项话术。
- **自检清单**：`references/checklist.md` 分 Grill 阶段 / 交接单结构 / 交付回复三段共 30 项检查，附常见失败模式自查表。

### Design Rationale

- **为什么先问身份**：一人公司往往同时承载投资、机构、个人等多个身份，「以谁的身份做」与「谁来判断做完」经常被默认成同一个人。身份不先定，后续所有权限边界与验收主体都会错位。
- **为什么禁止代填**：一份被通用话填满的「完整」文档，会让委托方误以为依据已确认。显式暴露三个洞，比交付一份看起来完美的错单更有价值。
- **为什么隐藏验收细则**：执行者若预先知道验收标准，行为会从「解决问题」转向「迎合标准」。这是显式的信息隔离，不是文档格式要求。
- **为什么四态而非布尔值**：源自论文实测结论——真实仓库的终态标签在 17 个场景中错 10 次。`Executed` 与 `Accepted` 之间的折叠是最常见也最贵的错误。

### Evidence Boundary

本 skill 的理论来源已声明自身的证据边界，复述如下以避免误用：

- ToWow 论文的 2026-08-01 结算中，公平比较运行数为 0，`winner = NONE`；「主权 A2A 普遍优于中心」**不是已验证结论**。
- ToWow 与 Flowness 是两条独立研究线，公开证据**不证明**二者已接成产品栈并通过现实验收。
- 论文的 20 个 OPC 案例是**单编码者的公开历史过程构造**，不估计总体频率、因果效果或产品价值。
- Flowness 当前仅「执行 → 独立审查 → 定向返工 → 新鲜验收」一条链路为 `RUNNABLE`，通用跨领域 Flow runtime 仍为 `OPEN QUESTION`。

本 skill 交付的是**规范与模板**，不声称经过真实 OPC 场景的前瞻性实验验证。

### License

MIT License · © 2026 OPC-Studio
