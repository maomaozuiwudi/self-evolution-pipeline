# Cold Storage 管理指南

## 原则
低频 skill 移出 `skills/` 目录 → `cold-storage/` 目录，即不会自动注入上下文。
需要时手动移回即可恢复。

## 存储位置
```
~/AppData/Local/hermes/cold-storage/
  ├── README.md          # 索引文件，列所有归档skill及用途
  └── ecc-imports/       # 23个ECC导入skill
      ├── agent-eval/
      ├── benchmark/
      ├── fastapi-patterns/
      └── ...
```

## 归档条件
- 大类技能数 > 15 → 考虑将低频项归档
- 某skill连续30天未使用 → 自动归档（curator机制）
- ecc-imports 等第三方skill → 默认归档（不常用且不修改）

## 恢复方式
```bash
# 从冷存储恢复到活跃skills目录
cp -r ~/AppData/Local/hermes/cold-storage/ecc-imports/<skill> \
      ~/AppData/Local/hermes/skills/<category>/
# 或单个
cp -r ~/AppData/Local/hermes/cold-storage/ecc-imports/fastapi-patterns \
      ~/AppData/Local/hermes/skills/development/
```

## Stage 2 冷热分离检查
每月审计时，以下技能应被优先考虑归档：
- 存储在某大类但超过15个skill的类别中的低频项
- 已明确被其他skill吸收的

## 注意事项
- 归档技能不自动加载到系统提示词中，需用时手动恢复
- 不要直接删除归档技能（移出即可）
- 第三方skill（如ecc-imports）只归档不修改内容
- 恢复后需重启会话才能在skills_list中看到
