# hyj-workspace

> 垃圾车间——也是灵感与实验的起点。

所有的好点子，最开始都像一堆散落的零件。  
别怕试错，先跑起来再说；把奇思妙想丢进来，总有一天能拼出点有意思的东西。

## 当前沉淀内容

### 设计与落地方案
- [大型网管系统自驱动 Agent 知识与技能体系设计](docs/architecture-and-design.md) — 涵盖三层资产模型、百级微服务四层检索设计、LLM Wiki 防腐与复利机制、自驱动闭环及落地路线图。
- [Multica 网管知识探索小队落地方案](docs/multica-squad-setup.md) — 基于 Multica Squads / Workflows / Runtimes / Autopilots 的 4 人小队配置、完整角色 Prompt、6 列看板流转规则与首日启动 Checklist。
- [知识库演进日志](log.md) — 只追加的演进与审计时间线。

### 标准资产模板（Phase 1 起步用）
- [微服务实体档案模板](templates/service-card.template.md) — `knowledge/services/` 卡片规范（含反向索引 YAML 元数据）。
- [操作技能模板](templates/skill.template.md) — `skills/<name>/SKILL.md` 规范（SOP + 确定性脚本）。
- [故障模式模板](templates/troubleshooting.template.md) — `knowledge/troubleshooting/` 规范（报错特征 -> 代码根因）。
- [探索与验证证据模板](templates/evidence.template.md) — `evidence/` 实证留痕规范。
