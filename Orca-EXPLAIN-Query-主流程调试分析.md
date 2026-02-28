

通过 LLDB attach postgres 进程，调试 `EXPLAIN SELECT * FROM semi_repl;` 的完整执行路径。

## 1. 端到端调用栈

```
PostgresMain (postgres.c:5702)
 └─ exec_simple_query (postgres.c:1939)
     └─ PortalRun (pquery.c:971)
         └─ FillPortalStore (pquery.c:1242)
             └─ PortalRunUtility (pquery.c:1374)
                 └─ ProcessUtility (utility.c:601)
                     └─ standard_ProcessUtility (utility.c:1059)
                         └─ ExplainQuery (explain.c:331)
                             └─ ExplainOneQuery (explain.c:544)
                                 └─ pg_plan_query (postgres.c:996)
                                     └─ planner (planner.c:371)
                                         └─ standard_planner (planner.c:431)
                                             └─ optimize_query (orca.c:283)
                                                 └─ GPOPTOptimizedPlan (CGPOptimizer.cpp:206)
                                                     └─ CGPOptimizer::GPOPTOptimizedPlan (CGPOptimizer.cpp:59)
                                                         └─ COptTasks::GPOPTOptimizedPlan (COptTasks.cpp:1191)
                                                             └─ COptTasks::Execute → gpos_exec (_api.cpp:210)
                                                                 └─ COptTasks::OptimizeTask (COptTasks.cpp:990)
                                                                     └─ COptimizer::PdxlnOptimize (COptimizer.cpp:240)
```

## 2. 四个阶段

| 阶段 | 入口函数 | 源文件 | 说明 |
|------|---------|--------|------|
| SQL 解析 & Portal | `exec_simple_query` | postgres.c | 解析 SQL → 创建 Portal → 执行 |
| EXPLAIN 处理 | `ExplainQuery` → `ExplainOneQuery` | explain.c | 解析 EXPLAIN 选项，对内部查询调用 planner |
| Planner → Orca 桥接 | `standard_planner` → `optimize_query` | planner.c / orca.c | GP 判断走 Orca，跨 C/C++ 边界 |
| Orca 优化核心 | `COptimizer::PdxlnOptimize` | COptimizer.cpp | DXL→Expr→Memo→搜索→最优计划 |

## 3. Orca 内部三轮优化

```
COptimizer::PdxlnOptimize (COptimizer.cpp:318)
 └─ COptimizer::PexprOptimize (COptimizer.cpp:435)
     └─ CEngine::Optimize (CEngine.cpp:1678)
         │
         ├─ 第1轮: CEngine::Explore  (CEngine.cpp:1245)  ← 逻辑等价探索
         ├─ 第2轮: CEngine::Implement (CEngine.cpp:1267)  ← 物理实现生成
         └─ 第3轮: CEngine::Optimize  (cost 阶段)          ← 代价估算 & 最优计划选择
```

## 4. Exploration 阶段详细流程

### 4.1 调度器架构

```
CEngine::Explore
 └─ CScheduler::Run (CScheduler.cpp:94)
     └─ CScheduler::ExecuteJobs (CScheduler.cpp:120)
         │
         ├─ CJobGroupExploration::FExecute (CJobGroupExploration.cpp:250)
         │   └─ CJobStateMachine::FRun (CJobStateMachine.h:161)
         │       └─ EevtExploreChildren (CJobGroupExploration.cpp:212)
         │           ↳ 递归探索子 Group
         │
         └─ CJobTransformation::FExecute (CJobTransformation.cpp:159)
             └─ CJobStateMachine::FRun
                 └─ EevtTransform (CJobTransformation.cpp:126)
                     └─ CGroupExpression::Transform (CGroupExpression.cpp:769)
                         └─ CXform::Transform()
                             ↳ 产生等价逻辑/物理表达式，插入 Memo
```

### 4.2 关键组件

| 组件 | 职责 |
|------|------|
| `CScheduler` | Job 调度器，管理所有 exploration/implementation/optimization job 的执行 |
| `CJobStateMachine` | 每个 job 用状态机驱动，状态转换产生事件触发下一步 |
| `CJobGroupExploration` | Group 级别的探索 job，先递归探索子 group，再对当前 group 调度 Transform |
| `CJobTransformation` | 核心转换 job，对 GroupExpression 应用单个 Xform |
| `CGroupExpression::Transform` | 执行具体的 xform，产生新的等价表达式 |
| `CXformResult` | 收集 xform 产生的所有替代表达式 |

### 4.3 Xform 执行序列 (`SELECT * FROM semi_repl`)

| # | Xform 名称 | 说明 |
|---|-----------|------|
| 1 | `CXformGet2ParallelTableScan` | LogicalGet → ParallelTableScan（并行扫描替代） |
| 2 | `CXformGet2TableScan` | LogicalGet → SeqScan（顺序扫描） |
| 3 | `CXformGet2TableScan` | 对复制表的另一个 group 再次应用 |

> 因为 `SELECT * FROM semi_repl` 是简单全表扫描，Exploration 阶段非常轻量，
> 只需将 `LogicalGet` 探索为 `TableScan` 和 `ParallelTableScan` 两种物理替代。

## 5. LLDB 调试断点参考

```bash
# 1. Attach
lldb -p <pid>

# 2. SQL 层
breakpoint set --name ExplainQuery
breakpoint set --name pg_plan_query
breakpoint set --name standard_planner

# 3. Orca 桥接层
breakpoint set --name optimize_query
breakpoint set --method COptimizer::PdxlnOptimize

# 4. Orca 三轮优化
breakpoint set --method CEngine::Explore
breakpoint set --method CEngine::Implement
breakpoint set --method CEngine::Optimize

# 5. Exploration 调度
breakpoint set --method CScheduler::Run
breakpoint set --method CJobGroupExploration::EevtExploreChildren
breakpoint set --method CJobTransformation::EevtTransform

# 6. Xform 执行（查看具体 xform 名称）
breakpoint set --method CGroupExpression::Transform
# 命中后: expression pxform->SzId()
```

## 6. 调试环境

- **进程**: postgres (PID 38544)
- **平台**: macOS arm64 (Apple Silicon)
- **数据库**: Cloudberry / Greenplum (Orca 优化器)
- **查询**: `EXPLAIN SELECT * FROM semi_repl;`
- **表类型**: 半复制表 (semi-replicated table)
