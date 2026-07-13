# Skill基座 — GitHub竞品验证（2026-07-05）

## 背景

2026-07-05 session，用 gh CLI（已登录 maomaozuiwudi）搜索各分类基座的 GitHub 替代方案。
目的：确认当前基座选择是否合理，还是有大星项目值得替换。

## 验证结果

### ① 感知/搜索 — agent-reach ✅ 合理

| 竞品 | ⭐ | 定位 |
|------|---|------|
| Crawl4AI | 70.9k | 网页爬取/抓取 |
| LlamaIndex | 50.6k | RAG文档检索 |

→ agent-reach是多平台路由器（13源），不是单一爬虫/检索。定位不同。Crawl4AI可以作为子Skill吸收进来补强网页爬取能力，但基座不用换。

### ② 执行/代码 — claude-code-integration ✅ 合理

| 竞品 | ⭐ | 定位 |
|------|---|------|
| Aider | 47k | AI pair编程 |
| OpenHands | 79.4k | AI开发代理 |

→ 用户的三层路由（Codex/CC/Hermes）本身就是成熟方案，不是OpenHands那种all-in-one。不用换。

### ③ 框架编排 — agent-framework ✅ 合理

| 竞品 | ⭐ | 定位 |
|------|---|------|
| LangGraph | 36.5k | DAG编排（绑LangChain生态）|
| CrewAI | 54.9k | 角色扮演多Agent |
| AutoGen (Microsoft) | 59.5k | Microsoft多Agent框架 |
| OpenAI Swarm | 21.7k | 轻量多Agent |

→ agent-framework走DAG+状态机+仲裁器路线，绑Hermes生态。LangGraph最接近但绑LangChain。暂不用换。

### ④ 单体Agent构筑 — agent-architecture ✅ 合理

| 竞品 | ⭐ | 定位 |
|------|---|------|
| LangChain | 141k | 超大生态但泛而不精 |

→ agent-architecture是垂直深度（6层+HAML+Builder+豆包救援），LangChain是通用框架。方向不同。不用换。

### ⑤ 内容生产 — xhs-content-factory ✅ 合理

| 竞品 | ⭐ | 定位 |
|------|---|------|
| n8n | 195k | 通用工作流自动化 |

→ n8n是通用自动化基础设施，xhs-content-factory是小红书垂直全链路。不用换。

### ⑥ 安全 — plugin-guard ⚠️ 偏窄

| 竞品 | ⭐ | 定位 |
|------|---|------|
| ZenGuard AI | 153 | LLM护栏（输出过滤） |
| NVIDIA NeMo Guardrails | — | LLM安全护栏 |

→ plugin-guard只做插件扫描，运行时沙箱/过滤/审计散在外面。目前没有能一个基座全包的成熟成熟方案。先留着，后续吸收扩大。

### ⑦ 运维 — hermes-background-tasks ⚠️ 偏窄

| 竞品 | ⭐ | 定位 |
|------|---|------|
| （无明显直接竞品） | — | — |

→ 只管后台异步任务，运维的其他能力（自愈/可观测性/配额）散着。先留着。

### ⑧ 进化 — self-evolution-pipeline ✅ 合理

| 竞品 | ⭐ | 定位 |
|------|---|------|
| （独有概念） | — | 记忆→技能闭环 |

→ 没有竞品。这是用户独有的。不用换。

## 结论

- **6个基座合理**：agent-reach / claude-code-integration / agent-framework / agent-architecture / xhs-content-factory / self-evolution-pipeline
- **2个偏窄暂留**：plugin-guard（安全）/ hermes-background-tasks（运维）— 能力散着，先当基座用，后续吸收扩大
- **潜在补强**：Crawl4AI可吸收进agent-reach补网页爬取能力
