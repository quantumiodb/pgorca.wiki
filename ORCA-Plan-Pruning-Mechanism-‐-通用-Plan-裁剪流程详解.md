
## 目录

1. [概述](#概述)
2. [核心数据结构](#核心数据结构)
3. [裁剪流程的五个阶段](#裁剪流程的五个阶段)
4. [关键函数详解](#关键函数详解)
5. [属性裁剪机制](#属性裁剪机制)
6. [实际案例分析](#实际案例分析)
7. [调试和优化建议](#调试和优化建议)

---

## 概述

### Plan 裁剪的目的

在基于代价的优化器（CBO）中，搜索空间呈指数级增长。ORCA 通过多层次的 plan 裁剪机制，在保证最优性的前提下大幅减少搜索空间：

1. **减少内存消耗**：避免存储无效的优化上下文和代价上下文
2. **加速优化过程**：跳过无法满足约束的 plan 组合
3. **提前失败**：在早期阶段识别并拒绝无效 plan

### ORCA 的三层裁剪机制

```
┌─────────────────────────────────────────────────────────┐
│                    优化请求                              │
│          (Root Group, Required Properties)              │
└─────────────────────┬───────────────────────────────────┘
                      │
          ┌───────────┴──────────┐
          │   Layer 1: 上下文裁剪  │  ← 查找已存在的优化上下文
          │   Context Pruning    │     如果没有满足的上下文，裁剪
          └───────────┬──────────┘
                      │
          ┌───────────┴──────────┐
          │   Layer 2: 属性裁剪   │  ← 检查 Required vs Derived Properties
          │   Property Pruning   │     如果属性不兼容，裁剪
          └───────────┬──────────┘
                      │
          ┌───────────┴──────────┐
          │   Layer 3: 代价裁剪   │  ← 比较 Cost 和 Cost Bound
          │   Cost Pruning       │     如果代价过高，裁剪
          └───────────┬──────────┘
                      │
                  有效 Plan
```

---

## 核心数据结构

### 1. CGroup - 等价表达式组

```cpp
class CGroup {
private:
    CGroupExpressionArray *m_pdrgpgexpr;     // 逻辑和物理表达式数组
    ShtAcc m_sht;                             // 优化上下文哈希表

public:
    // 查找优化上下文
    COptimizationContext *PocLookup(CMemoryPool *mp, CReqdPropPlan *prpp,
                                     ULONG ulSearchStageIndex);

    // 查找最优上下文（跨所有 stage）
    COptimizationContext *PocLookupBest(CMemoryPool *mp, ULONG ulSearchStages,
                                        CReqdPropPlan *prpp);

    // 更新最优代价上下文
    void UpdateBestCost(COptimizationContext *poc, CCostContext *pcc);
};
```

**关键点**：
- 一个 CGroup 包含多个等价的 CGroupExpression（逻辑/物理）
- 每个 CGroup 维护一个优化上下文哈希表，key 是 Required Properties
- `PocLookup` 是裁剪的**第一道关卡**：如果没有找到匹配的上下文，说明没有 plan 能满足需求

### 2. COptimizationContext - 优化上下文

```cpp
class COptimizationContext {
private:
    CGroup *m_pgroup;                   // 所属 Group
    CReqdPropPlan *m_prpp;              // Required Plan Properties
    CCostContext *m_pccBest;            // 当前最优代价上下文

public:
    // 获取最优代价上下文
    CCostContext *PccBest() const { return m_pccBest; }

    // 设置最优代价上下文
    void SetBest(CCostContext *pcc);
};
```

**职责**：
- 封装一组 Required Properties（分布、排序、可重复性等）
- 跟踪满足这些属性的最优 Plan（通过 CCostContext）
- 作为优化过程中的"搜索节点"

### 3. CCostContext - 代价上下文

```cpp
class CCostContext {
private:
    CGroupExpression *m_pgexpr;              // 对应的物理表达式
    COptimizationContext *m_poc;             // 优化上下文
    COptimizationContextArray *m_pdrgpoc;    // 子节点的优化上下文
    CDrvdPropPlan *m_pdpplan;                // 推导出的物理属性
    CCost m_cost;                            // 计算出的代价

public:
    // 验证代价上下文是否有效
    BOOL IsValid(CMemoryPool *mp);

    // 比较代价
    BOOL FBetterThan(const CCostContext *pcc) const;
};
```

**职责**：
- 表示一个具体的 Plan 选择（算子 + 子 Plan）
- 存储推导出的物理属性（Derived Properties）
- 计算并缓存该 Plan 的代价

### 4. CGroupExpression - 组表达式

```cpp
class CGroupExpression {
private:
    COperator *m_pop;                        // 物理或逻辑算子
    CGroup *m_pgroup;                        // 所属 Group
    CGroupArray *m_pdrgpgroup;               // 子 Group 数组

public:
    // 检查上下文有效性
    BOOL FValidContext(CMemoryPool *mp, COptimizationContext *poc,
                       COptimizationContextArray *pdrgpocChild);

    // 计算并插入代价上下文
    CCostContext *PccComputeCost(CMemoryPool *mp, COptimizationContext *poc,
                                  ULONG ulOptReq, COptimizationContextArray *pdrgpoc,
                                  BOOL fPruned, CCost costLowerBound);
};
```

**职责**：
- 代表一个具体的算子实例（如 NLJoin, HashJoin）
- 管理该算子对应的所有代价上下文
- 执行属性推导和代价计算

---

## 裁剪流程的五个阶段

### 阶段 1：优化上下文查找裁剪 (Context Lookup Pruning)

**发生时机**：在为一个 Group 创建优化上下文之前

**代码位置**：`CGroup::PocLookup` ([CGroup.cpp:325](src/backend/gporca/libgpopt/src/search/CGroup.cpp#L325))

```cpp
COptimizationContext *
CGroup::PocLookup(CMemoryPool *mp, CReqdPropPlan *prpp, ULONG ulSearchStageIndex)
{
    // 创建临时优化上下文用于查找
    prpp->AddRef();
    COptimizationContext *poc = GPOS_NEW(mp) COptimizationContext(
        mp, this, prpp, ..., ulSearchStageIndex);

    // 在哈希表中查找
    COptimizationContext *pocFound = nullptr;
    {
        ShtAcc shta(Sht(), *poc);
        pocFound = shta.Find();  // ← 查找匹配的上下文
    }
    poc->Release();

    return pocFound;  // 如果返回 nullptr，说明没有满足的上下文
}
```

**裁剪逻辑**：

```
如果 PocLookup 返回 nullptr：
  └─> 没有 Plan 能满足 Required Properties
      └─> 所有可能的 Plan 组合都被裁剪
```

**实际案例**：

```sql
-- 查询要求 SINGLETON distribution + NO-MOTION constraint
SELECT * FROM r, s WHERE r.a < s.c OR r.a > s.c;

-- ORCA 在 Root Group 查找优化上下文时：
PocLookup(Group 9, Required: {SINGLETON, NO-MOTION}, stage=0)
  └─> 没有找到满足的上下文
      └─> NLJoin 的两个子 plan 都需要 Motion（REPLICATED 内表）
          └─> 与 NO-MOTION 约束冲突
              └─> 返回 nullptr，触发 fallback
```

### 阶段 2：子节点优化失败裁剪 (Child Optimization Failure Pruning)

**发生时机**：在优化子节点过程中

**代码位置**：`CJobGroupExpressionOptimization::EevtOptimizeChildren` ([CJobGroupExpressionOptimization.cpp:388](src/backend/gporca/libgpopt/src/search/CJobGroupExpressionOptimization.cpp#L388))

```cpp
// 子节点优化失败
if (nullptr == pccChildBest) {
    // 创建一个 pruned cost context，标记为已裁剪
    (void) m_pgexpr->PccComputeCost(
        psc->GetGlobalMemoryPool(), m_poc, m_ulOptReq,
        nullptr /*pdrgpoc*/, true /*fPruned*/, costLowerBound);

    m_fChildOptimizationFailed = true;  // ← 标记失败
    return;
}
```

**裁剪逻辑**：

```
对于 GroupExpression GE：
  for each child_index:
    pccChild = OptimizeChild(child_index, required_props)

    if pccChild == nullptr:
      └─> 子节点无法满足 required_props
          └─> 整个 GE 的 Plan 被裁剪
          └─> 创建 pruned CCostContext（标记为无效）
```

**示例**：

```cpp
// NLJoin 要求内表是 REPLICATED
CEnfdDistribution *ped = new CEnfdDistribution(
    new CDistributionSpecReplicated(), EdmExact);

// 子节点（ParallelTableScan）推导出 WORKER_RANDOM[workers=2]
// EdmExact 要求精确匹配：
if (!WORKER_RANDOM[2].Matches(REPLICATED)) {
    // 不匹配！子节点优化失败
    return nullptr;  // ← 触发裁剪
}
```

### 阶段 3：属性兼容性裁剪 (Property Compatibility Pruning)

**发生时机**：在创建 CCostContext 之前

**代码位置**：`CGroupExpression::FValidContext` ([CGroupExpression.cpp:241](src/backend/gporca/libgpopt/src/search/CGroupExpression.cpp#L241))

```cpp
BOOL
CGroupExpression::FValidContext(CMemoryPool *mp, COptimizationContext *poc,
                                COptimizationContextArray *pdrgpocChild)
{
    GPOS_ASSERT(m_pop->FPhysical());

    // 委托给物理算子的 FValidContext 方法
    return CPhysical::PopConvert(m_pop)->FValidContext(mp, poc, pdrgpocChild);
}
```

**物理算子的验证示例**（Motion）：

```cpp
BOOL
CPhysicalMotion::FValidContext(CMemoryPool *mp, COptimizationContext *poc,
                               COptimizationContextArray *pdrgpocChild)
{
    COptimizationContext *pocChild = (*pdrgpocChild)[0];
    CDrvdPropPlan *pdpplanChild = pocChild->PccBest()->Pdpplan();

    // 检查子节点是否有 outer references
    if (pdpplanChild->Ppc()->FHasOuterRefs()) {
        // Motion 不能有 outer references
        return false;  // ← 裁剪此 Plan
    }

    return true;
}
```

**裁剪逻辑**：

```
在 PccComputeCost 中：
  if (!FValidContext(mp, poc, pdrgpoc)) {
      return nullptr;  // ← 直接裁剪，不计算代价
  }
```

### 阶段 4：属性推导验证裁剪 (Derived Property Validation Pruning)

**发生时机**：在计算代价过程中，验证推导出的属性

**代码位置**：`CCostContext::IsValid` ([CCostContext.cpp:240](src/backend/gporca/libgpopt/src/base/CCostContext.cpp#L240))

```cpp
BOOL
CCostContext::IsValid(CMemoryPool *mp)
{
    // 推导物理属性
    CExpressionHandle exprhdl(mp);
    exprhdl.Attach(this);
    exprhdl.DerivePlanProps();
    m_pdpplan = CDrvdPropPlan::Pdpplan(exprhdl.Pdp());
    m_pdpplan->AddRef();

    // 验证推导出的属性是否满足要求
    CReqdPropPlan *prpp = m_poc->Prpp();

    // 检查分布属性
    if (!m_pdpplan->Pds()->FSatisfies(prpp->Ped()->PdsRequired())) {
        return false;  // ← 分布不满足，裁剪
    }

    // 检查排序属性
    if (!m_pdpplan->Pos()->FSatisfies(prpp->Peo()->PosRequired())) {
        return false;  // ← 排序不满足，裁剪
    }

    // 检查 Rewindability
    if (!m_pdpplan->Prs()->FSatisfies(prpp->Per()->PrsRequired())) {
        return false;  // ← Rewindability 不满足，裁剪
    }

    // 检查分区传播
    if (!m_pdpplan->Ppps()->FSatisfies(prpp->Pepp()->PppsRequired())) {
        return false;  // ← 分区传播不满足，裁剪
    }

    return true;  // 所有属性都满足
}
```

**调用流程**：

```cpp
CCostContext *
CGroupExpression::PccComputeCost(...)
{
    // ...

    CCostContext *pcc = GPOS_NEW(mp) CCostContext(mp, poc, ulOptReq, this);
    BOOL fValid = true;

    if (!fPruned) {
        pcc->SetChildContexts(pdrgpoc);

        fValid = pcc->IsValid(mp);  // ← 验证属性
        if (fValid) {
            CCost cost = CostCompute(mp, pcc);
            pcc->SetCost(cost);
        }
    }

    if (fValid) {
        return PccInsertBest(pcc);
    }

    pcc->Release();
    return nullptr;  // ← 无效的 CCostContext 被丢弃
}
```

**裁剪场景示例**：

```cpp
// 场景：NLJoin 推导分布属性
CDistributionSpec *pdsOuter = exprhdl.Pdpplan(0)->Pds();  // WORKER_RANDOM[2]
CDistributionSpec *pdsInner = exprhdl.Pdpplan(1)->Pds();  // REPLICATED

// NLJoin 推导规则：返回 Outer 的分布
CDistributionSpec *pdsDerived = pdsOuter;  // WORKER_RANDOM[2]

// Required: SINGLETON (master)
if (!pdsDerived->FSatisfies(SINGLETON)) {
    // WORKER_RANDOM[2] 不能满足 SINGLETON
    return false;  // ← IsValid 返回 false，CCostContext 被裁剪
}
```

### 阶段 5：代价边界裁剪 (Cost-Based Pruning)

**发生时机**：在计算子节点代价时，使用 cost lower bound 提前裁剪

**代码位置**：`CGroupExpression::CostLowerBound` ([CGroupExpression.cpp:490](src/backend/gporca/libgpopt/src/search/CGroupExpression.cpp#L490))

```cpp
CCost
CGroupExpression::CostLowerBound(CMemoryPool *mp, CReqdPropPlan *prppInput,
                                 CCostContext *pccChild, ULONG child_index)
{
    // 创建部分 Plan
    CPartialPlan *ppp = GPOS_NEW(mp) CPartialPlan(
        this, prppInput, pccChild, child_index);

    // 查找缓存的 lower bound
    CCost *pcostLowerBound = m_ppartialplancostmap->Find(ppp);
    if (nullptr != pcostLowerBound) {
        ppp->Release();
        return *pcostLowerBound;
    }

    // 计算部分 Plan 的代价
    CCost cost = ppp->CostCompute(mp);

    // 缓存 lower bound
    m_ppartialplancostmap->Insert(ppp, GPOS_NEW(mp) CCost(cost.Get()));

    return cost;
}
```

**使用 Lower Bound 裁剪**：

```cpp
// 在优化子节点时
for (ULONG ul = 0; ul < arity; ul++) {
    // 计算当前部分 Plan 的代价下界
    CCost costLowerBound = CostLowerBound(mp, prpp, pccChild, ul);

    // 获取当前最优代价
    CCostContext *pccBest = m_poc->PccBest();

    if (nullptr != pccBest && costLowerBound > pccBest->Cost()) {
        // 代价下界已经超过当前最优解
        // 即使后续子节点代价为 0，总代价也会超过最优解
        // ← 裁剪！不继续优化剩余子节点

        (void) m_pgexpr->PccComputeCost(
            mp, m_poc, m_ulOptReq, nullptr,
            true /*fPruned*/, costLowerBound);

        return eevFinalized;
    }
}
```

**裁剪效果示例**：

```
当前最优 Plan 代价: 1000

部分 Plan 计算：
  NLJoin (cost = 10)
  ├─ Outer Child (cost = 500) ✓ 已完成
  └─ Inner Child (cost = ?)    ← 待优化

  部分代价 = 10 + 500 = 510

  假设 Inner Child 的最优代价 ≥ 600
  总代价 ≥ 510 + 600 = 1110 > 1000

  ← 裁剪！不需要继续优化 Inner Child
```

---

## 关键函数详解

### 1. CGroup::PocLookupBest - 跨 Stage 查找最优上下文

```cpp
COptimizationContext *
CGroup::PocLookupBest(CMemoryPool *mp, ULONG ulSearchStages,
                      CReqdPropPlan *prpp)
{
    COptimizationContext *pocBest = nullptr;
    CCostContext *pccBest = nullptr;

    // 遍历所有 search stage
    for (ULONG ul = 0; ul < ulSearchStages; ul++) {
        // 在当前 stage 查找
        COptimizationContext *pocCurrent = PocLookup(mp, prpp, ul);
        if (nullptr == pocCurrent) {
            continue;  // 当前 stage 没有匹配的上下文
        }

        CCostContext *pccCurrent = pocCurrent->PccBest();

        // 比较代价，选择最优的
        if (nullptr == pccBest ||
            (nullptr != pccCurrent && pccCurrent->FBetterThan(pccBest))) {
            pocBest = pocCurrent;
            pccBest = pccCurrent;
        }
    }

    return pocBest;  // 可能返回 nullptr（所有 stage 都没有满足的上下文）
}
```

**重要性**：
- 这是 Plan 提取时的入口函数
- 如果返回 `nullptr`，触发 `ExmiNoPlanFound` 异常，fallback 到 PostgreSQL planner

### 2. CEnfdDistribution::FCompatible - 分布属性兼容性检查

```cpp
BOOL
CEnfdDistribution::FCompatible(CDistributionSpec *pds) const
{
    switch (m_edm) {
        case EdmExact:
            // 精确匹配：必须完全相同
            return pds->Matches(m_pds);

        case EdmSatisfy:
            // 满足性检查：派生属性能满足要求即可
            return pds->FSatisfies(m_pds);

        case EdmSubset:
            // 子集匹配：仅用于 Hashed distribution
            if (EdtHashed == m_pds->Edt() && EdtHashed == pds->Edt()) {
                return CDistributionSpecHashed::PdsConvert(pds)->FMatchSubset(
                    CDistributionSpecHashed::PdsConvert(m_pds));
            }
            return false;
    }

    return false;
}
```

**匹配模式的影响**：

| 模式 | 含义 | 裁剪强度 | 使用场景 |
|------|------|----------|---------|
| `EdmExact` | 精确匹配 | 最严格 | 第二个优化的子节点（依赖第一个子节点的分布） |
| `EdmSatisfy` | 满足性 | 中等 | 第一个优化的子节点、REPLICATED/UNIVERSAL 父节点 |
| `EdmSubset` | 子集匹配 | 最宽松 | Hashed Join 的内表（可以是外表 hash keys 的子集） |

### 3. CDistributionSpecWorkerRandom::FSatisfies - Worker 分布满足性

```cpp
BOOL
CDistributionSpecWorkerRandom::FSatisfies(const CDistributionSpec *pds) const
{
    if (EdtWorkerRandom == pds->Edt()) {
        const CDistributionSpecWorkerRandom *pdsWorkerRandom =
            CDistributionSpecWorkerRandom::PdsConvert(pds);

        // Worker 数量必须相同（硬约束）
        return (m_ulWorkers == pdsWorkerRandom->m_ulWorkers &&
                m_pdsSegmentBase->FSatisfies(pdsWorkerRandom->m_pdsSegmentBase) &&
                (IsDuplicateSensitive() || !pdsWorkerRandom->IsDuplicateSensitive()));
    }

    // 可以满足通用的分布要求
    return EdtAny == pds->Edt() ||
           EdtNonSingleton == pds->Edt() ||
           EdtNonReplicated == pds->Edt();
}
```

**关键点**：
- `m_ulWorkers == pdsWorkerRandom->m_ulWorkers` 是**硬约束**
- WORKER_RANDOM[2] 不能满足 WORKER_RANDOM[4]
- 这是导致并行 Plan 裁剪的主要原因之一

### 4. CCostContext::FBetterThan - 代价比较

```cpp
BOOL
CCostContext::FBetterThan(const CCostContext *pcc) const
{
    GPOS_ASSERT(nullptr != pcc);

    // 比较代价
    if (m_cost < pcc->Cost()) {
        return true;
    }

    // 代价相同时，考虑其他因素（如内存消耗）
    if (m_cost == pcc->Cost()) {
        // 可以扩展为多目标优化
        // 例如：优先选择内存消耗少的 Plan
    }

    return false;
}
```

**使用场景**：
1. 在 `PccInsertBest` 中决定是否更新最优 Plan
2. 在 `PocLookupBest` 中跨 stage 比较
3. 在 `UpdateBestCost` 中更新 Group 的最优代价

---

## 属性裁剪机制

### 1. Distribution 属性裁剪

#### 1.1 分布类型层次

```
CDistributionSpec (基类)
├── EdtSingleton           - 单节点（master）
├── EdtStrictSingleton     - 严格单节点
├── EdtUniversal           - 通用分布（所有节点都有全量数据）
├── EdtReplicated          - 复制分布
├── EdtStrictReplicated    - 严格复制
├── EdtHashed              - 哈希分布
├── EdtHashedNoOp          - 哈希（不需要重分布）
├── EdtRandom              - 随机分布
├── EdtStrictRandom        - 严格随机
├── EdtWorkerRandom        - Worker 级别随机（新增）
├── EdtRouted              - 路由分布
├── EdtNonSingleton        - 非单节点
├── EdtNonReplicated       - 非复制
└── EdtAny                 - 任意分布
```

#### 1.2 满足性规则

```cpp
// 示例：各种分布的 FSatisfies 关系

// 1. REPLICATED 可以满足大部分要求
REPLICATED.FSatisfies(ANY) = true
REPLICATED.FSatisfies(NON_SINGLETON) = true
REPLICATED.FSatisfies(HASHED) = true  // 如果允许 EdmSatisfy

// 2. WORKER_RANDOM 有严格约束
WORKER_RANDOM[2].FSatisfies(WORKER_RANDOM[2]) = true
WORKER_RANDOM[2].FSatisfies(WORKER_RANDOM[4]) = false  // Worker 数量不匹配
WORKER_RANDOM[2].FSatisfies(RANDOM) = true  // 可以满足 segment-level RANDOM

// 3. HASHED 的子集匹配
HASHED[a,b].FSatisfies(HASHED[a]) = true  // 如果 EdmSubset
HASHED[a].FSatisfies(HASHED[a,b]) = false  // 子集不能满足超集

// 4. SINGLETON 是最严格的要求
SINGLETON.FSatisfies(ANY) = false  // SINGLETON 只能自己满足自己
```

#### 1.3 裁剪案例：Worker 数量不匹配

```cpp
// 场景：外表和内表的 worker 数量不同
CDistributionSpec *pdsOuter = WORKER_RANDOM[workers=2];
CDistributionSpec *pdsInner = WORKER_RANDOM[workers=4];

// NLJoin 的分布匹配模式
CEnfdDistribution::EDistributionMatching dmatch =
    (EdtStrictReplicated == pdsOuter->Edt())
        ? EdmSatisfy
        : EdmExact;  // ← 对于 WORKER_RANDOM，使用 EdmExact

// 内表要求匹配外表的分布
if (dmatch == EdmExact) {
    // 检查：WORKER_RANDOM[4] Matches WORKER_RANDOM[2]?
    if (!pdsInner->Matches(pdsOuter)) {
        // workers 数量不同：4 != 2
        // ← 裁剪！这个 Plan 组合无效
        return nullptr;
    }
}
```

### 2. Rewindability 属性裁剪

#### 2.1 Rewindability 类型

```cpp
enum ERewindabilityType {
    ErtNone,           // 不可重复（如 Motion）
    ErtRescannable,    // 可重扫（需要重新启动）
    ErtRewindable,     // 可重复（如物化节点）
    ErtMarkRestore,    // 支持 Mark/Restore
};

enum EMotionHazardType {
    EmhtNoMotion,      // 子树中没有 Motion
    EmhtMotion,        // 子树中有 Motion
};
```

#### 2.2 Motion Hazard 的传播

```cpp
// NLJoin 的 Rewindability 推导
CRewindabilitySpec *
CPhysicalJoin::PrsDerive(CMemoryPool *mp, CExpressionHandle &exprhdl) const
{
    CRewindabilitySpec *prsOuter = exprhdl.Pdpplan(0)->Prs();
    CRewindabilitySpec *prsInner = exprhdl.Pdpplan(1)->Prs();

    // Motion Hazard 传播：有一个子节点有 Motion，父节点就有
    CRewindabilitySpec::EMotionHazardType motion_hazard =
        (prsOuter->HasMotionHazard() || prsInner->HasMotionHazard())
            ? CRewindabilitySpec::EmhtMotion
            : CRewindabilitySpec::EmhtNoMotion;

    // Rewindability 推导
    if (prsOuter->IsRewindable() && prsInner->IsRewindable()) {
        return GPOS_NEW(mp) CRewindabilitySpec(
            CRewindabilitySpec::ErtRewindable, motion_hazard);
    }

    return GPOS_NEW(mp) CRewindabilitySpec(
        CRewindabilitySpec::ErtRescannable, motion_hazard);
}
```

#### 2.3 裁剪案例：NO-MOTION 约束

```cpp
// Root 要求：NONE NO-MOTION
CRewindabilitySpec *prsRequired = GPOS_NEW(mp) CRewindabilitySpec(
    CRewindabilitySpec::ErtNone,
    CRewindabilitySpec::EmhtNoMotion);  // ← NO-MOTION 约束

// Plan 推导：包含 Motion 节点
CRewindabilitySpec *prsDerived = GPOS_NEW(mp) CRewindabilitySpec(
    CRewindabilitySpec::ErtNone,
    CRewindabilitySpec::EmhtMotion);  // ← 有 Motion

// 验证
if (!prsDerived->FSatisfies(prsRequired)) {
    // EmhtMotion 不能满足 EmhtNoMotion
    // ← 裁剪！这个 Plan 有 Motion 节点，不满足要求
    return false;
}
```

### 3. Order 属性裁剪

#### 3.1 排序匹配

```cpp
BOOL
COrderSpec::FSatisfies(const COrderSpec *pos) const
{
    // 空排序可以满足任意排序
    if (0 == m_pdrgpcr->Size()) {
        return true;
    }

    // 检查每个排序列是否匹配
    const ULONG size = pos->UlSortColumns();
    for (ULONG ul = 0; ul < size; ul++) {
        CColRef *colref = pos->Pcr(ul);
        ENullTreatment ent = pos->Ent(ul);

        // 查找当前排序规范中是否有这个列
        if (!FContains(colref, ent)) {
            return false;  // ← 不满足
        }
    }

    return true;
}
```

#### 3.2 裁剪案例：排序不兼容

```cpp
// 场景：MergeJoin 要求输入有序
COrderSpec *posRequired = GPOS_NEW(mp) COrderSpec(mp);
posRequired->Append(..., COrderSpec::EntFirst);  // 按某列升序

// 子节点推导：无序
COrderSpec *posDerived = GPOS_NEW(mp) COrderSpec(mp);  // 空排序

// 验证
if (!posDerived->FSatisfies(posRequired)) {
    // 无序不能满足有序要求
    // 需要插入 Sort 节点
    // 如果禁用了 Sort enforcer (EopttraceDisableSort = true)
    // ← 裁剪！无法满足排序要求
    return false;
}
```

### 4. Partition Propagation 属性裁剪

#### 4.1 分区传播规范

```cpp
class CPartitionPropagationSpec {
private:
    CPartFilterMap *m_ppfm;  // 分区过滤器映射

public:
    BOOL FSatisfies(const CPartitionPropagationSpec *ppps) const {
        // 检查是否能传播所需的分区信息
        return m_ppfm->FSatisfies(ppps->Ppfm());
    }
};
```

#### 4.2 Dynamic Partition Elimination (DPE) 裁剪

```cpp
// NLJoin 的分区传播
// 场景：外表的分区信息需要传播到内表

// Required: 需要传播 partition selector
CPartitionPropagationSpec *pppsRequired = ...;

// Derived: 如果内表之前插入了 Motion
//          Motion 会阻断 DPE 的传播
CPartitionPropagationSpec *pppsDerived = ...;

if (!pppsDerived->FSatisfies(pppsRequired)) {
    // 分区传播被阻断
    // ← 裁剪！无法实现 DPE 优化
    return false;
}
```

---

## 实际案例分析

### 案例 1：Worker 数量不匹配导致的裁剪

#### 背景

```sql
-- 两表 Join，ORCA 生成了不同 worker 数量的并行扫描
SELECT * FROM r JOIN s ON r.a = s.c;
```

#### 裁剪过程

```
1. Root Group 要求：ANY distribution
   ├─ 生成 NLJoin
   │  ├─ 优化请求 0：Outer: ANY, Inner: REPLICATED
   │  └─ 优化请求 1：Outer: REPLICATED, Inner: NON-SINGLETON
   │
   └─ 子节点优化：
       ├─ r: ParallelTableScan → WORKER_RANDOM[workers=2]
       └─ s: ParallelTableScan → WORKER_RANDOM[workers=4]

2. 尝试优化请求 0：
   ├─ Outer (r): WORKER_RANDOM[2] ✓ 满足 ANY
   │
   └─ Inner (s): 要求 REPLICATED
       ├─ 可用: WORKER_RANDOM[4]
       ├─ 检查: WORKER_RANDOM[4].FSatisfies(REPLICATED)?
       │   └─> YES (通过 EdtNonReplicated 分支)
       │
       ├─ 但是！NLJoin 使用 EdmExact 匹配模式
       │   因为 Outer 不是 REPLICATED/UNIVERSAL
       │
       └─ EdmExact 要求: Inner 必须 Matches REPLICATED
           ├─ WORKER_RANDOM[4].Matches(REPLICATED)?
           └─> NO!  ← 裁剪

3. 尝试优化请求 1：
   ├─ Outer (r): 要求 REPLICATED
   │   ├─ 可用: WORKER_RANDOM[2]
   │   └─> 不满足！需要插入 Broadcast Motion
   │
   └─ Inner (s): 要求 NON-SINGLETON
       └─> 可以满足

4. 结果：两个优化请求都失败
   └─> Plan 被裁剪
```

#### 解决方案

```cpp
// 方案 1：放松 Worker 数量约束
BOOL CDistributionSpecWorkerRandom::FSatisfies(const CDistributionSpec *pds) const {
    if (EdtWorkerRandom == pds->Edt()) {
        const CDistributionSpecWorkerRandom *pdsWorkerRandom =
            CDistributionSpecWorkerRandom::PdsConvert(pds);

        // 改为：只要 worker 数量 >= 要求即可
        return (m_ulWorkers >= pdsWorkerRandom->m_ulWorkers &&  // ← 修改
                m_pdsSegmentBase->FSatisfies(pdsWorkerRandom->m_pdsSegmentBase));
    }
    return EdtAny == pds->Edt() || EdtNonSingleton == pds->Edt();
}

// 方案 2：动态调整 Worker 数量
// 在 ParallelTableScan 的 PdsRequired 中传递父节点的 worker 要求
```

### 案例 2：NO-MOTION 约束导致的裁剪

#### 背景

```sql
-- 复杂的 OR 条件，必须使用 NLJoin
SELECT * FROM r, s WHERE r.a < s.c+1 OR r.a > s.c;
```

#### 裁剪过程

```
1. Root 要求：
   ├─ Distribution: SINGLETON (master)
   ├─ Rewindability: NONE NO-MOTION  ← 关键约束
   └─ Order: <empty>

2. NLJoin 优化：
   ├─ 优化请求 0：
   │  ├─ Outer: ANY
   │  │   └─> ParallelTableScan → WORKER_RANDOM[2]
   │  │
   │  └─ Inner: REPLICATED
   │      ├─> 需要 Broadcast Motion 来转换分布
   │      │
   │      └─> 但是！Root 有 NO-MOTION 约束
   │          └─> 无法插入 Motion
   │              └─> 子节点优化失败
   │                  └─> 裁剪 ✗
   │
   └─ 优化请求 1：
       ├─ Outer: REPLICATED
       │   └─> 需要 Broadcast Motion
       │       └─> NO-MOTION 约束
       │           └─> 裁剪 ✗
       │
       └─ Inner: NON-SINGLETON
           └─> 类似问题

3. Join 推导分布：
   假设某个 Plan 成功了，推导出 WORKER_RANDOM[2]

   ├─ Root 要求: SINGLETON
   └─> WORKER_RANDOM[2].FSatisfies(SINGLETON)?
       └─> NO!  需要 Gather Motion
           └─> 但有 NO-MOTION 约束
               └─> IsValid() 返回 false
                   └─> 裁剪 ✗

4. 所有 Plan 都被裁剪
   └─> PocLookupBest 返回 nullptr
       └─> 触发 ExmiNoPlanFound
           └─> Fallback to PostgreSQL planner
```

#### 解决方案

```cpp
// 方案 1：识别并放松 NO-MOTION 约束
// 在某些情况下，如果无法找到 Plan，允许插入 Motion

// 方案 2：改进 ParallelTableScan 的选择
// 如果顶层有 SINGLETON 要求且有 NO-MOTION 约束
// 不生成 ParallelTableScan，直接使用普通 TableScan

// 方案 3：增强 NLJoin 的分布处理
// 检测到 NO-MOTION 约束时，不生成需要 Motion 的优化请求
```

### 案例 3：代价边界裁剪示例

#### 背景

```sql
-- 多个 Join 的查询
SELECT * FROM r, s, t
WHERE r.a = s.c AND s.d = t.x;
```

#### 裁剪过程

```
当前最优 Plan：
  HashJoin (r ⋈ s ⋈ t)
  代价: 1000

尝试新的 Plan：
  NLJoin (r ⋈ (s ⋈ t))

  1. 优化外表 (r)：
     ├─ ParallelTableScan(r)
     └─ 代价: 100

  2. 计算部分 Plan 的代价下界：
     ├─ NLJoin overhead: 50
     ├─ Outer: 100
     ├─ 部分代价: 50 + 100 = 150
     └─ Lower Bound = 150

  3. 开始优化内表 (s ⋈ t)：
     ├─ 探索 HashJoin(s, t)：
     │   ├─ s: 400
     │   ├─ t: 600
     │   ├─ Join: 200
     │   └─ 内表代价: 1200
     │
     ├─ 计算总代价：
     │   ├─ Lower Bound + Inner = 150 + 1200 = 1350
     │   └─> 1350 > 1000 (当前最优)
     │       └─> 提前裁剪！ ✗
     │
     └─ 不再探索 NLJoin(s, t) 或其他内表选项
         └─> 节省大量计算时间

  4. 创建 Pruned CCostContext：
     └─> 标记为已裁剪，代价 = Lower Bound
```

#### 效果

```
传统方法（无裁剪）：
  └─> 需要完整优化所有内表选项
      └─> 时间复杂度：O(n^3)

代价边界裁剪：
  └─> 一旦发现 Lower Bound 过高，立即停止
      └─> 时间复杂度：O(n) 或 O(n log n)

实际加速：
  └─> 对于复杂查询，加速可达 10x - 100x
```

---

## 调试和优化建议

### 1. 诊断裁剪问题

#### 1.1 启用 ORCA 日志

```sql
-- 启用详细的优化日志
SET optimizer_trace_fallback = on;
SET client_min_messages = log;

-- 查看 MEMO 结构
SET optimizer_print_memo_after_optimization = on;

-- 查看属性推导
SET optimizer_print_plan = on;
```

#### 1.2 分析 MEMO 日志

```
关键信息：
1. "Grp OptCtxts:" 后面是否有 "Best Expr:"
   └─> 如果为空，说明没有找到满足约束的 Plan

2. "Cost Ctxts:" 显示代价上下文
   └─> 如果为空或很少，说明大量 Plan 被裁剪

3. 查找 "req dist:", "req rewind:" 等
   └─> 确认 Required Properties

4. 查找推导的属性
   └─> 确认 Derived Properties 是否满足要求
```

#### 1.3 使用 GDB 调试

```bash
# 在关键函数设置断点
(gdb) b CGroup::PocLookupBest
(gdb) b CCostContext::IsValid
(gdb) b CGroupExpression::FValidContext
(gdb) b CEnfdDistribution::FCompatible

# 运行查询
(gdb) r

# 查看变量
(gdb) p *prpp  # Required Properties
(gdb) p *pds   # Distribution Spec
(gdb) p m_ulWorkers  # Worker 数量
```

### 2. 避免过度裁剪

#### 2.1 放松约束

```sql
-- 禁用并行执行（避免 Worker 数量冲突）
SET max_parallel_workers_per_gather = 0;

-- 允许插入 Motion 节点
SET optimizer_enable_motion_broadcast = on;
SET optimizer_enable_motion_gather = on;

-- 放松分布要求
-- （在代码层面修改 EdmExact → EdmSatisfy）
```

#### 2.2 调整优化器参数

```sql
-- 增加优化时间限制
SET optimizer_search_strategy_path = 'exhaust';

-- 启用更多 enforcer
SET optimizer_force_multistage_agg = on;
```

#### 2.3 改写查询

```sql
-- 原查询：复杂 OR 条件（只能用 NLJoin）
SELECT * FROM r, s WHERE r.a < s.c OR r.a > s.c;

-- 改写：拆分为 UNION
SELECT * FROM r, s WHERE r.a < s.c
UNION ALL
SELECT * FROM r, s WHERE r.a > s.c AND r.a >= s.c;  -- 避免重复
```

### 3. 性能优化建议

#### 3.1 合理使用并行

```sql
-- 对于小表，不使用并行扫描
CREATE TABLE small_table (...);
ALTER TABLE small_table SET (parallel_workers = 0);

-- 对于大表，显式设置 worker 数量
CREATE TABLE large_table (...);
ALTER TABLE large_table SET (parallel_workers = 4);
```

#### 3.2 索引优化

```sql
-- 使用 Index NLJoin 代替 Parallel TableScan
CREATE INDEX idx_s_c ON s(c);

-- ORCA 可能选择 IndexNLJoin，避免 Motion
SELECT * FROM r, s WHERE r.a = s.c;
```

#### 3.3 统计信息

```sql
-- 确保统计信息准确
ANALYZE r;
ANALYZE s;

-- 增加统计信息目标
ALTER TABLE r ALTER COLUMN a SET STATISTICS 1000;
```

### 4. Trace Flags 参考

```cpp
// 禁用特定 enforcer（用于调试）
EopttraceDisableMotions                // 禁用所有 Motion
EopttraceDisableMotionBroadcast       // 禁用 Broadcast Motion
EopttraceDisableMotionGather          // 禁用 Gather Motion
EopttraceDisableMotionHashDistribute  // 禁用 Hash Redistribute
EopttraceDisableMotionRandom          // 禁用 Random Motion
EopttraceDisableSort                  // 禁用 Sort

// 启用额外的验证（用于开发）
EopttraceMotionHazardHandling         // 启用 Motion Hazard 处理

// 调试输出
EopttracePrintQuery                   // 打印查询
EopttracePrintPlan                    // 打印最终 Plan
EopttracePrintMemoAfterOptimization   // 打印优化后的 MEMO
```

### 5. 常见问题和解决方案

#### 问题 1：所有 Plan 都被裁剪

**症状**：
```
ERROR: Falling back to Postgres-based planner because no plan has been
       computed for required properties in GPORCA
```

**诊断**：
1. 查看 MEMO 日志，确认哪个 Group 的 "Best Expr:" 为空
2. 查看 Required Properties，特别是 distribution 和 rewindability
3. 检查是否有 Motion 节点被禁用

**解决**：
- 检查是否有不合理的约束（如 NO-MOTION）
- 尝试禁用并行执行
- 简化查询或改写

#### 问题 2：Worker 数量冲突

**症状**：
```
-- MEMO 显示多个 WORKER_RANDOM 但 worker 数量不同
Group 0: WORKER_RANDOM[workers=2]
Group 1: WORKER_RANDOM[workers=4]
```

**诊断**：
1. 确认两个表的 `parallel_workers` 设置
2. 查看 ParallelTableScan 的生成逻辑

**解决**：
```sql
-- 统一 worker 数量
ALTER TABLE r SET (parallel_workers = 2);
ALTER TABLE s SET (parallel_workers = 2);
```

#### 问题 3：代价计算异常

**症状**：
```
-- 明明有更好的 Plan，但被裁剪了
```

**诊断**：
1. 检查统计信息是否准确
2. 查看 Cost Model 参数
3. 验证代价计算逻辑

**解决**：
```sql
-- 更新统计信息
ANALYZE table_name;

-- 调整代价参数
SET optimizer_segments = 8;
SET optimizer_nestloop_factor = 1.0;
```

---

## 总结

ORCA 的 Plan 裁剪机制是一个**多层次、多维度**的复杂系统：

### 核心要点

1. **三层裁剪**：
   - 上下文查找裁剪（最早）
   - 属性兼容性裁剪（中期）
   - 代价边界裁剪（最晚）

2. **五个阶段**：
   - Context Lookup
   - Child Optimization Failure
   - Property Compatibility
   - Derived Property Validation
   - Cost-Based Pruning

3. **关键属性**：
   - Distribution：最复杂，涉及 Worker 数量、分布类型
   - Rewindability：Motion Hazard 是关键
   - Order：影响 Join 算法选择
   - Partition Propagation：影响 DPE 优化

### 设计哲学

- **早期失败优于晚期失败**：尽早发现无效 Plan
- **属性驱动裁剪**：通过属性不兼容来裁剪，而不是穷举
- **代价辅助裁剪**：在属性满足的前提下，用代价进一步筛选

### 调试建议

1. 启用详细日志，查看 MEMO 结构
2. 关注 "Best Expr:" 为空的 Group
3. 检查 Required vs Derived Properties 的匹配
4. 使用 GDB 在关键函数设置断点

### 优化方向

1. 放松 Worker 数量的硬约束
2. 改进 NO-MOTION 约束的处理
3. 增强代价估算的准确性
4. 提供更好的错误诊断信息

---

## 参考资料

- [ORCA Parallel Plan Implementation](orca-parallel-plan-implementation.md)
- [ORCA Distribution Spec Analysis](gporca-distribution-mismatch-motion-example.md)
- [ORCA Worker Random Distribution Issue](orca-worker-random-distribution-compatibility-issue.md)
- [Cloudberry Parallel Execution Analysis](cloudberry-parallel-execution-analysis.md)

---

**文档版本**: 1.0
**最后更新**: 2025-09-30
**作者**: Cloudberry ORCA Team
