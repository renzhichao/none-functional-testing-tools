# PrecisionQA Spring Boot —— Spec Set

> 本目录是精准测试平台 (PrecisionQA) **Spring Boot 模块**的完整 spec 集合，按老师讲的 **Spec Coding + Harness** 方法论组织。
>
> 配套作业：把仓库现有 `docs/precision_testing/product_solution.md` 的产品方案，落到一个**可独立运行的 Spring Boot 3 服务**上。

## 1. MVP 一句话定义

> 接收 PR diff，返回必跑测试清单和风险评分，并提供一份 GitHub Actions 模板让 CI 可以直接用。

核心闭环：

```
git diff → 类级影响分析 → 测试用例选择 → CI 门禁判定
```

## 2. 文档导航

### 2.1 核心 Spec（按 Spec Coding 流程顺序阅读）

| 顺序 | 文档 | 作用 |
|---|---|---|
| 1 | [GAP_PrecisionQA_SpringBoot.md](GAP_PrecisionQA_SpringBoot.md) | 现状 vs 目标，识别全部待落地 gap |
| 2 | [REQ_PrecisionQA_SpringBoot.md](REQ_PrecisionQA_SpringBoot.md) | 一级/二级需求 + MVP 边界 |
| 3 | [FIP_PrecisionQA_SpringBoot.md](FIP_PrecisionQA_SpringBoot.md) | 技术架构 + 模块划分 + 数据模型 |
| 4 | [TASK_LIST_PrecisionQA_SpringBoot.md](TASK_LIST_PrecisionQA_SpringBoot.md) | 任务拆解 + 依赖图 + 验收标准 |

### 2.2 Harness 四件套（约束注入）

老师讲的 Harness 四件套，约束 AI Coding 在执行 task 时的行为，避免 spec 落地时漂移：

| 类型 | 文档 | 作用 |
|---|---|---|
| Learning Rules | [NAMING_PrecisionQA_SpringBoot.md](NAMING_PrecisionQA_SpringBoot.md) | 包名、类名、API、DB、日志的命名约束 |
| Failure Patterns | [FAILURE_PATTERNS_PrecisionQA_SpringBoot.md](FAILURE_PATTERNS_PrecisionQA_SpringBoot.md) | 项目领域内反复出现的失效模式 |
| Auto Task Config | [AUTO_TASK_CONFIG_PrecisionQA_SpringBoot.yaml](AUTO_TASK_CONFIG_PrecisionQA_SpringBoot.yaml) | 任务自动调度、上下文注入、Lark Loop 配置 |
| Infra / DevOps | [INFRA_DEPENDENCIES_PrecisionQA_SpringBoot.md](INFRA_DEPENDENCIES_PrecisionQA_SpringBoot.md) | 环境、容器、CI/CD、配置与密钥 |

## 3. 阅读顺序建议

| 角色 | 推荐顺序 |
|---|---|
| 新人快速上手 | README → REQ → FIP |
| Code Review | 改动文件对应模块 → NAMING → FAILURE_PATTERNS |
| 接手实施 | TASK_LIST → AUTO_TASK_CONFIG → 对应模块 spec |
| 部署运维 | INFRA_DEPENDENCIES → FIP §6 |

## 4. 与仓库其他内容的关系

| 内容 | 关系 |
|---|---|
| `docs/precision_testing/product_solution.md` | **上游产品方案**，本 spec 是其工程实现的 MVP |
| `power-gatling/` (LoadForge) | 同仓不同模块，**完全独立**，不共享代码 |
| 仓库根目录 `gap_analysis.md` 等初稿 | 本次作业开始前的全仓库治理初稿，**已在 commit `xxx` 中迁移到 `archive/`** |

## 5. 范围之外（明确不做）

- ❌ 行级追溯（仅类级）
- ❌ ML 推荐
- ❌ 多语言支持（仅 Java）
- ❌ Gradle 项目（仅 Maven）
- ❌ 前端 Web Console（用 Swagger UI）
- ❌ 多租户与权限模型
- ❌ 与 ChaosForge / LoadForge 的协同

## 6. 完成度

| 交付物 | 状态 |
|---|---|
| Spec 文档（8 份） | ✅ 本次作业范围 |
| 后端代码骨架 | ⏳ 后续阶段 |
| Dockerfile + docker-compose | ⏳ 后续阶段 |
| PetClinic E2E 验证 | ⏳ 后续阶段 |

## 7. 作业说明

- **分支**：`bolin`（本人姓名拼音）
- **作业要求来源**：现场培训老师布置的"Spec Coding 实操作业 - 选项 2 精准测试 Spring Boot"
- **本次提交内容**：8 份 spec 文档 + 旧初稿归档
- **代码留待后续 PR**：老师明确说"代码可以不全，spec 必须完整"
