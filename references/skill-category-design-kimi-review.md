# Skill分类设计 — Kimi审查（2026-07-05）

## 背景

设计AI Agent skill分类体系。核心理念：每个大类只留一个基座skill，跨领域的能力由它吸收合并，逐步进化。

原始9类：
1. 搜索 → agent-reach
2. 代码 → claude-code-integration
3. 循环/自动化 → hermes-background-tasks
4. 审查 → code-review-by-doubao
5. 框架编排 → agent-framework（超级楠）
6. 单体Agent构筑 → agent-architecture（小小楠）
7. 内容生产 → xhs-content-factory
8. 运营维护 → 暂无基座
9. 方法论/学习 → self-evolution-pipeline

## Kimi分析要点

### ① 缺4个关键大类

| 缺失类别 | 建议基座名 | 能力范围 |
|---------|-----------|---------|
| 数据/记忆层 | memory-kernel | 向量管理、RAG管道、知识图谱、长上下文压缩 |
| 安全/权限层 | agent-guard | 零信任、沙箱执行、输出过滤、API密钥轮转 |
| 通信/接口层 | agent-bridge | MCP协议、人机界面、跨Agent消息总线 |
| 测试/仿真层 | agent-sandbox | 回归测试、对抗测试、沙盒仿真 |

### ② 3处边界模糊

- **5框架编排 vs 6单体构筑**：运行时 vs 设计时。建议合并为`agent-orchestration`。
- **4审查定位不清**：代码审查 vs 内容审查混杂。建议改为`quality-gate`横向覆盖，或并入安全层。
- **3循环 vs 8运营**：任务调度(when) vs 资源健康(how)重叠。区分清楚后可保持分离。

### ③ 第8类运营维护的建议基座

`agent-ops-center`（或别名`agent-sre`/`ops-base`）
核心能力：
- 可观测性（日志/指标/追踪）
- 故障自愈（自动回滚/重启）
- 资源调度（GPU/Token配额）
- 版本管理（Skill A/B测试）

### ④ 其他遗漏

- 模型路由层：模型选择、负载均衡、成本优化（按任务复杂度自动切换模型）
- 多Agent协商协议：基座skill冲突时的仲裁机制
- 合规/审计追踪：不可篡改日志（金融/医疗场景）

### ⑤ Kimi终极方案：7大基座重构

1. **感知**（multimodal-perception，吸收原搜索+文件解析）
2. **执行**（tool-execution，合并代码+搜索的API调用）
3. **记忆**（memory-kernel，新增）
4. **编排**（agent-orchestration，合并框架+单体构筑）
5. **安全**（agent-guard，新增，吸收审查）
6. **运维**（agent-ops-center，第8类）
7. **进化**（self-evolution-pipeline，原9）

内容生产(7)降级为应用层插件，不作为基座。

## 最终决策（用户确认）

当前保留9类结构，保持「超级楠」/「小小楠」命名。后续审计时参考此Kimi分析做分类合并。

关键确认：
- 框架类基座：agent-framework（超级楠）
- 单体Agent基座：agent-architecture（小小楠）
- 两者平级，不合并

## 2026-07-06 补充：Skill进化三终点与最终类别映射

### 进化终点模型

吸收足够的Skill走向三种形态之一：

- **工作流型** — 重复执行。同类任务直接跑的流水线（内容生产/代码执行/运维/进化）
- **框架/引擎型** — 赋能，产出工作流的工厂（超级楠/小小楠/记忆）
- **协议/接口型** — 统一服务通道（搜索/安全）

### 最终8类映射（用户确认）

| 大类 | 基座 | 进化终点 |
|------|------|---------|
| 感知/搜索 | agent-reach | 协议/接口 |
| 执行/代码 | claude-code-integration | 工作流 |
| 框架编排 | agent-framework（超级楠） | 框架/引擎 |
| 单体Agent | agent-architecture（小小楠） | 框架/引擎 |
| 内容生产 | xhs-content-factory | 工作流 |
| 安全 | plugin-guard | 协议/接口 |
| 运维 | hermes-background-tasks | 工作流 |
| 进化 | self-evolution-pipeline | 工作流 |

### 用户纠正记录

1. **基座≠新建** — 基座是从现有skill里挑最好的当底子，不是从头造一个。没有合适基座就留空，不硬塞。
2. **每个子项标注具体工具** — 做体系类内容时，子Skill必须写具体工具/SaaS名，空洞的分类会被批。
3. **超级楠/小小楠不合并** — 框架编排和单体构筑是两个独立类别，平级存在。
4. **系列化标题** — 体系类长文放入"和AI时代接轨的正确姿态"系列，命名"方法论之Skill篇"。
