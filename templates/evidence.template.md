---
type: evidence
date: YYYY-MM-DD
target_service: <service-name>
env: test                        # dev | test | staging
conclusion: verified             # verified | partial | failed
updated_assets:
  - knowledge/services/<service-name>.md
---

# 探索与验证记录：<主题>

> 说明：本文件为情景记忆（实证留痕），供人工审计与交叉验收，不常驻 Agent 上下文，也不进入向量检索库。

## 1. 本次探索目标
- 待验证问题 / 假设：

## 2. 代码仓静态线索
- 关键文件与行号：
  - `<repo>:<file>:<line>` — 说明

## 3. 运行态实测过程与输出
### 步骤 1：<动作说明>
- **执行命令**：
  ```bash
  # 实际执行的命令（已脱敏）
  ```
- **关键输出摘要**：
  ```text
  # 截断后的核心日志或响应片段
  ```

## 4. 结论与未解事项
- **已证实事实**：
- **仍存疑问 / 下一步探索切片**：
