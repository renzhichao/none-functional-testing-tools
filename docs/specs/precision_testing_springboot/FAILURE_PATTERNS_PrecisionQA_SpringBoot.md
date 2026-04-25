# Failure Patterns - PrecisionQA Spring Boot 精准测试模块

| Field | Value |
|-------|-------|
| Document Status | Draft |
| Version | 0.1 |
| Last Updated | 2026-04-25 |

## 1. 失败模式清单

| Pattern ID | 场景 | 影响 | 恢复方式 |
|------------|------|------|----------|
| FP-01 | JaCoCo 文件未生成 | 无法分析覆盖率 | 检查 Maven 插件与测试任务 |
| FP-02 | 测试方法级映射缺失 | 推荐结果失真 | 回退到类级推荐 |
| FP-03 | Spring 代理类进入覆盖结果 | 影响分析噪音大 | 启用代理类过滤规则 |
| FP-04 | git diff 范围错误 | 分析目标不准确 | 校验 base/head commit |
| FP-05 | 多模块路径映射失败 | 覆盖数据归属错误 | 按模块重新建立路径前缀 |
| FP-06 | 反射调用未被识别 | 漏掉真实影响范围 | 提升为 broad 模式并标记未知风险 |

## 2. 根因模板

### FP-01 JaCoCo 文件未生成

- 常见根因：
  - Maven profile 未启用
  - 测试未执行
  - 路径配置错误
- 诊断动作：
  - 检查 `target/site/jacoco` 和 `jacoco.exec`
  - 检查 surefire/failsafe 执行结果

### FP-03 Spring 代理类进入覆盖结果

- 常见根因：
  - AOP/CGLIB 增强类未过滤
  - 测试时加载了代理实现
- 诊断动作：
  - 检查类名中 `$$SpringCGLIB$$`、`$Proxy`
  - 比对源类和运行时类映射

## 3. 降级策略

- 覆盖映射缺失时：回退到类级推荐
- 方法级依赖分析失败时：回退到类级影响分析
- diff 解析失败时：回退到全量测试
- Spring 特性无法解析时：标记 `unknown-impact` 并扩大推荐范围

## 4. 预防清单

- [ ] 所有样板项目必须固定 JDK 版本
- [ ] Maven 插件版本必须统一
- [ ] 覆盖率与 diff 解析必须有结构化日志
- [ ] 所有降级必须记录原因码
