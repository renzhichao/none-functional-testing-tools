# 任务列表 — PrecisionQA Spring Boot

## 字段约定

每个任务包含：

- **ID**：`PQA-阶段-序号`
- **描述**：做什么
- **优先级**：P0 / P1 / P2
- **预估**：人天（按古法程序员节奏估，AI Coding 实际可减半）
- **依赖**：阻塞此任务的前置任务
- **参考文档**：完成此任务时需要载入上下文的文档
- **验收标准**：明确的 Done 条件

## 阶段 0：工程骨架

### PQA-0-01 创建 Maven 父 POM
- 优先级：P0
- 预估：0.2
- 依赖：无
- 参考：FIP §3, §6
- 验收：
  - 父 POM 声明 Java 17、Spring Boot 3.2.x parent
  - 子模块占位声明完整
  - `mvn validate` 通过

### PQA-0-02 创建 7 个子模块骨架
- 优先级：P0
- 预估：0.3
- 依赖：PQA-0-01
- 参考：FIP §3
- 验收：
  - 每个子模块有独立 pom 与 `package-info.java`
  - `mvn clean install -DskipTests` 全部子模块构建成功

### PQA-0-03 主应用启动 + Actuator
- 优先级：P0
- 预估：0.2
- 依赖：PQA-0-02
- 参考：FIP §6
- 验收：
  - `precision-api` 模块包含 `PrecisionQaApplication`
  - 启动后 `GET /actuator/health` 返回 `{"status":"UP"}`
  - 端口、profile 来自 `application.yml`

### PQA-0-04 配置 Checkstyle / SpotBugs / Jacoco
- 优先级：P1
- 预估：0.3
- 依赖：PQA-0-01
- 参考：NAMING, FAILURE_PATTERNS
- 验收：
  - `mvn verify` 触发三套静态检查
  - Jacoco 报告输出到 `target/site/jacoco/`

## 阶段 1：数据模型与持久化

### PQA-1-01 定义 5 张核心表的 Flyway 迁移
- 优先级：P0
- 预估：0.5
- 依赖：PQA-0-02
- 参考：FIP §4
- 验收：
  - `V1__init_schema.sql` 包含 `project / class_dependency / test_class_mapping / analysis_history / coverage_session`
  - 索引按 FIP §4.2 创建
  - H2 与 PostgreSQL 双 profile 均可执行

### PQA-1-02 JPA Entity + Repository
- 优先级：P0
- 预估：0.5
- 依赖：PQA-1-01
- 参考：FIP §4
- 验收：
  - 每张表对应一个 Entity 与 Repository
  - 命名遵循 NAMING_PrecisionQA_SpringBoot.md
  - Repository 单测覆盖增删改查 + 索引命中

### PQA-1-03 Domain 模型类
- 优先级：P0
- 预估：0.3
- 依赖：PQA-1-02
- 参考：FIP §3
- 验收：
  - `ChangeSet / ImpactScope / TestCaseMapping / SelectionResult` 在 `precision-core` 模块
  - 与 Entity 解耦（不依赖 JPA 注解）
  - 提供 Entity ↔ Domain 的 Mapper

## 阶段 2：解析能力

### PQA-2-01 DiffParser 实现
- 优先级：P0
- 预估：1.0
- 依赖：PQA-1-03
- 参考：FIP §5.1, FAILURE_PATTERNS §1
- 验收：
  - 输入 unified diff 文本，输出 `ChangeSet{javaClasses, nonJavaFiles}`
  - 类路径还原正确（`a/src/main/java/com/x/Foo.java` → `com.x.Foo`）
  - 至少 5 个 fixture 用例（含改名、删除、新增、纯 import 变更、resource 变更）

### PQA-2-02 ClassGraphBuilder 冷启动
- 优先级：P0
- 预估：1.5
- 依赖：PQA-1-03
- 参考：FIP §5.3, FAILURE_PATTERNS §3
- 验收：
  - 对 Spring PetClinic 全量解析 < 60s
  - 持久化到 `class_dependency` 表
  - 单测覆盖：import / 字段 / 方法调用 / 内部类 / 泛型

### PQA-2-03 ClassGraphBuilder 增量更新
- 优先级：P1
- 预估：1.0
- 依赖：PQA-2-02
- 参考：FIP §5.3
- 验收：
  - 给定变更类列表，只重解析这些类
  - 反向可达节点不重解析（依赖图天然不变）
  - 增量耗时 < 5s（变更类数 ≤ 50）

### PQA-2-04 JacocoExecParser
- 优先级：P0
- 预估：1.0
- 依赖：PQA-1-03
- 参考：FIP §5.2, FAILURE_PATTERNS §2
- 验收：
  - 解析 jacoco.exec 提取每个 test 命中的类
  - 与 class 文件目录一起解析（解决符号表）
  - 输出 `List<TestExecution>` 可被 MappingWriter 消费

### PQA-2-05 MappingWriter 批量入库
- 优先级：P0
- 预估：0.5
- 依赖：PQA-2-04, PQA-1-02
- 参考：FIP §5.2
- 验收：
  - 同 session_id 下幂等
  - 1 万条记录批量写入 < 3s

## 阶段 3：分析与选择

### PQA-3-01 ImpactAnalyzer 反向 BFS
- 优先级：P0
- 预估：0.8
- 依赖：PQA-2-02
- 参考：FIP §5.1, FAILURE_PATTERNS §3
- 验收：
  - 输入 ChangeSet 输出 ImpactScope
  - BFS 深度上限可配置（默认 5）
  - 节点数上限可配置（默认 2000，超出截断并标记）

### PQA-3-02 SelectionService
- 优先级：P0
- 预估：0.5
- 依赖：PQA-3-01, PQA-2-05
- 参考：FIP §5.1
- 验收：
  - 用 ImpactScope 反查 test_class_mapping
  - 去重 + 按风险评分排序
  - 上限 N（默认 500）截断

### PQA-3-03 RiskScoreService
- 优先级：P1
- 预估：0.5
- 依赖：PQA-3-01
- 参考：REQ §3 R4
- 验收：
  - 输出 0–100 整数评分
  - 公式参数走 `application.yml`，无硬编码
  - 公式至少包含：变更行数、变更类依赖深度均值、变更类历史覆盖率

### PQA-3-04 AnalyzeService 编排
- 优先级：P0
- 预估：0.5
- 依赖：PQA-2-01, PQA-3-02, PQA-3-03
- 参考：FIP §5.1
- 验收：
  - 端到端跑通 `analyze(projectId, baseSha, headSha, diff)`
  - 写 analysis_history
  - 异常按 FAILURE_PATTERNS §6 处理

## 阶段 4：API 与门禁

### PQA-4-01 Controller + DTO + 异常处理
- 优先级：P0
- 预估：1.0
- 依赖：PQA-3-04, PQA-2-05
- 参考：FIP §7, NAMING §3
- 验收：
  - 6 个 endpoint 全部实现
  - 统一响应包装 `{code, message, data}`
  - Bean Validation 生效，参数错误返回 400
  - 全局 `@RestControllerAdvice` 兜底

### PQA-4-02 OpenAPI 集成
- 优先级：P0
- 预估：0.3
- 依赖：PQA-4-01
- 参考：FIP §6
- 验收：
  - `/swagger-ui.html` 可访问
  - 所有 endpoint 有完整 schema
  - 导出 `openapi.yaml` 提交到 spec 目录

### PQA-4-03 GateController CI 门禁判定
- 优先级：P1
- 预估：0.5
- 依赖：PQA-3-02
- 参考：REQ §3 R3, FIP §7
- 验收：
  - 输入：analysis_id + 已通过的测试列表
  - 输出：`{passed: bool, missing: [...]}`
  - 风险评分超阈值时强制要求 100% 通过

### PQA-4-04 GitHub Actions 模板
- 优先级：P1
- 预估：0.5
- 依赖：PQA-4-03
- 参考：INFRA_DEPENDENCIES §3
- 验收：
  - 在 `precision-ci/action-template/` 提供 `precision-qa.yml`
  - 包含：调用 analyze → 跑测试 → 调用 gate/verify → 评论 PR
  - README 提供 5 步接入说明

## 阶段 5：质量基线与交付

### PQA-5-01 单元测试覆盖率达标
- 优先级：P1
- 预估：1.0（贯穿前 4 阶段）
- 依赖：所有功能任务
- 参考：FIP §6
- 验收：
  - `precision-core` / `precision-diff` / `precision-graph` 三模块行覆盖率 ≥ 70%
  - 关键分支覆盖率 ≥ 50%

### PQA-5-02 Dockerfile + docker-compose
- 优先级：P1
- 预估：0.5
- 依赖：PQA-4-01
- 参考：INFRA_DEPENDENCIES §2
- 验收：
  - `docker build .` 一次成功
  - `docker compose up` 拉起服务 + PostgreSQL，健康检查通过
  - 镜像 < 350 MB

### PQA-5-03 README 与开发者文档
- 优先级：P1
- 预估：0.5
- 依赖：PQA-5-02
- 参考：所有
- 验收：
  - 根 README 包含：快速开始、API 概览、架构图、开发者指南
  - 包含一份对 PetClinic 跑通的端到端 demo 步骤

### PQA-5-04 集成测试 PetClinic E2E
- 优先级：P1
- 预估：1.0
- 依赖：PQA-5-02
- 参考：FIP §8 风险 4
- 验收：
  - 在测试容器内拉取 PetClinic
  - 跑完冷启动 → 上传 exec → 模拟 PR → 拿到推荐用例
  - 推荐用例集合包含真实受影响用例（人工标注的 ground truth）

## 阶段 6：测试与文档（独立于功能）

### PQA-6-01 测试用例文档
- 优先级：P1
- 预估：0.3
- 依赖：PQA-5-04
- 参考：FAILURE_PATTERNS
- 验收：
  - 提供 `test/spec/test_strategy.md`，按 FAST 原则组织
  - 列出 P0/P1/P2 测试用例的覆盖矩阵

## 任务依赖图（关键路径）

```
PQA-0-01 → PQA-0-02 → PQA-0-03
                  └→ PQA-1-01 → PQA-1-02 → PQA-1-03
                                                ├→ PQA-2-01
                                                ├→ PQA-2-02 → PQA-2-03
                                                │              └→ PQA-3-01 → PQA-3-02 → PQA-3-04 → PQA-4-01 → PQA-4-02
                                                └→ PQA-2-04 → PQA-2-05 ──┘                              └→ PQA-4-03 → PQA-4-04
                                                                                          PQA-3-03 ─────┘                          └→ PQA-5-04
```

关键路径：`0-01 → 0-02 → 1-01 → 1-02 → 1-03 → 2-02 → 3-01 → 3-02 → 3-04 → 4-01 → 4-03 → 4-04 → 5-04`

## 阶段验收

| 阶段 | 出口标准 |
|---|---|
| 0 | 工程骨架可启动，CI 静态检查接入 |
| 1 | 数据库可读写，所有 Entity CRUD 单测全绿 |
| 2 | 三个 Parser 在 PetClinic 上跑通 |
| 3 | `analyze()` 编排端到端可调用 |
| 4 | REST API 全部就绪，CI 模板可用 |
| 5 | E2E 跑通，覆盖率达标，可一条命令部署 |
