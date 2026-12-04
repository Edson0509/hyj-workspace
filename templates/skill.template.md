---
type: skill
name: <skill-name>               # 如 api-trace-replay / db-redis-inspect
category: platform               # platform | business | troubleshooting
status: hypothesis               # hypothesis | verified
verified_at: YYYY-MM-DD
risk_level: read-only            # read-only | write-test-env | restricted
triggers:                        # Agent 命中该技能的典型场景描述
  - "<什么时候该调用此技能>"
---

# <skill-name>

## 1. 适用场景与目标
- 解决什么问题：
- 产出什么结果：

## 2. 前置条件与权限检查
- 所需环境（开发/测试/只读账号）：
- 依赖环境变量或凭据位置（禁止明文写入密钥）：
- 依赖工具（如 `curl`、`jq`、`kubectl`、`redis-cli`）：

## 3. 执行步骤

### 方式 A：调用确定性脚本（优先）
```bash
./scripts/<script-name>.sh --arg1 <value>
```
- 参数说明：
- 预期输出格式：

### 方式 B：手动原子命令（脚本不可用时回退）
1. 第一步：
   ```bash
   # 精确命令
   ```
2. 第二步：
   ```bash
   # 精确命令
   ```

## 4. 结果判定与常见失败处理
- **成功标志**：
- **常见报错与排查**：
  - 报错 A -> 原因与处理方式

## 5. 风险提示与回退
- 禁止执行的操作：
- 关联验证记录：`../../evidence/<date>-<topic>.md`
