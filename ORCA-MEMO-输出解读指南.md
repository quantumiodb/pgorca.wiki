

## 概述

ORCA (Greenplum/Cloudberry 的查询优化器) 使用 MEMO 数据结构来组织和优化查询计划。MEMO 输出展示了优化器探索的所有可能执行路径、它们的成本，以及最终选择的计划。

## MEMO 基本结构

### Group（组）

MEMO 将等价的表达式组织在一起，每个 **Group** 代表一组产生相同结果的逻辑或物理算子：

```
Group 9 (#GExprs: 6):
  0: CLogicalGbAgg( Local ) ...
  1: CPhysicalStreamAgg( Local, multi-stage ) ...
  2: CPhysicalHashAgg( Local, multi-stage ) ...
  3: CPhysicalMotionHashDistribute ...
  4: CPhysicalMotionHashDistributeWorkers ...
  5: CPhysicalSort ...
```

- **Group ID**: `Group 9` 是唯一标识符
- **#GExprs**: 该组包含 6 个等价表达式
- **表达式索引**: `0:`, `1:`, `2:` 等，每个代表一种实现方式

### 表达式的子节点

方括号 `[ ]` 内是子表达式的 Group ID：

```
CPhysicalHashAgg( Local, multi-stage ) [ 0 8 ]
                                         ↑  ↑
                                      子节点Group ID
```
- `[ 0 8 ]` 表示这个算子有两个子节点，分别来自 Group 0 和 Group 8

### ROOT 标记

```
ROOT
Group 5 (#GExprs: 7):
```
- 标记为 `ROOT` 的 Group 是查询的最顶层节点

## 成本上下文 (Cost Contexts)

每个物理算子都有多个成本上下文，对应不同的优化需求：

```
2: CPhysicalHashAgg( Local, multi-stage ) ...
  Cost Ctxts:
    main ctxt (stage 0)1.0, child ctxts:[1], rows:2025.000020 (group), cost: 238.037390
    main ctxt (stage 0)1.1, child ctxts:[3], rows:2025.000020 (group), cost: 238.705124
```

**解读**：
- `main ctxt (stage 0)1.0`: 主上下文编号，对应某个优化请求
- `child ctxts:[1]`: 使用子节点的第 1 个优化上下文
- `rows:2025.000020`: 预估行数
- `cost: 238.037390`: 该配置下的总成本

**关键点**：成本越低越好。优化器会为每个算子选择成本最低的配置。

## 优化上下文 (Optimization Contexts)

这是 MEMO 中最重要的部分，显示了优化器对每个 Group 提出的不同需求及最优解：

```
Grp OptCtxts:
  0 (stage 0): (req cols: [...], req dist: [HASHED: ...], ...) => Best Expr:3
  1 (stage 0): (req cols: [...], req dist: [ANY ...], ...) => Best Expr:2
  2 (stage 0): (req cols: [...], req dist: [WORKER_RANDOM[workers:2] ...], ...) => Best Expr:4
```

### 优化上下文的组成部分

每个优化上下文包含：

1. **req cols** (required columns): 需要输出的列
   ```
   req cols: ["stringu1" (13,Used), "ColRef_0025" (25,Used)]
   ```

2. **req dist** (required distribution): 需要的数据分布方式
   ```
   req dist: [HASHED: [ CScalarIdent "stringu1" (13,Used), nulls colocated ], opfamilies: (0.1995.1.0), match: satisfy]
   req dist: [WORKER_RANDOM[workers:2] base:HASHED: ..., match: satisfy]
   req dist: [ANY EOperatorId: 137 match: satisfy]
   req dist: [SINGLETON (master) match: satisfy]
   ```

   **分布类型**：
   - `HASHED`: Segment 级别的哈希分布（3 个 segment）
   - `WORKER_RANDOM[workers:2]`: Worker 级别的随机分布（6 个 worker）
   - `ANY`: 任意分布即可
   - `SINGLETON (master)`: 数据在 master 节点

3. **req order**: 需要的排序顺序
   ```
   req order: [<empty> match: satisfy]  // 不需要排序
   req order: [( (0.660.1.0), "stringu1" (13,Used), Auto ) match: satisfy]  // 需要按 stringu1 排序
   ```

4. **Best Expr**: 满足该需求的最优表达式
   ```
   => Best Expr:4
   ```
   指向该 Group 中索引为 4 的表达式

## 如何追踪最终计划

### 步骤 1: 找到 ROOT Group 的 SINGLETON 需求

```
ROOT
Group 5 (#GExprs: 7):
  ...
  Grp OptCtxts:
    0 (stage 0): (req dist: [SINGLETON (master) match: satisfy]) => Best Expr:6
```

- 最终计划需要 SINGLETON 分布（所有数据到 master）
- 最优表达式是 `Best Expr:6`

### 步骤 2: 查看 Best Expr:6

```
Group 5:
  6: CPhysicalMotionGather(master) [ 5 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:676.000000 (group), cost: 238.420802
```

- `CPhysicalMotionGather` = Gather Motion（将数据收集到 master）
- 子节点是 `[ 5 ]`，即 Group 5 自身
- 使用子节点的优化上下文 `[1]`

### 步骤 3: 查看 Group 5 的 OptCtxt 1

```
Group 5:
  Grp OptCtxts:
    1 (stage 0): (req dist: [ANY EOperatorId: 135 match: satisfy]) => Best Expr:3
```

- 子节点需求是 `ANY` 分布
- 最优表达式是 `Best Expr:3`

### 步骤 4: 查看 Best Expr:3

```
Group 5:
  3: CPhysicalHashAgg( Global, multi-stage ) [ 9 14 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[2], rows:676.000000 (group), cost: 238.239418
      main ctxt (stage 0)1.2, child ctxts:[0], rows:676.000000 (group), cost: 238.285053
```

- Global HashAggregate（最终聚合）
- 有两个成本上下文，`1.1` 成本更低 (238.239418)
- 子节点来自 Group 9 和 Group 14
- 使用 Group 9 的优化上下文 `[2]`

### 步骤 5: 查看 Group 9 的 OptCtxt 2

```
Group 9:
  Grp OptCtxts:
    2 (stage 0): (req dist: [WORKER_RANDOM[workers:2] base:HASHED: ...]) => Best Expr:4
```

- 需求是 `WORKER_RANDOM` 分布（worker 级别）
- 最优表达式是 `Best Expr:4`

### 步骤 6: 查看 Best Expr:4

```
Group 9:
  4: CPhysicalMotionHashDistributeWorkers (workers: 2)HASHED: [ CScalarIdent "stringu1" (13,Used), nulls colocated ], opfamilies: (0.1995.1.0), [ 9 ]
    Cost Ctxts:
      main ctxt (stage 0)2.0, child ctxts:[1], rows:2025.000020 (group), cost: 238.143873
```

- `HashDistributeWorkers` = 6:6 Worker 级别的重分布
- 成本: 238.143873
- 子节点来自 Group 9 自身，使用优化上下文 `[1]`

## 关键洞察：成本比较

在 Group 9 中，我们看到两种重分布方式：

```
Group 9:
  3: CPhysicalMotionHashDistribute [segment-level 6:3]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], cost: 238.189508

  4: CPhysicalMotionHashDistributeWorkers [worker-level 6:6]
    Cost Ctxts:
      main ctxt (stage 0)2.0, child ctxts:[1], cost: 238.143873
```

**成本对比**：
- Segment-level (6:3): **238.189508**
- Worker-level (6:6): **238.143873** ✓ (更便宜!)

**结论**：Worker-level redistribution 成本更低，因此被优化器选中。

## 从 MEMO 到 EXPLAIN 的映射

MEMO 中的计划对应 EXPLAIN 输出：

| MEMO 表达式 | EXPLAIN 输出 |
|------------|--------------|
| `CPhysicalMotionGather(master)` | `Gather Motion 3:1` 或 `Gather Motion 6:1` |
| `CPhysicalHashAgg( Global, multi-stage )` | `Finalize HashAggregate` |
| `CPhysicalMotionHashDistribute` | `Redistribute Motion 6:3` (segment-level) |
| `CPhysicalMotionHashDistributeWorkers` | `Redistribute Motion 6:6` (worker-level) |
| `CPhysicalHashAgg( Local, multi-stage )` | `Streaming Partial HashAggregate` |
| `CPhysicalParallelTableScan` | `Parallel Seq Scan` |

## 调试技巧

### 1. 检查是否探索了目标路径

搜索关键字查看是否生成了期望的算子：
```bash
grep "HashDistributeWorkers" memo_output.txt
```

### 2. 比较不同路径的成本

找到相同 Group 中的不同表达式，比较它们的成本：
```
Group 9:
  3: HashDistribute      cost: 238.189508
  4: HashDistributeWorkers cost: 238.143873  ← 更便宜
```

### 3. 验证优化上下文匹配

确认父节点的 `child ctxts` 与子节点的 `OptCtxts` 编号对应：
```
Parent:  child ctxts:[2]
         ↓
Child:   OptCtxts: 2 (stage 0): ... => Best Expr:4
```

### 4. PRUNED 标记

```
Cost Ctxts:
  main ctxt (stage 0)7.0, cost lower bound: 431.509667  PRUNED
```
- `PRUNED` 表示该路径成本过高，被提前剪枝

## 常见模式识别

### 多阶段聚合 (Multi-stage Aggregate)

```
Group 5: CPhysicalHashAgg( Global, multi-stage )  // 最终聚合
  ↓
Group 9: CPhysicalHashAgg( Local, multi-stage )   // 部分聚合
  ↓
Group 0: CPhysicalParallelTableScan                // 并行扫描
```

这是典型的两阶段聚合模式：
1. Local stage: 每个 worker 本地预聚合
2. Global stage: 最终全局聚合

### Motion 层级

```
CPhysicalMotionGather(master)              // 收集到 master (6→1 或 3→1)
  ↓
CPhysicalMotionHashDistribute              // Segment 级重分布 (6→3)
或
CPhysicalMotionHashDistributeWorkers        // Worker 级重分布 (6→6)
```

## 启用 MEMO 输出

要查看 MEMO 输出，需要启用 ORCA 的 trace 日志：

```sql
-- 启用 ORCA
SET optimizer = on;

-- 启用详细日志输出到客户端
SET client_min_messages = log;

-- 启用 ORCA trace（需要编译时启用 debug 模式）
SET optimizer_trace_fallback = on;

-- 执行查询
EXPLAIN SELECT stringu1, COUNT(*) FROM tenk1 GROUP BY stringu1;
```

或者直接查看 PostgreSQL 日志文件（通常在 `$PGDATA/log/` 目录）。

## 总结

**读 MEMO 的核心步骤**：

1. **找 ROOT Group** → 从顶层开始
2. **看 OptCtxts** → 找 `Best Expr`
3. **查 Cost Ctxts** → 看用哪个 `child ctxts`
4. **递归子节点** → 跟踪到叶子节点
5. **比较成本** → 理解为什么选这条路径

**调试技巧**：
- 搜索关键算子名称（如 `HashDistributeWorkers`）
- 比较同一 Group 内不同表达式的成本
- 验证 child ctxts 与子节点 OptCtxts 的对应关系
- 注意 `PRUNED` 标记，了解哪些路径被剪枝

掌握 MEMO 解读后，你就能理解 ORCA 的优化决策过程，诊断为什么某些计划没被选中，以及如何通过调整成本模型来影响优化器行为。

## 参考资料

- [ORCA 官方文档](https://github.com/greenplum-db/gporca)
- [Cloudberry 架构文档](../CLAUDE.md)
- [Parallel Execution Model](../CLAUDE.md#parallel-execution-model)
