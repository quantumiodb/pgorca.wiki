
## 概述

`EPropEnforcingType` 是 ORCA 优化器中的一个枚举类型，用于定义**属性强制类型**。它决定了在给定的优化上下文中，是否需要为操作符添加强制器（enforcer）来满足特定的属性要求。

## 枚举定义

```cpp
enum EPropEnforcingType
{
    EpetRequired,      // 必需的
    EpetOptional,      // 可选的
    EpetProhibited,    // 禁止的
    EpetUnnecessary,   // 不必要的
    
    EpetSentinel       // 哨兵值
};
```

## 各枚举值详解

### 1. EpetRequired（必需的）

**含义**：操作符自身**无法**提供所需的属性，必须添加强制器。

**使用场景**：
- 表扫描（Table Scan）无法提供排序属性
- 随机分布的数据需要哈希分布
- 没有索引的表需要特定顺序

**示例**：
```cpp
// 表扫描需要排序时
if (需要排序 && 操作符是表扫描) {
    return CEnfdProp::EpetRequired;  // 必须添加 Sort 强制器
}
```

### 2. EpetOptional（可选的）

**含义**：操作符可以从其子节点请求所需属性并保持它们。

**特点**：
- 可以选择添加强制器
- 也可以将属性要求传递给子节点
- 优化器会根据成本选择最优方案

**示例**：
```cpp
// Filter 可以保持输入的排序
if (操作符是Filter && 需要排序) {
    return CEnfdProp::EpetOptional;  // 可以传递排序要求给子节点
}
```

### 3. EpetProhibited（禁止的）

**含义**：操作符**禁止**在其输出上强制执行所需的属性。

**重要性**：
- 具有"否决权"
- 一旦某个属性被标记为禁止，不会添加任何强制器
- 用于防止冲突或无效的属性组合

**示例**：
```cpp
// 已按列B排序的Sort操作符，禁止再按列A排序
if (已经按B排序 && 要求按A排序) {
    return CEnfdProp::EpetProhibited;  // 禁止添加新的排序
}
```

### 4. EpetUnnecessary（不必要的）

**含义**：操作符**已经建立了**所需的属性，不需要额外的强制器。

**场景**：
- 操作符自然产生所需属性
- 要求的属性规范为空
- 现有属性已满足需求

**示例**：
```cpp
// Sort(A)已经提供了按A的排序
if (已按A排序 && 要求按A排序) {
    return CEnfdProp::EpetUnnecessary;  // 不需要额外操作
}
```

## 辅助方法

### FEnforce（是否需要强制器）

```cpp
static BOOL FEnforce(EPropEnforcingType epet)
{
    return CEnfdProp::EpetOptional == epet ||
           CEnfdProp::EpetRequired == epet;
}
```

当属性类型为 `EpetOptional` 或 `EpetRequired` 时，返回 true，表示需要考虑添加强制器。

### FOptimize（是否需要优化）

```cpp
static BOOL FOptimize(EPropEnforcingType epet)
{
    return CEnfdProp::EpetOptional == epet ||
           CEnfdProp::EpetUnnecessary == epet;
}
```

当属性类型为 `EpetOptional` 或 `EpetUnnecessary` 时，返回 true，表示需要进行优化。

## 在优化器中的作用

### 1. 决策流程

```cpp
// CEngine::FCheckEnfdProps() 中的使用
CEnfdProp::EPropEnforcingType epetOrder = prpp->Peo()->Epet(...);
CEnfdProp::EPropEnforcingType epetDistribution = prpp->Ped()->Epet(...);

// 检查是否有任何属性被禁止
if (FProhibited(epetOrder, epetDistribution, ...)) {
    // 跳过添加强制器
    return;
}

// 检查是否可以优化
if (FOptimize(epetOrder, epetDistribution, ...)) {
    // 继续优化过程
}
```

### 2. 属性类型判断

每个物理操作符都实现了相应的方法来返回其属性强制类型：

```cpp
// 排序属性
virtual CEnfdProp::EPropEnforcingType EpetOrder(...) const;

// 分布属性
virtual CEnfdProp::EPropEnforcingType EpetDistribution(...) const;

// 重绕属性
virtual CEnfdProp::EPropEnforcingType EpetRewindability(...) const;

// 分区传播属性
virtual CEnfdProp::EPropEnforcingType EpetPartitionPropagation(...) const;
```

## 实际应用示例

### 表扫描的排序需求

```cpp
CEnfdProp::EPropEnforcingType
CPhysicalTableScan::EpetOrder(CExpressionHandle &, const CEnfdOrder *peo) const
{
    if (peo->PosRequired()->IsEmpty()) {
        return CEnfdProp::EpetUnnecessary;  // 无排序要求
    }
    return CEnfdProp::EpetRequired;  // 需要添加 Sort
}
```

### 索引扫描的排序优化

```cpp
CEnfdProp::EPropEnforcingType
CPhysicalIndexScan::EpetOrder(CExpressionHandle &, const CEnfdOrder *peo) const
{
    if (peo->FCompatible(m_pos)) {
        // 索引已经提供了所需的排序
        return CEnfdProp::EpetUnnecessary;
    }
    return CEnfdProp::EpetRequired;
}
```

### 处理 DISTINCT 聚合的分布问题

```cpp
CEnfdProp::EPropEnforcingType
CPhysicalAgg::EpetDistribution(CExpressionHandle &exprhdl, 
                              const CEnfdDistribution *ped) const
{
    // 如果有 DISTINCT 聚合且输入是 WorkerRandom 分布
    if (FHasDistinctAggregates(exprhdl) && 
        输入分布是WorkerRandom) {
        // 禁止这种组合，防止错误结果
        return CEnfdProp::EpetProhibited;
    }
    // ... 其他逻辑
}
```

## 总结

`EPropEnforcingType` 是 ORCA 优化器中的核心概念，它帮助优化器决定：
- 何时需要添加强制器（如 Sort、Motion）
- 何时可以利用现有属性
- 何时必须禁止某些操作组合

通过这种机制，ORCA 能够生成正确且高效的执行计划，同时避免无效或错误的操作组合。