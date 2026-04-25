# Deployment Failure Patterns and Solutions - PrecisionQA

**Created**: 2026-04-25
**Last Updated**: 2026-04-25
**Context**: PrecisionQA 平台实施

---

## 0. Pre-Deployment Checklist

- [ ] 核心服务健康检查接口可达（200）
- [ ] Redis / PostgreSQL / Neo4j / ClickHouse 连通
- [ ] 必要密钥与配置已加载
- [ ] 关键镜像版本已存在并可拉取

---

## 1. 常见失败模式

### Problem 1.1: 影响分析结果为空
**Symptom**: 代码有变更但推荐用例集为空。  
**Root Cause**: diff 解析正常，但依赖图未刷新或追溯数据过期。  
**Solution**: 先触发依赖图增量构建，再执行影响分析。  
**Prevention**: 在流水线中强制“构图完成”作为前置门禁。

### Problem 1.2: 覆盖率聚合偏低
**Symptom**: 总覆盖率显著低于各测试子项。  
**Root Cause**: 不同测试框架路径映射未统一导致去重失败。  
**Solution**: 统一源码路径规范并增加source-map映射规则。  
**Prevention**: 新语言接入必须通过路径映射校验用例。

### Problem 1.3: 推荐结果抖动大
**Symptom**: 相同变更在不同时间推荐集合差异明显。  
**Root Cause**: 训练样本分布漂移且缺少稳定性约束。  
**Solution**: 引入基线规则兜底和最小稳定集。  
**Prevention**: 周期性回归评估并设置模型回滚阈值。
