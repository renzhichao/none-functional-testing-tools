# Feature Implementation Plan - PrecisionQA 精准测试平台

**Document ID**: FIP_PRECISIONQA
**Issue**: #N/A - PrecisionQA 方案落地
**Created**: 2026-04-25
**Branch**: zengfankai
**Status**: Draft
**Author**: PrecisionQA 产品组

---

## Executive Summary

PrecisionQA 将以“追溯+影响+推荐+治理”四条主线实施，先完成 Java 与 JS/TS 场景 MVP，再逐步扩展多语言和跨平台协同。实施采用三阶段：基础能力建设、智能化增强、平台协同联动。

### Key Technical Decisions

| Decision | Options Considered | Selected | Rationale |
|----------|-------------------|----------|-----------|
| 覆盖采集 | 语言自研采集器 / 复用生态工具 | 复用生态工具 | 降低接入成本与风险 |
| 依赖存储 | 关系型 / 图数据库 | Neo4j | 更适合依赖关系查询 |
| 指标存储 | PostgreSQL / ClickHouse | ClickHouse | 更适合高频聚合分析 |
| 推荐方式 | 纯规则 / 纯ML / 混合 | 规则+ML | 兼顾可解释性与效果 |
| 部署方式 | 单体 / 微服务 | 分层服务化 | 便于扩展与治理 |

---

## Section 1: Architecture Design

### 1.1 System Architecture
- 接入层：Web Console、REST API、CI/CD 插件
- 服务层：任务调度器、认证鉴权服务、配置与元数据服务、通知告警服务
- 引擎层：覆盖采集适配层、依赖图引擎、影响分析引擎、推荐引擎、覆盖聚合引擎
- 存储层：PostgreSQL（业务元数据）、Neo4j（依赖图）、ClickHouse（指标）、Redis（缓存与任务队列）

### 1.2 API Design

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/scenarios` | 创建测试场景 |
| POST | `/api/executions` | 触发分析与执行 |
| GET | `/api/executions/{id}` | 查询执行状态 |
| GET | `/api/executions/{id}/realtime` | 实时指标流 |
| GET | `/api/reports/{id}` | 查询质量报告 |

---

## Section 6: Implementation Plan

> 时间估算基于 2-3 人小组并行开发，需结合实际资源再评估。

### Phase 1: MVP — 基础能力与 Java/JS 场景（4-6 周）

| Task ID | Task Description | Dependency | Effort | Owner | Status |
|---------|-----------------|------------|--------|-------|--------|
| P1-101 | 建立覆盖数据采集适配层（Java/JaCoCo） | 无 | 3d | TBD | ❌ |
| P1-102 | 建立覆盖数据采集适配层（JS/TS/Istanbul） | 无 | 3d | TBD | ❌ |
| P1-103 | 设计并实现统一覆盖数据模型与入库流水线 | P1-101,P1-102 | 4d | TBD | ❌ |
| P1-104 | 实现静态依赖图构建（AST + 导入依赖） | 无 | 4d | TBD | ❌ |
| P1-105 | 实现基于 git diff 的基础影响分析链路 | P1-104 | 3d | TBD | ❌ |
| P1-106 | 建立规则引擎版最小回归集推荐 | P1-103,P1-105 | 3d | TBD | ❌ |
| P1-107 | 落地行/分支覆盖率聚合与基础看板 | P1-103 | 3d | TBD | ❌ |
| P1-108 | 与 GitLab CI/GitHub Actions 的 MVP 集成样例 | P1-106,P1-107 | 3d | TBD | ❌ |

**Phase 1 验收要点**：
- 至少 1 个 Java 服务 + 1 个前端项目完成接入并跑通“变更 → 影响分析 → 推荐 → 门禁”闭环。
- 行/分支覆盖率与推荐结果可视化可在 Web Console 中查看。

### Phase 2: 增强 — 动态分析与智能化（4 周）

| Task ID | Task Description | Dependency | Effort | Owner | Status |
|---------|-----------------|------------|--------|-------|--------|
| P2-201 | 接入动态调用链数据（如 APM/探针）并入 Neo4j | P1-104 | 4d | TBD | ❌ |
| P2-202 | 在影响分析中融合动态调用链，提升覆盖率 | P2-201 | 4d | TBD | ❌ |
| P2-203 | 设计并实现风险评分模型（规则版） | P1-105 | 3d | TBD | ❌ |
| P2-204 | 建立推荐 ML 特征与样本抽取流水线 | P1-106 | 4d | TBD | ❌ |
| P2-205 | 训练并接入首个 ML 推荐模型 | P2-204 | 5d | TBD | ❌ |
| P2-206 | 实现趋势看板与团队质量画像视图 | P1-107 | 4d | TBD | ❌ |

**Phase 2 验收要点**：
- 影响分析支持“静态 + 动态”组合，能明显减少误报或漏报。
- 推荐结果同时展示“规则 + ML”来源及置信度。
- 质量趋势看板可按项目/模块/团队维度切换。

### Phase 3: 协同 — 与压测/混沌平台联动（4 周）

| Task ID | Task Description | Dependency | Effort | Owner | Status |
|---------|-----------------|------------|--------|-------|--------|
| P3-301 | 定义与全链路压测平台的接口契约（覆盖+依赖+风险） | P1-107,P2-203 | 3d | TBD | ❌ |
| P3-302 | 定义与混沌测试平台的接口契约（高风险模块与实验结果） | P2-203 | 3d | TBD | ❌ |
| P3-303 | 实现压测/混沌平台数据回流 PrecisionQA 的指标映射 | P3-301,P3-302 | 4d | TBD | ❌ |
| P3-304 | 构建统一非功能质量视图与策略引擎 MVP | P3-303 | 5d | TBD | ❌ |

**Phase 3 验收要点**：
- 至少完成与压测或混沌平台之一的单向联动 POC。
- 统一质量视图中可以同时展示功能质量与稳定性/性能指标。
