# 交接.skill · grill-handoff-skill

> 把 AI Agent 变成一名**交接官**：先用 Grill 把需求问干净，再产出一页纸交接单——下一个执行者看得懂，委托方也看得懂，且可被验收。

![version](https://img.shields.io/badge/version-1.0.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![platforms](https://img.shields.io/badge/platforms-Claude%20%7C%20WorkBuddy%20%7C%20OpenClaw%20%7C%20Hermes%20%7C%20SkillHub-orange)
![made by](https://img.shields.io/badge/made%20by-OPC--Studio-black)
![deps](https://img.shields.io/badge/deps-none-lightgrey)

---

## 这是什么

`grill-handoff-skill` 是一个符合 [agentskills.io](https://agentskills.io) 开放规范的 AI Agent 技能包。

安装后，你的 Agent 将具备一名**交接官**的工作能力——在你派活、委派任务、跨 Agent 交接或跨项目交接时，它会**先反问你**，把「不知道的事」逼出来，再产出一页纸交接单。

**派活的真实成本不在写任务，在把不知道的事问干净。**

对话里保留了很多信息，但下一段工作往往只带走了错误的那一部分，而且事后无法判断偏差来自哪一层。这个 skill 解决的就是这件事。

## 它能做什么

| # | 能力 | 产出 |
|---|---|---|
| 1 | **Grill 追问** | 四道必问（身份权限 → 完成条件 → 动作边界 → 依据材料），把 Unknown 逼出来 |
| 2 | **未知识别** | 五类 UNKNOWN 标记，每类绑定不同的处置动作 |
| 3 | **双读者交接单** | 执行者段与委托方段硬隔离，一页纸双方都能读 |
| 4 | **四态验收** | Built / Integrated / Activated / Accepted，逐态打勾 |
| 5 | **六层回流** | 按根因退回 L1-L6，不用「重跑一次」掩盖问题 |
| 6 | **边界隔离** | 明确标注不可逆动作，强制确认 |

## 何时触发

> 派活、交接、布置任务、任务说明、交接单、交给下一个 agent、跨 agent 协作、这件事我让谁来做、怎么交接、帮我写个需求说明、grill me、做完的标准是什么……

## 三条硬规则

### 1. 禁止代填

用户没说的判断项，写 `UNKNOWN`，**绝不用常识补**。

原因很简单：一份被通用话填满的「完整」文档，会让你误以为依据已确认。显式暴露三个洞，比交一份看起来完美的错单安全得多。

| 标记 | 含义 | 执行者该做什么 |
|---|---|---|
| `UNKNOWN-EPISTEMIC` | 缺事实、缺证据 | 先自行查找，找不到再报 |
| `UNKNOWN-AUTHORITY` | 不知道谁有权决定 | **停下问委托方**，不得自行代理 |
| `UNKNOWN-PREFERENCE` | 委托方自己也没想清 | 给 2-3 个可比选项让委托方选 |
| `UNKNOWN-CAPABILITY` | 不知能不能做成 | 先做最小可逆试做 |
| `UNKNOWN-RIGHTS` | 版权、数据、署名权不清 | **不要开始**，涉及法律风险 |

### 2. 身份先于任务

第一个问题永远是「**这件事以谁的身份做？权限来自哪？**」，不是「做什么」。

一人公司往往同时承载投资、机构、个人等多个身份。身份不先定，后面所有权限边界和验收主体都会错位。

### 3. 完成条件必须可证伪

- 不合格：「做好了」
- 合格：「XX 系统里能读到 YYY」

派活前必须逼出**可观测的证据**，不是主观判断。

## 四态完成判定

这是本 skill 最核心的机制——**「做完了」不是布尔值**。

| 状态 | 含义 | 谁来判 |
|---|---|---|
| **Built** | 产物存在于指定位置 | 执行方可声明 |
| **Integrated** | 已接入真实环境 | 执行方可声明 |
| **Activated** | 环境实际开始使用它 | 需读回证据 |
| **Accepted** | 责任人明确认领结果 | **只能由委托方做出** |

**铁律：执行者最多只能声明到 Integrated。** 他说「已全部完成」一律不成立。

四态的实战价值：

- 只到 Built → 东西有了，没接进真实世界（写完文档没发出去）
- 到 Integrated 未 Activated → 接上了但没人用（上了功能没人访问）
- 到 Activated 未 Accepted → **有人在用但没人认领责任，最大风险区**

## Finding 六层回流

发现问题按**根因**而非现象退回：

| 层 | 动作 | 什么时候退到这层 |
|---|---|---|
| L6 | 重跑 `re-execute` | 偶发失败，同前提可能自愈 |
| L5 | 修补 `repair` | 方案对，执行细节错 |
| L4 | 重规划 `replan` | 任务拆分或依赖关系错 |
| L3 | 重做工程方案 `re_engineer` | 做法本身选错了 |
| L2 | 重设计 `redesign` | 方案满足目标但漏了个性要求 |
| L1 | 重新采访 `re_interview` | 需求本身没说清 |

**判断规则**：失败若源于「前提不成立」，退回前提所在层；只有「手滑」才用 L6。

禁止用「重跑一次」掩盖根因——专治「改了半天 prompt，其实是需求错了」。

## 快速上手

### 安装

Claude Skills / WorkBuddy：

```bash
git clone https://github.com/D-kart/grill-handoff-skill.git ~/.workbuddy/skills/grill-handoff-skill
# 或
git clone https://github.com/D-kart/grill-handoff-skill.git ~/.claude/skills/grill-handoff-skill
```

SkillHub：

```bash
zip -r grill-handoff-skill.zip grill-handoff-skill/
```

### 使用

1. 把 `grill-handoff-skill/` 放进 `~/.workbuddy/skills/` 或 `~/.claude/skills/`
2. 重启客户端，向 Agent 说：

> **「帮我派个活，让下一个 agent 做 X」**
> **「这个项目要交接给 Y，帮我写个交接单」**
> **「帮我 grill 一下这个需求，我不确定完成标准是什么」**

技能自动触发，Agent 会先问你 3-4 个问题，然后产出一页纸交接单并停下等你审阅。

### 典型流程

```
你说：帮我派个活，让 agent 帮我做投研系统首页改版
  ↓
Agent 反问（≤4 题）
  ① 这件事以谁的身份做？权限来自哪？
  ② 做完的判断标准是什么？在哪里能看到？
  ③ 哪些事绝对不能做？哪些做了收不回来？
  ④ 依据哪些材料？
  ↓
Agent 追问（仅针对暴露的缺口）
  ↓
Agent 产出一页纸 → ./handoffs/2026-10-11-首页改版.md
  ↓
Agent 报告：文件路径 + 未解决的 UNKNOWN 清单 + 需你确认的不可逆动作
  ↓
停下。等你审阅。不擅自开始执行。
```

## 目录结构

```
grill-handoff-skill/
├── SKILL.md                          # 主路由（必读）
├── CHANGELOG.md                      # 版本日志
├── README.md                         # GitHub 门面
├── LICENSE                           # MIT
├── .gitignore
├── templates/
│   └── handoff-sheet.md              # 一页纸交接单模板（双读者）
└── references/
    ├── grill-questions.md            # 七场景追问库 + 追问礼仪
    └── checklist.md                  # 生成前后 30 项自检清单
```

## 一页纸长什么样

```
第 1-6 节   → 执行者读
              1 目标（一句话，可验证）
              2 身份与授权依据
              3 动作边界（允许 / 禁止 / 必须先问）
              4 必须交回的产物
              5 依据材料
              6 已知 UNKNOWN 与处理方式
   ═══ STOP ═══════════════════════════
第 7-9 节   → 只有委托方读
              7 完成条件四态
              8 验收动作清单
              9 问题回流规则
```

**执行者看不到验收细则——这是刻意的信息隔离。** 让他知道验收标准，行为就会从「解决问题」转向「迎合标准」。

## 七条设计哲学

1. **问出来的比写出来的可靠**：不确定就标 UNKNOWN，不代填。
2. **身份先于任务**：权限和验收主体都从身份派生。
3. **可证伪优先**：完成条件必须能被观测，不能是主观判断。
4. **信息隔离**：执行者不看验收细则，委托方不看执行细节。
5. **按根因回流**：六层返回，不用重跑掩盖问题。
6. **不可逆必须显式**：钱、对外、删除、公开发布，一律单独确认。
7. **停下等审阅**：Agent 出完单子不擅自开工，把决定权交回委托方。

## 反模式清单

| 反模式 | 问题 | 正确做法 |
|---|---|---|
| 「帮我写个需求文档」 | 需求和任务混了 | 先问完成条件 |
| 交接单写「按最佳实践做」 | 不可证伪 | 写出可观测的完成条件 |
| 「完成标准：代码能跑」 | 只到 Built | 追问：接到哪个环境？谁签收？ |
| 一个单子包含五件事 | 无法验收 | 拆成五张，各有独立完成条件 |
| 执行者自己写「已完成」 | 越权 | 执行者只能声明到 Integrated |
| 授权写「按需处理」 | 无边界 | 写明金额 / 对象 / 时间上限 |

## 兼容性

| 平台 | 状态 | 备注 |
|---|---|---|
| Claude Skills | ✅ | 遵循 agentskills.io 规范，frontmatter 覆盖触发词 |
| WorkBuddy | ✅ | 原生支持 |
| OpenClaw | ✅ | 通过 clawhub 兼容 |
| Hermes Agent | ✅ | 通过 agentskills.io 标准 |
| SkillHub | ✅ | zip 上传 |

无运行时依赖、无脚本、无网络调用，产出纯 Markdown。

## 理论来源与证据边界

本 skill 的理论来自两条**独立**研究线的公共材料：

- **ToWow《主权智能主体的共同现实形成》** v1.1-public.1 — Principal / Agent Entity / Mandate / 七级不可折叠链条
- **Flowness**（`github.com/Towow-ai/Flowness`）— Brief / Concept / Task / Envelope / Commit Gate / Finding / Acceptance

**必须如实说明的边界**（来源方自述，非本 skill 转述夸大）：

- ToWow 论文 2026-08-01 结算中，公平比较运行数为 0，`winner = NONE`。「主权 A2A 普遍优于中心」**不是已验证结论**。
- ToWow 与 Flowness 是两条独立线，公开证据**不证明**二者已接成产品栈。
- 论文的 20 个 OPC 案例是**单编码者的公开历史过程构造**，不估计总体频率、因果效果或产品价值。
- Flowness 当前仅「执行 → 审查 → 返工 → 验收」一条链路为 `RUNNABLE`，通用 Flow runtime 仍为 `OPEN QUESTION`。

本 skill 交付的是**规范与模板**，不声称经过真实 OPC 场景的前瞻性实验验证。它给你的是一面检查用的镜子，不是一份成功方法论。

## 与 OPC-Studio 其他 skill 协同

- 上游：本 skill 产出的交接单是其他 skill 的**输入**——先定清身份与完成条件，再让 [`gazette-skill`](../gazette-skill/)、`blueprint-skill` 等去执行排版。
- 下游：一张交接单用三次以上，就该把完成条件沉淀成 SOP，把派活动作本身编译掉。

## 许可证

MIT License · © 2026 OPC-Studio

## 反馈与贡献

- Issue / PR：欢迎在本仓库提交
- 兼容问题：请附上平台名与 Agent 版本号
- 场景补充：欢迎贡献不同赛道的 grill 追问模板

---

*OPC-Studio 出品 · 让每个 AI Agent 都能成为靠谱的执行者。*
