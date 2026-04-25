# Requirement Analysis — LoadForge 全链路压测平台

> 基于 gap_analysis.md 的需求分解文档，面向 Spring Boot 重写/实现
>
> 日期：2026-04-25

---

## 一、范围界定

本文聚焦 **Phase 1（MVP）的需求完整化** 以及对 **Phase 2 核心能力**的需求定义。Phase 3 暂不展开。

技术选型调整：后端由 Python/FastAPI 重写为 **Spring Boot**，以满足企业级 Java 生态要求，同时修复现有 PoC 的所有已知缺陷。

---

## 二、功能需求

### FR-01：压测场景管理

**描述**：用户可以创建、查询、更新、删除压测场景（Scenario），场景是发起压测的基础配置单元。

**详细需求**：

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-01-1 | 创建场景：名称、描述、目标 URL、HTTP 方法（GET/POST/PUT/DELETE）、请求头、请求体、并发用户数、Ramp-up 时长、持续时长、Worker 数量、标签 | P0 |
| FR-01-2 | 查询场景列表，支持按名称/标签过滤，分页返回 | P0 |
| FR-01-3 | 查询单个场景详情 | P0 |
| FR-01-4 | 更新场景配置（部分字段更新） | P0 |
| FR-01-5 | 删除场景（正在执行中的场景禁止删除） | P0 |
| FR-01-6 | 场景配置校验：URL 格式合法性、并发数范围（1-100000）、时长范围 | P0 |
| FR-01-7 | 场景数据持久化到数据库（MySQL） | P0 |

**验收标准**：
- 所有接口返回统一 ApiResponse 格式 `{code, message, data}`
- 非法参数返回 400，场景不存在返回 404

---

### FR-02：压测执行管理

**描述**：用户可以启动、停止、查询压测执行（Execution），执行是场景的一次运行实例。

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-02-1 | 基于场景 ID 创建并启动执行，系统自动计算 users_per_worker | P0 |
| FR-02-2 | 停止正在进行的执行 | P0 |
| FR-02-3 | 查询执行列表（含状态过滤），分页 | P0 |
| FR-02-4 | 查询执行详情（包含实时/历史指标） | P0 |
| FR-02-5 | 执行状态机：pending → running → completed/failed/stopped | P0 |
| FR-02-6 | 执行数据持久化到数据库；指标时序数据存入时序存储 | P0 |
| FR-02-7 | 执行结果报告生成（总量 QPS、RT 分布、错误率） | P1 |

---

### FR-03：Worker 管理与任务分发

**描述**：系统管理压测 Worker 节点的注册、健康检测，并将任务精确分发给指定数量的 Worker。

**核心设计（修复 PoC 广播缺陷）**：

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-03-1 | Worker 启动时向 Master 注册，定期发送心跳（10s） | P0 |
| FR-03-2 | Master 超过 30s 未收到心跳则标记 Worker 为 offline | P0 |
| FR-03-3 | 任务分发采用**点对点**机制（每个 Worker 一个专属 Queue/Channel），而非广播 | P0 |
| FR-03-4 | 分发任务时从 idle Worker 池中选取 N 个，N = scenario.workers | P0 |
| FR-03-5 | 若可用 Worker 数不足 N，返回错误，执行不启动 | P0 |
| FR-03-6 | Worker 状态查询（idle/running/offline） | P0 |
| FR-03-7 | 支持通过环境变量配置 WORKER_ID，避免 hostname 冲突 | P0 |

---

### FR-04：实时指标采集与聚合

**描述**：Worker 实时采集 Gatling 执行指标，Master 聚合多 Worker 指标后存储并推送前端。

**核心设计（修复 PoC 指标缺陷）**：

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-04-1 | Worker 每秒解析 simulation.log 新增行，提取请求记录 | P0 |
| FR-04-2 | RPS 计算使用**滑动窗口**（最近 5s 内的请求数 / 5），而非全程累计均值 | P0 |
| FR-04-3 | 百分位数（P50/P90/P95/P99）基于该 Worker 本轮采集周期内的原始 RT 样本计算 | P0 |
| FR-04-4 | Master 聚合：RPS 求和；错误率 = 全局错误数/全局请求数；RT 百分位数使用加权合并算法（T-Digest 或近似分位数） | P0 |
| FR-04-5 | Active Users 统计：解析 simulation.log 中 USER 记录的 start/end 事件 | P1 |
| FR-04-6 | 指标时序数据以 1s 粒度持久化（可选：InfluxDB / 内嵌 SQLite 时序表） | P1 |
| FR-04-7 | 内存保护：Worker 端 all_rts 使用固定大小环形缓冲区（最多保留最近 10 万条） | P0 |

---

### FR-05：WebSocket 实时推送

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-05-1 | 提供 WebSocket 端点 `/ws/executions/{id}/metrics` | P0 |
| FR-05-2 | Master 每秒将最新聚合指标推送到订阅该执行的所有前端连接 | P0 |
| FR-05-3 | 执行结束后自动断开 WebSocket 连接并发送 `done` 信令 | P0 |

---

### FR-06：Gatling 脚本生成

**描述**：根据场景配置动态生成 Gatling Java DSL 仿真代码。

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-06-1 | 支持 GET/POST/PUT/DELETE/PATCH 五种方法 | P0 |
| FR-06-2 | 支持自定义请求头 | P0 |
| FR-06-3 | 支持请求体（任意 Content-Type） | P0 |
| FR-06-4 | URL 和 body 严格转义，防止 Java 代码注入 | P0 |
| FR-06-5 | 使用 Gatling CLI 参数直接指定 simulation class，不依赖交互式 stdin hack | P0 |
| FR-06-6 | 断言：失败率超过 50% 时 Gatling 返回非 0 退出码 | P0 |

---

### FR-07：压测报告

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-07-1 | 执行详情页展示：总请求数、总错误数、最终 QPS、P50/P90/P95/P99 | P0 |
| FR-07-2 | 时序图：RPS 曲线、RT 曲线（P50/P90）、错误率曲线 | P1 |
| FR-07-3 | 多次执行对比报告 | P2 |
| FR-07-4 | 报告导出（CSV/JSON） | P2 |

---

### FR-08：安全管控

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-08-1 | CORS 白名单配置（不允许 allow_origins=*） | P0 |
| FR-08-2 | 全局最大并发数上限（默认 100000，可配置） | P0 |
| FR-08-3 | 执行安全熔断：错误率 > 阈值（默认 80%）自动停止执行 | P1 |
| FR-08-4 | Redis Key 统一设置 TTL（场景永久，执行记录 7 天，Worker 心跳 60s） | P0 |

---

### FR-09：全链路能力（Phase 2，部分需求）

| ID | 需求描述 | 优先级 |
|:---|:---------|:------:|
| FR-09-1 | 流量染色：生成脚本自动在请求头注入 `X-LoadForge-Test: true` | P1 |
| FR-09-2 | 影子库路由规则配置 UI（数据源 URL、映射关系） | P2 |
| FR-09-3 | Java Agent 自动注入流量标记（基于 ByteBuddy/Instrumentation） | P2 |

---

## 三、非功能需求

### NFR-01：性能

| 需求 | 指标 |
|:-----|:-----|
| Master API 响应时延 | P99 < 500ms（正常负载下） |
| 指标聚合延迟 | Worker 上报到前端展示 < 3s |
| 单 Worker 最大并发 | 支持 10000 并发用户（Gatling JVM 配置优化后） |
| 集群最大并发 | 10 Worker × 10000 = 100000 并发 |

### NFR-02：可用性

| 需求 | 指标 |
|:-----|:-----|
| Master 可用性 | 99.9%（有 Redis 高可用时） |
| Worker 故障不影响 Master | Worker 崩溃只导致本节点执行失败，不传播 |
| 执行记录不丢失 | 执行结果持久化到 MySQL，Redis 故障不导致数据丢失 |

### NFR-03：安全

| 需求 | 描述 |
|:-----|:-----|
| 无硬编码密钥 | 所有密钥通过环境变量注入 |
| 输入校验 | 所有 API 入参通过 Bean Validation 校验 |
| SQL 注入防护 | 使用 MyBatis/JPA 参数化查询 |

### NFR-04：可观测性

| 需求 | 描述 |
|:-----|:-----|
| 结构化日志 | 使用 SLF4J + Logback，JSON 格式输出 |
| 健康检查端点 | `/actuator/health` |
| 指标暴露 | `/actuator/prometheus`（Micrometer 集成） |

### NFR-05：可测试性

| 需求 | 指标 |
|:-----|:-----|
| 单元测试覆盖率 | ≥ 80% |
| 集成测试 | 所有 REST API 端点有对应集成测试 |
| 测试数据隔离 | 使用内嵌 H2 + 嵌入式 Redis 运行测试 |

---

## 四、接口规范

### 统一响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

错误码约定：
- `0`：成功
- `400xx`：客户端参数错误
- `404xx`：资源不存在
- `500xx`：服务器内部错误

### 分页响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [...],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

---

## 五、数据模型

### Scenario（场景）

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| id | UUID | 主键 |
| name | String(100) | 场景名称，非空 |
| description | String(500) | 描述 |
| target_url | String(2048) | 目标 URL |
| method | Enum | GET/POST/PUT/DELETE/PATCH |
| headers | JSON | 自定义请求头 |
| body | TEXT | 请求体 |
| concurrent_users | int | 并发用户数，1-100000 |
| ramp_up_duration | int | Ramp-up 时长（秒） |
| sustained_duration | int | 持续压测时长（秒） |
| workers | int | 使用 Worker 数量 |
| tags | JSON | 标签列表 |
| created_at | DateTime | 创建时间 |
| updated_at | DateTime | 更新时间 |

### Execution（执行）

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| id | UUID | 主键 |
| scenario_id | UUID | 关联场景 |
| status | Enum | pending/running/completed/failed/stopped |
| workers | int | 实际使用的 Worker 数量 |
| started_at | DateTime | 启动时间 |
| ended_at | DateTime | 结束时间 |
| total_requests | long | 总请求数 |
| total_errors | long | 总错误数 |
| mean_rt | double | 平均响应时间（ms） |
| p50_rt | double | P50 响应时间（ms） |
| p90_rt | double | P90 响应时间（ms） |
| p95_rt | double | P95 响应时间（ms） |
| p99_rt | double | P99 响应时间（ms） |
| max_rt | double | 最大响应时间（ms） |
| rps | double | 最终 RPS |
| error_rate | double | 错误率（0-1） |

### MetricPoint（时序指标点）

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| execution_id | UUID | 关联执行 |
| timestamp | long | Unix 时间戳（秒） |
| rps | double | 当前 RPS |
| mean_rt | double | 当前平均 RT |
| p50_rt | double | 当前 P50 |
| p90_rt | double | 当前 P90 |
| p99_rt | double | 当前 P99 |
| error_rate | double | 当前错误率 |
| active_users | int | 当前活跃用户数 |
| total_requests | long | 累计请求数 |
| total_errors | long | 累计错误数 |
