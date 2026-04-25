# PrecisionQA Docs Prototype Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 完善 PrecisionQA 精准测试产品方案，并新增一个可直接打开的完整静态 HTML 平台原型。

**Architecture:** 文档继续沿用现有 Markdown 产品方案结构，在第 4-8 节之间补充产品落地、数据模型、页面结构和治理指标，并在末尾增加原型说明。原型采用单文件 HTML，内联 CSS/JS 和 mock 数据，实现左侧导航、项目切换、影响分析、用例推荐、覆盖治理、质量门禁、报告和设置页面。

**Tech Stack:** Markdown, HTML5, CSS3, vanilla JavaScript, no external dependencies.

---

## File Structure

- Modify: `docs/precision_testing/product_solution.md`
  - 保留现有产品方案主线。
  - 新增用户旅程、页面功能、数据模型、算法指标、安全集成、原型说明等章节。
  - 更新文档版本日期为 `2026-04-25`。
- Create: `docs/precision_testing/prototype/index.html`
  - 单文件静态原型。
  - 内联 CSS 定义企业 SaaS 控制台视觉。
  - 内联 JS 定义 mock 数据、导航渲染、项目切换、扫描变更、生成推荐、报告选择。
- Verify only: `docs/superpowers/specs/2026-04-25-precisionqa-docs-prototype-design.md`
  - 用作需求核对，不修改。

---

### Task 1: Expand Product Solution

**Files:**
- Modify: `docs/precision_testing/product_solution.md`

- [ ] **Step 1: Inspect current section boundaries**

Run:

```bash
rg -n "^## |^### |文档版本" docs/precision_testing/product_solution.md
```

Expected: Output lists sections 1-8 and the existing version footer. Use this to insert new content without breaking existing numbering.

- [ ] **Step 2: Add user roles and journeys after Section 2**

Insert after the existing `## 2. 目标客户` section a new section named `## 3. 用户角色与核心旅程`, then renumber the old sections 3-8 to 4-9. The inserted content must include this structure:

```markdown
## 3. 用户角色与核心旅程

### 3.1 核心用户角色

| 角色 | 关注目标 | 典型动作 | 核心指标 |
|------|---------|---------|---------|
| 研发工程师 | 快速确认代码变更影响范围 | 在 PR 中查看受影响模块和推荐用例 | PR反馈时长、缺陷逃逸率 |
| 测试工程师 | 用最少用例覆盖最高风险变更 | 复核推荐用例、补充手工验证、跟踪覆盖盲区 | 推荐命中率、覆盖盲区数 |
| 测试负责人 | 管理团队测试效率和质量风险 | 设置门禁策略、查看团队质量趋势 | 回归节省时长、门禁拦截率 |
| 架构/质量负责人 | 建立代码到质量的追溯体系 | 审视高风险模块、推动技术债治理 | 高风险模块收敛率、质量基线达标率 |
| DevOps 管理员 | 确保平台稳定接入研发流水线 | 配置仓库、CI插件、权限和通知 | 接入成功率、流水线稳定性 |

### 3.2 端到端业务旅程

```mermaid
graph LR
    A[项目接入] --> B[覆盖基线采集]
    B --> C[代码变更扫描]
    C --> D[影响范围分析]
    D --> E[智能用例推荐]
    E --> F[CI/CD门禁执行]
    F --> G[质量报告沉淀]
    G --> B
```

1. **项目接入**：绑定代码仓库、测试框架和 CI/CD 流水线，建立项目质量空间。
2. **覆盖基线采集**：通过 Agent 或测试框架插件采集单元、集成、E2E 和手工测试覆盖数据。
3. **代码变更扫描**：解析 PR、分支或版本差异，识别变更文件、方法和依赖节点。
4. **影响范围分析**：结合静态依赖图、动态调用链和历史缺陷数据，计算影响模块和风险等级。
5. **智能用例推荐**：生成最小但可信的测试集合，并说明推荐理由、置信度和预计节省时间。
6. **CI/CD门禁执行**：根据新增代码覆盖率、高风险模块覆盖率和推荐用例结果判断是否放行。
7. **质量报告沉淀**：沉淀覆盖趋势、用例有效性、门禁拦截和盲区收敛数据，反哺下一轮推荐。
```

- [ ] **Step 3: Add product page matrix after core feature matrix**

After the existing core features section, add `### 页面与功能清单` under the core capability section. Use this exact table content:

```markdown
### 页面与功能清单

| 页面 | 目标 | 关键能力 | 关键指标 |
|------|------|---------|---------|
| 总览 Dashboard | 快速判断项目质量状态 | 覆盖趋势、风险变更、门禁状态、节省时长 | 综合覆盖率、门禁通过率、节省执行时长 |
| 项目空间 | 管理多项目接入与质量基线 | 仓库列表、语言栈、CI状态、基线版本 | 项目接入率、基线新鲜度 |
| 变更影响分析 | 解释一次代码变更影响了什么 | Diff解析、依赖链、风险评分、影响服务 | 影响模块数、高风险节点数 |
| 智能用例推荐 | 决定本次应该测哪些用例 | 推荐集合、置信度、推荐理由、执行优先级 | 推荐命中率、用例压缩率 |
| 覆盖率治理 | 发现覆盖盲区并推动收敛 | 多维覆盖、模块热力图、盲区列表、趋势 | 行/分支/方法/需求覆盖率 |
| 质量门禁 | 将精准测试结果接入发布流程 | 阈值策略、失败原因、豁免审批、审计 | 拦截率、误拦截率、豁免率 |
| 报告中心 | 沉淀可追溯质量资产 | 影响分析报告、推荐报告、覆盖趋势报告 | 报告生成数、整改闭环率 |
| 平台设置 | 完成企业级接入与治理配置 | 仓库、CI、测试框架、角色、通知配置 | 集成成功率、配置合规率 |
```

- [ ] **Step 4: Add data model and traceability section after architecture module description**

After `### 4.2 核心模块说明`, add a section named `### 4.3 数据模型与追溯关系`, and increment the original `### 4.3 技术选型` to `### 4.4 技术选型`. Insert:

```markdown
### 4.3 数据模型与追溯关系

| 实体 | 说明 | 关键字段 |
|------|------|---------|
| Project | 质量空间和配置边界 | project_id, name, domain, owner, quality_baseline |
| Repository | 代码仓库与分支信息 | repo_id, url, default_branch, language_stack |
| Commit/PR | 一次可分析的代码变更 | commit_id, diff, author, changed_files, risk_score |
| CodeNode | 可追溯的代码节点 | node_id, file_path, symbol, node_type, complexity |
| TestCase | 自动化或手工测试用例 | case_id, name, type, owner, avg_duration, flakiness |
| CoverageRecord | 测试执行产生的覆盖记录 | run_id, case_id, node_id, line_hits, branch_hits |
| RecommendationTask | 一次用例推荐任务 | task_id, commit_id, confidence, selected_cases, saved_time |
| QualityGate | CI/CD质量门禁策略 | gate_id, scope, threshold, status, exception_rule |
| Report | 可审计的质量报告 | report_id, type, conclusion, generated_at, actions |

```mermaid
graph TB
    PR[Commit/PR] --> CN[CodeNode]
    CN --> CR[CoverageRecord]
    TC[TestCase] --> CR
    PR --> RT[RecommendationTask]
    RT --> TC
    RT --> QG[QualityGate]
    QG --> RP[Report]
```
```

- [ ] **Step 5: Add recommendation and metrics details after key technical solution**

After current `## 6. 关键技术方案`, add two subsections before the next major section:

```markdown
### 6.5 智能推荐评分策略

推荐引擎采用规则优先、模型增强的组合策略，避免纯黑盒推荐难以解释的问题。

| 因子 | 权重建议 | 说明 |
|------|---------|------|
| 变更直接覆盖 | 35% | 用例是否覆盖变更代码节点，是推荐的最高优先级信号 |
| 依赖链路距离 | 20% | 受影响节点与变更节点的调用/依赖距离越近，优先级越高 |
| 历史缺陷关联 | 15% | 曾经发现相关模块缺陷的用例获得更高权重 |
| 用例稳定性 | 10% | flaky 率高的用例降低推荐优先级，避免污染门禁结果 |
| 执行成本 | 10% | 在置信度相近时优先选择耗时更短的用例 |
| 业务风险等级 | 10% | 支付、交易、账务等高风险业务链路提高推荐阈值 |

推荐结果必须输出可解释理由，例如“覆盖本次变更方法”“覆盖上游调用服务”“历史上发现过该模块缺陷”。

### 6.6 质量指标体系

| 指标类别 | 指标 | 计算方式 | 使用场景 |
|---------|------|---------|---------|
| 覆盖充分性 | 新增代码覆盖率 | 新增代码被覆盖行数 / 新增代码总行数 | PR门禁 |
| 覆盖充分性 | 高风险模块覆盖率 | 高风险模块被覆盖节点 / 高风险模块总节点 | 发布评审 |
| 推荐效果 | 用例压缩率 | 1 - 推荐用例数 / 全量用例数 | 效率评估 |
| 推荐效果 | 推荐命中率 | 推荐用例发现缺陷数 / 全部缺陷发现用例数 | 模型优化 |
| 执行效率 | 节省执行时长 | 全量回归耗时 - 推荐集合耗时 | ROI度量 |
| 风险治理 | 门禁拦截率 | 拦截次数 / 门禁执行次数 | 质量治理 |
| 风险治理 | 盲区收敛率 | 已关闭盲区数 / 新增盲区数 | 覆盖治理 |
```

- [ ] **Step 6: Add permission, security, and integrations before roadmap**

Before `## 8. 实施路线图` after renumbering, add:

```markdown
## 9. 权限、安全与集成设计

### 9.1 角色权限

| 权限域 | 研发工程师 | 测试工程师 | 测试负责人 | 管理员 |
|--------|-----------|-----------|-----------|--------|
| 查看项目质量数据 | 可查看所属项目 | 可查看所属项目 | 可查看团队项目 | 全部可见 |
| 执行影响分析 | 可执行 | 可执行 | 可执行 | 可执行 |
| 调整推荐结果 | 可申请 | 可调整 | 可审批 | 可配置策略 |
| 修改门禁策略 | 不可 | 不可 | 可修改团队策略 | 可修改全局策略 |
| 配置集成与权限 | 不可 | 不可 | 可查看 | 可配置 |

### 9.2 数据安全

- **源码最小化存储**：默认仅保存代码结构、符号、覆盖映射和 diff 元数据，不长期保存完整源码。
- **覆盖数据隔离**：按租户、项目和环境隔离覆盖数据，支持私有化部署和专属存储。
- **审计追溯**：门禁豁免、策略修改、推荐结果人工调整均记录审计日志。
- **敏感信息脱敏**：报告导出时对仓库地址、提交人、业务参数进行可配置脱敏。

### 9.3 集成方式

| 集成对象 | 集成方式 | 说明 |
|---------|---------|------|
| GitLab/GitHub | Webhook + PR Check | 接收代码变更事件并回写门禁结果 |
| Jenkins/GitLab CI/GitHub Actions | Pipeline Plugin/CLI | 在流水线中触发扫描、推荐和质量门禁 |
| JUnit/TestNG/Jest/Pytest | Reporter/Agent | 采集测试结果和覆盖率数据 |
| Jira/禅道 | API同步 | 将覆盖盲区和质量风险转为治理任务 |
| Prometheus/Grafana | 指标导出 | 输出平台运行指标和质量趋势指标 |
```

- [ ] **Step 7: Add prototype explanation near document end**

Before the final version footer, add:

```markdown
---

## 11. 静态原型说明

原型文件位于：`docs/precision_testing/prototype/index.html`。

### 11.1 原型覆盖页面

- 总览 Dashboard：展示项目质量状态、覆盖率、风险变更和门禁结果。
- 项目空间：展示多项目接入状态、语言栈、CI集成和覆盖基线。
- 变更影响分析：模拟扫描一次 PR 变更并展示影响模块、依赖链和风险评分。
- 智能用例推荐：展示推荐用例、推荐理由、置信度、预计耗时和节省时间。
- 覆盖率治理：展示多维覆盖率、模块热力图、覆盖盲区和趋势。
- 质量门禁：展示门禁策略、执行结果、失败原因和豁免流程。
- 报告中心：展示影响分析报告、推荐报告、覆盖趋势报告和治理建议。
- 平台设置：展示仓库接入、CI/CD、测试框架、角色权限和通知配置。

### 11.2 推荐演示流程

1. 打开原型后进入总览页面，确认项目质量概况。
2. 切换到“变更影响分析”，点击“扫描变更”。
3. 查看受影响模块、依赖链路和风险评分。
4. 切换到“智能用例推荐”，点击“生成推荐”。
5. 查看推荐用例、推荐理由、置信度和预计节省时长。
6. 切换到“质量门禁”，查看本次变更是否满足发布要求。
```

Update the footer to:

```markdown
> **文档版本**：v1.1 | **最后更新**：2026-04-25 | **维护团队**：PrecisionQA 产品组
```

- [ ] **Step 8: Validate Markdown structure**

Run:

```bash
rg -n "^## |^### |文档版本" docs/precision_testing/product_solution.md
```

Expected: Headings are in logical order, there is exactly one footer, and the new sections appear once.

- [ ] **Step 9: Commit product solution update**

Run:

```bash
git add docs/precision_testing/product_solution.md
git commit -m "docs: expand PrecisionQA product solution"
```

Expected: Commit succeeds and only `docs/precision_testing/product_solution.md` is included.

---

### Task 2: Build Static Prototype Shell

**Files:**
- Create: `docs/precision_testing/prototype/index.html`

- [ ] **Step 1: Create prototype directory and file**

Run:

```bash
mkdir -p docs/precision_testing/prototype
touch docs/precision_testing/prototype/index.html
```

Expected: File exists at `docs/precision_testing/prototype/index.html`.

- [ ] **Step 2: Add HTML skeleton, CSS theme, and fallback content**

Write the initial file with:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PrecisionQA 精准测试平台原型</title>
  <style>
    :root {
      --bg: #f5f7fb;
      --panel: #ffffff;
      --sidebar: #111827;
      --sidebar-soft: #1f2937;
      --primary: #4f46e5;
      --primary-soft: #eef2ff;
      --accent: #06b6d4;
      --success: #16a34a;
      --warning: #f59e0b;
      --danger: #dc2626;
      --text: #111827;
      --muted: #6b7280;
      --border: #e5e7eb;
      --shadow: 0 18px 45px rgba(15, 23, 42, 0.08);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    .app { display: grid; grid-template-columns: 260px 1fr; min-height: 100vh; }
    .sidebar { background: linear-gradient(180deg, var(--sidebar), #0f172a); color: #fff; padding: 24px 18px; }
    .brand { display: flex; gap: 12px; align-items: center; margin-bottom: 28px; }
    .brand-logo { width: 42px; height: 42px; border-radius: 14px; background: linear-gradient(135deg, var(--primary), var(--accent)); display: grid; place-items: center; font-weight: 800; }
    .brand-title { font-size: 18px; font-weight: 800; }
    .brand-subtitle { font-size: 12px; color: #9ca3af; margin-top: 2px; }
    .nav { display: grid; gap: 8px; }
    .nav button { border: 0; width: 100%; text-align: left; padding: 12px 14px; border-radius: 12px; color: #cbd5e1; background: transparent; cursor: pointer; font-size: 14px; }
    .nav button.active, .nav button:hover { background: var(--sidebar-soft); color: #fff; }
    .main { display: grid; grid-template-rows: auto 1fr; }
    .topbar { height: 76px; background: rgba(255,255,255,0.86); backdrop-filter: blur(16px); border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; padding: 0 28px; position: sticky; top: 0; z-index: 5; }
    .title h1 { margin: 0; font-size: 22px; }
    .title p { margin: 4px 0 0; color: var(--muted); font-size: 13px; }
    .toolbar { display: flex; gap: 10px; align-items: center; }
    select, .btn { border: 1px solid var(--border); border-radius: 12px; background: #fff; padding: 10px 12px; font-size: 14px; }
    .btn { cursor: pointer; font-weight: 700; }
    .btn.primary { background: var(--primary); border-color: var(--primary); color: #fff; }
    .content { padding: 28px; }
    .grid { display: grid; gap: 18px; }
    .grid.cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .grid.cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .grid.cols-4 { grid-template-columns: repeat(4, minmax(0, 1fr)); }
    .card { background: var(--panel); border: 1px solid var(--border); border-radius: 20px; padding: 20px; box-shadow: var(--shadow); }
    .metric { color: var(--muted); font-size: 13px; }
    .metric strong { display: block; color: var(--text); font-size: 30px; margin-top: 8px; }
    .badge { display: inline-flex; align-items: center; gap: 6px; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 700; }
    .badge.success { color: #166534; background: #dcfce7; }
    .badge.warning { color: #92400e; background: #fef3c7; }
    .badge.danger { color: #991b1b; background: #fee2e2; }
    .badge.info { color: #3730a3; background: var(--primary-soft); }
    table { width: 100%; border-collapse: collapse; }
    th, td { text-align: left; padding: 12px 10px; border-bottom: 1px solid var(--border); font-size: 13px; }
    th { color: var(--muted); font-weight: 700; }
    .progress { height: 9px; background: #e5e7eb; border-radius: 999px; overflow: hidden; }
    .progress span { display: block; height: 100%; background: linear-gradient(90deg, var(--primary), var(--accent)); }
    .bars { display: flex; align-items: end; gap: 8px; height: 120px; }
    .bars span { flex: 1; border-radius: 10px 10px 0 0; background: linear-gradient(180deg, var(--primary), var(--accent)); min-height: 18px; }
    .timeline { display: grid; gap: 12px; }
    .timeline div { border-left: 3px solid var(--primary); padding-left: 12px; color: var(--muted); }
    .heatmap { display: grid; grid-template-columns: repeat(6, 1fr); gap: 8px; }
    .heat { border-radius: 12px; padding: 14px 8px; text-align: center; font-size: 12px; color: #fff; }
    .empty { border: 1px dashed var(--border); border-radius: 16px; padding: 24px; color: var(--muted); text-align: center; background: #fafafa; }
    @media (max-width: 960px) {
      .app { grid-template-columns: 1fr; }
      .sidebar { position: static; }
      .grid.cols-2, .grid.cols-3, .grid.cols-4 { grid-template-columns: 1fr; }
      .topbar { height: auto; gap: 16px; align-items: flex-start; flex-direction: column; padding: 18px; }
    }
  </style>
</head>
<body>
  <noscript>请启用 JavaScript 以体验完整交互；当前页面仍可作为 PrecisionQA 静态原型查看。</noscript>
  <div class="app">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-logo">PQ</div>
        <div>
          <div class="brand-title">PrecisionQA</div>
          <div class="brand-subtitle">精准测试平台</div>
        </div>
      </div>
      <nav id="nav" class="nav"></nav>
    </aside>
    <main class="main">
      <header class="topbar">
        <div class="title">
          <h1 id="page-title">总览 Dashboard</h1>
          <p id="page-desc">代码变更驱动的精准测试质量驾驶舱</p>
        </div>
        <div class="toolbar">
          <select id="project-select" aria-label="选择项目"></select>
          <span class="badge info">main / staging</span>
          <button class="btn primary" id="quick-scan">扫描变更</button>
        </div>
      </header>
      <section id="content" class="content">
        <div class="empty">原型加载中...</div>
      </section>
    </main>
  </div>
  <script>
    const state = { page: 'dashboard', projectId: 'paycore', scanned: false, recommended: false, selectedReport: 'impact' };
  </script>
</body>
</html>
```

- [ ] **Step 3: Validate shell opens as static HTML**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
path = Path('docs/precision_testing/prototype/index.html')
text = path.read_text(encoding='utf-8')
assert '<title>PrecisionQA 精准测试平台原型</title>' in text
assert 'const state' in text
assert 'id="content"' in text
print('prototype shell ok')
PY
```

Expected: `prototype shell ok`.

- [ ] **Step 4: Commit prototype shell**

Run:

```bash
git add docs/precision_testing/prototype/index.html
git commit -m "feat: add PrecisionQA static prototype shell"
```

Expected: Commit succeeds and only the prototype file is included.

---

### Task 3: Add Prototype Data and Rendering

**Files:**
- Modify: `docs/precision_testing/prototype/index.html`

- [ ] **Step 1: Replace the script block with mock data and helpers**

Replace the current `<script>` block with a complete script that defines `state`, `pages`, `projects`, helpers, and all page rendering functions. The script must include these top-level definitions:

```javascript
const state = { page: 'dashboard', projectId: 'paycore', scanned: false, recommended: false, selectedReport: 'impact' };
const pages = [
  { id: 'dashboard', label: '总览 Dashboard', desc: '代码变更驱动的精准测试质量驾驶舱' },
  { id: 'projects', label: '项目空间', desc: '统一管理项目接入、覆盖基线与 CI 状态' },
  { id: 'impact', label: '变更影响分析', desc: '从代码 diff 到影响模块、依赖链和风险评分' },
  { id: 'recommend', label: '智能用例推荐', desc: '生成最小可信测试集合并解释推荐理由' },
  { id: 'coverage', label: '覆盖率治理', desc: '聚合多维覆盖率并推动盲区收敛' },
  { id: 'gates', label: '质量门禁', desc: '将精准测试结果接入 PR 和发布流水线' },
  { id: 'reports', label: '报告中心', desc: '沉淀可追溯质量报告与整改建议' },
  { id: 'settings', label: '平台设置', desc: '配置仓库、CI/CD、测试框架、权限和通知' }
];
const projects = [
  {
    id: 'paycore', name: '支付核心 PayCore', domain: '金融支付', stack: 'Java / Go / TypeScript', coverage: 86, branch: 78, method: 82, requirement: 74,
    saved: 72, gate: 'warning', risk: 83, ci: 'GitLab CI 已接入', baseline: '2026.04.25-rc1',
    modules: ['支付路由', '账务记账', '风控校验', '订单网关', '清结算'],
    changes: ['src/payment/RouteService.java', 'src/risk/RuleEvaluator.go', 'web/checkout/Confirm.tsx'],
    tests: [
      ['支付路由-银行卡快捷支付成功链路', 'E2E', '支付路由 / 订单网关', '8m', 96, '覆盖本次变更入口与核心交易链路'],
      ['风控规则-高风险用户拦截', '集成', '风控校验', '5m', 92, '覆盖变更方法和上游调用服务'],
      ['账务记账-幂等补偿', '集成', '账务记账', '6m', 88, '历史上发现过该模块缺陷'],
      ['收银台确认页-优惠券组合', 'UI', '订单网关', '4m', 81, '覆盖前端确认页变更和关键分支']
    ]
  },
  {
    id: 'retail', name: '零售中台 RetailHub', domain: '电商零售', stack: 'Java / Python / Vue', coverage: 79, branch: 70, method: 76, requirement: 68,
    saved: 64, gate: 'danger', risk: 91, ci: 'Jenkins 已接入', baseline: '2026.04.24-release',
    modules: ['商品中心', '库存中心', '营销中心', '订单履约', '会员权益'],
    changes: ['catalog/SkuMergeService.java', 'promo/coupon_rule.py', 'fulfillment/StockLock.vue'],
    tests: [
      ['库存锁定-并发扣减一致性', '集成', '库存中心', '7m', 94, '覆盖高风险库存扣减链路'],
      ['营销券叠加-满减互斥校验', '单元', '营销中心', '3m', 89, '覆盖规则变更分支'],
      ['商品合并-多规格迁移', 'E2E', '商品中心', '9m', 84, '覆盖依赖链路和历史缺陷模块']
    ]
  },
  {
    id: 'crm', name: '客户运营 CRM+', domain: '企业服务', stack: 'Node.js / Python / React', coverage: 91, branch: 83, method: 88, requirement: 81,
    saved: 78, gate: 'success', risk: 58, ci: 'GitHub Actions 已接入', baseline: '2026.04.25-main',
    modules: ['客户画像', '线索分配', '触达任务', '权限中心', '数据同步'],
    changes: ['lead/AssignPolicy.ts', 'profile/tag_sync.py'],
    tests: [
      ['线索分配-区域优先策略', '单元', '线索分配', '2m', 93, '覆盖变更策略函数'],
      ['客户标签同步-失败重试', '集成', '数据同步', '4m', 87, '覆盖下游同步依赖']
    ]
  }
];
function project() { return projects.find(item => item.id === state.projectId); }
function gateBadge(status) { return status === 'success' ? '<span class="badge success">通过</span>' : status === 'warning' ? '<span class="badge warning">需关注</span>' : '<span class="badge danger">未通过</span>'; }
function riskBadge(score) { return score >= 85 ? '<span class="badge danger">高风险</span>' : score >= 70 ? '<span class="badge warning">中风险</span>' : '<span class="badge success">低风险</span>'; }
function metric(label, value, hint) { return `<div class="card metric">${label}<strong>${value}</strong><span>${hint}</span></div>`; }
```

The complete script must render every page listed in `pages` and call `init()` at the end.

- [ ] **Step 2: Implement required render functions**

The same script must define these functions exactly once:

```javascript
function renderNav() { /* creates nav buttons from pages */ }
function renderProjectSelect() { /* creates select options from projects */ }
function render() { /* updates title, desc, active nav, and content */ }
function dashboardPage(current) { /* returns dashboard HTML */ }
function projectsPage() { /* returns project list HTML */ }
function impactPage(current) { /* returns scanned or empty impact analysis */ }
function recommendPage(current) { /* returns recommendation empty state or table */ }
function coveragePage(current) { /* returns coverage cards, heatmap, blind spot table */ }
function gatesPage(current) { /* returns quality gate status and policies */ }
function reportsPage(current) { /* returns report cards and selected report detail */ }
function settingsPage(current) { /* returns integration and permission settings */ }
function scanChanges() { state.scanned = true; state.page = 'impact'; render(); }
function generateRecommendation() { state.scanned = true; state.recommended = true; state.page = 'recommend'; render(); }
function init() { /* wires select and quick scan, then renders */ }
```

- [ ] **Step 3: Add action buttons and report selection**

Ensure rendered HTML includes:

```html
<button class="btn primary" onclick="scanChanges()">扫描变更</button>
<button class="btn primary" onclick="generateRecommendation()">生成推荐</button>
<button class="btn" onclick="state.selectedReport='impact';render()">影响分析报告</button>
<button class="btn" onclick="state.selectedReport='coverage';render()">覆盖趋势报告</button>
<button class="btn" onclick="state.selectedReport='gate';render()">门禁审计报告</button>
```

Expected: These actions change page state without refreshing the browser.

- [ ] **Step 4: Validate script definitions and required labels**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
text = Path('docs/precision_testing/prototype/index.html').read_text(encoding='utf-8')
required = [
    'function renderNav()', 'function renderProjectSelect()', 'function render()',
    'function dashboardPage(current)', 'function projectsPage()', 'function impactPage(current)',
    'function recommendPage(current)', 'function coveragePage(current)', 'function gatesPage(current)',
    'function reportsPage(current)', 'function settingsPage(current)', 'function scanChanges()',
    'function generateRecommendation()', 'function init()', '总览 Dashboard', '项目空间',
    '变更影响分析', '智能用例推荐', '覆盖率治理', '质量门禁', '报告中心', '平台设置'
]
missing = [item for item in required if item not in text]
assert not missing, missing
assert text.count('function init()') == 1
assert text.count('function render()') == 1
print('prototype render requirements ok')
PY
```

Expected: `prototype render requirements ok`.

- [ ] **Step 5: Commit prototype rendering**

Run:

```bash
git add docs/precision_testing/prototype/index.html
git commit -m "feat: implement PrecisionQA prototype interactions"
```

Expected: Commit succeeds and only the prototype file is included.

---

### Task 4: Final Cross-Check and Polish

**Files:**
- Modify if needed: `docs/precision_testing/product_solution.md`
- Modify if needed: `docs/precision_testing/prototype/index.html`

- [ ] **Step 1: Check spec coverage**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
product = Path('docs/precision_testing/product_solution.md').read_text(encoding='utf-8')
proto = Path('docs/precision_testing/prototype/index.html').read_text(encoding='utf-8')
product_required = ['用户角色与核心旅程', '页面与功能清单', '数据模型与追溯关系', '智能推荐评分策略', '质量指标体系', '权限、安全与集成设计', '静态原型说明']
proto_required = ['总览 Dashboard', '项目空间', '变更影响分析', '智能用例推荐', '覆盖率治理', '质量门禁', '报告中心', '平台设置', '扫描变更', '生成推荐']
missing = [item for item in product_required if item not in product] + [item for item in proto_required if item not in proto]
assert not missing, missing
print('spec coverage ok')
PY
```

Expected: `spec coverage ok`.

- [ ] **Step 2: Check HTML basics**

Run:

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
class Parser(HTMLParser):
    pass
text = Path('docs/precision_testing/prototype/index.html').read_text(encoding='utf-8')
Parser().feed(text)
assert text.count('<script>') == 1
assert text.count('</script>') == 1
assert '</html>' in text
print('html parse ok')
PY
```

Expected: `html parse ok`.

- [ ] **Step 3: Check no placeholder language remains**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
tokens = ['TB' + 'D', 'TO' + 'DO', '待' + '定', 'lorem' + ' ipsum', 'FIX' + 'ME']
paths = [
    Path('docs/precision_testing/product_solution.md'),
    Path('docs/precision_testing/prototype/index.html'),
    Path('docs/superpowers/plans/2026-04-25-precisionqa-docs-prototype.md'),
]
matches = []
for path in paths:
    if not path.exists():
        continue
    for number, line in enumerate(path.read_text(encoding='utf-8').splitlines(), 1):
        if any(token in line for token in tokens):
            matches.append(f'{path}:{number}:{line}')
assert not matches, '\n'.join(matches)
print('placeholder scan ok')
PY
```

Expected: `placeholder scan ok`.

- [ ] **Step 4: Review final diff**

Run:

```bash
git diff --stat HEAD~2..HEAD
git status --short
```

Expected: The two implementation commits contain product doc and prototype changes. Working tree is clean, or only intentional final polish changes remain.

- [ ] **Step 5: Commit final polish if changes were made**

If Step 4 shows modified files, run:

```bash
git add docs/precision_testing/product_solution.md docs/precision_testing/prototype/index.html
git commit -m "chore: polish PrecisionQA docs prototype"
```

Expected: Commit succeeds. If Step 4 showed no modified files, skip this step.
