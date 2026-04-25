# 命名规则（Learning Rules）— PrecisionQA Spring Boot

老师讲的 Harness 四件套之一：**Naming Rules / Learning Rules**。本文件记录在本模块开发过程中需要 AI Coding 工具一致遵守的命名约束，避免不同 session 生成的代码漂移。

## 1. 包名

| 层 | 包名 | 示例 |
|---|---|---|
| 入口 | `com.example.pqa` | `PrecisionQaApplication` |
| Controller | `com.example.pqa.api.controller` | `AnalyzeController` |
| DTO | `com.example.pqa.api.dto` | `AnalyzeRequest`, `AnalyzeResponse` |
| Domain | `com.example.pqa.core.domain` | `ChangeSet`, `ImpactScope` |
| Service | `com.example.pqa.core.service` | `AnalyzeService` |
| Port | `com.example.pqa.core.port` | `GraphPort`, `MappingPort` |
| 解析器 | `com.example.pqa.diff` / `pqa.coverage` / `pqa.graph` | `DiffParser`, `JacocoExecParser` |
| 持久化 | `com.example.pqa.storage.entity` / `.repository` | `ProjectEntity`, `ProjectRepository` |
| 配置 | `com.example.pqa.config` | `JpaConfig`, `OpenApiConfig` |

## 2. 类名

### 2.1 后缀约定（强约束）

| 类型 | 后缀 | 例子 |
|---|---|---|
| REST Controller | `Controller` | `AnalyzeController` |
| 应用服务 | `Service` | `AnalyzeService` |
| 仓储接口 | `Repository` | `ProjectRepository` |
| JPA 实体 | `Entity` | `ProjectEntity` |
| 领域对象 | 无后缀 | `ChangeSet` |
| 请求/响应 DTO | `Request` / `Response` | `AnalyzeRequest` |
| 异常 | `Exception` | `ProjectNotFoundException` |
| 配置 | `Config` | `JpaConfig` |
| 静态工具 | `Utils` | `ClassNameUtils` |
| 常量 | `Constants` | `ApiConstants` |
| 端口接口 | 无后缀（业务名 + 角色） | `GraphPort`, `MappingPort` |

### 2.2 禁止的命名

- ❌ `*Manager` / `*Helper` / `*Handler`（除非是 Spring 框架强制要求的，如 `ExceptionHandler`）
- ❌ `*Impl` 后缀（接口与实现 1:1 时直接合并；多实现时按业务能力命名 `JpaProjectRepository`）
- ❌ 全大写缩写（如 `JSONParser` → 应写作 `JsonParser`）

## 3. REST API 路径

- 前缀：`/api/v1`
- 资源使用复数名词：`/projects`、`/analyses`、`/mappings`
- 动作型 endpoint 使用动词：`/coverage/upload`、`/gate/verify`
- kebab-case 不使用 camelCase：`/analysis-history` 而不是 `/analysisHistory`
- 路径参数语义化：`/projects/{projectId}` 而不是 `/projects/{id}`

## 4. 数据库

### 4.1 表名

- 蛇形小写：`test_class_mapping`
- 单数：`project` 而不是 `projects`
- 不加业务前缀（库名已隔离）

### 4.2 列名

- 蛇形小写：`created_at`
- 主键统一 `id`（`BIGINT` + 自增）
- 外键格式：`{ref_table}_id`，例：`project_id`
- 时间戳统一：`created_at` / `updated_at`（`TIMESTAMPTZ`）
- 软删除字段：`deleted_at`（`NULL` 表示未删）

### 4.3 索引名

- 普通索引：`idx_{table}_{col1}_{col2}`
- 唯一索引：`uk_{table}_{col1}_{col2}`
- 外键：`fk_{table}_{ref_table}`

## 5. 配置项

- 配置 key 全小写、点号分隔：`pqa.analyze.bfs-max-depth`
- 自定义前缀统一 `pqa.`，避免与 `spring.` / `management.` 冲突
- 环境变量：`PQA_ANALYZE_BFS_MAX_DEPTH`（前缀 + 全大写下划线）

## 6. 测试

### 6.1 测试类命名

- 单测：被测类名 + `Test`，例：`DiffParserTest`
- 集成测：`*IT`（让 Failsafe 识别），例：`AnalyzeControllerIT`
- E2E：`*E2E`，例：`PetClinicE2E`

### 6.2 测试方法命名（强约束）

格式：`should_{预期结果}_when_{条件}`

```java
@Test
void should_extract_java_classes_when_diff_contains_only_src_main()
@Test
void should_skip_non_java_files_when_diff_contains_resources()
@Test
void should_throw_when_input_diff_is_blank()
```

不接受：`testParse()`、`test1()`、`parseSuccess()`。

### 6.3 测试数据

- Fixture 文件放在 `src/test/resources/fixtures/{模块}/{用途}.txt`
- Fixture 命名：`{场景}.{ext}`，例：`fixtures/diff/rename_file.diff`

## 7. Git 与 PR

### 7.1 分支

- 功能分支：`feature/{姓名拼音}-{简短描述}`，例：`feature/bolin-precision-qa-spec`
- 修复分支：`fix/{issue-id}-{简短描述}`
- 发布分支：`release/v{x.y.z}`

### 7.2 Commit 信息

- 遵循 Conventional Commits
- 类型：`feat / fix / docs / refactor / test / chore / ci`
- 中文/英文均可，不混用

### 7.3 PR 标题

- 与首个 commit 一致：`docs(pqa): add precision testing spec set`

## 8. 日志与异常

### 8.1 日志

- 使用 SLF4J，禁止 `System.out`
- 占位符：`{}`，禁止字符串拼接
- 日志级别：
  - `ERROR`：业务异常 + 堆栈
  - `WARN`：可恢复异常 + 业务降级
  - `INFO`：关键流程进出（每次 analyze 一条）
  - `DEBUG`：解析细节、依赖图遍历过程
- traceId 写入 MDC，每条日志自动带

### 8.2 异常

- 业务异常继承 `PqaBusinessException`，带错误码
- 系统异常不 catch，由 `@RestControllerAdvice` 兜底
- 错误码格式：`PQA-{模块}-{序号}`，例：`PQA-DIFF-001`
- 错误码集中维护在 `ApiConstants.ErrorCode`

## 9. 来源说明

本规则随项目演进。**禁止手工修改本文件**，必须由 AI 工具基于 commit 历史与 review 反馈重新生成（参考老师讲的"learning rules 自动生成"原则）。

本文件初版基于 FIP §3 / §6 / §7 + 团队过往 Spring Boot 项目的常见踩坑总结而成。
