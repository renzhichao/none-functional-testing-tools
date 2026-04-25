# FIP（Feature Implementation Plan）— LoadForge Spring Boot 重写

> 技术实现方案文档
>
> 日期：2026-04-25

---

## 一、技术选型

### 1.1 后端技术栈

| 层级 | 技术选型 | 选型理由 |
|:-----|:---------|:---------|
| 框架 | Spring Boot 3.2 | 企业标准；WebSocket、Actuator、Validation 开箱即用 |
| 语言 | Java 21 | LTS 版本；Virtual Threads 降低 WebSocket 并发成本 |
| 数据库 | MySQL 8.0 | 场景/执行记录持久化 |
| ORM | MyBatis-Plus | SQL 透明、批量操作性能好 |
| 缓存/消息 | Redis 7 | Worker 注册、任务分发（点对点 List Queue）、实时指标 Pub/Sub |
| 连接池 | HikariCP（默认） | — |
| API 文档 | SpringDoc（OpenAPI 3） | — |
| 测试 | JUnit 5 + Mockito + Testcontainers | 集成测试用真实 MySQL/Redis 容器 |
| 日志 | SLF4J + Logback（JSON 格式） | — |
| 指标 | Micrometer + Prometheus | — |

### 1.2 Worker 技术栈

Worker 保持 Python，但修复所有已知缺陷：

| 技术 | 版本 | 说明 |
|:-----|:-----|:-----|
| Python | 3.11 | — |
| redis-py | 5.x | 异步客户端 |
| Gatling | 3.10 | 压测引擎 |

### 1.3 基础设施

与现有 PoC 保持一致（Docker Compose），新增 MySQL 容器。

---

## 二、模块划分

```
loadforge-master/                    ← Spring Boot 主模块
├── loadforge-api/                   ← REST API + WebSocket 层
├── loadforge-service/               ← 业务逻辑层
├── loadforge-infrastructure/        ← Redis、MySQL 适配层
└── loadforge-common/                ← 共享模型、工具类

power-gatling/worker/               ← Python Worker（保留并修复）
```

---

## 三、核心设计决策

### 3.1 任务分发重设计（修复广播缺陷）

**现状问题**：PoC 使用 Redis Pub/Sub 广播，所有 Worker 都收到命令并执行。

**新设计**：

```
Master 分发逻辑：
1. 从 Redis 查询所有 idle Worker（心跳 < 30s）
2. 选取前 N 个 Worker（N = scenario.workers）
3. 对每个 Worker，向其专属队列 loadforge:worker:queue:{worker_id} LPUSH 任务
4. Worker 阻塞监听自己的专属队列（BRPOP），有消息才执行

Worker 监听逻辑：
- BRPOP loadforge:worker:queue:{worker_id} 0  （永久阻塞等待）
- 收到任务后启动 Gatling，更新状态为 running
- 任务完成后更新状态为 idle，继续 BRPOP
```

**优势**：
- 精确控制哪些 Worker 执行任务
- 天然支持 Worker 级别任务去重（一次只能处理一个队列消息）
- 可扩展为优先级队列

### 3.2 实时指标流设计

```
Worker（Python）
  → 每秒计算滑动窗口 RPS 和 RT 百分位
  → PUBLISH loadforge:metrics {execution_id, worker_id, ...}

Master（Spring Boot）
  → Redis Pub/Sub Listener 订阅 loadforge:metrics
  → 接收到消息 → 更新内存中的 WorkerMetricsStore（Map<workerId, MetricPoint>）
  → 每秒触发聚合：RPS 求和，RT 使用 T-Digest 近似百分位
  → 持久化到 MetricPoint 表（每秒一行）
  → WebSocket 推送到订阅该执行的前端连接
```

### 3.3 WebSocket 设计

```
端点：/ws/executions/{executionId}
协议：STOMP over WebSocket（Spring WebSocket + SockJS fallback）

订阅路径：/topic/executions/{executionId}/metrics
服务端推送：每秒广播 MetricPoint JSON 到该 topic
执行结束：推送 {type: "done", final: MetricPoint} 后关闭
```

### 3.4 数据库 Schema

```sql
-- 场景表
CREATE TABLE scenario (
    id          CHAR(36)     PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    description VARCHAR(500),
    target_url  VARCHAR(2048) NOT NULL,
    method      VARCHAR(10)  NOT NULL DEFAULT 'GET',
    headers     JSON,
    body        MEDIUMTEXT,
    concurrent_users INT     NOT NULL DEFAULT 100,
    ramp_up_duration INT     NOT NULL DEFAULT 10,
    sustained_duration INT  NOT NULL DEFAULT 60,
    workers     INT          NOT NULL DEFAULT 1,
    tags        JSON,
    created_at  DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at  DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    INDEX idx_created_at (created_at)
);

-- 执行记录表
CREATE TABLE execution (
    id              CHAR(36)     PRIMARY KEY,
    scenario_id     CHAR(36)     NOT NULL,
    status          VARCHAR(20)  NOT NULL DEFAULT 'pending',
    workers         INT          NOT NULL DEFAULT 1,
    started_at      DATETIME(3),
    ended_at        DATETIME(3),
    total_requests  BIGINT       NOT NULL DEFAULT 0,
    total_errors    BIGINT       NOT NULL DEFAULT 0,
    mean_rt         DOUBLE       NOT NULL DEFAULT 0,
    p50_rt          DOUBLE       NOT NULL DEFAULT 0,
    p90_rt          DOUBLE       NOT NULL DEFAULT 0,
    p95_rt          DOUBLE       NOT NULL DEFAULT 0,
    p99_rt          DOUBLE       NOT NULL DEFAULT 0,
    max_rt          DOUBLE       NOT NULL DEFAULT 0,
    rps             DOUBLE       NOT NULL DEFAULT 0,
    error_rate      DOUBLE       NOT NULL DEFAULT 0,
    created_at      DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    INDEX idx_scenario_id (scenario_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
);

-- 指标时序表（按 execution_id 分区）
CREATE TABLE metric_point (
    id              BIGINT       AUTO_INCREMENT PRIMARY KEY,
    execution_id    CHAR(36)     NOT NULL,
    ts              BIGINT       NOT NULL COMMENT 'Unix timestamp (秒)',
    rps             DOUBLE       NOT NULL DEFAULT 0,
    mean_rt         DOUBLE       NOT NULL DEFAULT 0,
    p50_rt          DOUBLE       NOT NULL DEFAULT 0,
    p90_rt          DOUBLE       NOT NULL DEFAULT 0,
    p99_rt          DOUBLE       NOT NULL DEFAULT 0,
    error_rate      DOUBLE       NOT NULL DEFAULT 0,
    active_users    INT          NOT NULL DEFAULT 0,
    total_requests  BIGINT       NOT NULL DEFAULT 0,
    total_errors    BIGINT       NOT NULL DEFAULT 0,
    INDEX idx_execution_ts (execution_id, ts)
);
```

### 3.5 Redis Key 规范（含 TTL）

| Key 模式 | TTL | 说明 |
|:---------|:-----|:-----|
| `loadforge:workers:{worker_id}` | 60s（Worker 每 10s 续期） | Worker 注册信息 |
| `loadforge:worker:queue:{worker_id}` | 无 TTL（由业务控制） | Worker 专属任务队列 |
| `loadforge:executions:{id}` | 7天 | 执行实时状态缓存 |
| `loadforge:task:{execution_id}` | 1天 | 任务配置 |
| `loadforge:simulation:{execution_id}` | 1天 | 生成的 Gatling 代码 |

### 3.6 RPS 滑动窗口算法（Worker 端修复）

```python
from collections import deque
import time

class SlidingWindowCounter:
    def __init__(self, window_secs=5):
        self.window = window_secs
        self.timestamps = deque()  # 存储每次请求的时间戳

    def record(self):
        now = time.time()
        self.timestamps.append(now)
        # 清除窗口外的记录
        cutoff = now - self.window
        while self.timestamps and self.timestamps[0] < cutoff:
            self.timestamps.popleft()

    def rps(self):
        now = time.time()
        cutoff = now - self.window
        while self.timestamps and self.timestamps[0] < cutoff:
            self.timestamps.popleft()
        return len(self.timestamps) / self.window
```

### 3.7 百分位数聚合方案

Worker 端：使用 HdrHistogram（Python 版 `hdrh`）记录 RT 分布。每次上报时携带 compressed histogram 数据而非原始列表，解决内存泄漏问题。

Master 端：从各 Worker 的 compressed histogram 合并后重新计算百分位，结果精确。

备选：若引入 HdrHistogram 依赖复杂，Worker 端改为上报固定大小的随机采样列表（最近 1000 条），Master 合并后排序取百分位（近似值，误差在 2% 以内）。

---

## 四、API 设计

### 4.1 场景管理

```
POST   /api/v1/scenarios          创建场景
GET    /api/v1/scenarios          查询场景列表（?page=1&size=20&name=&tag=）
GET    /api/v1/scenarios/{id}     查询场景详情
PUT    /api/v1/scenarios/{id}     更新场景
DELETE /api/v1/scenarios/{id}     删除场景
```

### 4.2 执行管理

```
POST   /api/v1/executions               启动执行（body: {scenarioId}）
POST   /api/v1/executions/{id}/stop     停止执行
GET    /api/v1/executions               查询执行列表（?status=&scenarioId=&page=&size=）
GET    /api/v1/executions/{id}          查询执行详情
GET    /api/v1/executions/{id}/metrics  查询执行历史指标（时序数据）
```

### 4.3 系统管理

```
GET    /api/v1/system/workers     查询所有 Worker 状态
GET    /api/health                健康检查
```

### 4.4 WebSocket

```
WS  /ws                                           WebSocket 连接端点
订阅: /topic/executions/{id}/metrics              订阅执行实时指标
发布: /app/executions/{id}/subscribe             订阅命令（可选）
```

---

## 五、项目结构

```
loadforge-master/
├── pom.xml
├── src/main/java/com/loadforge/
│   ├── LoadForgeApplication.java
│   ├── api/
│   │   ├── controller/
│   │   │   ├── ScenarioController.java
│   │   │   ├── ExecutionController.java
│   │   │   └── SystemController.java
│   │   └── websocket/
│   │       └── MetricsWebSocketHandler.java
│   ├── service/
│   │   ├── ScenarioService.java
│   │   ├── ExecutionService.java
│   │   ├── WorkerManagerService.java
│   │   ├── MetricsAggregatorService.java
│   │   └── GatlingScriptGenerator.java
│   ├── infrastructure/
│   │   ├── redis/
│   │   │   ├── RedisConfig.java
│   │   │   ├── RedisMetricsListener.java
│   │   │   └── WorkerQueuePublisher.java
│   │   ├── persistence/
│   │   │   ├── ScenarioMapper.java
│   │   │   ├── ExecutionMapper.java
│   │   │   └── MetricPointMapper.java
│   │   └── scheduler/
│   │       └── WorkerHealthCheckScheduler.java
│   ├── model/
│   │   ├── entity/
│   │   │   ├── Scenario.java
│   │   │   ├── Execution.java
│   │   │   └── MetricPoint.java
│   │   ├── dto/
│   │   │   ├── ScenarioCreateRequest.java
│   │   │   ├── ExecutionStartRequest.java
│   │   │   └── MetricPointDTO.java
│   │   └── enums/
│   │       ├── ExecutionStatus.java
│   │       └── HttpMethod.java
│   └── common/
│       ├── ApiResponse.java
│       ├── GlobalExceptionHandler.java
│       └── PageResult.java
└── src/main/resources/
    ├── application.yml
    ├── mapper/
    │   ├── ScenarioMapper.xml
    │   ├── ExecutionMapper.xml
    │   └── MetricPointMapper.xml
    └── db/migration/
        └── V1__init_schema.sql
```

---

## 六、关键实现要点

### 6.1 ExecutionService.startExecution()

```java
@Transactional
public Execution startExecution(String scenarioId) {
    Scenario scenario = scenarioMapper.selectById(scenarioId);
    if (scenario == null) throw new NotFoundException("Scenario not found");

    // 1. 选取 N 个空闲 Worker
    List<String> idleWorkers = workerManagerService.selectIdleWorkers(scenario.getWorkers());
    if (idleWorkers.size() < scenario.getWorkers()) {
        throw new BusinessException("可用 Worker 不足，需要 " + scenario.getWorkers() + " 个，当前空闲 " + idleWorkers.size() + " 个");
    }

    // 2. 创建 Execution 记录
    Execution execution = Execution.create(scenario);
    executionMapper.insert(execution);

    // 3. 生成 Gatling 脚本
    String simCode = gatlingScriptGenerator.generate(execution.getId(), scenario);
    redisTemplate.opsForValue().set("loadforge:simulation:" + execution.getId(), simCode, 1, TimeUnit.DAYS);

    // 4. 构建任务配置
    TaskConfig task = TaskConfig.from(execution, scenario);
    String taskKey = "loadforge:task:" + execution.getId();
    redisTemplate.opsForValue().set(taskKey, task, 1, TimeUnit.DAYS);

    // 5. 点对点分发到每个 Worker 的专属队列
    for (String workerId : idleWorkers) {
        StartCommand cmd = new StartCommand(execution.getId(), taskKey);
        workerQueuePublisher.push(workerId, cmd);
    }

    return execution;
}
```

### 6.2 WorkerHealthCheckScheduler

```java
@Scheduled(fixedRate = 15000)  // 每 15s 检查一次
public void checkWorkerHealth() {
    List<WorkerInfo> allWorkers = workerManagerService.getAllWorkers();
    long now = System.currentTimeMillis();
    for (WorkerInfo worker : allWorkers) {
        long lastHeartbeat = worker.getLastHeartbeatMillis();
        if (now - lastHeartbeat > 30_000) {
            // 超过 30s 未心跳，标记为 offline
            worker.setStatus("offline");
            workerManagerService.updateWorker(worker);
            log.warn("Worker {} marked offline, last heartbeat {}s ago",
                worker.getWorkerId(), (now - lastHeartbeat) / 1000);
        }
    }
}
```

### 6.3 MetricsAggregatorService（聚合逻辑）

```java
// 每秒触发
@Scheduled(fixedRate = 1000)
public void aggregateAndPush() {
    for (String executionId : activeExecutions.keySet()) {
        Map<String, MetricPoint> workerMetrics = workerMetricsStore.get(executionId);
        if (workerMetrics == null || workerMetrics.isEmpty()) continue;

        MetricPoint aggregated = aggregate(workerMetrics.values());
        aggregated.setExecutionId(executionId);
        aggregated.setTs(Instant.now().getEpochSecond());

        // 持久化时序数据
        metricPointMapper.insert(aggregated);

        // 更新 Execution 汇总字段
        executionMapper.updateMetrics(executionId, aggregated);

        // WebSocket 推送
        messagingTemplate.convertAndSend("/topic/executions/" + executionId + "/metrics", aggregated);
    }
}

private MetricPoint aggregate(Collection<MetricPoint> points) {
    long totalRequests = points.stream().mapToLong(MetricPoint::getTotalRequests).sum();
    long totalErrors   = points.stream().mapToLong(MetricPoint::getTotalErrors).sum();
    double rps         = points.stream().mapToDouble(MetricPoint::getRps).sum();
    // RT 加权平均（以请求数为权重）
    double meanRt = totalRequests == 0 ? 0 :
        points.stream().mapToDouble(p -> p.getMeanRt() * p.getTotalRequests()).sum() / totalRequests;
    // P90 取最大值（保守估计，实际应使用合并 histogram）
    double p90Rt = points.stream().mapToDouble(MetricPoint::getP90Rt).max().orElse(0);
    double p99Rt = points.stream().mapToDouble(MetricPoint::getP99Rt).max().orElse(0);

    return MetricPoint.builder()
        .totalRequests(totalRequests).totalErrors(totalErrors)
        .rps(rps).meanRt(meanRt).p90Rt(p90Rt).p99Rt(p99Rt)
        .errorRate(totalRequests == 0 ? 0 : (double) totalErrors / totalRequests)
        .build();
}
```

---

## 七、Worker 端修复方案（Python）

### 7.1 点对点任务接收

```python
# 替换原来的 pubsub.subscribe 方式
def listen_for_commands():
    queue_key = f"loadforge:worker:queue:{WORKER_ID}"
    logger.info(f"Listening on queue: {queue_key}")
    while running:
        # BRPOP 阻塞等待，timeout=5s 方便退出
        result = r.brpop(queue_key, timeout=5)
        if result:
            _, data = result
            handle_command(json.loads(data))
```

### 7.2 RPS 滑动窗口

见 3.6 节 SlidingWindowCounter 实现，替换 MetricsCollector 中的 RPS 计算逻辑。

### 7.3 内存保护（环形缓冲）

```python
from collections import deque
self.all_rts = deque(maxlen=100_000)  # 最多保留 10 万条
```

### 7.4 Gatling 非交互式启动

```python
cmd = [
    os.path.join(GATLING_HOME, "bin", "gatling.sh"),
    "--run-mode", "local",
    "--simulation", f"loadforge.{class_name}",
    "--results-folder", results_subdir,
]
proc = subprocess.Popen(cmd, env=env, cwd=GATLING_HOME)
# 不再写 stdin
```

---

## 八、配置文件（application.yml）

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:3306/loadforge?useSSL=false&serverTimezone=UTC}
    username: ${DB_USERNAME:loadforge}
    password: ${DB_PASSWORD:loadforge}
    driver-class-name: com.mysql.cj.jdbc.Driver

  data:
    redis:
      url: ${REDIS_URL:redis://localhost:6379}

  websocket:
    allowed-origins: ${CORS_ORIGINS:http://localhost:3000}

mybatis-plus:
  mapper-locations: classpath*:mapper/*.xml
  type-aliases-package: com.loadforge.model.entity
  global-config:
    db-config:
      logic-delete-field: deleted

loadforge:
  worker:
    heartbeat-timeout-seconds: 30
  execution:
    max-concurrent-users: 100000
    error-rate-breaker-threshold: 0.8

management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,info
  metrics:
    export:
      prometheus:
        enabled: true
```

---

## 九、风险与缓解措施

| 风险 | 影响 | 缓解措施 |
|:-----|:-----|:---------|
| Gatling JVM 内存 OOM | 高并发时 Worker 崩溃 | 为 Gatling JVM 设置 -Xmx 上限；配置 ulimit |
| Redis 单点故障 | Master 无法分发任务 | 部署 Redis Sentinel 或 Cluster；Master 实现降级逻辑 |
| Worker 任务执行中崩溃 | 执行状态卡在 running | Master 监听 Worker offline 事件，自动将相关执行置为 failed |
| MySQL 时序表写入压力 | 大量并发执行时 metric_point 写入瓶颈 | 批量写入（每 5s 批次）；按 execution_id 分区 |
| Gatling 版本升级导致 simulation.log 格式变化 | MetricsCollector 解析失败 | 日志解析层单独抽象，版本适配隔离 |
