# 需求分析 — PrecisionQA Spring Boot 模块

## 1. 项目目标

构建一个**单实例、Spring Boot 3 + Java 17** 的精准测试服务，对外提供 REST API。核心诉求是回答一个问题：

> "**我这次 PR 改动了这些类，需要跑哪些已有测试？**"

## 2. 服务对象与场景

| 角色 | 场景 | 期望输出 |
|---|---|---|
| 后端开发 | 提一个 PR | 看到一份"必跑测试清单"，不必跑全量 |
| CI 流水线 | 收到 PR webhook | 拿到测试清单，分阶段执行 |
| QA / 测试经理 | 需要评估变更风险 | 看到风险评分 + 影响范围列表 |
| 平台运维 | 接入新仓库 | 一条命令完成接入并跑首轮采集 |

## 3. 一级需求（产品级）

### R1 提供 PR 级精准测试选择
- R1.1 接收 git diff（统一 diff 文本或 base/head SHA）
- R1.2 输出推荐测试用例清单（含用例 ID、所属类、推荐理由）
- R1.3 在指定时间内返回（性能要求见 §6）

### R2 提供"用例 ↔ 代码"追溯关系
- R2.1 支持上传 JaCoCo `exec` 文件并解析
- R2.2 入库后可查询：某用例覆盖了哪些类 / 某类被哪些用例覆盖
- R2.3 支持按测试 session 隔离（CI 跑 = 一个 session）

### R3 提供 CI 门禁判定
- R3.1 提供 GitHub Actions 模板（用作示例集成）
- R3.2 服务端可判定"推荐用例是否全部通过"
- R3.3 失败时返回结构化原因（可在 PR comment 展示）

### R4 提供风险评分
- R4.1 对每个 PR 输出 0–100 的风险评分
- R4.2 评分维度至少包含：变更行数、变更类的依赖深度、变更类历史覆盖率
- R4.3 评分高于阈值时强制要求 100% 推荐用例通过

## 4. 二级需求（模块级）

### M1 git diff 解析模块
- 支持 unified diff 格式
- 提取被改动的 Java 类名集合
- 过滤非源码改动（pom.xml、resources/、test/ 目录单独标记）

### M2 静态依赖分析模块
- 基于 JavaParser 解析 import / 字段 / 方法调用
- 构建类级有向依赖图（节点 = 类，边 = "依赖")
- 支持增量更新：只重解析变更类及其反向可达节点

### M3 覆盖率采集模块
- 解析 JaCoCo `exec` + 项目 `class` 文件
- 写入 `test_class_mapping(test_id, class_fqn, hit_count)`
- 支持批量上传与去重

### M4 影响分析与选择模块
- 输入：变更类集合
- 中间：通过依赖图反向可达，得到"受影响类集合"
- 输出：通过 `test_class_mapping` 反查得到推荐测试用例
- 提供截断策略：用例量超过 N 时按风险得分排序截取 Top N

### M5 REST API 模块
- 统一前缀 `/api/v1`
- 统一响应包装 `{code, message, data}`
- 参数校验使用 Bean Validation
- 提供 Swagger UI

### M6 持久化模块
- 本地开发：H2
- 生产：PostgreSQL 14+
- Schema 管理：Flyway
- 关键表：`project`、`test_class_mapping`、`analysis_history`、`class_dependency`

## 5. 通用支撑需求

| 需求 | 说明 |
|---|---|
| 配置管理 | `application.yml` + `application-{profile}.yml`，敏感配置走环境变量 |
| 日志 | Logback + JSON 格式（生产环境），traceId 贯穿一次 API 请求 |
| 错误处理 | 全局 `@RestControllerAdvice`，业务异常 4xx，系统异常 5xx |
| 健康检查 | Spring Actuator `/actuator/health` |
| 文档 | springdoc-openapi 自动生成 OpenAPI 3.0 |

## 6. 非功能需求

| 维度 | 指标 |
|---|---|
| **响应时间** | `POST /analyze` p95 < 3s（仓库类数 < 5000 时） |
| **依赖图构建** | 5000 类规模冷启动 < 60s，增量更新 < 5s |
| **可用性** | MVP 阶段单实例即可，不强求 HA |
| **可观测** | 关键路径打 metrics（Prometheus 格式） |
| **可维护** | 模块边界清晰，单元测试行覆盖率 ≥ 70% |
| **可部署** | 一份 Dockerfile 直接构建可运行镜像 |

## 7. 约束与事实

1. 当前仓库根目录已有偏离方向的初稿（`gap_analysis.md` 等），将作为 MVP 范围之外的内容处理
2. CLAUDE.md 要求文档与注释使用中文
3. 仓库已存在 `power-gatling/`（LoadForge 压测平台 PoC），与本模块独立，互不依赖
4. 老师布置的作业要求：feature 分支以姓名拼音命名，本模块代码可以不全，**spec 必须完整**

## 8. 需求优先级

### P0（MVP 必交付）
- R1 PR 级精准测试选择（完整闭环）
- R2 "用例 ↔ 代码"追溯关系
- M1 / M2 / M3 / M4 / M5 / M6 全部模块

### P1（MVP 可接受降级）
- R3 CI 门禁判定（接入示例可以只给一个 GitHub Actions YAML 样板）
- R4 风险评分（先用简化公式：变更行数 × 依赖深度系数）

### P2（明确延后）
- ML 推荐
- 行级追溯
- 多语言 / Gradle
- 前端 Web Console
- 多租户 / 权限

## 9. 输出结论

MVP 的需求收敛在一句话：

> **"接收 PR diff，返回必跑测试清单和风险评分，并提供一份 GitHub Actions 模板让 CI 可以直接用。"**

任何超出这个范围的能力均推迟到 Phase 2 之后。
