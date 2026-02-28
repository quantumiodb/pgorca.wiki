# Orca EXPLAIN Query 主流程调试分析

> 通过 LLDB attach postgres 进程，调试 `EXPLAIN SELECT * FROM semi_repl;` 的完整执行路径。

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

## 3. Orca 内部优化架构

### 3.1 重要发现：单调度器驱动，非三次独立调用

通过 LLDB 逐行 step `CEngine::Optimize()` (CEngine.cpp:1678)，发现 Orca **并非**独立调用三次
`Explore()`/`Implement()`/`Optimize()`，而是：

1. `ScheduleMainJob()` 调度一个 `CJobGroupOptimization` 根 job
2. **一次** `CScheduler::Run()` 调用驱动所有 job
3. Explore/Implement/Optimize 通过 **job 依赖关系** 在同一个调度器内自动串联

```
CEngine::Optimize (CEngine.cpp:1678)
 │
 ├─ 创建 COptimizationContext (line 1699)
 ├─ ScheduleMainJob(&sc, poc)  (line 1708)
 │   └─ CJobGroupOptimization::ScheduleJob(root_group)  (line 1431)
 │
 └─ CScheduler::Run(&sc)  (line 1711)  ← 唯一一次调度器运行
     └─ 通过 job 依赖自动触发:
         Exploration jobs → Implementation jobs → Optimization jobs
```

### 3.2 CEngine::Optimize 源码关键路径

```cpp
// CEngine.cpp:1693-1711
for (ULONG ul = 0; !FSearchTerminated() && ul < ulSearchStages; ul++)
{
    PssCurrent()->RestartTimer();

    // optimize root group
    m_pqc->Prpp()->AddRef();
    COptimizationContext *poc = GPOS_NEW(m_mp) COptimizationContext(
        m_mp, PgroupRoot(), m_pqc->Prpp(),
        GPOS_NEW(m_mp) CReqdPropRelational(GPOS_NEW(m_mp) CColRefSet(m_mp)),
        GPOS_NEW(m_mp) IStatisticsArray(m_mp),
        m_ulCurrSearchStage);

    // schedule main optimization job
    ScheduleMainJob(&sc, poc);      // ← 调度 CJobGroupOptimization

    // run optimization job
    CScheduler::Run(&sc);           // ← 一次调用，驱动所有 Explore/Implement/Optimize
}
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

## 5. Implementation 阶段详细流程

### 5.1 调度器架构

Implementation 阶段将 Exploration 产生的逻辑表达式转换为物理算子（如 Seq Scan、Hash Join、Motion 等）。

```
CScheduler::Run
 └─ CScheduler::ExecuteJobs (CScheduler.cpp:120)
     │
     ├─ CJobGroupImplementation::FExecute (CJobGroupImplementation.cpp:270)
     │   └─ CJobStateMachine::FRun
     │       ├─ EevtImplementChildren (CJobGroupImplementation.cpp:234)
     │       │   ↳ 递归：先 implement 子 Group
     │       └─ EevtImplementSelf
     │           ↳ 对当前 Group 的每个 GroupExpression 调度 Implementation
     │
     ├─ CJobGroupExpressionImplementation::FExecute (CJobGroupExpressionImplementation.cpp:299)
     │   └─ CJobStateMachine::FRun
     │       └─ 对每个 implementation xform 调度 CJobTransformation
     │
     └─ CJobTransformation::FExecute (CJobTransformation.cpp:159)
         └─ EevtTransform → CGroupExpression::Transform
             └─ CXform::Transform()
                 ↳ 产生物理算子替代，插入 Memo
```

### 5.2 关键发现

1. **Implementation 复用 Exploration 的 job 框架**：`CJobTransformation` + `CGroupExpression::Transform` 是共享的，
   区别仅在于应用的 xform 类型不同（exploration xform vs implementation xform）

2. **job 依赖链**：
   ```
   CJobGroupOptimization
    ├─ CJobGroupExploration (先完成)
    │   └─ CJobTransformation (exploration xforms)
    ├─ CJobGroupImplementation (exploration 完成后触发)
    │   └─ CJobGroupExpressionImplementation
    │       └─ CJobTransformation (implementation xforms)
    └─ CJobGroupOptimization (implementation 完成后，递归子 group)
   ```

3. **CEngine::Explore() 和 CEngine::Implement() 是编译器内联的空壳**：
   这两个函数在 debug build 中 resolved 但实际优化构建中被内联到 job 执行路径中，
   无法通过 `breakpoint set --method` 直接命中。
   需要在 `CJobGroupImplementation::FExecute` 或 `CGroupExpression::Transform` 上设断点。

### 5.3 Implementation Xform 执行序列 (`SELECT * FROM semi_repl`)

| # | Xform 名称 | 说明 |
|---|-----------|------|
| 1 | `CXformGet2ParallelTableScan` | LogicalGet → PhysicalParallelTableScan |
| 2 | `CXformGet2TableScan` | LogicalGet → PhysicalTableScan (Seq Scan) |

> Implementation 阶段对简单全表扫描只产生两个物理替代。
> 最终优化器选择了 `Seq Scan`（代价更低），加上 `Gather Motion 1:1` 汇聚到 coordinator。

### 5.4 最终查询计划

```
 Gather Motion 1:1  (slice1; segments: 1)  (cost=0.00..431.00 rows=20 width=8)
   ->  Seq Scan on semi_repl  (cost=0.00..431.00 rows=60 width=8)
 Optimizer: GPORCA
```

- **semi_repl** 是半复制表，数据仅在 1 个 segment 上
- `Gather Motion 1:1` 从该 segment 收集结果到 coordinator
- Orca 选择 Seq Scan 而非 Parallel Table Scan（单 segment 无并行收益）

## 6. LLDB 调试断点参考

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

# 4. Orca 主优化入口 (推荐用 file:line 避免内联问题)
breakpoint set --file CEngine.cpp --line 1678    # CEngine::Optimize 入口
breakpoint set --file CEngine.cpp --line 1708    # ScheduleMainJob
breakpoint set --file CEngine.cpp --line 1711    # CScheduler::Run

# 5. Exploration 阶段
breakpoint set --method CJobGroupExploration::FExecute
breakpoint set --method CJobGroupExploration::EevtExploreChildren

# 6. Implementation 阶段
breakpoint set --method CJobGroupImplementation::FExecute
breakpoint set --method CJobGroupExpressionImplementation::FExecute

# 7. 共享的 Transform 执行 (Explore + Implement 都走这里)
breakpoint set --method CJobTransformation::EevtTransform
breakpoint set --method CGroupExpression::Transform
# 命中后查看 xform 名称:
#   expression pxform->SzId()

# 8. 调度器
breakpoint set --method CScheduler::Run
```

### 调试技巧

1. **CEngine::Explore/Implement 可能被内联**：优化构建中直接在 job 层设断点更可靠
2. **区分 Explore vs Implement 的 Transform**：同一个 `CGroupExpression::Transform` 被两个阶段共用，
   通过 `pxform->SzId()` 查看 xform 名称来判断当前阶段
3. **自动化 psql + LLDB**：用 named pipe 保持 psql 连接:
   ```bash
   mkfifo /tmp/psql_pipe
   tail -f /tmp/psql_pipe | psql -d postgres -p 7100 &>/tmp/psql_output &
   echo "SELECT pg_backend_pid();" > /tmp/psql_pipe  # 获取 PID
   # attach LLDB 后:
   echo "EXPLAIN SELECT * FROM semi_repl;" > /tmp/psql_pipe
   ```

## 7. 调试环境

- **平台**: macOS arm64 (Apple Silicon)
- **数据库**: Cloudberry / Greenplum (Orca 优化器)
- **端口**: 7100
- **查询**: `EXPLAIN SELECT * FROM semi_repl;`
- **表类型**: 半复制表 (semi-replicated table)
- **最终计划**: `Gather Motion 1:1 → Seq Scan`，Optimizer: GPORCA
