# Cron 数据库损坏恢复记录

## 事件

2026-07-13 发现 cron job 未按计划在周一 09:00 触发 Stage 1（每周记忆整合）。

## 检测过程

1. 用户问"为什么今天没有自动整理更新" → 怀疑 cron 异常
2. `cronjob action='list'` → 返回 `Cron database corrupted and unrepairable`
3. `hermes cron status` → 同样报错，附带 `no tick has succeeded in 92398s ⚠`
4. 检查文件：
   - `ls ~/AppData/Local/hermes/cron/jobs.json` → 文件存在但内容全是 null bytes
   - `cat cron/ticker_heartbeat` → 约 10 分钟前（ticker 进程存活）
   - `cat cron/ticker_last_success` → 约 25 小时前（最后一次成功执行）
   - 无备份文件（cron.db.bak 不存在）
5. 结论：`jobs.json` 被写坏，ticker 进程存活但无法解析任务列表

## 修复

```bash
# 1. 删除损坏文件
rm ~/AppData/Local/hermes/cron/jobs.json

# 2. 重建 cron job（Hermes 自动重建空 jobs.json）
cronjob action=create name="Stage1-每周记忆整合" schedule="0 9 * * 1" \
  prompt="..." deliver="origin"

# 3. 验证
cronjob action='list'
# 应显示新 job，next_run_at 正确，enabled: true
```

## 恢复后的 job IDs

- Stage 1: 26d4d271497b (记忆整合，每周一 09:00)
- Stage 2: 8267f2d9cae9 (技能进化，每月第一周一 10:00)

## 补跑

当天漏跑的 Stage 1 需要手动补跑：
```bash
cronjob action='run' job_id=26d4d271497b
```
首次因 WeChat 网络闪断投递失败，重试一次后成功。

## 预防

- 用户询问"为什么没跑"时优先查 cron 健康度，再查其他
- cron 健康度检测三件套：
  1. `cronjob action='list' 2>&1 | grep -i "corrupted"` → 检测损坏
  2. `cat ~/AppData/Local/hermes/cron/ticker_heartbeat` → ticker 是否存活
  3. `cat ~/AppData/Local/hermes/cron/ticker_last_success` → 最后一次成功时间
