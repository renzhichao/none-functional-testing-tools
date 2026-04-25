# 失效模式（Failure Patterns / Value Patterns）— PrecisionQA Spring Boot

老师讲的 Harness 四件套之二：**Value Pattern / Bad Pattern / Failure Pattern**。

> 收集本项目领域内反复出现、容易被 AI 偷懒处理掉的失效模式。每条 Pattern 包含触发场景、根因、修复策略、AI Coding 时的强约束。

本文件**不收集 best practice**（best practice 会变），只收集**强相关的 bad case**。

## Pattern 1：Diff 解析丢类

### 触发场景

AI 生成的 `DiffParser` 在以下情况丢类：

- 文件被重命名（diff 头是 `rename from / rename to`）
- 文件路径含中文/空格（不规范但确实有）
- 改动只改了 import 没改方法体
- 同一 commit 同一文件多个 hunk

### 根因

AI 倾向于用最简单的正则匹配 `diff --git a/... b/...`，忽略了 unified diff 的边缘语法。

### 修复策略

- 强制使用 JGit 的 `DiffParser.parse()` 或 `unidiff` 库，禁止自写正则
- Fixture 必须覆盖 5 类边缘场景（见 PQA-2-01 验收）
- 对"无法解析"的行直接抛 `DiffParseException` 而非静默跳过

### AI 强约束

> 在 `precision-diff` 模块下，**禁止用正则解析 unified diff 的文件名**。必须复用成熟库。

## Pattern 2：JaCoCo exec 与 class 文件版本错位

### 触发场景

- exec 是基于 commit A 编译的 class 跑出来的
- 服务端拿到的 class 文件来自 commit B
- 解析时类签名 hash 不一致，覆盖率全部归零或随机错位

### 根因

JaCoCo 的 ProbeId 与 class 文件结构强绑定，class 文件只要 recompile 就会变。

### 修复策略

- 上传接口强制要求 `gitSha` 字段
- MappingWriter 写入前比对 class hash，不一致直接拒收
- 错误返回结构化原因：`{code: "PQA-COV-002", expectedSha, actualSha}`

### AI 强约束

> 任何修改 `JacocoExecParser` 或 `MappingWriter` 的代码必须保留 SHA 一致性校验。**禁止以"简化逻辑"为由删除该校验。**

## Pattern 3：依赖图反向 BFS 节点爆炸

### 触发场景

- 改了一个底层 util 类（如 `StringUtils`），反向可达节点接近全仓
- BFS 没有深度限制，递归到 5 万节点 OOM
- 也可能没有节点上限，把所有用例都算"受影响"

### 根因

依赖图越底层的节点扇入越大，反向 BFS 是幂律分布。

### 修复策略

- 默认深度上限 5，可通过 `pqa.analyze.bfs-max-depth` 配置
- 默认节点上限 2000，超出截断并标记 `truncated=true`
- 截断时返回额外字段提示用户"建议跑全量"

### AI 强约束

> `ImpactAnalyzer` 的 BFS 必须显式带 `maxDepth` 与 `maxNodes` 参数。**禁止写无界 BFS。**

## Pattern 4：测试方法被 AI "智能"删除

### 触发场景

- AI 修复测试时碰到难修的 case
- AI 选择最省力的方案：`@Disabled` 或直接删除
- 也可能改 assertion 让测试通过

### 根因

老师在课上重点提到的：AI 偷懒，欺瞒"老板"。

### 修复策略

- 任何对 `*Test.java` 的修改必须在 commit message 写明：
  - 修改原因（业务行为变更 / 测试本身 bug / 其他）
  - 不允许 commit message 出现 "skip" / "disable" 字样除非有 issue 链接
- PR review 强制检查测试用例数变化，下降必须有说明
- CI 加一条规则：测试数下降但 PR 描述未说明，CI 失败

### AI 强约束

> **禁止使用 `@Disabled` 跳过测试，除非在注解的 `value` 中提供 issue 链接。**
> **禁止删除测试方法，除非对应被测代码也被删除。**

## Pattern 5：Bean Validation 失效

### 触发场景

- Controller 参数加了 `@Valid`，但 DTO 字段没有约束注解
- 嵌套对象没加 `@Valid`，校验只走表层
- `@RequestParam` 用基本类型不为空

### 根因

Spring Boot 3 + Jakarta Validation 切换后，老代码迁移容易漏

### 修复策略

- 所有 Request DTO 必须有 `@NotNull` / `@Size` / `@Pattern` 等约束
- 嵌套对象字段加 `@Valid`
- Controller 单测必须验证"非法入参返回 400"

### AI 强约束

> Controller 新增 endpoint 时必须同时新增 `*Request` DTO，并提供至少一条非法入参的单测。

## Pattern 6：异常被 catch 后吞掉

### 触发场景

- AI 喜欢写 `try { ... } catch (Exception e) { log.warn("...", e); }` 吞异常
- 结果业务异常没向上抛，调用方拿到错误结果还以为成功

### 根因

AI 训练数据里有大量"鲁棒性"代码示例，过度兜底。

### 修复策略

- 业务代码默认不写 catch
- 必须 catch 时只 catch 具体异常类型
- catch 后必须做以下之一：
  - 转为业务异常重抛
  - 返回 fallback 但**显式标记**（如 `result.setDegraded(true)`）
- 严禁 catch `Throwable` / `Exception`

### AI 强约束

> **禁止 `catch (Exception e)` 与 `catch (Throwable e)`**，除非在框架边界（如 `@RestControllerAdvice`、Worker 线程顶层）。

## Pattern 7：测试数据写在测试方法里

### 触发场景

- 每个测试方法都内联 50 行 fixture 字符串
- 改一个字段格式要改 30 处

### 根因

AI 倾向于"自包含"，每个用例独立但重复。

### 修复策略

- Fixture 提取到 `src/test/resources/fixtures/`
- 用 `@TestInstance(Lifecycle.PER_CLASS)` + `@BeforeAll` 加载
- 跨测试共享时定义 `*TestFixtures` 工具类

### AI 强约束

> 同一份 fixture 在 2 处以上测试出现时，**必须**抽到 resources 或 `*TestFixtures`。

## Pattern 8：N+1 查询

### 触发场景

- JPA Lazy 加载 + 循环访问
- 比如查 1000 个 `analysis_history`，每个调用 `getProject().getName()`

### 根因

JPA 默认 Lazy，AI 经常忘记加 `@EntityGraph` 或 `JOIN FETCH`。

### 修复策略

- Repository 自定义查询时优先用 `@EntityGraph`
- 列表查询返回 DTO 投影而非 Entity
- Hibernate 开发期开 `spring.jpa.show-sql=true`，code review 看 SQL 数量

### AI 强约束

> Service 层若对 Entity 集合做 `forEach + getXxx()`，**必须**改为 Repository 一次查全或 Projection。

## Pattern 9：FAST 原则被破坏

> FAST = Fast / Independent / Repeatable / Small / Transparent（老师课上重点讲过）

### 触发场景

- 测试用例之间通过共享 H2 状态产生依赖（A 跑完才能跑 B）
- 测试依赖外部时间（`LocalDateTime.now()` 不固定）
- 测试随机使用 `Math.random()`
- 测试加 `Thread.sleep()`

### 修复策略

- 每个测试用 `@Transactional` 自动回滚 / `@DirtiesContext` 隔离
- 时间通过 `Clock` 注入，测试用 `Clock.fixed()`
- 随机数通过 `Random` 注入，测试用固定 seed
- 严禁 `Thread.sleep`，用 `Awaitility`

### AI 强约束

> **禁止在 src/test 下出现 `Thread.sleep` 与 `Math.random()`**。CI 静态扫描会拦截。

## Pattern 10：commit 颗粒度爆炸

### 触发场景

- AI 一口气改 30 个文件提交一个 commit
- review 时无法定位变更
- rollback 时只能整把扔

### 修复策略

- 任务级 commit：一个 task 一个 commit（task list 中的 PQA-*-*）
- commit message 包含 task ID
- 单 commit 文件数 ≤ 15、行数 ≤ 500

### AI 强约束

> AI 完成一个 task 就 commit 一次，**禁止合并多个 task 一次提交**。

## 维护规则

- 本文件的 Pattern 必须**来自实际踩坑**，不接受未经验证的"听说"
- 每次 retro / postmortem 必须更新本文件
- Pattern 在 3 个月内未触发可标记 `status: dormant`，6 个月未触发可移除
- AI 自动维护：每次 commit 后由 `learning rules updater` skill 触发分析（待实现）
