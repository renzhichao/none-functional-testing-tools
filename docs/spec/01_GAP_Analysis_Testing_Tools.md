# Baseline & GAP Analysis - Testing Tools

**Document ID**: GAP_TESTING_TOOLS
**Issue**: Internal backlog - Testing Tools baseline alignment and productization
**Created**: 2026-04-25
**Branch**: feature_csha
**Status**: Analysis Phase
**Reviewers**: Platform Architect, Load Testing Backend Owner, Frontend Owner
**Required Approvals**: Minimum 2 reviewers must approve before execution moves to delivery
**Dependencies**:
- `README.md`
- `power-gatling/README.md`
- `docs/stress_testing/product_solution.md`
- `docs/precision_testing/product_solution.md`
- `docs/chaos_testing/product_solution.md`

---

## Executive Summary

### Current Baseline Status: 🟡 **Partially Ready, Productization Gap Still Large**

- **产品战略与方案文档**: 85% - 三大非功能测试方向已经有清晰产品说明
- **全链路压测 PoC**: 75% - `power-gatling` 已具备可运行的演示闭环
- **控制面 API 与前端**: 70% - 场景管理、执行、报告、系统状态均已落地
- **运行可靠性与安全性**: 35% - 缺少鉴权、租户隔离、持久化策略和发布控制
- **统一平台能力**: 20% - 精准测试与混沌测试只有方案文档，没有统一实现骨架

### Key Findings

1. ✅ **产品方向清晰**: 根目录 `README.md` 已定义精准测试、混沌测试、全链路压测三条产品线。
2. ✅ **压测核心链路可运行**: `power-gatling/docker-compose.yml` 已串起 `frontend -> master -> redis -> worker -> demo-target`。
3. ✅ **主控服务已形成闭环**: FastAPI 已提供场景、执行、报告、系统状态 API。
4. ✅ **Worker 具备真实执行能力**: Gatling Java 模板生成、执行、指标采集和汇报已经打通。
5. ❌ **平台级交付边界未收敛**: 当前代码只覆盖压测 PoC，距离“Testing Tools”统一平台仍有明显落差。
6. ❌ **执行编排存在关键控制缺口**: 当前控制命令通过 Redis Pub/Sub 广播，缺少按 Worker 精准投递机制。
7. ❌ **生产级治理缺失**: 没有鉴权、审批、审计、命名规范落地和环境推广流程。
8. ❌ **多产品线共用基础能力未沉淀**: 报告、身份、项目管理、环境管理、配置管理尚未抽象成共享层。
9. ✅ **规格驱动交付方向明确**: 规格文档可以直接作为 AI Prompt、生成约束和评审基线。

### Critical Gap: Unified Product Platform Gap

**Requirement**: 将当前仓库从“产品方案 + 单一压测 PoC”推进为“可继续扩展的非功能测试工具规范化基线”，并为后续精准测试、混沌测试、压测三条线共用同一套规格、流程与交付规则。

#### Option A: Keep `power-gatling` as an isolated PoC only (Considered but Not Selected)
- **核心特征**: 仅维护压测演示能力，不引入统一平台治理和共享规范
- **Benefits**: 交付速度最快、短期改动最少
- **Not Selected**: 只能维持演示价值，无法支撑 Testing Tools 的统一产品化目标

#### Option B: Use `power-gatling` as the first production baseline and standardize the repository ✅ **SELECTED**

**实施焦点**:
- **统一规格层**: 用 `docs/spec` 约束 GAP、需求、任务、命名、依赖和故障处理
- **压测先行落地**: 以 `power-gatling` 作为第一条真实可交付产品线
- **共享能力沉淀**: 报告、任务状态、环境规则、审批与运维规范统一建设
- **多产品扩展路径**: 后续精准测试与混沌测试沿同一治理框架接入

**Benefits**:
- ✅ 现有可运行代码可以直接复用，不是从零开始
- ✅ 文档、实现、运维规则可以收敛到同一套基线
- ✅ 后续新增产品线时不会继续复制 PoC 式结构
- ✅ 规格文档可以直接驱动 AI 生成与审查流程

**✅ Decision Made**: 选择 Option B，先把 `power-gatling` 提升为 Testing Tools 的规范化起点。

---

## Section 0: Architecture Comparison

### 0.1 Current Architecture (Repository Baseline)

```text
┌──────────────────────────────────────────────────────────────┐
│                      Product Documents                       │
│ README.md + stress/chaos/precision solution docs            │
└─────────────────────────────┬────────────────────────────────┘
                              │
                              ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│   Frontend    │─────▶│    Master     │─────▶│     Redis     │
│ React + Nginx │      │    FastAPI    │      │  State + Pub  │
└───────────────┘      └───────┬───────┘      └───────┬───────┘
                                │                      │
                                ▼                      ▼
                         ┌───────────────┐      ┌───────────────┐
                         │    Worker     │◀────▶│  Demo Target  │
                         │ Gatling JVM   │      │  Sample API   │
                         └───────────────┘      └───────────────┘
```

### 0.2 Option A: Isolated PoC Architecture

```text
┌──────────────────────┐
│ Product Docs         │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ power-gatling only   │
│ demo deployment      │
└──────────────────────┘

Outcome:
- 文档与实现分离
- 无统一治理层
- 无法承接其他测试产品线
```

### 0.3 Option B: Testing Tools Baseline Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                     Testing Tools Governance                 │
│ specs / task rules / naming / dependency / review process   │
└─────────────────────────────┬────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│ Precision Docs │   │ Chaos Docs     │   │ LoadForge Code │
│ future impl    │   │ future impl    │   │ first baseline │
└────────────────┘   └────────────────┘   └───────┬────────┘
                                                   ▼
                                ┌────────────────────────────────┐
                                │ shared release / review rules  │
                                │ shared config / observability  │
                                └────────────────────────────────┘
```

**Data Flow**:
1. 用户在前端创建场景。
2. Master 将场景写入 Redis，并生成执行记录。
3. Master 生成 Gatling simulation，并通过控制通道下发任务。
4. Worker 执行 Gatling，用指标采集器上报实时数据。
5. Master 汇总时间线与摘要报告，前端展示结果。

---

## Section 1: Current Architecture Baseline

### 1.1 Distributed Load Testing Runtime

#### ✅ EXISTING ASSETS

**Container topology** (`power-gatling/docker-compose.yml`):
```yaml
services:
  redis:
    image: redis:7-alpine
  master:
    build:
      context: ./master
    environment:
      - REDIS_URL=${REDIS_URL:-redis://redis:6379}
      - WORKER_COUNT=${WORKER_COUNT:-3}
  worker:
    build:
      context: ./worker
  frontend:
    build:
      context: ./frontend
```

**Current runtime features**:
- ✅ 单机 Docker Compose 可一键启动
- ✅ Redis、Master、Worker、Frontend、Demo Target 已串通
- ✅ Worker 数量可以通过 `WORKER_COUNT` 扩缩

#### ❌ MISSING RUNTIME GOVERNANCE

```text
- ❌ No environment split between local demo, shared test, and production-like deployment
- ❌ No persistent metadata store beyond Redis runtime records
- ❌ No release gating or deployment approval process
- ❌ No container resource quota policy documented in repo
- ❌ No service-level backup or restore strategy
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 当前运行形态只适合 PoC，无法直接作为团队级长期交付基线。

### 1.2 Master API and Orchestration

#### ✅ EXISTING ASSETS

**API composition** (`power-gatling/master/app/main.py`):
```python
app.include_router(scenarios.router)
app.include_router(executions.router)
app.include_router(reports.router)
app.include_router(system.router)
```

**Execution lifecycle** (`power-gatling/master/app/services/orchestrator.py`):
```python
execution = {
    "id": execution_id,
    "scenario_id": scenario["id"],
    "status": "running",
    "workers": num_workers,
}
await redis_store.json_set(f"loadforge:executions:{execution_id}", execution)
await worker_manager.distribute_task(execution_id, scenario, num_workers)
```

**Current control-plane features**:
- ✅ 支持场景 CRUD
- ✅ 支持启动、停止执行
- ✅ 支持报告汇总和时间线查询
- ✅ 支持系统状态与 Worker 状态查询

#### ❌ MISSING CONTROL PLANE HARDENING

```text
- ❌ No authentication or authorization on any API endpoint
- ❌ No idempotency guard for repeated execution requests
- ❌ No request validation for dangerous target URLs or excessive load values
- ❌ No audit trail for who created, modified, or executed a scenario
- ❌ No execution queue, rate limit, or concurrency protection
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 一旦多人共用，误操作、越权执行和资源打爆的风险都不可接受。

### 1.3 Worker Execution Model

#### ✅ EXISTING ASSETS

**Worker command listener** (`power-gatling/worker/worker_agent.py`):
```python
pubsub = r.pubsub()
pubsub.subscribe("loadforge:control")

if action == "start_test":
    task_json = r.get(task_key)
    if task_json:
        config = json.loads(task_json)
        handle_start_test(config)
```

**Task distribution logic** (`power-gatling/master/app/core/worker_manager.py`):
```python
command = {
    "action": "start_test",
    "execution_id": execution_id,
    "task_key": f"loadforge:task:{execution_id}",
}
await redis_store.publish("loadforge:control", command)
```

**Current worker-side features**:
- ✅ Worker 可注册、心跳、状态更新
- ✅ 可生成 simulation Java 文件并启动 Gatling
- ✅ 可采集并回传指标

#### ❌ MISSING TARGETED DISPATCH

```text
- ❌ No per-worker task assignment; all subscribed workers can consume the same broadcast command
- ❌ No worker capability labels such as region, protocol, or capacity class
- ❌ No ack / retry / timeout protocol between master and worker
- ❌ No execution lease to prevent duplicate starts
- ❌ No dead-worker cleanup strategy for in-flight executions
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 当前广播式分发直接影响执行准确性，是最需要优先收口的核心缺口。

### 1.4 Product Integration Layer

#### ✅ EXISTING ASSETS

**Scenario model** (`power-gatling/master/app/models.py`):
```python
class ScenarioCreate(BaseModel):
    name: str
    target_url: str
    method: str = "GET"
    concurrent_users: int = 100
    ramp_up_duration: int = 10
    sustained_duration: int = 60
    workers: int = 1
```

**Repository-level product context**:
- ✅ 根目录 `README.md` 已定义三大产品线与协同方向
- ✅ `docs/stress_testing/product_solution.md` 已沉淀压测产品方案
- ✅ `docs/precision_testing` 与 `docs/chaos_testing` 已有业务方案输入

#### ❌ MISSING SHARED PLATFORM LAYER

```text
- ❌ No shared project / tenant abstraction across testing products
- ❌ No unified identity, permission, and review flow
- ❌ No shared report taxonomy across precision, chaos, and stress testing
- ❌ No common metadata model for environments, services, and business domains
```

**GAP SEVERITY**: 🟡 **HIGH** - 不阻塞继续完善 `power-gatling`，但会阻塞 Testing Tools 形成统一平台。

---

## Section 2: Selected Approach Analysis

### 2.1 Option B Feature Analysis

#### ✅ What Option B Leverages Well

- ✅ 现有 LoadForge PoC 已有最难得的“可运行闭环”
- ✅ 文档层已经有完整产品叙事，可以支撑规格化落地
- ✅ 当前目录结构足够清晰，适合先补治理，再补能力
- ✅ 前后端与 Worker 已分层，具备逐步演进条件
- ✅ 已填充的规格文档可以直接作为 AI 执行输入，而不是二次转述需求

#### ❌ Remaining Gaps Under Option B

```text
- ❌ No production-grade dispatch protocol
- ❌ No standardized promotion path from local demo to team environment
- ❌ No baseline security controls
- ❌ No common platform contract for future precision / chaos modules
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 选择 Option B 后仍需优先修复执行控制和治理基线，否则只能停留在 PoC。

### 2.2 Comparative Analysis

| Aspect | Option A: Keep PoC Isolated | Option B: Productize from LoadForge |
|--------|------------------------------|-------------------------------------|
| **Repository Consistency** | Low - 文档与实现继续分裂 | High - 以规格驱动实现收敛 |
| **Delivery Speed** | Fast | Medium |
| **Long-term Maintainability** | Low | High |
| **Cross-product Reuse** | Very low | Medium to high |
| **Operational Risk** | High - 缺治理 | Medium - 可通过阶段改造降低 |
| **Implementation Cost** | Low initially | Moderate |
| **Recommendation** | Not suitable | **Selected** |

**Recommendation**: 以 Option B 为主线，优先修复执行编排、权限治理和环境推广规则，再扩展到其他测试产品线。

### 2.3 Option B Implementation GAPs

#### Execution Control
```text
- ❌ 缺少按 Worker 精准派发
- ❌ 缺少执行确认、重试与超时回收
- ❌ 缺少并发保护和队列控制
```
**Severity**: 🔴 **CRITICAL**

#### Security and Review
```text
- ❌ 缺少登录、鉴权、RBAC
- ❌ 缺少场景审批和二次确认
- ❌ 缺少操作审计与变更追踪
```
**Severity**: 🔴 **CRITICAL**

#### Persistence and Reporting
```text
- ❌ 缺少长期报告存储
- ❌ 缺少结果归档与查询筛选能力
- ❌ 缺少跨执行对比与趋势分析
```
**Severity**: 🟡 **HIGH**

#### Environment and Release Management
```text
- ❌ 缺少 dev / test / staging 分层部署规则
- ❌ 缺少配置注入规范
- ❌ 缺少 CI/CD 基线
```
**Severity**: 🟡 **HIGH**

#### Shared Platform Model
```text
- ❌ 缺少统一项目、服务、环境、资产模型
- ❌ 缺少跨产品线共享组件目录
- ❌ 缺少统一命名和依赖约束
```
**Severity**: 🟢 **MEDIUM**

---

## Section 3: Infrastructure GAP Analysis

### 3.1 Runtime and Networking

#### ✅ EXISTING NETWORKING
- ✅ Compose 网络内服务可直接通信
- ✅ `frontend`, `master`, `demo-target` 已暴露明确端口
- ✅ 基础健康检查已配置

#### ❌ MISSING NETWORKING CONTROLS
```text
- ❌ No ingress policy beyond open local ports
- ❌ No separation between admin traffic and load traffic
- ❌ No timeout / retry / circuit-breaker policy documented
```

**GAP SEVERITY**: 🟡 **HIGH**

### 3.2 Security Configuration

#### ✅ EXISTING SECURITY PATTERNS
- ✅ 当前镜像和配置分离，基础环境变量可注入
- ✅ Redis URL、目录路径等参数已抽到配置项

#### ❌ MISSING SECURITY COMPONENTS
```text
- ❌ No API auth
- ❌ No secret rotation policy
- ❌ No sensitive target allowlist
- ❌ No operation approval for high-risk runs
```

**GAP SEVERITY**: 🔴 **CRITICAL**

### 3.3 Monitoring and Logging

#### ✅ EXISTING OBSERVABILITY
- ✅ 执行时间线和摘要报告已存在
- ✅ Worker 心跳和系统状态接口已存在
- ✅ 服务端基本日志已输出

#### ❌ MISSING OBSERVABILITY DEPTH
```text
- ❌ No centralized log aggregation
- ❌ No alert rules for worker loss, Redis failure, or runaway executions
- ❌ No dashboard baseline for platform health
```

**GAP SEVERITY**: 🟡 **HIGH**

### 3.4 Scaling and Availability

#### ✅ EXISTING SCALING PATTERNS
- ✅ Worker 副本可横向扩展
- ✅ 压测任务天然适合分布式执行

#### ❌ MISSING AVAILABILITY CONTROLS
```text
- ❌ No master high-availability design
- ❌ No Redis failover strategy
- ❌ No execution recovery after process restart
```

**GAP SEVERITY**: 🔴 **CRITICAL**

---

## Section 4: Implementation GAP Analysis

### 4.1 Code and Repository Structure

#### ✅ EXISTING STRENGTHS
- ✅ `power-gatling` 内部按 `frontend/master/worker/demo-target` 分层
- ✅ API、服务、核心组件职责边界相对清晰
- ✅ 示例场景 JSON 已提供

#### ❌ MISSING IMPLEMENTATION BASELINE
```text
- ❌ No shared library area for cross-product models and contracts
- ❌ No test pyramid strategy documented in repo
- ❌ No repository-wide engineering standards enforced
```

**GAP SEVERITY**: 🟡 **HIGH**

### 4.2 CI/CD Pipeline

#### ✅ EXISTING STARTING POINT
- ✅ 已有 `scripts/setup.sh`、`scripts/scale-workers.sh`、`scripts/stop.sh`
- ✅ 本地演示路径清楚

#### ❌ MISSING PIPELINE
```text
- ❌ No CI checks for backend, frontend, or worker
- ❌ No image build/publish workflow
- ❌ No release tagging or promotion process
```

**GAP SEVERITY**: 🔴 **CRITICAL**

### 4.3 Configuration Management

#### ✅ EXISTING CONFIGURATION
- ✅ `master/app/config.py` 已集中管理基础配置
- ✅ Compose 文件支持环境变量覆盖

#### ❌ MISSING CONFIGURATION CONTROLS
```text
- ❌ No per-environment config matrix
- ❌ No secret separation from plain env files
- ❌ No validation for configuration completeness
```

**GAP SEVERITY**: 🟡 **HIGH**

---

## Section 5: Migration Path Analysis

### 5.1 Current State -> Target State

| Area | Current State | Target State |
|------|---------------|--------------|
| Product Scope | 文档全、代码偏单产品 | 至少一条产品线生产可用，其他产品线可接入 |
| Execution Control | 广播式控制 | 精准派发 + ack + 超时治理 |
| Security | 无鉴权 | 基础登录、权限、审计 |
| Release | 手工启动 | 有环境分层和审批流程 |
| Reporting | 单次执行摘要 | 可归档、可检索、可对比 |

### 5.2 Migration Steps

#### Phase 1: Governance Baseline
- 完成 `docs/spec` 全套文档落地
- 固化命名、依赖、任务和故障规则
- 明确最小评审门槛：至少 2 人审批

#### Phase 2: Execution Hardening
- 将广播式 Worker 调度改为定向派发
- 增加执行确认、超时、重试和回收
- 增加压测参数边界校验

#### Phase 3: Security and Release
- 增加登录、角色和执行审批
- 增加环境配置矩阵与发布流程
- 增加告警和 dashboard

#### Phase 4: Shared Platformization
- 抽象统一项目/环境/报告模型
- 为精准测试与混沌测试预留接入面
- 将 PoC 工程标准提升为平台标准

---

## Section 6: Risk Assessment

### 6.1 High Risk Areas

| Risk Area | Severity | Description | Mitigation |
|-----------|----------|-------------|------------|
| Worker broadcast dispatch | 🔴 CRITICAL | 实际执行节点数可能超过期望值，导致结果失真 | 引入 worker lease、定向队列和 ack |
| No auth on execution APIs | 🔴 CRITICAL | 任意用户可创建或触发压测 | 增加登录、RBAC、审批与操作日志 |
| No recovery after restart | 🔴 CRITICAL | Master/Redis 重启后执行状态可能失真 | 持久化执行状态并补偿恢复 |

### 6.2 Medium Risk Areas

| Risk Area | Severity | Description | Mitigation |
|-----------|----------|-------------|------------|
| Reporting retention | 🟡 HIGH | 历史结果难以长期保存与比对 | 引入持久化存储与归档策略 |
| Multi-product alignment | 🟡 HIGH | 文档和实现节奏可能继续脱节 | 先统一规格，再逐线接入 |
| Naming inconsistency | 🟢 MEDIUM | 后续多模块接入时容易失控 | 用命名规则和校验脚本约束 |

---

## Section 7: Recommendations

### 7.1 Selected Approach: Productize from LoadForge ✅ **DECISION MADE**

建议把当前仓库定义为“统一规格先行、压测产品先落地”的演进模式。短期内不追求三条产品线同时编码交付，先把 `power-gatling` 做成规范化、可评审、可扩展的第一条生产基线。

### 7.1.1 Spec-Driven AI Delivery Workflow

1. 已填好的规格文档直接作为 AI Prompt，不再额外写一层模糊需求说明。
2. AI 必须按规格逐条生成代码，不能跳过约束、验收条件和严重等级要求。
3. 代码审查必须回到规格文档逐条核对，验证“是否实现”“是否偏离”“是否遗漏”。
4. 同一份规格文档同时承担需求基线、生成约束和审查清单三种职责。

### 7.1.2 Scenario Selection Rules

| Use Scenario | Recommended Spec Input | AI Execution Mode | Review Focus |
|-------------|------------------------|-------------------|--------------|
| New feature delivery | GAP + Requirements + FIP + Task List | Full implementation | 逐条校验功能、风险、验收标准 |
| Existing module hardening | GAP + FIP + Failure Patterns | Targeted modification | 逐条校验缺陷修复和回归风险 |
| Infrastructure / DevOps change | GAP + Requirements + Dependency Rules | Controlled rollout implementation | 逐条校验依赖顺序、阻断规则、回滚路径 |
| Naming / governance alignment | Naming Rules + Dependency Rules | Refactor / standardization | 逐条校验命名、标签、环境一致性 |
| Review-only task | Relevant spec documents only | No code generation | 逐条比对代码与规格偏差 |

### 7.2 Alternative Approach: Keep PoC Isolated - Not Selected

该方案唯一优势是省事，但会继续放大文档与实现脱节的问题。它不满足 Testing Tools 的平台目标，因此不建议采用。

### 7.3 Immediate Priority Order

1. 🔴 修复 Worker 广播调度缺口。
2. 🔴 增加 API 鉴权、审批、审计。
3. 🟡 建立环境配置、CI/CD 和观测基线。
4. 🟢 再抽象跨产品共用模型。

---

## Section 8: Success Criteria

### 8.1 Delivery Success Criteria

- 🔴 同一执行只能由被选中的 Worker 消费，不能出现超额执行
- 🔴 高风险压测必须经过至少 2 人评审后才能进入执行阶段
- 🔴 执行 API 必须具备基础身份校验和权限控制
- 🔴 AI 生成代码时必须以已批准规格文档为唯一主输入
- 🔴 代码评审必须能映射回规格条目，不能只做主观式 review
- 🟡 历史报告可保存、查询和对比
- 🟡 环境配置具备 dev / test 分层
- 🟢 精准测试和混沌测试可以复用同一套规格文档和命名规则

---

## Section 9: Dependencies

### 9.1 External Dependencies

- Docker Engine / Docker Compose
- Redis 7
- Gatling 3.10.x
- FastAPI runtime
- React + Vite frontend toolchain

### 9.2 Internal Dependencies

- `power-gatling/master/app/core/worker_manager.py`
- `power-gatling/master/app/services/orchestrator.py`
- `power-gatling/worker/worker_agent.py`
- `power-gatling/master/app/services/report_service.py`

### 9.3 Reference Implementations

- `README.md`
- `power-gatling/README.md`
- `docs/stress_testing/product_solution.md`

---

## Section 10: Next Steps

### 10.1 Immediate Actions

- 完成本轮 spec 文档收口
- 修正 Worker 定向派发模型设计
- 定义最小鉴权与审批方案
- 明确“场景选择 -> 规格组合 -> AI 执行 -> 对照审查”的标准流程

### 10.2 Short-term Actions

- 增加执行安全阈值和目标地址校验
- 落地 CI 基线与镜像发布流程
- 增加平台健康告警和日志归集

### 10.3 Long-term Actions

- 抽象统一项目、环境、报告、审批模型
- 让精准测试与混沌测试模块按同一治理规则接入
- 从单机 Compose 演进到团队共享环境部署

---

## Related Documentation

- `docs/spec/02_Requirements_Template.md`
- `docs/spec/03_FIP_Template.md`
- `docs/spec/04_Task_List_Template.md`
- `docs/stress_testing/product_solution.md`
- `power-gatling/README.md`

## Review History

| Version | Date | Reviewer | Outcome | Notes |
|---------|------|----------|---------|-------|
| 1.0 | 2026-04-25 | Platform Architect | Approved with comments | 要求优先修复 Worker 定向派发问题 |
| 1.0 | 2026-04-25 | Load Testing Backend Owner | Approved with comments | 要求补充执行确认、超时与重试协议 |
| 1.0 | 2026-04-25 | Frontend Owner | Reviewed | 前端依赖后端鉴权方案后再补交互限制 |

**Next Review**: 2026-05-09
