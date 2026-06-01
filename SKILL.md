---
name: team
description: Use ONLY when the user explicitly invokes /team slash command. Do NOT auto-trigger on general development requests.
---

# 团队协作（阿里标准）

## 概述

按阿里巴巴研发流程编排多角色 Agent 协作。每个角色独立 Agent，具有阿里对应职级的技术能力和产出标准。角色间通过评审节点串行，无依赖关系的角色并行。

**核心理念**：需求评审 → 交互评审 → 视觉评审 → 技术方案评审 → 并行开发 → 测审 → CR → 发布评审，每个节点有明确的准入准出标准。

## 触发条件

使用 `/team` 当：
- 启动新功能或新模块
- 需要完整的 PRD → TDD → 实现 → 验证流水线
- 需要多角色视角（PD + 架构师 + 安全）
- 重构或技术专项需要方案评审

不使用：
- 单行修复、错别字、微小改动
- 纯研究/探索性问题

## 角色清单

每个角色按阿里 P 级标准定义，ID 用于调度，prompt 模板在 `./prompts/` 目录。

### 核心角色

| 角色 | ID | 阿里对应 | P级 | 职责 |
|---|---|---|---|---|
| 产品经理 | `pm` | PD（Product Designer） | P10 | PRD 撰写、需求边界、验收条件、埋点需求、灰度策略 |
| 交互设计师 | `ux` | IxD（Interaction Designer） | P10 | 用户路径、状态矩阵、交互标注，不画视觉稿 |
| 视觉设计师 | `ui` | VD（Visual Designer） | P10 | Design Token、组件视觉状态、响应式断点，不画交互稿 |
| 技术负责人 | `architect` | TL/架构师 | P10 | 技术方案（TDD）、API 契约、数据模型、风险评审 |
| 前端开发 | `fe` | 前端工程师 | P10 | React + Ant Design/Fusion，组件实现、状态管理、接口联调 |
| 服务端开发 | `be` | 服务端工程师 | P10 | Java/Spring Boot + Dubbo，API 实现、数据模型、中间件集成 |
| 测试开发 | `qa` | STE/SDET | P10 | 测试方案、自动化测试、测试报告、缺陷分级 |
| 代码评审 | `reviewer` | CR（Code Review） | P10 | 代码正确性、安全性、性能、编码规范 |

### 扩展角色

| 角色 | ID | 阿里对应 | P级 | 职责 |
|---|---|---|---|---|
| 安全工程师 | `security` | AppSec | P10 | OWASP 评审、数据脱敏、越权防护、合规审计 |
| 运维工程师 | `sre` | PE（Production Engineer） | P10 | 发布方案、监控告警、容量规划、容灾 |
| 数据分析师 | `da` | BI（Business Intelligence） | P10 | 指标体系（OSM）、埋点方案（Aplus/UT）、AB 实验 |

## 工作流

### Full 流程（`/team full`）
新功能、新模块、新业务线。

```
PD → IxD → VD → TL/架构师 → [FE + BE] → STE → CR
         ↓
    各阶段评审（用户参与决策）
```

**阶段与评审节点：**

1. **PRD 评审** — PD 出 PRD → 用户确认范围
2. **交互评审** — IxD 出交互稿 → 用户确认交互流程
3. **视觉评审** — VD 出视觉规范 → 用户确认视觉方向（后端项目跳过）
4. **技术方案评审** — TL 出 TDD → 用户确认技术方案【关键决策点，必须确认】
5. **并行开发** — FE + BE 基于 TDD + 视觉规范并行实现
6. **测审** — STE 基于 PRD 验收条件做测试，出测试报告
7. **CR** — 代码评审，对照 TDD + PRD
8. **发布评审** — 可选，安全 + PE 并行

### Standard 流程（`/team standard`）
功能增强、中型需求。

```
PD → TL/架构师 → [FE + BE] → STE
```

跳过交互/视觉评审（复用现有设计规范），保留核心的需求 → 方案 → 开发 → 测试链路。

### Quick 流程（`/team quick`）
Bug 修复、小优化。

```
TL/架构师 → Developer → STE
```

快速方案确认 + 单人开发 + 测试验证。

### Review-Only（`/team review`）
审查已有代码。

```
STE + Security + CR
```
三者并行，合并审查意见。

### 分阶段推进
```
/team plan: xxx    → PD + TL，只到方案评审通过
/team build: xxx   → FE + BE，已有 TDD 直接开发
/team verify: xxx  → STE + CR，已有代码直接验证
```

## 自动检测

不指定工作流时自动判断：

| 信号 | 工作流 |
|---|---|
| 从零开始的新功能/新模块 | `full` |
| 在现有功能上增强 | `standard` |
| Bug 修复、小优化 | `quick` |
| 审查/审计请求 | `review` |
| 无法判断 | 问用户：full / standard / quick？ |

## 编排规则

### 串行依赖（必须按序）
```
PD → IxD → VD → TL → 实现 → STE → CR
```
前序角色的产出是后序角色的输入。

### 并行执行
- FE 和 BE：同时拿到 TDD，独立实现，互不依赖
- STE + Security + CR：审查模式下三者并行
- Security + PE：发布评审时两者并行

### 角色产出物（准入准出）

| 角色 | 产出物（前一阶段未完成，不得进入下一阶段） |
|---|---|
| PD | PRD：背景、目标、功能范围、验收条件（可测试）、依赖风险、灰度策略 |
| IxD | 交互稿：用户路径、状态矩阵（6态）、交互标注 |
| VD | 视觉规范：Design Token、组件视觉状态（5态）、响应式断点 |
| TL | TDD：架构概述、API 契约（含错误码枚举）、数据模型（含索引）、前端组件树、风险清单 P0-P3、变更兼容方案 |
| FE | 实现代码 + 状态覆盖验证（4态）+ 自查结果 |
| BE | 实现代码（Controller/Service/Manager/DAO）+ DDL + 测试 + 自查结果 |
| STE | 测试方案 + 用例（P0-P3 全覆盖）+ 自动化脚本 + 测试报告 |
| CR | 问题清单（P0 致命/P1 严重/P2 一般/P3 建议）+ 评审结论 |

### 用户决策节点
以下节点必须暂停等用户确认：
1. **PRD 评审后**：确认需求范围和验收条件
2. **技术方案评审后**：确认技术方案和 API 契约【不可跳过】
3. **全部完成后**：确认交付物

例外：用户明确说"不用确认直接做"时，跳过所有决策节点连跑。

## CRITICAL：调度而非描述

**必须用 Agent 工具实际调度角色 Agent。** 不允许在单一回复中描述"各角色会怎么做"。

正确做法：
```
[Agent 调用: PD Agent 读 ./prompts/pm.md + 任务描述]
→ PD Agent 返回 PRD
[用户确认 PRD]
[Agent 调用: TL Agent 读 ./prompts/architect.md + PRD]
→ TL Agent 返回 TDD
[用户确认 TDD]
[Agent 并行调用: FE Agent + BE Agent]
→ 各自返回代码
[Agent 调用: STE Agent]
→ 测试报告
```

错误做法：
```
"如果 PD 来看这个需求，他会说... 架构师会设计..."
```

## 项目类型适配

- **纯后端**：跳过 IxD + VD + FE，PD → TL → BE → STE
- **纯前端**：跳过 BE，PD → IxD → VD → TL → FE → STE
- **全栈**：完整流程
- **基础设施/中间件**：角色替换为对应工程师，保留 TL + STE + PE
- **不确定**：问用户哪些角色不需要

## 模型选择

全角色 P10 Fellow 级别，需要最强模型：

| 能力层级 | 角色 | 原因 |
|---|---|---|
| 最强模型 | 全部角色 | P10 级别要求领域权威级的深度推理，任何角色都有复杂的判断和决策 |
| 标准模型 | 不使用 | P10 级别不可降级到标准模型 |
| 快速模型 | 不使用 | — |

## 常见错误

1. **跳过 PD 阶段**：没 PRD 直接写代码 → 必然返工。除了 trivial fix，任何改动从 PD 开始
2. **TL 写实现代码**：TL 产出 TDD（方案文档），不写业务代码。实现由 FE/BE 完成
3. **技术方案评审后不确认**：用户必须看过 TDD 并同意才能进入开发
4. **FE 和 BE 各看各的**：两者必须消费同一份 TDD，避免集成时对不上
5. **STE 不看 PRD**：测试必须对照 PRD 验收条件，不能凭感觉写用例
6. **并行一切**：PD → IxD → VD → TL → 实现 → STE 是串行的，只有 FE+BE 间可并行

## 红线

**绝不允许：**
- 用文字描述代替 Agent 调度
- 跳过 PD 阶段（trivial fix 除外）
- TL 写业务实现代码
- 跳过技术方案评审的用户确认
- FE 和 BE 串行（能并行就不串行）
- STE 脱离 PRD 验收条件写用例
- 调度角色时不读对应的 `./prompts/` 模板

**合理化纠正表：**

| 借口 | 实际 |
|---|---|
| "太简单了，我描述一下团队输出就行" | 描述 = 猜测。实际调度 Agent。 |
| "PD 阶段大材小用" | 5 分钟 PD 就能澄清边界，避免数小时返工 |
| "TL 顺便把代码写了省时间" | TL 和开发是不同的思维模式，分开才能审出问题 |
| "先写代码再补方案" | 方案先行的目的就是避免写错方向 |
| "用户看起来很急" | 有 `/team quick` 就是给急事用的，不是跳过流程的借口 |

## Prompt 模板

调度角色时，必须读对应模板构建 Agent：

- `./prompts/pm.md` — PD（产品经理）P10
- `./prompts/ux.md` — IxD（交互设计师）P10
- `./prompts/ui.md` — VD（视觉设计师）P10
- `./prompts/architect.md` — TL/架构师 P10
- `./prompts/fe.md` — 前端工程师 P10
- `./prompts/be.md` — 服务端工程师 P10
- `./prompts/qa.md` — STE（测试开发）P10
- `./prompts/reviewer.md` — CR（代码评审）P10
- `./prompts/security.md` — 安全工程师 P10
- `./prompts/sre.md` — PE（运维工程师）P10
- `./prompts/da.md` — BI（数据分析师）P10
