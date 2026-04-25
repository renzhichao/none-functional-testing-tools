# Naming Convention Rules - PrecisionQA

**Document ID**: NAMING_PRECISIONQA
**Created**: 2026-04-25
**Branch**: zengfankai
**Status**: Draft

---

## 1. 命名总则

1. 统一使用小写英文与连字符 `-`（代码符号按语言惯例）。
2. 所有环境资源必须带环境标识：`dev/test/staging/prod`。
3. 名称应表达业务域、能力、用途，禁止无语义缩写。

## 2. 关键对象命名

| 对象 | 规则 | 示例 |
|------|------|------|
| 服务名 | `precisionqa-{module}-{env}` | `precisionqa-orchestrator-dev` |
| Redis key | `precisionqa:{domain}:{id}` | `precisionqa:executions:123` |
| API 路径 | `/api/{domain}/{resource}` | `/api/executions/{id}` |
| 任务ID | `{phase}-{seq}-{short}` | `p1-03-impact-analyzer` |
| 指标名 | `precisionqa.{domain}.{metric}` | `precisionqa.coverage.line_rate` |

## 3. 标签标准

必填标签：`Environment`、`Service`、`Owner`、`Project`、`ManagedBy`。
