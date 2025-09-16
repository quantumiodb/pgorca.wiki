# Cloudberry QE并行Worker重新设计方案

## 目录

1. [概述](#概述)
2. [现有架构分析](#现有架构分析)
3. [ORCA并行优化器设计](#orca并行优化器设计)
4. [并行Sequential Scan ORCA扩展](#并行sequential-scan-orca扩展)
5. [并行Hash Join ORCA扩展](#并行hash-join-orca扩展)
6. [分布规范和Motion系统扩展](#分布规范和motion系统扩展)
7. [成本模型集成](#成本模型集成)
8. [XForm转换规则](#xform转换规则)
9. [实现路线图](#实现路线图)
10. [配置和监控](#配置和监控)
11. [总结](#总结)

## 概述

基于对docs目录中ORCA并行设计文档的深入分析，本方案聚焦于**ORCA优化器层面**的并行worker支持扩展。设计充分利用Cloudberry现有的并行执行基础设施，专注于智能的并行计划生成和成本优化决策。

### 核心设计理念

1. **ORCA优化器扩展**: 在ORCA层面实现并行操作符和转换规则
2. **复用执行器基础设施**: 利用现有的parallel worker执行框架
3. **智能并行决策**: 基于成本的并行度选择和操作符生成
4. **透明优化**: 自动识别并行机会，无需应用层修改

## 现有架构分析

### CBDB Style vs PG Style

根据`src/backend/optimizer/README.cbdb.parallel`的分析，Cloudberry采用了与PostgreSQL不同的并行策略：

**PostgreSQL方式**:
- 使用Gather/GatherMerge节点启动worker
- Leader-worker模式，leader进程管理worker

**Cloudberry方式**:
- 将所有worker视为平等
- 通过扩展Gang size实现并行
- 避免分布式事务、快照、角色等复杂性问题

### 现有并行机制特点

```cpp
// ExecSlice结构包含并行worker支持
typedef struct ExecSlice
{
    int sliceIndex;
    int parentIndex;
    GangType gangType;
    int parallel_workers;        // 并行worker数量
    bool useMppParallelMode;     // MPP并行模式标志
} ExecSlice;
```

## ORCA并行优化器设计

### 设计范围

本方案专注于ORCA优化器层面的扩展，主要包括：

1. **并行操作符**: 新增`CPhysicalParallelTableScan`和`CPhysicalParallelHashJoin`
2. **转换规则**: 实现自动识别并行机会的XForm规则
3. **分布规范**: 扩展现有分布系统支持worker级别分布
4. **成本模型**: 集成并行操作符的精确成本计算

### ORCA并行决策流程

```
查询输入 → ORCA探索阶段 → 并行机会识别 → XForm规则应用 → 成本比较 → 最优并行计划
    ↓           ↓           ↓           ↓         ↓         ↓
逻辑计划   → 逻辑等价类   → 并行候选    → 物理实现   → 成本评估   → 执行计划
```

### 与现有执行器集成

- **复用Gang扩展机制**: 利用现有的`parallel_workers`字段和Gang Size扩展
- **保持CBDB Style**: 维持所有worker平等协作的执行模式
- **无缝执行器对接**: ORCA生成的并行计划直接使用现有执行器

## 并行Sequential Scan ORCA扩展

### 核心架构

```cpp
// 扩展现有CPhysicalTableScan支持worker级别并行
class CPhysicalParallelTableScan : public CPhysicalTableScan
{
private:
    ULONG m_ulWorkerCount;                     // worker数量
    CDistributionSpec *m_pdsWorkerDistribution; // worker级别分布

public:

    // 派生worker级别随机分布
    CDistributionSpec *PdsDerive(CMemoryPool *mp,
                                 CExpressionHandle &exprhdl) const override
    {
        CDistributionSpec *pdsSegmentBase = GetTableBaseDistribution(mp, exprhdl);
        return CDistributionSpecRandom::PdsCreateWorkerRandom(
            mp, m_ulWorkerCount, pdsSegmentBase);
    }
};
```

### XForm规则集成

```cpp
// 扩展现有XForm规则支持并行扫描
class CXformGet2ParallelTableScan : public CXformImplementation
{
public:
    void Transform(CXformContext *pxfctxt, CXformResult *pxfres,
                   CExpression *pexpr) const override
    {
        // 1. 创建标准TableScan（保持现有行为）
        CreateStandardTableScan(pxfctxt->Pmp(), pxfres, pexpr);

        // 2. 评估并行扫描的适用性
        if (ShouldCreateParallelScan(pexpr))
        {
            CreateParallelTableScan(pxfctxt->Pmp(), pxfres, pexpr);
        }
    }

private:
    // 并行扫描适用性检查
    static bool ShouldCreateParallelScan(CExpression *pexpr)
    {
        CLogicalGet *popGet = CLogicalGet::PopConvert(pexpr->Pop());
        CTableDescriptor *ptabdesc = popGet->Ptabdesc();

        // 检查表大小、parallel_workers配置等
        return (ptabdesc->UlEstimatedRows() > MIN_PARALLEL_SCAN_ROWS &&
                ptabdesc->UlParallelWorkers() > 1);
    }
};
```

## 并行Hash Join ORCA扩展

### 三阶段执行模型

```cpp
class CPhysicalParallelHashJoin : public CPhysicalHashJoin
{
private:
    ULONG m_ulWorkerCount;
    EHashPartitionStrategy m_ehps;            // Hash分区策略
    CDistributionSpec *m_pdsSegmentBase;      // 基础segment分布

public:
    enum EHashPartitionStrategy
    {
        EhpsRoundRobin,        // 轮询：hash(keys) % worker_count
        EhpsRangePartition,    // 范围：按hash值范围分区
        EhpsAdaptive          // 自适应：根据数据倾斜调整
    };

    // 派生worker级别分布
    CDistributionSpec *PdsDerive(CMemoryPool *mp,
                                 CExpressionHandle &exprhdl) const override
    {
        // 并行hash join输出worker级别随机分布
        return CDistributionSpecRandom::PdsCreateWorkerRandom(
            mp, m_ulWorkerCount, m_pdsSegmentBase);
    }
};
```

### 分布要求计算

```cpp
// 扩展分布要求计算支持worker级别
CEnfdDistribution *
CPhysicalParallelHashJoin::Ped(CMemoryPool *mp, CExpressionHandle &exprhdl,
                               CReqdPropPlan *prppInput, ULONG child_index,
                               CDrvdPropArray *pdrgpdpCtxt, ULONG ulOptReq)
{
    CEnfdDistribution::EDistributionMatching dmatch =
        Edm(prppInput, child_index, pdrgpdpCtxt, ulOptReq);

    // Worker级别redistribute请求
    if (IsWorkerLevelOptReq(ulOptReq))
    {
        CDistributionSpec *pdsWorker = nullptr;

        if (0 == child_index)
        {
            // 左子树（外表）：按outer join keys的worker级别分布
            pdsWorker = CreateWorkerHashDistribution(mp, m_pdrgpexprOuterKeys);
        }
        else
        {
            // 右子树（内表）：按inner join keys的worker级别分布
            pdsWorker = CreateWorkerHashDistribution(mp, m_pdrgpexprInnerKeys);
        }

        return GPOS_NEW(mp) CEnfdDistribution(pdsWorker, dmatch);
    }

    // 使用基类的segment级别逻辑
    return CPhysicalHashJoin::Ped(mp, exprhdl, prppInput, child_index,
                                  pdrgpdpCtxt, ulOptReq);
}

CDistributionSpec *
CPhysicalParallelHashJoin::CreateWorkerHashDistribution(
    CMemoryPool *mp, CExpressionArray *pdrgpexprKeys)
{
    // 创建基础的segment级别hash分布
    CDistributionSpecHashed *pdsSegmentHash =
        GPOS_NEW(mp) CDistributionSpecHashed(pdrgpexprKeys, true);

    // 在此基础上创建worker级别随机分布
    return CDistributionSpecRandom::PdsCreateWorkerRandom(
        mp, m_ulWorkerCount, pdsSegmentHash);
}
```

## 分布规范和Motion系统扩展

### 扩展CDistributionSpecRandom

```cpp
// 扩展现有CDistributionSpecRandom支持worker级别分布
class CDistributionSpecRandom : public CDistributionSpec
{
public:
    // 分布级别枚举
    enum EDistributionLevel
    {
        EdlSegment,     // 传统segment级别随机分布
        EdlWorker       // QE内worker级别随机分布
    };

private:
    // 现有成员保持不变
    BOOL m_is_duplicate_sensitive;
    BOOL m_fSatisfiedBySingleton;
    CColRef *m_gp_segment_id;

    // 新增成员
    EDistributionLevel m_edl;                 // 分布级别
    ULONG m_ulWorkers;                        // worker数量
    CDistributionSpec *m_pdsSegmentBase;      // 基础segment分布

public:
    // 现有构造函数保持不变（默认segment级别）
    CDistributionSpecRandom();

    // 新增：worker级别分布构造函数
    CDistributionSpecRandom(ULONG ulWorkers,
                            CDistributionSpec *pdsSegmentBase = nullptr);

    // 分布级别检查
    BOOL FWorkerLevel() const { return EdlWorker == m_edl; }
    ULONG UlWorkers() const { return m_ulWorkers; }
    CDistributionSpec *PdsSegmentBase() const { return m_pdsSegmentBase; }

    // 工厂方法
    static CDistributionSpecRandom *PdsCreateWorkerRandom(
        CMemoryPool *mp, ULONG ulWorkers, CDistributionSpec *pdsBase);

    // 重写分布兼容性检查
    BOOL FSatisfies(const CDistributionSpec *pds) const override
    {
        if (CDistributionSpec::EdtRandom == pds->Edt())
        {
            const CDistributionSpecRandom *pdsRandom =
                CDistributionSpecRandom::PdsConvert(pds);

            // Worker级别分布兼容性检查
            if (FWorkerLevel() && pdsRandom->FWorkerLevel())
            {
                return (m_ulWorkers >= pdsRandom->m_ulWorkers &&
                        m_pdsSegmentBase->FSatisfies(pdsRandom->m_pdsSegmentBase));
            }
            else if (FWorkerLevel() && !pdsRandom->FWorkerLevel())
            {
                // Worker级别可以满足segment级别需求
                return m_pdsSegmentBase->FSatisfies(pds);
            }
        }

        return CDistributionSpec::FSatisfies(pds);
    }
};
```

### Motion强制器扩展

```cpp
// 扩展Motion强制器支持worker级别
void CDistributionSpecRandom::AppendEnforcers(
    CMemoryPool *mp, CExpressionHandle &exprhdl,
    CReqdPropPlan *prpp, CExpressionArray *pdrgpexpr, CExpression *pexpr)
{
    if (FWorkerLevel())
    {
        // Worker级别Motion强制器
        AppendWorkerLevelEnforcers(mp, exprhdl, prpp, pdrgpexpr, pexpr);
        return;
    }

    // 现有的segment级别逻辑
    if (!GPOS_FTRACE(EopttraceDisableMotionRandom))
    {
        CDistributionSpecRandom *pdsRandom = CreateSegmentRandomDistribution(mp);
        CPhysicalMotionRandom *popMotion =
            GPOS_NEW(mp) CPhysicalMotionRandom(mp, pdsRandom);

        pexpr->AddRef();
        pdrgpexpr->Append(GPOS_NEW(mp) CExpression(mp, popMotion, pexpr));
    }
}

void CDistributionSpecRandom::AppendWorkerLevelEnforcers(
    CMemoryPool *mp, CExpressionHandle &exprhdl,
    CReqdPropPlan *prpp, CExpressionArray *pdrgpexpr, CExpression *pexpr)
{
    if (GPOS_FTRACE(EopttraceDisableWorkerMotion))
        return;

    // 创建worker级别Motion
    CDistributionSpecRandom *pdsWorkerRandom =
        GPOS_NEW(mp) CDistributionSpecRandom(m_ulWorkers, m_pdsSegmentBase);

    CPhysicalMotionRandom *popWorkerMotion =
        GPOS_NEW(mp) CPhysicalMotionRandom(mp, pdsWorkerRandom);

    pexpr->AddRef();
    CExpression *pexprWorkerMotion =
        GPOS_NEW(mp) CExpression(mp, popWorkerMotion, pexpr);

    pdrgpexpr->Append(pexprWorkerMotion);
}
```

## 成本模型集成

### 并行成本模型

```cpp
class CParallelCostModel
{
public:
    // 计算并行效率，考虑多种因素
    static DOUBLE CalculateParallelEfficiency(
        ULONG ulWorkerCount, ULONG ulDataSize, EParallelPhaseType phase)
    {
        DOUBLE dBaseEfficiency = GetBaseEfficiency(phase);
        DOUBLE dWorkerPenalty = 1.0 + 0.05 * std::log(ulWorkerCount);
        DOUBLE dNumaFactor = CalculateNumaFactor(ulWorkerCount);
        DOUBLE dDataFactor = CalculateDataFactor(ulDataSize, ulWorkerCount);

        return std::min(1.0, (dBaseEfficiency * dNumaFactor * dDataFactor) / dWorkerPenalty);
    }

    // 并行扫描成本
    static CCost CostParallelTableScan(ULONG ulWorkerCount, CCost baseCost)
    {
        if (ulWorkerCount <= 1)
            return baseCost;

        DOUBLE dEfficiency = CalculateParallelEfficiency(
            ulWorkerCount, 0, PARALLEL_PHASE_SCAN);
        DOUBLE dSpeedup = dEfficiency * ulWorkerCount;

        CCost parallelCost = CCost(baseCost.Get() / dSpeedup);
        CCost coordinationCost = CCost(ulWorkerCount * WORKER_COORDINATION_COST);

        return parallelCost + coordinationCost;
    }

    // 并行hash join成本
    static CCost CostParallelHashJoin(ULONG ulWorkerCount,
                                     CCost buildCost, CCost probeCost)
    {
        if (ulWorkerCount <= 1)
            return buildCost + probeCost;

        // Build阶段并行化
        DOUBLE dBuildEfficiency = CalculateParallelEfficiency(
            ulWorkerCount, 0, PARALLEL_PHASE_BUILD);
        CCost parallelBuildCost = CCost(buildCost.Get() /
            (dBuildEfficiency * ulWorkerCount));

        // Probe阶段并行化
        DOUBLE dProbeEfficiency = CalculateParallelEfficiency(
            ulWorkerCount, 0, PARALLEL_PHASE_PROBE);
        CCost parallelProbeCost = CCost(probeCost.Get() /
            (dProbeEfficiency * ulWorkerCount));

        // 同步和通信开销
        CCost syncCost = CCost(ulWorkerCount * WORKER_SYNC_COST);
        CCost commCost = CCost(ulWorkerCount * ulWorkerCount * WORKER_COMM_COST);

        return parallelBuildCost + parallelProbeCost + syncCost + commCost;
    }

private:
    static DOUBLE GetBaseEfficiency(EParallelPhaseType phase)
    {
        switch (phase)
        {
            case PARALLEL_PHASE_SCAN:   return 0.90;  // 扫描并行度高
            case PARALLEL_PHASE_BUILD:  return 0.85;  // 构建中等并行度
            case PARALLEL_PHASE_PROBE:  return 0.80;  // 探测有数据依赖
            default: return 0.70;
        }
    }

    static DOUBLE CalculateNumaFactor(ULONG ulWorkerCount)
    {
        // 考虑NUMA效应：超过8个worker时性能下降
        return (ulWorkerCount > 8) ? 0.85 : 1.0;
    }

    static DOUBLE CalculateDataFactor(ULONG ulDataSize, ULONG ulWorkerCount)
    {
        // 考虑数据量：数据量太小时并行效果差
        ULONG ulDataPerWorker = ulDataSize / ulWorkerCount;
        if (ulDataPerWorker < MIN_DATA_PER_WORKER)
        {
            return (double)ulDataPerWorker / MIN_DATA_PER_WORKER;
        }
        return 1.0;
    }
};
```

### CCostModelGPDB集成

```cpp
// 扩展GPDB成本模型支持并行操作符
CCost CCostModelGPDB::CostParallelTableScan(CMemoryPool *mp,
                                            CExpressionHandle &exprhdl,
                                            const CCostModelGPDB *pcmgpdb,
                                            const SCostingInfo *pci)
{
    CPhysicalParallelTableScan *popParallelScan =
        CPhysicalParallelTableScan::PopConvert(exprhdl.Pop());

    ULONG ulWorkers = popParallelScan->UlWorkerCount();

    // 计算基础顺序扫描成本
    CCost baseCost = CostSequentialScan(mp, exprhdl, pcmgpdb, pci);

    // 应用并行化成本模型
    return CParallelCostModel::CostParallelTableScan(ulWorkers, baseCost);
}

CCost CCostModelGPDB::CostParallelHashJoin(CMemoryPool *mp,
                                          CExpressionHandle &exprhdl,
                                          const CCostModelGPDB *pcmgpdb,
                                          const SCostingInfo *pci)
{
    CPhysicalParallelHashJoin *popParallelHashJoin =
        CPhysicalParallelHashJoin::PopConvert(exprhdl.Pop());

    ULONG ulWorkers = popParallelHashJoin->UlWorkerCount();

    // 分别计算build和probe成本
    CCost buildCost = EstimateHashJoinBuildCost(mp, exprhdl, pcmgpdb, pci);
    CCost probeCost = EstimateHashJoinProbeCost(mp, exprhdl, pcmgpdb, pci);

    // 应用并行化成本模型
    return CParallelCostModel::CostParallelHashJoin(ulWorkers, buildCost, probeCost);
}
```

## XForm转换规则

### CXformGet2ParallelTableScan

自动将逻辑Get转换为并行表扫描的规则：

```cpp
class CXformGet2ParallelTableScan : public CXformImplementation
{
public:
    void Transform(CXformContext *pxfctxt, CXformResult *pxfres,
                   CExpression *pexpr) const override
    {
        // 1. 创建标准TableScan（保持现有行为）
        CreateStandardTableScan(pxfctxt->Pmp(), pxfres, pexpr);

        // 2. 评估并行扫描的适用性
        if (ShouldCreateParallelScan(pexpr))
        {
            CreateParallelTableScan(pxfctxt->Pmp(), pxfres, pexpr);
        }
    }

private:
    // 并行扫描适用性检查
    static bool ShouldCreateParallelScan(CExpression *pexpr)
    {
        CLogicalGet *popGet = CLogicalGet::PopConvert(pexpr->Pop());
        CTableDescriptor *ptabdesc = popGet->Ptabdesc();

        // 检查表大小、parallel_workers配置等
        return (ptabdesc->UlEstimatedRows() > MIN_PARALLEL_SCAN_ROWS &&
                ptabdesc->UlParallelWorkers() > 1);
    }
};
```

### CXformInnerJoin2ParallelHashJoin

自动识别并行Hash Join机会的规则：

```cpp
class CXformInnerJoin2ParallelHashJoin : public CXformImplementation
{
public:
    void Transform(CXformContext *pxfctxt, CXformResult *pxfres,
                   CExpression *pexpr) const override
    {
        // 1. 创建标准Hash Join选项
        CreateStandardHashJoin(pxfctxt->Pmp(), pxfres, pexpr);

        // 2. 评估并行Hash Join的收益
        if (ShouldCreateParallelHashJoin(pexpr))
        {
            CreateParallelHashJoinAlternatives(pxfctxt->Pmp(), pxfres, pexpr);
        }
    }

private:
    // 基于成本和数据特征的并行决策
    static bool ShouldCreateParallelHashJoin(CExpression *pexpr)
    {
        // 评估输入数据量、join selectivity、系统资源等
        return EstimateParallelBenefit(pexpr) > PARALLEL_THRESHOLD;
    }
};
```

## 实现路线图

### 阶段1：分布规范扩展
1. 扩展`CDistributionSpecRandom`支持worker级别分布
2. 实现worker级别Motion强制器
3. 添加相关的DXL序列化支持

### 阶段2：并行操作符实现
1. 实现`CPhysicalParallelTableScan`操作符
2. 实现`CPhysicalParallelHashJoin`操作符
3. 集成到ORCA操作符体系

### 阶段3：XForm转换规则
1. 实现`CXformGet2ParallelTableScan`规则
2. 实现`CXformInnerJoin2ParallelHashJoin`规则
3. 集成到ORCA探索引擎

### 阶段4：成本模型集成
1. 扩展`CCostModelGPDB`支持并行操作符成本计算
2. 实现并行效率模型和参数调优
3. 基于成本的并行度自动选择

### 阶段5：测试和优化
1. 单元测试和回归测试
2. 性能基准测试和调优
3. 文档更新和用户指南

### 关键实现文件

```
src/backend/gporca/libgpopt/src/operators/    # ORCA操作符扩展
  ├── CPhysicalParallelTableScan.cpp
  └── CPhysicalParallelHashJoin.cpp
src/backend/gporca/libgpopt/src/xforms/       # XForm转换规则
  ├── CXformGet2ParallelTableScan.cpp
  └── CXformInnerJoin2ParallelHashJoin.cpp
src/backend/gporca/libgpopt/src/base/         # 分布规范扩展
  └── CDistributionSpecRandom.cpp
src/backend/gporca/libgpdbcost/src/           # 成本模型扩展
  └── CCostModelGPDB.cpp
```

## 配置和监控

### GUC参数配置

```cpp
// 并行扫描控制
bool gp_enable_parallel_scan = true;              // 启用并行扫描
int gp_parallel_scan_degree = 0;                  // 0=自动，>0=固定worker数
int gp_parallel_scan_min_rows = 100000;           // 并行扫描最小行数阈值

// 并行Hash Join控制
bool gp_enable_parallel_hash_join = true;         // 启用并行Hash Join
int gp_parallel_hash_join_degree = 0;             // 0=自动，>0=固定worker数
int gp_parallel_hash_join_min_rows = 50000;       // 并行Join最小行数阈值

// 成本模型参数
double gp_parallel_efficiency_threshold = 0.7;    // 并行效率阈值
double gp_parallel_setup_cost = 1000.0;           // 并行启动成本
double gp_parallel_tuple_cost = 0.1;              // 并行处理单元组成本

// 调试和监控
bool gp_debug_parallel_execution = false;         // 并行执行调试输出
bool gp_log_parallel_plans = false;               // 记录并行计划
```

### 查询示例

```sql
-- 查看ORCA并行计划生成
SET optimizer = on;
SET gp_enable_parallel_scan = on;
SET gp_enable_parallel_hash_join = on;

EXPLAIN (COSTS OFF, ANALYZE OFF)
SELECT o.order_id, c.customer_name
FROM large_orders o
JOIN large_customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01';

-- 预期输出包含并行操作符：
-- Gather Motion 3:1 (slice1; segments: 3)
--   -> Parallel Hash Join
--        Hash Cond: (o.customer_id = c.customer_id)
--        -> Parallel Seq Scan on large_orders o
--             Filter: (order_date >= '2024-01-01')
--        -> Parallel Hash
--             -> Parallel Seq Scan on large_customers c
```

### 性能监控

```sql
-- 检查并行操作符使用情况
SELECT
    schemaname,
    tablename,
    parallel_workers,
    last_analyze
FROM pg_stat_user_tables
WHERE parallel_workers > 1;

-- 查看查询计划中的并行度
SELECT
    query,
    plan_time,
    execution_time,
    parallel_degree
FROM gp_toolkit.gp_log_command_timings
WHERE query LIKE '%Parallel%';
```

## 总结

本方案聚焦于ORCA优化器层面的并行worker支持，主要特点包括：

### 核心优势

1. **ORCA原生集成**: 在ORCA优化器层面实现并行操作符和转换规则
2. **智能并行决策**: 基于成本模型的自动并行度选择和操作符生成
