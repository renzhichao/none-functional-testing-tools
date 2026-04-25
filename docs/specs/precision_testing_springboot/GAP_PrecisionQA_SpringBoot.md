# GAP 分析 — PrecisionQA Spring Boot 模块

## 1. 分析口径

仓库当前对精准测试平台 (PrecisionQA) 只有一份产品方案文档 (`docs/precision_testing/product_solution.md`)，**没有任何代码实现**。

本次按"零代码、从 0 开发"的口径做差距分析。目标是把产品方案中描述的"精准测试能力"，落到一个**可独立运行的 Spring Boot MVP** 上。

凡未实现的能力均视为 gap，但本文档只列入 MVP 必须覆盖的 gap，避免范围发散。

## 2. 目标基线（来自产品方案）

| 能力 | 产品方案描述 | MVP 是否纳入 |
|---|---|---|
| 代码级双向追溯 | 用例 ↔ 代码行的精确映射 | ✅ 类级粒度（行级延后） |
| 变更影响分析 | 基于依赖图 + 调用链分析 diff 影响范围 | ✅ 静态依赖图 |
| 智能用例推荐 | 规则引擎 + ML 模型 | ⚠️ 仅规则引擎，ML 延后 |
| 多维覆盖率度量 | 单测/集成/E2E/手动测试聚合 | ✅ 仅单测 + 集成（JaCoCo） |
| CI/CD 深度集成 | PR 门禁、流水线分阶段 | ✅ GitHub Actions 模板 |
| 测试质量治理 | 趋势分析、画像、热力图 | ❌ 延后 |
| ML 模型 / LLM 辅助 | 历史数据训练预测模型 | ❌ 延后 |
| IDE 插件 | IntelliJ / VSCode 插件 | ❌ 延后 |
| 多语言支持 | Java/Go/Python/JS/TS | ❌ MVP 仅 Java |

## 3. 当前状态

| 维度 | 现状 |
|---|---|
| 后端工程 | 不存在 |
| 数据模型 | 未定义 |
| API 协议 | 未定义 |
| 静态分析能力 | 未实现 |
| 覆盖率采集 | 未集成 |
| 持久化层 | 未选型 |
| CI 集成产物 | 未提供 |
| 单元测试 | 未建立 |
| 部署脚本 | 未提供 |

## 4. 核心 GAP 清单

### GAP-1：缺少 Spring Boot 基础工程
- 缺少 Maven 多模块工程结构
- 缺少 Spring Boot 3 主应用、配置、启动类
- 缺少 pom 依赖管理与父 POM
- 缺少基础的 health check / actuator 配置

### GAP-2：缺少核心领域模型
- 缺少"测试用例 ↔ 代码类"映射模型 (`TestCaseMapping`)
- 缺少"变更集"模型 (`ChangeSet`)
- 缺少"影响范围"模型 (`ImpactScope`)
- 缺少"测试选择结果"模型 (`SelectionResult`)

### GAP-3：缺少 git diff 解析能力
- 缺少 git diff 文本解析器（按文件、按 hunk）
- 缺少 Java 类路径还原（`a/src/main/java/com/x/Foo.java` → `com.x.Foo`）
- 缺少非 Java 文件过滤策略（pom 改动、resource 改动如何处理）

### GAP-4：缺少静态依赖图构建
- 缺少基于 JavaParser/Spoon 的类级依赖分析器
- 缺少依赖图存储（内存图 + 持久化快照）
- 缺少增量更新策略（避免每次重新解析整个仓库）

### GAP-5：缺少 JaCoCo 覆盖率接入
- 缺少对 JaCoCo `exec` 文件的解析
- 缺少"用例 → 类"映射的写入路径
- 缺少 JaCoCo session 与测试用例 ID 的关联机制

### GAP-6：缺少影响分析与测试选择
- 缺少"变更类 → 受影响测试集"反查能力
- 缺少风险评分逻辑（变更规模、依赖深度等维度）
- 缺少选择结果的稳定排序与限流策略（用例量过大时的截断）

### GAP-7：缺少对外 REST API
- 缺少 `POST /api/v1/analyze`（提交 diff，返回选择结果）
- 缺少 `POST /api/v1/coverage/upload`（上传 JaCoCo exec）
- 缺少 `GET /api/v1/mappings`（查询追溯关系）
- 缺少统一错误码、响应包装、参数校验

### GAP-8：缺少 CI 门禁产物
- 缺少 GitHub Actions 可调用的 CLI / Action
- 缺少门禁判定规则（推荐用例必须全跑通）
- 缺少与 PR comment 的对接

### GAP-9：缺少持久化方案
- 未选型数据库（H2 用于本地，PostgreSQL 用于生产）
- 未定义 schema 迁移工具（Flyway / Liquibase）
- 未定义索引与查询优化策略

### GAP-10：缺少质量基线
- 缺少单元测试框架与覆盖率门禁（项目自身的测试）
- 缺少 Checkstyle / SpotBugs 配置
- 缺少 Dockerfile 与 docker-compose
- 缺少 README 与开发者上手文档

## 5. GAP 优先级

| 优先级 | GAP | 阻塞关系 |
|---|---|---|
| P0 | GAP-1, GAP-2, GAP-9 | 不做这些其他都没法落地 |
| P0 | GAP-3, GAP-4 | 没有 diff 解析与依赖图，影响分析无从谈起 |
| P1 | GAP-5, GAP-6 | 闭环关键节点 |
| P1 | GAP-7 | 对外可用的入口 |
| P2 | GAP-8 | 拿到完整闭环后再做 CI 集成 |
| P2 | GAP-10 | 工程质量保障 |

## 6. 范围之外（明确不在 MVP 内）

- 不做行级追溯（仅类级）
- 不做 ML 推荐
- 不做多语言支持（仅 Java）
- 不做 Gradle 项目支持（仅 Maven）
- 不做前端 Web Console（用 Swagger UI 凑合）
- 不做多租户、不做权限模型
- 不做与 ChaosForge / LoadForge 的协同

## 7. 输出结论

按"全需求待落地"口径，本次 MVP 的目标闭环是：

```
git diff → 类级影响分析 → 测试用例选择 → CI 门禁判定
```

围绕这个闭环，P0/P1 的 7 个 GAP 必须完成，P2 的 3 个 GAP 在 MVP 验收前补齐工程质量基线。
