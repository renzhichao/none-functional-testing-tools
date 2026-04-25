# Feature Implementation Plan - PrecisionQA Spring Boot 精准测试模块

| Field | Value |
|-------|-------|
| Document Status | Draft |
| Version | 0.1 |
| Scope | Spring Boot 精准测试模块 MVP |
| Last Updated | 2026-04-25 |

## 1. 架构设计

### 1.1 总体方案

首期采用“本地分析引擎 + CI 执行 + 文件报告”的轻量方案，不先引入复杂平台依赖。模块划分如下：

```mermaid
graph TB
    A["Spring Boot 项目仓库"] --> B["Precision CLI / Runner"]
    B --> C["Maven Test Executor"]
    C --> D["JaCoCo Exec/XML"]
    B --> E["Git Diff Analyzer"]
    B --> F["Java Static Dependency Analyzer"]
    D --> G["Coverage Mapper"]
    E --> H["Changed Symbol Set"]
    F --> I["Impact Analyzer"]
    G --> I
    I --> J["Test Selector"]
    J --> K["JSON / HTML Report"]
    J --> L["CI Gate Result"]
```

### 1.2 模块分层

| 模块 | 职责 |
|------|------|
| `project-discovery` | 识别 Maven 模块、源码目录、测试目录 |
| `coverage-ingest` | 读取 JaCoCo 结果并标准化 |
| `git-diff-parser` | 解析变更文件、类、方法、行 |
| `java-symbol-indexer` | 构建类、方法、注解、Bean 定义索引 |
| `dependency-graph` | 构建类级/方法级依赖关系 |
| `impact-engine` | 计算变更传播范围 |
| `test-selector` | 基于规则推荐测试集合 |
| `reporting` | 输出 JSON/Markdown/HTML 报告 |

## 2. 详细设计

### 2.1 技术选型

| 领域 | 选型 | 理由 |
|------|------|------|
| 主实现语言 | Java 17 | 与 Spring Boot 项目生态一致 |
| CLI 框架 | Picocli 或 Spring Boot CLI 模式 | 便于命令式执行 |
| 覆盖率 | JaCoCo | Java 生态成熟稳定 |
| Java 解析 | JavaParser | 适合首期静态分析 |
| 构建系统 | Maven 优先 | Spring Boot 企业项目常见 |
| 报告格式 | JSON + Markdown | 先满足 CI 和人工阅读 |

### 2.2 关键数据模型

#### Project

- `projectId`
- `name`
- `buildTool`
- `modules`

#### TestCase

- `testId`
- `className`
- `methodName`
- `module`
- `tags`

#### CoverageRecord

- `testId`
- `className`
- `methodSignature`
- `lineNumbers`

#### ChangedSymbol

- `filePath`
- `className`
- `methodSignature`
- `changeType`
- `lineRange`

#### Recommendation

- `testId`
- `reason`
- `confidence`
- `mode`

### 2.3 分析流程

1. 扫描项目结构并校验构建工具
2. 执行测试并产出 JaCoCo 数据
3. 生成测试到代码覆盖映射
4. 读取 git diff 生成变更符号集
5. 构建静态依赖图
6. 计算受影响范围
7. 生成推荐测试集合
8. 输出报告并执行门禁

### 2.4 Spring Boot 特殊处理

- 识别 `@SpringBootApplication` 作为应用根
- 识别 `@Bean` 工厂方法建立 Bean 到实现类的映射
- 识别 `@Autowired`、构造注入、`@Resource`
- 过滤 `$$SpringCGLIB$$`、`$Proxy` 等代理类
- 对反射和条件装配保留“分析不确定”标记

## 3. 安全设计

- 所有分析在本地或客户 CI 环境内运行
- 默认不向外部网络发送源码或覆盖数据
- 日志脱敏处理路径中的环境变量和 token

## 4. 性能设计

- 覆盖率解析、diff 解析、依赖构建分阶段计时
- 依赖分析优先做增量缓存
- 多模块项目支持按模块并行分析

## 5. 风险评估

参考 [`FAILURE_PATTERNS_PrecisionQA_SpringBoot.md`](/Users/yumei/codes/none-functional-testing-tools/docs/specs/precision_testing_springboot/FAILURE_PATTERNS_PrecisionQA_SpringBoot.md:1)。

| 风险 ID | 描述 | 应对方式 |
|---------|------|----------|
| R-01 | JaCoCo 无法精确区分测试方法级覆盖 | 必要时接入 test-level 执行模式 |
| R-02 | Spring 代理导致符号映射错误 | 增加代理类过滤和源类回溯 |
| R-03 | 反射/动态加载导致静态分析不全 | 标记未知影响并扩大推荐集 |
| R-04 | 多模块依赖链过大导致性能抖动 | 增量缓存 + 模块级边界分析 |

## 6. 实施计划

### Phase 1

- CLI 骨架
- 项目扫描
- Maven + JaCoCo 跑通
- 基础覆盖映射

### Phase 2

- git diff 解析
- Java 静态依赖分析
- 影响分析
- 基础推荐器

### Phase 3

- CI 门禁
- 报告输出
- 多模块优化
- 示例项目验证

## 7. 测试策略

- 解析器单元测试
- Spring Boot 示例项目集成测试
- 多模块 Maven 回归测试
- 降级与错误场景测试

## 8. 发布与回滚

- 首先以 CLI 工具方式交付
- 在 1 到 2 个内部样板项目灰度验证
- 如推荐结果异常，回退至全量测试模式

## 9. Review History

| Version | Date | Author | Notes |
|---------|------|--------|-------|
| 0.1 | 2026-04-25 | Codex | 首版 FIP 草案 |
