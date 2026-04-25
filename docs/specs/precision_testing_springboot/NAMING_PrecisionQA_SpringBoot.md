# Naming Rules - PrecisionQA Spring Boot 精准测试模块

| Field | Value |
|-------|-------|
| Document Status | Draft |
| Version | 0.1 |
| Last Updated | 2026-04-25 |

## 1. 总原则

- 使用小写短横线命名目录和部署单元
- 使用驼峰或大驼峰命名 Java 类型
- 命名必须体现职责，不允许出现 `misc`、`temp`、`util2` 这类模糊名称

## 2. 模块命名

| 对象 | 规则 | 示例 |
|------|------|------|
| Maven 模块 | `precision-{domain}` | `precision-cli` |
| Java 包 | `com.company.precision.{domain}` | `com.company.precision.coverage` |
| Spring Bean | `{domain}{role}` | `impactAnalyzer` |
| 配置前缀 | `precision.{domain}` | `precision.git` |

## 3. 测试命名

| 对象 | 规则 | 示例 |
|------|------|------|
| 单元测试类 | `{ClassName}Test` | `ImpactAnalyzerTest` |
| 集成测试类 | `{FeatureName}IT` | `CoveragePipelineIT` |
| 测试 ID | `{module}:{class}#{method}` | `order-service:OrderServiceTest#shouldCreateOrder` |

## 4. 报告文件命名

- JSON 报告：`precision-report-{commit}.json`
- Markdown 报告：`precision-summary-{commit}.md`
- HTML 报告：`precision-summary-{commit}.html`

## 5. 分支命名建议

- `feature/precision-springboot-mvp`
- `feature/precision-impact-analysis`
- `fix/precision-jacoco-parser`

## 6. 保留字与禁用词

- 禁止：`tmp`、`misc`、`helper2`、`newService`
- 谨慎使用：`common`、`core`

## 7. 标签规范

- `system=precisionqa`
- `module=precision-testing`
- `language=java`
- `runtime=spring-boot`
