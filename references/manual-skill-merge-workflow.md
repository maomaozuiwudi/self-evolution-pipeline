# 手动 Skill 合并工作流

当发现两个或多个 skill 功能重叠时，手动合并比等月审更及时。
2026-07-01 实操：52→40个（6组合并，12删除），全程验证无断裂。

## 触发器

- 多个 skill 描述/内容高度重叠（如视频类5个、AEO类4个）
- 某 skill 的 description 说"见XXX skill"（耦合信号）
- skills_list 中同一关键词命中3+个结果

## 合并流程

### 第一步：识别重叠群

1. `skills_list()` 获取全部 + description
2. 按关键词分组（视频、小红书、AEO、Python桌面等）
3. 读每个 skill 内容判断实际重叠度
4. 确定目标（最全面的那个）和需要吸收的

### 第二步：文件迁移

1. 用 `terminal('ls -R "path"')` 列出源 skill 的所有文件（SKILL.md + references/ + scripts/ + templates/）
2. 对比目标已有文件，找出独有文件
3. `cp` 复制到目标目录，加前缀防冲突（如 `abs-xxx-` 前缀）
4. 确保 scripts/ 和 templates/ 也复制

### 第三步：更新目标 SKILL.md

1. YAML frontmatter：更新 description 标注"合并自XXX"，更新 tags
2. 内容主体：在新位置添加吸收的各板块（保持原有结构不被破坏）
3. 在末尾或相关位置添加"合并来源速查"表格
4. 删除原 skill 中指向被删 skill 的链接引用

### 第四步：删除源 Skill

```bash
skill_manage(action='delete', name='source-skill', absorbed_into='target-skill')
```

- `absorbed_into` 参数是关键——cron job 和其他引用不会断裂
- 不加这个参数等于硬删除，有断裂风险

### 第五步：验证

1. `skills_list()` 确认计数减少
2. `skill_view(name='target')` 确认内容完整
3. 确认被删 skill 的文件已实际清除（`ls -R`）
4. 确认目标 skill 的 linked_files 正确列出了新文件

## 避坑

| 坑 | 解决 |
|---|------|
| 文件同名冲突 | 加前缀 `abs-source-`，不要直接覆盖 |
| 忘记复制 scripts/templates | 源skill可能有可运行脚本，漏了就真没了 |
| cron job 引用了被删 skill | `absorbed_into` 参数解决，删除前先查 cron |
| 删除后才发现有独特内容没吸收 | 先 read_file 全部确认再删 |
| 目标 SKILL.md 里还链接被删 skill | 删除旧链接、更新 related_skills |

## 示例

2026-07-01 实操合并6组：
- 视频生产：5→1（video-production 吸收4个）
- 小红书内容：3→1（xhs-content-factory 吸收2个）
- AEO/GEO：4→1（aeo-geo-content-optimization 吸收3个）
- Python桌面：2→1（python-desktop-app 吸收1个）
- Hermes异步：2→1（hermes-background-tasks 吸收1个）
- SkillHub：2→1（skillhub-publish 吸收1个）
