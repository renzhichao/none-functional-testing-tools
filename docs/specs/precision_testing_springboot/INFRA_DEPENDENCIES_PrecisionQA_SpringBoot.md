# 基建与依赖（Infra / DevOps Dependencies）— PrecisionQA Spring Boot

老师讲的 Harness 四件套之四：**Infra / DevOps Rules**。

> 描述本服务运行所依赖的环境、配置、密钥、部署链路、CI/CD 流水线。AI Coding 在写涉及部署、外部调用的代码前，必须先读本文件。

## 1. 运行环境

### 1.1 环境分层

| 环境 | 用途 | 部署模式 | 数据库 |
|---|---|---|---|
| `local` | 开发者本地 | `mvn spring-boot:run` | H2（内存） |
| `dev` | 团队联调 | `docker compose` | PostgreSQL（容器） |
| `staging` | 预发验证 | K8s（待） | PostgreSQL（云托管） |
| `prod` | 生产 | K8s（待） | PostgreSQL（云托管，多 AZ） |

> MVP 阶段只交付 `local` + `dev` 两套，`staging` / `prod` 在后续阶段补齐。

### 1.2 端口与协议

| 服务 | 端口 | 协议 |
|---|---|---|
| precision-api | 8080 | HTTP |
| Actuator | 8081 | HTTP（内网） |
| PostgreSQL | 5432 | TCP |
| Prometheus 拉取 | 8081 | HTTP `/actuator/prometheus` |

## 2. 容器化

### 2.1 Dockerfile 约定

- 基础镜像：`eclipse-temurin:17-jre-jammy`
- 工作目录：`/app`
- 启动用户：非 root（`appuser:appgroup` UID 1000）
- 暴露端口：8080、8081
- HEALTHCHECK：`curl -f http://localhost:8081/actuator/health`
- 镜像标签：`precision-qa-springboot:{git_sha_short}`

### 2.2 docker-compose（dev 环境）

服务列表：
- `app` —— precision-api 主服务
- `db` —— PostgreSQL 14
- `petclinic` —— Spring PetClinic（用作 E2E fixture，可选）
- `prometheus` —— 指标抓取（可选）

依赖关系：`app` 启动需等待 `db` healthcheck pass，使用 `depends_on.condition: service_healthy`。

## 3. CI/CD

### 3.1 仓库 CI（GitHub Actions）

`.github/workflows/ci.yml` 必须包含：

- `mvn -B verify`（测试 + 静态检查 + 覆盖率）
- `docker build`（验证可构建）
- 单测覆盖率门禁（见 AUTO_TASK_CONFIG.guardrails）
- 失败时禁止合并 PR

### 3.2 客户接入用 Action 模板

提供 `precision-ci/action-template/precision-qa.yml`，客户在自己的仓库 `.github/workflows/` 下复制使用。

模板做的事：

```
1. checkout
2. setup-java 17
3. 调用 PrecisionQA /api/v1/analyze 获取推荐用例
4. mvn test -Dtest={recommended_tests}
5. 调用 PrecisionQA /api/v1/coverage/upload 上传 jacoco.exec
6. 调用 PrecisionQA /api/v1/gate/verify 判定门禁
7. 失败时 PR comment 推送结果
```

## 4. 配置与密钥

### 4.1 配置文件

- `application.yml` —— 公共默认值（**不含密钥**）
- `application-local.yml` —— 本地默认值（H2、debug 日志）
- `application-dev.yml` —— dev 环境默认值（PostgreSQL 容器）
- 敏感配置一律走环境变量

### 4.2 关键环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `local` | 启动 profile |
| `PQA_DB_URL` | `jdbc:h2:mem:pqa` | JDBC URL |
| `PQA_DB_USERNAME` | `sa` | DB 用户名 |
| `PQA_DB_PASSWORD` | （空） | DB 密码（生产必须设置） |
| `PQA_GITHUB_TOKEN` | （空） | 调用 GitHub API 的 PAT，CI 模板需要 |
| `PQA_ANALYZE_BFS_MAX_DEPTH` | `5` | 反向 BFS 深度上限 |
| `PQA_ANALYZE_BFS_MAX_NODES` | `2000` | 反向 BFS 节点上限 |
| `PQA_SELECTION_MAX_TESTS` | `500` | 推荐用例上限 |

### 4.3 密钥管理

- 本地：`.env` 文件（已加入 `.gitignore`）
- CI：GitHub Actions Secrets
- 生产：K8s `Secret` + 运行时挂载

强约束：**任何时候不得把 token / password 写入仓库或日志**。日志框架已做脱敏过滤，但 AI 写新日志语句时仍需注意。

## 5. 外部依赖

| 依赖 | 用途 | 调用方式 | 失效降级 |
|---|---|---|---|
| GitHub API | PR diff 拉取、comment 推送 | REST + PAT | 拉取失败 → 退化到 base/head SHA 比对，由调用方传 diff 文本 |
| Maven Central | 依赖下载 | 构建期 | 用本地 mirror（公司内网 Nexus） |
| Spring PetClinic | E2E fixture | git clone | 无 → 跳过 E2E 用例（CI 标记 skipped） |

## 6. 部署蓝图（Blueprint）

> 老师在课上提到的 Blueprint 概念：把"如何部署"视作一种 skill / configuration，而不是简单的 rule。

### 6.1 dev 环境一键起

```bash
cd precision-qa-springboot
cp .env.example .env
docker compose up -d
# 验证
curl http://localhost:8080/actuator/health
curl http://localhost:8080/swagger-ui.html
```

### 6.2 接入新项目（自助）

```bash
# 1. 注册项目
curl -X POST http://pqa.example.com/api/v1/projects \
  -H "Content-Type: application/json" \
  -d '{"repoUrl":"https://github.com/x/y", "defaultBranch":"main"}'

# 2. 触发首轮覆盖率上传（在客户 CI 内）
mvn test -Pcoverage
curl -X POST http://pqa.example.com/api/v1/coverage/upload \
  -F "exec=@target/jacoco.exec" \
  -F "classes=@target/classes.zip" \
  -F "session={projectId, ciRunId, gitSha}"

# 3. 在 PR 流水线复制 Action 模板即可
```

## 7. 可观测

### 7.1 日志

- 输出：`stdout`（容器友好）
- 格式：JSON（生产）、Pretty（local）
- 字段：`@timestamp / level / logger / message / traceId / spanId / mdc.*`
- 采集：由集群侧 Fluent Bit 处理，本服务不直接对接 ES

### 7.2 指标

- 暴露：`/actuator/prometheus`
- 关键 metric：
  - `pqa_analyze_total{result}` —— 分析总次数
  - `pqa_analyze_duration_seconds{quantile}` —— 分析耗时
  - `pqa_graph_build_duration_seconds{mode}` —— 依赖图构建耗时（cold / incremental）
  - `pqa_selection_size{bucket}` —— 推荐用例集大小分布

### 7.3 链路

MVP 不接 OpenTelemetry。后续接 OTLP exporter 推送到 Tempo / Jaeger。

## 8. 与仓库内其他模块的边界

| 模块 | 关系 |
|---|---|
| `power-gatling/` (LoadForge) | **完全独立**，不共享代码、配置、数据库 |
| `docs/precision_testing/product_solution.md` | 上游产品方案，本模块为其工程实现之一 |
| 其他根目录文档（`gap_analysis.md` 等） | 本次作业开始前的全仓库治理初稿，与本模块无依赖 |

## 9. 维护规则

- 本文件描述的环境信息**必须保持与实际部署同步**
- 每次 infra 变更（升级、迁移、改 secret 名）必须同步更新本文件
- AI 生成涉及部署、外部调用的代码时，**禁止虚构本文件未声明的环境变量与外部依赖**
