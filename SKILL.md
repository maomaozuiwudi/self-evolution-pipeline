---
name: self-evolution-pipeline
description: |
  自我进化管道 — 记忆→技能闭环。每周记忆整合 + 每月技能审计+冷热分离+方法论提炼。
  8大类分类体系 + cold-storage冷存储。两阶段cron job保证越用越聪明且不臃肿。
  首次部署：77→52 active skills (-32%), 23 cold-storage, 5 repo cleanup, 3→1 plugin merge.
category: hermes
---

# Self-Evolution Pipeline

Hermes Agent 自我进化的闭环管道：**Stage 1 每周记忆整合** → **Stage 2 每月技能进化**。

## 核心理念

```
日常交互 → 产生记忆
    ↓
Stage1 每周一09:00：记忆去重·合并·归类
    ↓ (context_from 注入)
Stage2 每月第一周一10:00：
  ① 冷热分离检查 → ② 全量技能审计(体积/重叠/过时) → ③ 记忆→方法论提炼
    ↓
使用skill干活 → 产生新的记忆 → 🔄
```

**记忆** = "用户是谁、偏好、当前状态"
**技能** = "这类任务怎么做、流程、pitfalls"
**进化** = 记忆→技能→新记忆→更好的技能

**一句话：Skill不是死的配置包，是用一次就长一点的活系统。**

## 技能架构原则 — 每类一基座

分类体系的核心原则：**每个类别只留一个基座skill，同类子skill全部吸收进去。** 不是功能覆盖多就是好，是边界清晰、触发条件唯一、不需要停下想"该用哪个"。

### 基座选择标准（基座≠新建）

⚠️ **基座不是从头造一个新的skill，是从现有skill里挑最好的当底子。** 用户2026-07-05明确纠正过这个混淆。

同类多个skill竞争基座时，按优先级判断：

1. **最成熟** — v版最高、验收最全、代码最完整
2. **覆盖最广** — 覆盖该类别最关键的能力，子skill基本都是它的衍生
3. **边界最清晰** — 和别的类别不打架，一句话说清trigger条件
4. **持续维护** — 用户还在迭代，不是一次性的试验品
5. **无合适基座时** — 能力散落在多个子skill中但没有一个能扛大梁的，先留空不设基座，等出现了再吸收。不要为了凑数新建一个skill当基座。

### 吸收方向

基座确定后，同类skill走这条路径：

- 子skill的独特能力 → 写入基座的SKILL.md（新章节或扩展trigger）
- 子skill的参考材料 → 移入基座的references/
- 子skill自身 → 删除（absorbed_into标记指向基座）
- 基座的SKILL.md在吸收后必须有更新时间变化（不然说明没真的吸收）

### 常见错误

- 一个类别留2-3个skill，触发条件打架 → 合并到一个，边界清晰
- 新能力来了直接做新skill → 先评估是否属于已有类别，是就吸收到基座
- 基座SKILL.md太久没更新 → 说明没吸收新东西，该检查了
- 类别划分过细（每类1个skill而不是每类1个基座）→ 大类合并
- **误以为"基座"要自己新建** → 基座是挑出来的不是造出来的。从现有skill里选最好的当底子。没有合适基座就留空，不硬塞

### 当前实践的类别-基座映射（2026-07-06 9类定稿）

当前分类体系：9类，每类一个基座skill。基座=现有最合适的skill，不是新建。审查(code-review-by-doubao)作为独立类别，有实操验证的进化路径。

| 类别 | 基座skill | 方向 | 子Skill范围 | GitHub对比结论 |
|------|----------|------|------------|---------------|
| **①感知** | agent-reach | → 协议/接口 | 通用搜索/社交搜索/技术搜索/学术搜索/多模态 | Crawl4AI(70k⭐)是单爬虫，agent-reach是多平台路由器。不用换 |
| **②执行** | claude-code-integration | → 工作流 | 代码生成/重构/Shell/MCP/文件操作 | Aider(47k⭐)/OpenHands(79k⭐)是整体Agent，你是三层路由架构。不用换 |
| **③框架编排** | agent-framework（超级楠） | → 框架/引擎 | DAG/状态机/仲裁器/评估闭环/告警 | LangGraph(36k⭐)/CrewAI(55k⭐)/AutoGen(60k⭐)是另一种路线。暂不用换 |
| **④单体构筑** | agent-architecture（小小楠） | → 框架/引擎 | 6层架构/HAML/Builder/迁移/救援 | LangChain(141k⭐)泛而不精。不用换 |
| **⑤内容生产** | xhs-content-factory | → 工作流 | 图文轮播/视频/文案/TTS/AI绘图 | n8n(195k⭐)是通用自动化，你是垂直深。不用换 |
| **⑥审查** | code-review-by-doubao | → 工作流 | 代码审查/critic评估/双模型交叉验证 | 实操验证：CC写→豆包审→CC改→豆包再审 |
| **⑦安全** | plugin-guard ⚠️偏窄 | → 协议/接口 | 插件扫描/沙箱/注入检测/密钥/审计 | 无成熟全包方案。散落能力待归拢，先放着 |
| **⑧运维** | hermes-background-tasks ⚠️偏窄 | → 工作流 | 调度/cron/清理/桌面自动化/自愈 | 无直接竞品。散落能力待归拢，先放着 |
| **⑨进化** | self-evolution-pipeline | → 工作流 | 记忆整合/审计/冷热/提炼/报告 | 独有概念，无竞品 |

**⚠️偏窄的含义：** ⑥⑦的能力已经在系统中散落分布（沙箱/过滤/审计/自愈/监控），但还没归拢成一个统一的基座Skill。不是没有，是还没合并吸收。用户纠正过"新建中的意思是我没有吗"——不是新建，是把散落的能力归拢。等有成熟方案后再归拢。

**跨类别重叠检测：** 如果同一个子skill被两个基座都试图吸收，说明类别边界有问题。重新划分。

## 吸收闭环 — Skill怎么吸收新东西

技能吸收新能力的路径，不是靠装更对新的，是靠**使用即训练**。

```
每次使用 → 记录场景+结果
    ↓
提炼失败模式 → 写入SKILL.md（Pitfalls/Usage更新）
    ↓
同类新工具出现 → 评估吸收，合并进基座
    ↓
30天没用 → 自动沉底冷区
    ↓
重新启用 → 继续吸收 → 循环
```

### 每步规则

1. **使用即训练** — 每次调Skill都是一次训练。记录：哪个场景调的、结果如何、失败模式是什么。
2. **记录→提炼→写入** — 踩坑记到Memory，提炼成新规则或pitfall，patch进基座的SKILL.md。
3. **吸收胜于新增** — 发现同类新工具，评估吸收进基座，不是建新skill两个都留着。
4. **冷热分离** — 30天没用自动冷区，不占工作记忆。要用时还能找回来。
5. **每月对比** — 这个月SKILL.md和上个月一样？说明没在吸收。

### 怎么判断Skill真的在吸收

- SKILL.md有更新时间戳变化（不是静态文档）
- Pitfalls章节在增长（踩过的坑沉淀成文档了）
- Usage章节补充了新场景（用多了找到更准的触发条件）
- 同类合并后基座变强了（吸收了新工具的独特能力）
- 调用时不需要停下来想"该用哪个"——吸收到位了

## Skill进化三终点

一个Skill吸收同类能力到足够稳定后，通往三种形态之一。每月审计时判定每个基座的方向是否正确：

### ① 工作流型 — 重复执行
同类能力吸收够了，变成标准执行步骤序列。下次同类任务来了直接跑。
→ 典型：执行（代码开发）、内容生产、运维自愈、进化管道

### ② 框架/引擎型 — 赋能
不直接干活，它抽象出通用模式，让Agent用它编排无数种工作流。它不是流水线，是产生流水线的工厂。
→ 典型：框架编排（超级楠DAG/状态机/仲裁器）、单体构筑（小小楠6层架构）、记忆引擎（向量/RAG/上下文）

### ③ 协议/接口型 — 服务
收敛成标准化的服务通道。所有同类请求过它一个口子，不问它不干活。
→ 典型：感知（agent-reach统一搜索口）、安全网关（统一过滤/审计）

### 方向判定表（9类定稿）

| 类别 | 基座 | 进化终点 |
|------|------|---------|
| ①感知 | agent-reach | 协议/接口 |
| ②执行 | claude-code-integration | 工作流 |
| ③框架编排 | agent-framework | 框架/引擎 |
| ④单体构筑 | agent-architecture | 框架/引擎 |
| ⑤内容生产 | xhs-content-factory | 工作流 |
| ⑥审查 | code-review-by-doubao | 工作流 |
| ⑦安全 | plugin-guard | 协议/接口 |
| ⑧运维 | hermes-background-tasks | 工作流 |
| ⑨进化 | self-evolution-pipeline | 工作流 |

**进化方向错了最浪费：** 该走向工作流的Skill硬做成框架，该做协议层的结果写出了工作流。每月审计要检查每个基座的方向是否还在正轨，偏离了就修正。

## 8大类分类体系

所有 skill 归入以下大类（目录即大类）：

| 大类 | 说明 | 典型技能 |
|------|------|---------|
| **core** | 常备通用能力 | avoid-ai-writing, concept-diagrams, scrapling, plugin-guard, drawio, meme, anti-hallucination |
| **content** | 内容生产（XHS/视频/音频） | xhs-content-factory, video-production, video-tts-*, ai-video, animegan, jimeng |
| **development** | 代码开发 | code-review, python-desktop-app/gui, standalone-agent, v3-license, skillhub-publish |
| **hermes** | Hermes系统管理 | all hermes-*, plugin-dev-workflow, hindsight-troubleshoot, self-evolution-pipeline, skill-factory |
| **marketing** | AEO/GEO优化 | aeo-geo-*, ai-search-* |
| **operations** | 桌面自动化/运维 | windows-desktop-automation, cc-browser-cleanup, multi-agent-orchestration, skillhub-publisher |
| **workflow** | 方法论框架 | ai-era-workflow, ai-tech-evaluation, technical-tutorial-writing, indie-web-stack |
| **cold-storage/** | 低频归档，不自动加载 | ecc-imports (23 skills)，路径 ~/AppData/Local/hermes/cold-storage/ |

## 冷热分离机制

低频 skill 移出 `skills/` 目录 → `cold-storage/`，不再自动注入上下文。

- **归档条件**：大类超过15个skill，或某skill连续30天未使用
- **恢复方式**：`cp -r cold-storage/<category>/<skill> skills/<category>/`
- **索引文件**：`cold-storage/README.md` 列出所有归档skill及用途
- Stage 2 每月审计时自动检查是否有新可归档项

## Stage 1: 每周记忆整合（每周一 09:00）

### 操作
1. **合并重复** — 同一信息的中英文/不同表述合并
2. **清理旧版** — 被后续记忆覆盖的旧版本删除
3. **归类整理** — 零散同主题条目合并，减少碎片
4. **标记矛盾** — 发现矛盾保留全部，加注释说明

### ⚠️ 关键区别：内存整合 vs 文件写入

Stage 1 有两种执行模式，**必须区分**：

| 模式 | tool可用 | 操作方式 | 输出 |
|------|---------|---------|------|
| **桌面/微信会话** | memory() ✅ 可用 | 用 memory() 的 operations 批量操作 | tool自动持久化 |
| **cron job 会话** | memory() ❌ 不可用 | 直接读/写 MEMORY.md 文件 | 投递报告作为输出 |

**cron 模式限制（2026-07-06 实操验证）：**
- `memory()` tool 返回 "Memory is not available" — 本地嵌入式内存不向 cron session 暴露 tool
- `execute_code()` 被 cron 安全策略拦截（"BLOCKED: execute_code runs arbitrary local Python… Cron jobs run without a user present to approve it"）
- 可用工具：`read_file`, `write_file`, `terminal`（仅 POSIX shell, 无pty）

### cron模式操作流程

1. **读取记忆文件**：`read_file(path='C:\\Users\\Administrator\\AppData\\Local\\hermes\\memories\\MEMORY.md')`
2. **分析内容**：文件格式为内容行与 `§` 分割行交替。**注意**：`read_file` 会添加 `N|` 行号前缀（如 `1|内容...`），但文件本身不含此前缀。写入时内容必须纯净
3. **设计合并方案**：同类碎片合并、测试条目标记删除、矛盾检查
4. **写入合并版**：`write_file()` 覆盖 MEMORY.md，保持相同格式（内容行 + § + 内容行...）
5. **输出报告**：直接以回复内容输出（cron job 将最终回复自动投递）

### 桌面/微信模式操作流程

1. **通过 memory() 查看当前状态**（尝试 add 被拒时返回全部条目）
2. **用 operations 批量操作**：一个 batch 完成所有 replace + remove
3. **输出报告**

### 约束
- 保守操作，不删有独立价值的条目
- 批处理，一口气完成所有替换和删除
- cron 模式下最后一行的末尾不加 `§`（文件以内容行结束）

### 输出格式
```
📦 整合报告：合并X条 | 删除Y条 | 矛盾Z处 | 当前记忆数N条
一句话总结变化
```

参考 prompt 模板：`references/stage1-prompt.txt`

## Stage 2: 每月技能进化（每月第一周一 10:00）

### 第一阶段：冷热分离检查
- 获取 skills_list()，检查各大类技能数
- 如某大类 > 15 或技能明显失活 → mv 到 cold-storage/
- 记录归档索引

### 第二阶段：全量技能审计（三态判定）
- **体积** — SKILL.md > 8K？压缩（删啰嗦示例、合并重复段）
- **重复段** — 同一个 section 编号出现两次？检查是否有重复内容被意外 paste 两次（hermes-troubleshooting 曾出现 duplicate section 6）
- **YAML frontmatter 完整性** — 压缩后 `grep '^---$' SKILL.md | wc -l` 应返回 2。多或少都说明 frontmatter 损坏
- **重叠（合并态）** — 多个skill覆盖同一任务类型，trigger条件高度重叠，或用户做任务时常同时加载2+个？合并到一个，其余absorbed_into标记
- **覆盖（吸收态）** — A的步骤完全被B覆盖？关键步骤并入B，A删除标记absorbed_into=B
- **过时/一次性（删除态）** — 依赖的工具/API已弃用，或内容是一次性操作？直接删除，absorbed_into为空
- **冗余** — 无SKILL.md的孤立目录？清理

> 手动合并工作流见 `references/manual-skill-merge-workflow.md`。2026-07-01 实操案例：52→40（6组合并，12删除）。

#### Skill 压缩细则

2026-07-04 实操案例：`avoid-ai-writing` 从 650 行/61KB → 346 行/21KB（-47%行数，-66%体积），保留全部核心价值。

2026-07-04 大规模实操：11 个 skill 并行压缩，总 455KB → 126KB (-72%)。6 个委托子代理（3+3 两批），3 个手动直接重写。用时约 5 分钟。验证：所有压缩后的 SKILL.md 的 YAML frontmatter 完整、核心内容保留、写回成功。

**压缩决策树：**

| 内容类型 | 处理 | 示例 |
|---------|------|------|
| YAML frontmatter | **保留** 完整不动 | name, description, version, metadata |
| 词表/配置表 | **保留** — 核心价值 | Tier1/2/3 替换表 |
| 严重程度分级 | **保留** | P0/P1/P2 分级 |
| 核心工作流 | **保留** 压缩为1行/步 | 三种模式的流程 |
| 模式名+一句话说明 | **保留** 1行 | "**Em dashes:** Replace with commas" |
| 长篇示例/阐释 | **砍掉** 只留一个 | 多个例子的砍到1个 |
| 学术引用/论文引文 | **砍掉** | 保留核心观点，删引用 |
| 过度详细的 Tone calibration | **砍掉** | 压缩到≤5条原则 |
| 重复说明/冗余限定 | **砍掉** | 每类规则说一次即可 |
| 触发条件详细列表 | **合并** | 浓缩为一两句话 |

**压缩流程：** `wc -l SKILL.md` 记基线 → `write_file` 覆盖压缩版 → `wc -l` 验证 → 超了再剪一轮。一般需 2-3 轮迭代。验证关键锚点：`grep -c 'P0|P1|Tier 1|Severity' SKILL.md`。

### 第三阶段：记忆→方法论提炼

根据 L4 技能层框架（详见 `references/memory-layer-architecture.md`），两种模式：

#### 模式A：会话内实时观察（吸收自 Skill Factory）
当前会话中持续观察，满足条件时主动提案：
| 触发条件 | 说明 |
|---------|------|
| 用户明确要求 | "存为skill"、"记下这个工作流" |
| 重复模式 2x+ | 同一工作流在会话中出现两次 |
| 会话收尾 | 用户说"好了"、"谢谢"时检查 |
| 用户抱怨 | "每次都要手动做..." |

提案格式见具体实现。生成标准：SKILL.md ≤600行，包含触发条件+步骤+真实案例+反模式。

#### 模式B：离线提炼（月度审计）
从 L5 反馈 + L3 会话记录中提取步骤/命令/参数/坑，触发条件：
- **积累量**：同一 topic 积累 3+ 条相关记忆
- **复杂度**：刚完成一个 5 步以上的复杂任务
- **顽固错误**：同一个坑踩了两次

操作流程：提取→写入→关联参考文件→标记原记忆"已固化为skill"

分类处理：用户偏好类保留在记忆；可复用工作流类创建新skill或patch已有skill。

### 第四阶段：记录

在记忆中添加一行轻量进化记录：

🔄 [日期] 技能进化: 归档N个 | 压缩X | 合并Y | 删除Z | 新建W | 更新N

### 输出格式

🧬 技能进化报告
冷热：归档N个
审计：压缩X | 合并Y | 删除Z
提炼：新建W | 更新N
涉及skill：列表
一句话总结

参考 prompt 模板：`references/stage2-prompt.txt`

## Stage 3: 技能分发到执行层（每次任务实时）

Skills 创建和整理完毕后，在每次实际任务中分发：

1. **拆解任务**：Hermes 判断需要哪些能力领域
2. **加载 skill**：skill_view() 读取对应 SKILL.md
3. **精炼**：提取关键步骤和坑，不要整个 SKILL.md 原文
4. **分发**：精炼摘要附在 delegate_task 的 context 里喂给 CC/Codex
5. **禁忌**：
   - 不给执行层开放 skill 编辑权（他们会写脏）
   - 不在执行层维护独立技能库（散落=不可管）
   - 不暴露完整 SKILL.md 给执行层（trigger条件等元信息与执行无关）

## 部署命令

```bash
# Stage 1
cronjob action=create name="Stage1-每周记忆整合" \
  schedule="0 9 * * 1" prompt="..." deliver="origin"

# Stage 2 (context_from指向Stage 1)
cronjob action=create name="Stage2-技能进化" \
  schedule="0 10 * * 1" prompt="..." \
  context_from='["<stage1_job_id>"]' deliver="origin"
```

实际 prompt 内容见 references/ 目录下的模板文件。

## 首次部署记录（2026-06-30）

### 分类体系建立
所有技能从77个扁平列表 → 8大类 + cold-storage：
- **77→52 active**（减少32%上下文负担）
- **23个技能移入cold-storage**（ecc-imports，不自动加载）
- **5个Git克隆仓库移出skills目录**（不是skill）
- **3份插件开发文档合并为1份**（plugin-development-workflow吸收hermes-plugin-dev + hermes-plugin-development）

### 实际cron job IDs（2026-07-13 重建）

```bash
# 当前活跃 job ID（2026-07-13 因 cron DB 损坏重建）
Stage 1: 26d4d271497b  (记忆整合，每周一09:00)
Stage 2: 8267f2d9cae9  (技能进化，每月第一周一10:00)
```

⚠️ cron jobs.json 可能因写入异常被空字节填满而损坏，损坏后 cron job 静默不跑。详见「Cron 数据库损坏检测与恢复」。
后续迭代更新时参考这些ID做 update/run。

### 冷存储索引
- 路径：`~/AppData/Local/hermes/cold-storage/`
- 配套 README.md 列所有归档skill名称及用途
- 恢复命令：`cp -r cold-storage/ecc-imports/<skill> skills/<category>/`

## 更新此 skill 的触发条件

当以下情况发生时，应立即 patch 此 skill：
- 管道架构发生变化（新增/删除stage）
- 分类体系更新（新增/合并大类）
- 新增冷热分离规则
- cron job prompt 模板有实质性改动
- cron 数据库故障模式或修复流程有更新

## 相关文件

本 skill 包含以下参考文件：
- `references/stage1-prompt.txt` — Stage 1 cron job 完整 prompt 模板
- `references/stage2-prompt.txt` — Stage 2 cron job 完整 prompt 模板（含冷热分离+审计+提炼）
- `references/cold-storage-guide.md` — 冷存储管理指南
- `references/skill-inventory-2026-07-01.md` — 当前40个skill分级清单（含合并记录）
- `references/memory-layer-architecture.md` — 五层记忆架构(L1-L5)，进化管道运作的记忆模型基础
- `references/skill-category-design-kimi-review.md` — Kimi审查分析（缺类/边界模糊/终极方案/用户纠正记录）
- `references/skill-base-github-validation.md` — 各分类基座 vs GitHub竞品大星项目验证（2026-07-05）
- `references/cron-db-recovery.md` — Cron 数据库损坏恢复记录（2026-07-13 实操）

## 验证

1. `cronjob action='list'` 检查状态（两job都应enabled，且 `last_run_at` 不应长期为 null——首次部署后等待到触发时间点，超过2周仍 null 说明有问题）
2. `cronjob action='run' job_id=<id>` 手动测试（谨慎，会消耗token）
3. 每周一看投递报告

## Pre-Flight Check（两阶段执行前必须做）

### Stage 1 预检

### Stage 1 预检

**2026-07-06 坑：** `memory_enabled: false` 时 Stage 1 跑完日志显示**0条整合**，不是 bug——记忆系统根本没开。

**2026-07-13 坑：** cron jobs.json 损坏时 Stage 1 静默不跑，用户质问「为什么没跑」。cron DB 损坏不会主动报错，需要手动检测。

```bash
# 检查 memory 是否启用
grep memory_enabled ~/AppData/Local/hermes/config.yaml
# 期望输出: memory_enabled: true
# 如为 false，修完再跑 Stage 1:
# hermes config set memory.memory_enabled true

# 检查 cron 数据库是否健康
cronjob action='list' 2>&1
# 如报 "Cron database corrupted" → 按「Cron 数据库损坏检测与恢复」修复
# 或查 ticker 状态
cat ~/AppData/Local/hermes/cron/ticker_heartbeat
cat ~/AppData/Local/hermes/cron/ticker_last_success
# 两时间戳相差 >6h → cron 长期未成功执行
```

memory 关着时 Stage 1 不报错也不警告，静默返回 0。跑之前看一眼 config 是唯一预防手段。
# 如报 "Cron database corrupted" → 按本节「Cron 数据库损坏检测与恢复」修复
# 或查 ticker 状态
cat ~/AppData/Local/hermes/cron/ticker_heartbeat
cat ~/AppData/Local/hermes/cron/ticker_last_success
# 两时间戳相差 >6h → cron 长期未成功执行
```

memory 关着时 Stage 1 不报错也不警告，静默返回 0。跑之前看一眼 config 是唯一预防手段。

### Stage 2 预检

Stage 2 运行时，cron job 在独立 session 执行。如果该 session 的 API key 已失效（如 Kimi 计费切换、DeepSeek key 过期），所有依赖该 provider 的操作会立即 401 失败。

**必须的执行前检查清单：**

```bash
# 1. 验证所有辅助 API key 是否存活
curl -s -w "\nHTTP %{http_code}" https://api.deepseek.com/v1/models \
  -H "Authorization: Bearer $DEEPSEEK_API_KEY" --max-time 10

# 2. 检查 title_generation key（最常被遗漏）
python -c "
import yaml
cfg = yaml.safe_load(open(r'C:\Users\Administrator\AppData\Local\hermes\config.yaml'))
aux = cfg.get('auxiliary', {})
for k in ['vision', 'compression', 'title_generation', 'web_extract', 'triage_specifier']:
    comp = aux.get(k, {})
    ak = comp.get('api_key', '')
    status = 'OK' if ak and len(ak) > 10 else 'EMPTY/INVALID'
    print(f'  {k:20s} api_key: {status} ({ak[:8]}...{ak[-4:] if len(ak)>12 else \"\"})')
"

# 3. 验证 memory provider 正常
hermes memory status
```

**任何 key 失效 → 立即 abort，不执行审计操作。** 在投递报告中说明哪些 key 失效，让用户先修 key 再从其他 session（如微信）重试。

**不要尝试在 session 内修 key** — config.yaml 受保护无法 write_file，.env 也是保护文件。让用户去桌面终端跑 `hermes config set` 或手动编辑 .env。

## Desktop Session Fallback

当 cron job 或桌面端手动执行的 Stage 2 因以下原因失败时，用户可在其他 session（如微信/Telegram）接手补完：

- **API 401** — key 失效，桌面端 config 受保护无法修
- **Protected file writes** — `.env` 或 config.yaml 的 patch 被 Hermes 安全层拦截
- **Desktop daemon 状态异常** — gateway 进程崩溃但 state 文件显示 running

**接手流程：**
1. 用户在其他 session 说"你这边更新吧"
2. 先检查桌面端是否已执行了部分工作（check SKILL.md 修改时间：`stat -c '%y' .../SKILL.md`）
3. 从已完成的步骤之后继续，不重复已做的修改
4. 在进化报告中注明"接手自桌面端 [原因]"

## Parallel Compression Pattern

当审计发现大量 skill 体积超标（>8KB）时，可用 delegate_task 并行压缩以加快速度：

**适用条件：**
- 3 个以上 skill 需要压缩
- 每个 skill 的压缩要求明确且独立
- 单个 session 的 token budget 不足以按顺序处理全部

**操作流程：**
1. 先扫一遍所有 skill 体积：`find skills/ -name "SKILL.md" -exec wc -c {} +`
2. 按体积降序排列，挑出 >8KB 的
3. 每个 delegate_task 负责一个 skill：读 SKILL.md → 砍 verbose 实现代码/重复说明 → 写回
4. 每批最多 3 个并行（delegate_task 上限）
5. 子代理完成后，用 `stat -c '%Y %n'` 验证所有目标文件都被修改了

**注意：** delegate_task 是 background 操作，结果会作为新消息返回。不要 poll，继续做其他工作等待即可。

## Post-Setup Verification（部署后 24 小时内）

创建 cron job 后，必须验证其首次触发成功：

```bash
cronjob action='list'
# 检查 last_run_at 字段 — null 表示从未触发
# Stage 1: 26d4d271497b → 下周一09:00
```

如果 `last_run_at: null` 且已过触发时间：
1. 检查 cron daemon 是否在运行：`hermes cron status`
2. 手动触发测试：`cronjob action='run' job_id=<id>`
3. 确认 prompt 不含硬编码的过时内容

## 🚨 Cron 数据库损坏检测与恢复

### 症状

cron job 应该触发但未触发时，用以下信号检测：

| 信号 | 检测命令 | 正常状态 | 损坏状态 |
|------|---------|---------|---------|
| cron list 报错 | `cronjob action='list'` | 返回 job 列表 | "Cron database corrupted and unrepairable" |
| ticker 存活但无推进 | `cat cron/ticker_heartbeat` vs `cron/ticker_last_success` | 两时间戳接近 | last_success 比 heartbeat 早 >6小时 |
| jobs.json 损坏 | `cat cron/jobs.json | head -1` | 有效 JSON | 空字节/乱码/空文件 |

关联日志信号：gateway 状态显示 "no tick has succeeded in Ns ⚠" 且 N > 3600。

### 修复步骤

```bash
# 1. 确认 cron 目录位置
ls ~/AppData/Local/hermes/cron/
# → jobs.json  output/  ticker_heartbeat  ticker_last_success

# 2. 删除损坏的 jobs.json（Hermes 会自动重建空库）
rm ~/AppData/Local/hermes/cron/jobs.json

# 3. 重新创建 cron job（prompt 从 references/ 取）
cronjob action=create name="Stage1-每周记忆整合" schedule="0 9 * * 1" prompt="..." deliver="origin"
cronjob action=create name="Stage2-技能进化" schedule="0 10 * * 1" prompt="..." deliver="origin"

# 4. 验证重建成功
cronjob action='list'
# Stage 1 next_run_at 应为下周一 09:00

# 5. 补跑今天漏掉的 stage
cronjob action='run' job_id=<stage1_id>
```

### 预防

- cron job 创建后检查 `last_run_at` 字段，不应长期为 null
- 用户问「为什么没跑」时，先查 cron DB 再查其他原因
- jobs.json 损坏没有备份可恢复，只能删除重建
- 详细恢复记录见 `references/cron-db-recovery.md`
3. 确认 prompt 不含硬编码的过时内容

## 🚨 Cron 数据库损坏检测与恢复

### 症状

当 cron job 应该触发但未触发时，用以下信号检测：

| 信号 | 检测命令 | 正常状态 | 损坏状态 |
|------|---------|---------|---------|
| cron list 报错 | `cronjob action='list'` | 返回 job 列表 | "Cron database corrupted and unrepairable" |
| ticker 存活但无推进 | `cat cron/ticker_heartbeat` vs `cron/ticker_last_success` | 两时间戳接近 | last_success 比 heartbeat 早 >6小时 |
| jobs.json 损坏 | `cat cron/jobs.json \| head -1` | 有效 JSON | 空字节/乱码/空文件 |

关联日志信号：gateway 状态显示 "no tick has succeeded in Ns ⚠" 且 N > 3600（1小时）。

### 修复步骤

```bash
# 1. 确认 cron 目录位置
ls ~/AppData/Local/hermes/cron/
# 应看到: jobs.json  output/  ticker_heartbeat  ticker_last_success

# 2. 删除损坏的 jobs.json（Hermes 会自动重建空库）
rm ~/AppData/Local/hermes/cron/jobs.json

# 3. 重新创建 cron job
cronjob action=create name="Stage1-每周记忆整合" schedule="0 9 * * 1" prompt="..." deliver="origin"
cronjob action=create name="Stage2-技能进化" schedule="0 10 * * 1" prompt="..." deliver="origin"

# 4. 验证重建成功
cronjob action='list'
# Stage 1 next_run_at 应为下周一 09:00
```

### 预防

- cron job 创建后检查 `last_run_at` 字段，不应长期为 null
- 如果用户问\"为什么没跑\"，先查 cron DB 再查其他原因
- jobs.json 损坏没有备份可恢复，只能删除重建
- 详细恢复记录见 `references/cron-db-recovery.md`

## Pitfalls

- cron job 在独立 session 运行，无当前对话记忆
- cron job 模式下 `memory()` tool 不可用（返回"Memory is not available"），Stage 1 必须直接读写 `MEMORY.md` 文件
- cron job 模式下 `execute_code()` 被安全策略拦截（"Cron jobs run without a user present to approve it"），无法用于数据聚合分析
- cron 模式可用工具：`read_file`, `write_file`, `terminal`（仅 foreground POSIX shell）
- MEMORY.md 文件格式：内容行与 `§` 分割行交替，**不含行号前缀**。`read_file` 显示的 `N|` 前缀仅用于展示，不是文件实际内容。实际格式：`内容文字\n§\n内容文字\n§\n...`。`write_file` 会拒绝含 `N|` 前缀的内容，必须先通过 `terminal` 的 `head`/`cat` 查看原始格式再构造写入内容
- Stage 2 prompt 必须包含日期判断（仅当月第1-7天执行）
- 两 stage 至少间隔1小时
- 大量 skill_manage 操作注意 token budget，每次最多处理10个
- skill_manage delete 必须带 `absorbed_into=` 参数
- 删除前先用 skill_view 确认内容已被吸收
- 冷存储的 skill 不自动加载，需用时手动 cp 回来
- 不修改 ecc-imports 等第三方 skill 的内容（只归档或还原）
- **401 是静默杀手** — Stage 2 执行过程中任何 API 401 都不会中断操作，而是 silently fail 导致部分工作未执行。必须在第一步就做 pre-flight check。
- **桌面端和微信端共享同一个 skills/ 目录** — 一个 session 的修改对另一个 session 即时可见。不要担心冲突或覆盖。
