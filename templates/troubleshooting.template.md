---
type: troubleshooting
id: TS-XXXX
title: <简明故障标题>
services:                        # 涉及的微服务
  - <service-name>
error_signatures:                # 供 .index/error_to_service.json 自动索引
  - "<精确错误码或日志报错特征子串>"
status: hypothesis               # hypothesis | verified
verified_at: YYYY-MM-DD
---

# <故障标题>

## 1. 故障现象与触发条件
- **外在现象 / 接口返回**：
- **典型报错日志**：
  ```text
  <粘贴脱敏后的真实报错特征行>
  ```

## 2. 快速定位步骤（按先后顺序）
1. 检查项 1（建议直接引用对应 Skill 或脚本）：
2. 检查项 2：
3. 检查项 3：

## 3. 根因分析与代码定位
- **代码位置**：`<repo>:<file_path>:<line_number>`
- **触发机制**：（请求参数、上下游依赖、状态机或配置项为何不满足）

## 4. 恢复与规避方案
- **临时止血 / 恢复步骤**：
- **彻底修复方向**：
- **验证恢复正常的指标**：

## 5. 实证来源
- 关联验证记录：`../../evidence/<date>-<topic>.md`
