# FIP — PrecisionQA Spring Boot 功能实现计划

## 1. 实现目标

把 `REQ_PrecisionQA_SpringBoot.md` 里 P0/P1 的需求落到一个**可独立运行的 Spring Boot 3 服务**，对外提供 REST API，闭环回答"PR 应跑哪些测试"。

## 2. 总体策略

- **单仓 + 多模块**：一个 Maven 父 POM，子模块按职责切分
- **API First**：先冻结 OpenAPI 契约，再写实现
- **测试驱动**：每个核心模块上线前必须有单测
- **Mock 优先**：JaCoCo 解析、git diff 解析的真实输入提前准备 fixture，避免依赖外部环境

## 3. 模块划分

```
precision-qa-springboot/
├── pom.xml                              # 父 POM，统一依赖版本
├── precision-api/                       # REST API 层
│   ├── controller/
│   ├── dto/
│   ├── exception/
│   └── PrecisionQaApplication.java
├── precision-core/                      # 领域模型 + 编排
│   ├── domain/
│   │   ├── ChangeSet.java
│   │   ├── ImpactScope.java
│   │   ├── TestCaseMapping.java
│   │   └── SelectionResult.java
│   ├── service/
│   │   ├── AnalyzeService.java          # 分析编排器
│   │   ├── SelectionService.java        # 选择策略
│   │   └── RiskScoreService.java
│   └── port/                            # 端口（六边形架构）
├── precision-diff/                      # git diff 解析
│   └── DiffParser.java
├── precision-graph/                     # 静态依赖图
│   ├── ClassGraphBuilder.java
│   ├── IncrementalUpdater.java
│   └── GraphSnapshot.java
├── precision-coverage/                  # JaCoCo 接入
│   ├── JacocoExecParser.java
│   └── MappingWriter.java
├── precision-storage/                   # 持久化适配
│   ├── repository/                      # Spring Data JPA
│   ├── entity/
│   └── migration/                       # Flyway SQL
├── precision-ci/                        # CI 门禁辅助
│   ├── action-template/                 # GitHub Actions YAML 样板
│   └── GateController.java
└── precision-bom/                       # 依赖版本集中管理
```

## 4. 数据模型

### 4.1 核心表

| 表 | 关键字段 | 说明 |
|---|---|---|
| `project` | id, repo_url, default_branch, created_at | 接入的项目 |
| `class_dependency` | project_id, source_class, target_class | 类级依赖图（持久化快照） |
| `test_class_mapping` | project_id, test_id, test_class, prod_class, hit_count, session_id | 用例 ↔ 代码追溯 |
| `analysis_history` | id, project_id, base_sha, head_sha, risk_score, selected_count, created_at | 分析记录 |
| `coverage_session` | id, project_id, ci_run_id, uploaded_at | JaCoCo 上传 session |

### 4.2 索引

- `test_class_mapping(project_id, prod_class)` —— 反查必须命中
- `class_dependency(project_id, target_class)` —— 反向可达必须命中
- `analysis_history(project_id, head_sha)` —— 幂等查询

## 5. 关键流程

### 5.1 PR 分析流程（核心闭环）

```
1. 接收 POST /api/v1/analyze {project_id, base_sha, head_sha, diff?}
2. DiffParser 解析 diff → ChangeSet (变更类集合)
3. ClassGraphBuilder 加载项目最新 GraphSnapshot
4. ImpactAnalyzer 反向 BFS 求得 ImpactScope (受影响类集合)
5. SelectionService 用 ImpactScope 反查 test_class_mapping → 候选用例集
6. RiskScoreService 计算风险评分
7. 按风险评分排序、按上限截断 → SelectionResult
8. 写 analysis_history
9. 返回 SelectionResult
```

### 5.2 覆盖率上传流程

```
1. POST /api/v1/coverage/upload (multipart: jacoco.exec + class 目录 zip + session 元信息)
2. JacocoExecParser 解析 .exec → List<TestExecution{test_id, classes_hit}>
3. MappingWriter 批量写 test_class_mapping (按 session_id 隔离)
4. 异步触发 ClassGraphBuilder.refresh(project_id)
5. 返回 session_id 与统计
```

### 5.3 依赖图构建流程

- 冷启动：扫描 `**/*.java`，逐文件用 JavaParser 提取依赖，全量写入 `class_dependency`
- 增量：监听 PR 合并事件 → 拿到合并 diff → 只对变更类及其反向可达节点重解析

## 6. 技术选型

| 维度 | 选型 | 备选 | 决策原因 |
|---|---|---|---|
| 运行时 | Java 17 | Java 21 | LTS、生态最广，团队熟 |
| 框架 | Spring Boot 3.2.x | Quarkus | 团队熟、文档生态足够 |
| 构建 | Maven | Gradle | MVP 简单 + 与目标项目一致 |
| ORM | Spring Data JPA + Hibernate | MyBatis | 加速 CRUD、Schema 演进自动 |
| DB（开发） | H2 | SQLite | 与 JPA 兼容好 |
| DB（生产） | PostgreSQL 14 | MySQL 8 | 索引/JSON 支持好 |
| Schema 迁移 | Flyway | Liquibase | 配置简单、SQL 直观 |
| 静态分析 | JavaParser 3.25 | Spoon | 上手快、AST 操作直观 |
| 覆盖率 | JaCoCo 0.8.11 | Cobertura | 行业事实标准 |
| API 文档 | springdoc-openapi 2.3 | Swagger Core | Spring Boot 3 兼容 |
| 容器 | OpenJDK 17 + jlink | distroless | 简单优先 |

## 7. API 契约（草案）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/v1/projects` | 接入新项目 |
| POST | `/api/v1/analyze` | 提交 diff，返回推荐测试 |
| POST | `/api/v1/coverage/upload` | 上传 JaCoCo exec |
| GET | `/api/v1/mappings` | 查询追溯关系（按用例或按类） |
| GET | `/api/v1/analysis/{id}` | 查询分析历史 |
| POST | `/api/v1/gate/verify` | CI 门禁判定 |
| GET | `/actuator/health` | 健康检查 |

详细 OpenAPI YAML 在 Task 中产出。

## 8. 风险与应对

### 风险 1：JavaParser 解析大型仓库 OOM
- 应对：流式解析、限制并发度、给 JVM 加 `-Xmx2g`
- 兜底：超过阈值时回退到"只解析变更类"模式

### 风险 2：JaCoCo exec 与 class 文件版本不匹配
- 应对：上传时强制带 git SHA，做一致性校验，不一致直接拒收

### 风险 3：依赖图反向 BFS 爆炸
- 应对：给 BFS 加最大深度（默认 5），并限制访问节点数上限（默认 2000）

### 风险 4：MVP 期没有真实仓库做验证
- 应对：用 Spring PetClinic 作为 fixture（开源、规模适中、有完整测试）

### 风险 5：风险评分公式不准
- 应对：MVP 接受简化公式，所有公式参数走配置文件，便于后续调整

## 9. 推荐实施顺序

| 阶段 | 时间盒 | 出口标准 |
|---|---|---|
| Phase 0：工程骨架 | 0.5 天 | `mvn clean install` 通过，`/actuator/health` 返回 200 |
| Phase 1：数据模型 + 持久化 | 1 天 | Flyway 迁移可执行，CRUD 单测全绿 |
| Phase 2：DiffParser + GraphBuilder | 2 天 | 对 PetClinic 跑通冷启动 |
| Phase 3：JaCoCo 接入 | 1.5 天 | 能解析 PetClinic 的 exec 并入库 |
| Phase 4：影响分析 + 选择 | 2 天 | `/analyze` 端到端跑通 |
| Phase 5：风险评分 + CI 门禁 | 1 天 | GitHub Actions 模板可复用 |
| Phase 6：质量基线 | 0.5 天 | 单测覆盖率 ≥ 70%，Dockerfile 构建通过 |

总预估：**8.5 个工作日**（单人，按 AI Coding 节奏可压缩到 3–4 天）

## 10. 评审建议

按老师讲的"三 Agent 评审"，本 FIP 建议由：

- **架构师 Agent**：审整体分层、模块边界、是否过度设计
- **后端专家 Agent**：审 Spring Boot 用法、数据模型、并发模型
- **QA Agent**：审验收标准是否可测、风险评分公式是否可量化

任意一个 Agent 提出阻塞性意见时不得进入 Task 拆解阶段。
