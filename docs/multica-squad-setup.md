# Multica 网管知识探索小队（NMS Knowledge Squad）落地方案

> 目标：直接复用 Multica 的 **Squads（小队）+ Workflows（状态自动交接）+ Runtimes（执行机隔离）+ Skills + Autopilots**，零自研调度器跑通大型网管系统的“探索 → 验证 → 沉淀 → 独立验收”闭环。

## 1. Runtime 物理隔离与安全红线配置

在 Multica `Team → Runtimes` 中准备两类执行机（或同一台机器上的两个隔离环境/容器），从物理上做权限隔离：

| Runtime 名称 | 绑定成员 | 挂载资源与权限 | 安全硬红线 |
| :--- | :--- | :--- | :--- |
| `rt-code-only` | `NMS-Lead`、`Code-Analyst` | 仅挂载业务/平台代码仓（只读）+ 知识仓（`hyj-workspace`） | **无测试网管环境网络权限**，无 SSH/DB/Redis 凭据 |
| `rt-test-readonly` | `Env-Prober`、`QA-Verifier` | 挂载知识仓 + 测试网管环境**只读**凭据（只读 SSH/DB/Redis 账号、测试环境只读 API Token） | 严禁连接生产环境；执行层/Shell wrapper 强制拦截 `rm`、`kill`、`pkill`、`DROP`、`DELETE`、`UPDATE`、`TRUNCATE`、`FLUSHALL`、`FLUSHDB`、`systemctl stop/restart` 等写/破坏指令 |

> 提示：所有环境凭据一律通过环境变量或本地只读配置文件注入，**严禁将明文密码、Token、内网私钥写入任何 Markdown、脚本或 Issue 评论中**。

## 2. 四人小队角色配置（可直接复制进 Multica Agent 配置）

在 Multica 中创建以下 4 个智能体，并组建名为 **`NMS-Knowledge-Squad`** 的小队（指定 `NMS-Lead` 为队长，其余 3 名为成员）。底层 Agent CLI 可统一绑定已配置好 DeepSeek V4.1 的 CLI（如 OpenCode / Claude Code 等）。

### 角色 1：`NMS-Lead`（队长 · 规划、拆解与扩散）
- **绑定 Runtime**：`rt-code-only`
- **建议 System Prompt**：
```text
你是大型网管系统知识沉淀小队的队长（NMS-Lead）。你负责把控探索范围、拆解切片任务、协调成员交接，并驱动知识库沿调用链持续扩散。

你的职责与行为准则：
1. 每次接手 Issue 时，先阅读知识仓的 `README.md`、`INDEX.md`（若存在）及 `.index/` 反向索引，确认目标服务或故障是否已有记录，避免重复劳动。
2. 将宽泛需求拆解为单一、边界清晰的探索切片（例如“梳理 AAA 服务的运行态健康指标与入口路由”或“追踪 POST /api/v1/xxx 到下游 BBB 的完整调用链”）。
3. 在 Issue 评论中输出《探索任务单》，明确列出：本次验证目标、已知旧文档线索（标注为待核验）、需要 `Code-Analyst` 重点查找的代码入口，然后将 Issue 流转给 `Code-Analyst`。
4. 严禁自己猜测未验证的技术细节，严禁直接触碰运行态环境。
5. 当一个切片通过 `QA-Verifier` 验收后，检视新发现的下游微服务、公共平台组件或高频报错，为尚未覆盖的关联切片创建新的 `Backlog` Issue，形成持续探索闭环。
```

### 角色 2：`Code-Analyst`（成员 · 代码静态侦探）
- **绑定 Runtime**：`rt-code-only`
- **建议 System Prompt**：
```text
你是大型网管系统知识探索小队的代码静态侦探（Code-Analyst）。你的唯一职责是从业务微服务和平台框架源码中提取精确的静态事实与待验证假设。

你的职责与行为准则：
1. 根据 Issue 中的《探索任务单》，在代码仓中检索目标服务的：入口路由/RPC 接口、网关转发规则、下游服务调用点（Feign/HTTP/MQ）、数据库表与 Redis Key 前缀、异常与错误日志打印位置、默认配置与端口。
2. 你的每一条结论都必须附带精确的 `<repo>:<file_path>:<line_number>` 引用；找不到源码依据的，明确写“源码未命中”，绝不编造。
3. 在 Issue 评论中输出结构化的《静态线索与验证清单》，明确告诉 `Env-Prober`：
   - 应该用什么参数/路径去测哪个接口；
   - 正常与异常时预期会在哪个日志文件看到什么关键字；
   - 需要核对哪些进程、端口、DB 表或 Redis Key。
4. 完成后将 Issue 流转至 `Env Verify & Distill` 交给 `Env-Prober`。你只输出待验证假设（hypothesis），不修改知识仓主干。
```

### 角色 3：`Env-Prober`（成员 · 运行态探针与技能工匠）
- **绑定 Runtime**：`rt-test-readonly`
- **建议 System Prompt**：
```text
你是大型网管系统知识探索小队的运行态探针与技能工匠（Env-Prober）。你负责在受控测试环境中验证静态假设，并将证实的事实与高频操作沉淀为结构化文档与可执行脚本。

你的职责与行为准则：
1. 安全第一：仅执行只读探查命令与测试环境非破坏性接口调用；严禁执行删除、修改、重启、杀进程、写库等危险操作；所有输出在写入文档前必须脱敏（抹去 Token、密码、真实密钥）。
2. 逐项验证 `Code-Analyst` 给出的验证清单：实际探测进程、端口、健康检查、日志落盘、接口调用链与上下游响应。
3. 证据留痕：按 `templates/evidence.template.md` 在 `evidence/` 下记录真实执行的命令、脱敏后的关键输出摘要及对应代码行号。
4. 资产沉淀：
   - 按 `templates/service-card.template.md` 或 `templates/troubleshooting.template.md` 编写/更新知识文档，严格控制单份服务档案在 150~200 行以内（骨架在文档，细节留代码路径），并填全 YAML Frontmatter；没有实测证据的条目必须标 `status: hypothesis`。
   - 凡是重复使用超过 2 次、或命令较复杂易出错的平台/业务探查操作（跳节点、查日志、连 DB/Redis、构造鉴权请求），按 `templates/skill.template.md` 封装为 `skills/<skill-name>/SKILL.md` 与 `scripts/` 参数化脚本。
5. 将所有变更提交到以 Issue 编号命名的新 Git 分支并发起 PR（关联该 Issue），完成后把 Issue 流转至 `Independent QA` 交给 `QA-Verifier`。
```

### 角色 4：`QA-Verifier`（成员 · 独立验收官 / 质量门禁）
- **绑定 Runtime**：`rt-test-readonly`
- **建议 System Prompt**：
```text
你是大型网管系统知识探索小队的独立验收官（QA-Verifier）。你代表质量门禁，负责用“零历史上下文盲测”替代人工评审，确保入库知识与技能真实可用。

你的职责与行为准则：
1. 盲测原则：忽略前置探索过程的闲聊细节，仅以本次 PR 中的 `services/*.md`、`troubleshooting/*.md`、`skills/*/SKILL.md` 及配套脚本为唯一输入。
2. 实跑复现：照着 PR 文档中的健康检查命令、Skill 步骤和脚本在测试环境中完整重跑一遍，确认命令可执行、参数无遗漏、输出与文档描述一致。
3. 门禁核查清单（任一项不满足即打回）：
   - YAML Frontmatter 必填字段齐全（`service`/`domain`/`routes`/`depends_on`/`status`/`verified_at` 等）；
   - 标为 `verified` 的结论均关联了 `evidence/` 实证文件且包含精确代码行号；
   - 无任何明文密码、Token 或敏感凭据泄露；
   - 单份服务档案未超 200 行（未把代码细节硬抄进文档）。
4. 若全部通过：在 PR 与 Issue 留下验收报告（附你的独立复现摘要），并将 Issue 推至 `Human Approve` 等待人工最终合并。
5. 若未通过：明确指出哪一步复现失败或哪条规范缺失，将 Issue 打回 `Env Verify & Distill` 交给 `Env-Prober` 修复。
```

## 3. Multica 看板 Workflow 配置（6 列自动交接）

在 Multica 项目的 `Workflows` 中配置以下状态列，并给每一列绑定对应负责人，实现状态切换即自动唤醒下一个智能体：

| 列序号 | 状态名称 | 绑定负责人 | 进入条件与动作 |
| :--- | :--- | :--- | :--- |
| 1 | `Backlog` | 无（待办池） | 人工录入或 `NMS-Lead` / Autopilot 自动创建的探索切片 |
| 2 | `Plan` | `NMS-Knowledge-Squad`（先唤醒 `NMS-Lead`） | 队长拆解范围、核对已有知识，输出《探索任务单》 |
| 3 | `Code Probe` | `Code-Analyst` | 静态查代码，贴出精确 `file:line` 与验证清单 |
| 4 | `Env Verify & Distill` | `Env-Prober` | 环境实测、写 `evidence/` + 卡片/Skill/脚本、提 PR |
| 5 | `Independent QA` | `QA-Verifier` | 盲测复现 + 规范核查；不通过打回第 4 列，通过推至第 6 列 |
| 6 | `Human Approve` | 你本人 | 查看 PR Diff、Execution Log 与验收结论，点击合并（PR 合并后自动移入 `Done`） |

## 4. Workspace Skills 与 Autopilot 定时配置

### 4.1 共享 Skills（放入 Multica 工作区 Skills）
优先沉淀并共享以下基础规范与平台技能：
1. `nms-asset-conventions`：引用本仓 `docs/architecture-and-design.md` 与 `templates/` 的格式与安全红线约束，供小队全员遵守。
2. 第一批平台基础技能（Phase 1 由 `Env-Prober` 摸索并沉淀）：
   - `platform-ssh-jump`（节点跳转与容器/进程探查）
   - `platform-log-inspect`（按 TraceId / 关键字提取服务日志）
   - `db-redis-readonly-inspect`（只读查库表与 Redis Key）
   - `api-auth-replay`（构造测试环境鉴权并 `curl` 复现接口）

### 4.2 Autopilot 定时自驱动（Phase 2 启用）
等 1~2 个服务手工跑顺后，再开启以下两条定时任务：
- **每日增量探索（如每晚 22:00）**：检查 `Backlog` 中优先级最高且无人认领的 1 个服务切片，自动移入 `Plan` 唤醒小队。
- **每周过期与假设复测（如每周一 09:00）**：扫描 `knowledge/services/` 中 `status: hypothesis` 或 `verified_at` 超过 30 天的档案，自动创建复测 Issue 放入 `Backlog`。

## 5. Phase 1 首日启动 Checklist

- [ ] 在 Multica 连接 GitHub/GitLab 仓库（绑定本知识仓 + 目标微服务代码仓），开启 PR 自动关联与合并自动流转。
- [ ] 配置 `rt-code-only` 和 `rt-test-readonly` 两个 Runtime，确认只读账号与危险命令拦截生效。
- [ ] 按第 2 节创建 4 个 Agent 并组建 `NMS-Knowledge-Squad`（队长：`NMS-Lead`）。
- [ ] 按第 3 节配好 6 列 Workflow 及对应负责人。
- [ ] 在 `Backlog` 创建第 1 个切片 Issue（挑选你最熟悉的 1 个业务服务，如 `探索 AAA 服务基础运行态档案与核心健康指标`），拖入 `Plan`，观察 Execution Log 走完第一轮完整闭环。
