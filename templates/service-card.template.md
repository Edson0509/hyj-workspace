---
type: service-card
service: <service-name>          # 如 aaa-service
domain: <domain-name>            # 如 alarm-domain / platform-core
status: hypothesis               # hypothesis | verified | deprecated
verified_at: YYYY-MM-DD
repo: <git-repo-url-or-path>
code_entry: <main-package-or-controller-dir>
routes:                          # 供 .index/route_to_service.json 自动索引
  - /api/v1/<prefix>
depends_on:                      # 下游微服务，供 dependency_graph.json 自动索引
  - <downstream-service>
components:                      # 依赖中间件与库表前缀，供 db_to_service.json 索引
  db: []
  redis_prefix: []
  mq_topics: []
tags: []
---

# <service-name> 服务档案

> 约束：本文件严格控制在 150~200 行以内，仅保留骨架、指标与代码导航入口，接口/表结构明细直读代码仓。

## 1. 职责定位
- **一句话职责**：
- **所属业务域**：
- **核心业务场景**：

## 2. 部署与运行态特征（健康判定标准）
- **部署节点 / 命名空间**：
- **安装目录 / 工作路径**：
- **进程名 / 容器名**：
- **监听端口**：
- **健康检查方式**：（精确命令或 HTTP 接口 + 预期返回码/响应体）
- **正常基线指标**：（CPU / 内存 / 线程数 / 关键队列堆积阈值）

## 3. 日志与配置位置
- **主日志路径**：
- **错误日志路径**：
- **关键配置文件路径**：
- **常见关键字 / TraceId 字段名**：

## 4. 核心入口与代码导航
| 模块/功能 | 入口路由 / RPC 方法 | 代码路径（文件:类名） | 调用的下游服务 |
| :--- | :--- | :--- | :--- |
| 示例功能 | `POST /api/v1/xxx` | `src/.../XxxController.java` | `bbb-service` |

## 5. 数据存储与外部依赖
- **数据库 / 核心表**：
- **Redis Key 规则**：
- **MQ Topic / 消费组**：

## 6. 已知坑点与关联故障
- 关联故障模式：`../troubleshooting/<case>.md`
- 关联验证证据：`../../evidence/<date>-<topic>.md`
