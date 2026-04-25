# Task List — LoadForge Spring Boot 实现计划

> 基于 FIP.md 的任务拆解，按优先级和依赖顺序排列
>
> 日期：2026-04-25

---

## 任务状态说明

- `[ ]` 待开始
- `[x]` 已完成
- `[-]` 进行中

---

## Phase 0：基础设施与项目搭建

> 前置任务，其他所有任务依赖此阶段完成

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-001 | 创建 Maven 多模块项目结构（loadforge-api / loadforge-service / loadforge-infrastructure / loadforge-common） | 2h | — |
| T-002 | 配置 Spring Boot 3.2 + Java 21 POM（依赖：Web, WebSocket, MyBatis-Plus, Redis, Validation, Actuator, SpringDoc） | 1h | T-001 |
| T-003 | 编写 application.yml（数据库、Redis、WebSocket CORS、自定义配置）；支持 .env 注入 | 1h | T-001 |
| T-004 | 编写数据库 Migration 脚本（V1__init_schema.sql），创建 scenario / execution / metric_point 三张表 | 1h | T-001 |
| T-005 | 更新 docker-compose.yml，新增 MySQL 服务；保留 Redis、Worker、Frontend 服务；新增 Spring Boot master 服务（替换 Python master） | 2h | T-001 |
| T-006 | 配置全局异常处理器（GlobalExceptionHandler），统一 ApiResponse 格式 | 1h | T-002 |
| T-007 | 配置 Logback JSON 日志格式 | 0.5h | T-002 |

**Phase 0 合计：约 8.5h**

---

## Phase 1：场景管理（FR-01）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-101 | 编写 Scenario 实体类（含 Bean Validation 注解） | 1h | T-004 |
| T-102 | 编写 ScenarioMapper 接口 + ScenarioMapper.xml（CRUD + 按名称/标签分页查询） | 2h | T-101 |
| T-103 | 编写 ScenarioService：创建、查询、更新、删除（含业务校验：正在执行的场景不可删） | 2h | T-102 |
| T-104 | 编写 ScenarioController：5 个端点，参数校验，统一响应 | 1.5h | T-103 |
| T-105 | 编写 ScenarioService 单元测试（Mock Mapper，覆盖正常路径 + 异常路径） | 2h | T-103 |
| T-106 | 编写 ScenarioController 集成测试（Testcontainers MySQL，测试全部 5 个端点） | 2h | T-104 |

**Phase 1 合计：约 10.5h**

---

## Phase 2：Worker 管理（FR-03）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-201 | 设计 WorkerInfo Redis 数据结构，编写 WorkerManagerService（注册、注销、查询、选取 idle Worker） | 2h | T-003 |
| T-202 | 编写 WorkerHealthCheckScheduler（每 15s 扫描，超 30s 未心跳标记 offline） | 1h | T-201 |
| T-203 | 编写 WorkerQueuePublisher（向 loadforge:worker:queue:{id} LPUSH 任务命令） | 1h | T-201 |
| T-204 | 编写 SystemController：GET /api/v1/system/workers | 0.5h | T-201 |
| T-205 | **修复 Worker Python 端**：将 pubsub 改为 BRPOP 专属队列监听 | 2h | — |
| T-206 | **修复 Worker Python 端**：Gatling 非交互式启动（移除 stdin hack，使用 --simulation 参数） | 1h | T-205 |
| T-207 | 编写 WorkerManagerService 单元测试 | 1.5h | T-201 |

**Phase 2 合计：约 9h**

---

## Phase 3：执行管理与任务分发（FR-02）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-301 | 编写 Execution 实体类、ExecutionStatus 枚举 | 0.5h | T-004 |
| T-302 | 编写 ExecutionMapper 接口 + XML（insert, updateStatus, updateMetrics, 分页查询） | 2h | T-301 |
| T-303 | 编写 GatlingScriptGenerator（Java 实现，替换 Python gatling_gen.py；严格转义防注入） | 2h | T-301 |
| T-304 | 编写 ExecutionService.startExecution()（选 Worker → 生成脚本 → 存 Redis → 点对点分发） | 3h | T-201, T-203, T-303, T-302 |
| T-305 | 编写 ExecutionService.stopExecution()（发送 stop 命令 → 更新状态） | 1h | T-304 |
| T-306 | 编写 ExecutionController：5 个端点 | 1.5h | T-304, T-305 |
| T-307 | 编写 ExecutionService 单元测试（Mock 所有外部依赖） | 3h | T-304 |
| T-308 | 编写 ExecutionController 集成测试 | 2h | T-306 |

**Phase 3 合计：约 15h**

---

## Phase 4：实时指标采集与聚合（FR-04）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-401 | 编写 MetricPoint 实体类、MetricPointMapper | 1h | T-004 |
| T-402 | 编写 RedisMetricsListener（订阅 loadforge:metrics，更新内存中的 workerMetricsStore） | 2h | T-003 |
| T-403 | 编写 MetricsAggregatorService（每秒聚合：RPS 求和、RT 加权均值、P90/P99 取最大值、错误率计算） | 3h | T-402, T-401 |
| T-404 | 实现批量写入 MetricPoint（每 5s 批次 INSERT，减少 MySQL 写压力） | 1.5h | T-403 |
| T-405 | **修复 Worker Python 端**：RPS 改为滑动窗口计算（SlidingWindowCounter） | 1h | — |
| T-406 | **修复 Worker Python 端**：all_rts 改为 deque(maxlen=100_000) 防内存泄漏 | 0.5h | — |
| T-407 | 编写 MetricsAggregatorService 单元测试（模拟多 Worker 数据聚合正确性） | 2h | T-403 |
| T-408 | 执行历史指标查询接口：GET /api/v1/executions/{id}/metrics（返回时序数据数组） | 1h | T-401 |

**Phase 4 合计：约 12h**

---

## Phase 5：WebSocket 实时推送（FR-05）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-501 | 配置 STOMP WebSocket（WebSocketConfig，允许 CORS 白名单） | 1h | T-003 |
| T-502 | 在 MetricsAggregatorService 中集成 SimpMessagingTemplate，推送到 /topic/executions/{id}/metrics | 1h | T-403, T-501 |
| T-503 | 执行结束时发送 done 信令并清理 WebSocket 订阅 | 1h | T-502 |
| T-504 | 前端对接：将 Executions 页面的轮询改为 WebSocket 订阅（SockJS + @stomp/stompjs） | 3h | T-502 |
| T-505 | 端到端测试：启动完整 Docker Compose，验证指标从 Worker → Master → 前端全链路 | 2h | T-504 |

**Phase 5 合计：约 8h**

---

## Phase 6：安全加固（FR-08）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-601 | 配置 CORS 白名单（从 application.yml 读取，替换 allow_origins=*） | 0.5h | T-003 |
| T-602 | Redis Key TTL 统一管理：Worker Key 60s，Execution Key 7天，Task Key 1天 | 1h | T-003 |
| T-603 | 全局并发用户数上限校验（ScenarioService 中校验 concurrent_users ≤ 100000） | 0.5h | T-103 |
| T-604 | GatlingScriptGenerator 输入校验：URL 白名单正则、请求头 Key/Value 字符集限制 | 1h | T-303 |
| T-605 | 安全熔断（可选 P1）：MetricsAggregatorService 检测到 error_rate > 0.8 时自动调用 stopExecution | 2h | T-403 |

**Phase 6 合计：约 5h**

---

## Phase 7：观测性（NFR-04）

| # | 任务 | 预估工时 | 依赖 |
|:-:|:-----|:--------:|:-----|
| T-701 | 配置 Micrometer + Prometheus 端点 | 0.5h | T-002 |
| T-702 | 添加自定义指标：active_executions（当前运行中的执行数）、worker_count（在线 Worker 数） | 1h | T-701 |
| T-703 | 配置 Spring Boot Actuator 健康检查（包含 Redis 和 MySQL 连通性） | 0.5h | T-002 |

**Phase 7 合计：约 2h**

---

## 全局任务依赖图

```
T-001 → T-002 → T-006
              → T-003 → T-004 → T-101 → T-102 → T-103 → T-104
                              → T-301 → T-302
                              → T-401 → T-402 → T-403 → T-404
                      → T-201 → T-202
                              → T-203
                              → T-204
T-205 → T-206 (Worker 端，独立)
T-405 → T-406 (Worker 端，独立)
T-303 ↘
T-304 ← T-201, T-203, T-302
T-304 → T-305 → T-306
T-402, T-401 → T-403 → T-502 → T-503 → T-504 → T-505
T-501 → T-502
```

---

## 工时汇总

| Phase | 内容 | 预估工时 |
|:------|:-----|:--------:|
| Phase 0 | 项目搭建 | 8.5h |
| Phase 1 | 场景管理 | 10.5h |
| Phase 2 | Worker 管理 | 9h |
| Phase 3 | 执行管理 | 15h |
| Phase 4 | 指标采集聚合 | 12h |
| Phase 5 | WebSocket 推送 | 8h |
| Phase 6 | 安全加固 | 5h |
| Phase 7 | 观测性 | 2h |
| **合计** | | **70h（约 9 个工作日）** |

---

## 并行执行建议

以下任务可并行：

- **Worker 端修复**（T-205、T-206、T-405、T-406）可与 Master 开发同步进行，互不阻塞
- Phase 1（场景管理）与 Phase 2（Worker 管理）可并行开发
- Phase 6（安全加固）中各任务互相独立

---

## 验收检查清单

完成所有任务后，逐项验收：

### 功能验收

- [ ] 创建场景 → 启动执行 → 前端实时看到 QPS/RT 曲线更新
- [ ] 多 Worker 场景：启动 3 个 Worker，创建 workers=3 的执行，验证 3 个 Worker 都参与压测
- [ ] 停止执行：点击停止后 Gatling 进程在 10s 内终止，状态变为 stopped
- [ ] 执行完成后：历史指标时序数据可查询，RPS/RT 曲线完整
- [ ] 并发用户超过 100000 时创建场景失败，返回 400
- [ ] Worker 断开后 30s 内 Master 将其标记为 offline，不再分配新任务

### 质量验收

- [ ] 单元测试覆盖率 ≥ 80%（`mvn test jacoco:report` 验证）
- [ ] 所有 REST API 集成测试通过
- [ ] `/actuator/health` 返回 UP
- [ ] 压测 1 分钟后 Worker 内存使用稳定，无持续增长
- [ ] RPS 指标在压测过程中实时反映当前吞吐量（不是累计均值）
