# Infrastructure & DevOps Dependency Rules - PrecisionQA

**Document ID**: DEPS_PRECISIONQA
**Created**: 2026-04-25
**Branch**: zengfankai
**Status**: Draft

---

## Section 1: Environment Dependency Rules

- 发布顺序必须遵循：`dev -> test -> staging -> prod`
- 禁止跨环境复用状态文件、密钥与数据库账号
- `staging/prod` 变更需人工审批（产品负责人 + 技术负责人）

| Env | VPC / 网络 | 数据源 | CI 规则 |
|-----|-----------|--------|---------|
| dev | 可共享 VPC，隔离命名空间 | 共享开发库或匿名数据 | 允许频繁变更，可跳过部分门禁 |
| test | 独立或半隔离网络 | 接近真实但可重置数据 | 必须通过基础门禁与回归套件 |
| staging | 与 prod 高度同构 | 生产数据脱敏或完整镜像 | 必须通过全部门禁，不允许手工改配置 |
| prod | 完整隔离网络 | 生产数据 | 严格变更流程与回滚预案 |

## Section 2: Component Dependencies

| Component | Depends On | Blocks |
|-----------|------------|--------|
| 覆盖采集引擎 | 代码仓库接入、测试执行器 | 追溯构建 |
| 依赖图引擎 | AST解析、调用链采集 | 影响分析 |
| 影响分析引擎 | 依赖图、diff解析 | 用例推荐 |
| 推荐引擎 | 追溯数据、历史执行结果 | CI门禁 |
| 覆盖聚合引擎 | 各测试类型覆盖数据 | 质量看板 |

## Section 3: Deployment Blocking Rules

### 🔴 Hard Blockers
- 依赖图构建失败
- 覆盖率采集链路中断
- 风险评分服务不可用
- 关键存储（Redis/PG/Neo4j/ClickHouse）不可达

### 🟡 Soft Blockers
- 非关键模块覆盖率低于阈值
- 推荐置信度低于预期但有规则兜底

### 环境级 Blocker 规则

| Environment | Hard Blockers | Soft Blockers | 说明 |
|-------------|--------------|---------------|------|
| dev | 仅“关键存储不可达”为硬阻塞 | 其余全部为告警 | 允许快速迭代排障 |
| test | 表中全部生效 | 推荐相关为告警 | 需保证功能正确性 |
| staging | 表中全部生效 | 表中全部生效 | 基本等同生产标准 |
| prod | 表中全部生效 + 手工审批未通过 | 表中全部生效 | 任一软阻塞需明确豁免说明 |

## Section 4: Validation Checklists

### Pre-Deployment
- [ ] 配置和密钥校验通过
- [ ] 依赖服务健康检查通过
- [ ] 核心接口冒烟通过

### Post-Deployment
- [ ] 变更影响分析可用
- [ ] 推荐结果可解释且可追溯
- [ ] 质量看板指标更新正常

### Rollback Readiness
- [ ] 所有 PrecisionQA 核心服务镜像保留最近 3 个可回滚版本
- [ ] 数据库与图/指标存储具备最近一次快照或备份点
- [ ] 回滚步骤已在运行手册中演练至少 1 次
