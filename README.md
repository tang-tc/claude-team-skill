# /team 团队协作命令（阿里标准）

## 快速使用

```bash
/team full: 实现用户评论回复功能       # 完整流程
/team standard: 添加暗色模式切换       # 标准流程
/team quick: 修复登录页密码可见性切换  # 快速流程
/team review: 审查认证模块             # 审查流程
```

## 按阶段推进

```bash
/team plan: 用户登录模块     # PD + TL，只到方案通过
/team build: 用户登录模块    # FE + BE，直接开发
/team verify: 用户登录模块   # STE + CR，直接验证
```

## 单角色咨询

```bash
/team pm: 分析这个需求的边界条件
/team architect: 评估 Dubbo vs HTTP 方案
/team security: 审计支付流程的安全风险
/team qa: 设计测试方案
```

## 工作流对照

| 模式 | 流程 | 适用 |
|---|---|---|
| `full` | PD → IxD → VD → TL → [FE+BE] → STE → CR | 新功能、新模块 |
| `standard` | PD → TL → [FE+BE] → STE | 功能增强 |
| `quick` | TL → Developer → STE | Bug 修复、小优化 |
| `review` | STE + Security + CR 并行 | 代码审查 |

## 角色清单

| ID | 阿里对应 | P级 | 产出 |
|---|---|---|---|
| `pm` | PD（产品经理） | P10 | PRD：背景、功能范围、验收条件、灰度策略 |
| `ux` | IxD（交互设计师） | P10 | 交互稿：用户路径、状态矩阵（6态）、交互标注 |
| `ui` | VD（视觉设计师） | P10 | 视觉规范：Design Token、组件状态、响应式断点 |
| `architect` | TL/架构师 | P10 | TDD：API 契约、数据模型、风险清单、变更方案 |
| `fe` | 前端工程师 | P10 | React + Ant Design/Fusion，组件、状态管理、联调 |
| `be` | 服务端工程师 | P10 | Java/Spring Boot + Dubbo，API、数据模型、中间件 |
| `qa` | STE（测试开发） | P10 | 测试方案、用例（P0-P3）、自动化、测试报告 |
| `reviewer` | CR（代码评审） | P10 | 问题清单（P0-P3）、评审结论 |
| `security` | AppSec（安全工程师） | P10 | 渗透测试报告、OWASP 审查、合规审计 |
| `sre` | PE（运维工程师） | P10 | 发布方案、监控告警、容量规划、容灾 |
| `da` | BI（数据分析师） | P10 | 指标体系（OSM）、埋点方案（Aplus/UT）、AB 实验 |

## 评审节点

| 评审 | 准入 | 决策 |
|---|---|---|
| PRD 评审 | PD 完成 PRD | 用户确认需求范围 |
| 交互评审 | IxD 完成交互稿 | 用户确认交互流程 |
| 视觉评审 | VD 完成视觉规范 | 用户确认视觉方向 |
| 技术方案评审 | TL 完成 TDD | **用户必须确认，不可跳过** |
| 测审 | STE 完成测试报告 | 是否可发布 |

## 阿里技术栈参考

| 层级 | 技术 |
|---|---|
| 前端 | React 18+ / Ant Design 5.x / Fusion Design / dva / umi / TypeScript |
| 后端 | Java 8+ / Spring Boot / Spring Cloud / Dubbo / MyBatis-Plus |
| 中间件 | RocketMQ / Nacos / Sentinel / Seata / Redis(Tair) |
| 存储 | MySQL(分库分表 ShardingSphere) / Lindorm / ElasticSearch / OSS |
| 监控 | Sunfire / EagleEye / SLS / ARMS / Prometheus |
| 发布 | Aone / K8s(ACK) / 分批发布 / 金丝雀发布 |

## 自动检测

不指定模式时自动判断：
- 从零新功能 → `full`
- 功能增强 → `standard`
- Bug/小改 → `quick`
- 审查/审计 → `review`
