# Infra / DevOps Dependencies - PrecisionQA Spring Boot 精准测试模块

| Field | Value |
|-------|-------|
| Document Status | Draft |
| Version | 0.1 |
| Last Updated | 2026-04-25 |

## 1. 环境依赖

| 环境项 | 要求 |
|--------|------|
| JDK | 17 或以上 |
| Maven | 3.8+ |
| CI Runner | 支持执行 Maven 和 Git 命令 |
| Git 权限 | 可读取 base/head commit |

## 2. 组件依赖顺序

1. 项目扫描器
2. Maven 测试执行
3. JaCoCo 覆盖率采集
4. git diff 解析
5. Java 静态依赖分析
6. impact engine
7. test selector
8. gate evaluator

## 3. 阻塞规则

- 若 Maven 测试无法执行，后续所有分析阻塞
- 若 JaCoCo 结果缺失，禁止输出方法级推荐
- 若 diff 获取失败，必须明确切换到全量测试
- 若 JDK 版本不兼容，任务直接失败

## 4. CI 集成约束

- 必须在源码 checkout 完成后执行
- 必须保留 `.git` 历史信息
- 必须归档覆盖率和推荐报告

## 5. 发布依赖

- 先在样板项目验证
- 再推广到一个真实 Spring Boot 服务
- 最后进入团队级 CI 模板
