
## 概述

Apache Cloudberry ORCA 优化器使用4个核心接口来处理物理操作符的属性传播。这些接口确保子操作符满足父操作符的执行要求，同时维护查询执行的正确性。

## 核心接口

### 1. PdsRequired() - 分布规格要求

```cpp
virtual CDistributionSpec *PdsRequired(
    CMemoryPool *mp,
    CExpressionHandle &exprhdl,
    CDistributionSpec *pdsRequired,
    ULONG child_index,
    CDrvdPropArray *pdrgpdpCtxt,
    ULONG ulOptReq
) const = 0;
```

**用途**: 计算对第n个子节点的分布要求

**参数说明**:
- `pdsRequired`: 父操作符要求的分布规格
- `child_index`: 子节点索引 (0为左子树，1为右子树)
- `ulOptReq`: 优化请求索引

**特点**:
- 大多数操作符都实现此接口
- 用于确定子节点需要什么样的数据分布
- 返回具体的分布规格对象

**示例应用场景**:
- Hash Join需要两个子表在连接键上有相同的哈希分布
- Sort需要子表有特定的排序分布

### 2. Ped() - 分布执行策略

```cpp
virtual CEnfdDistribution *Ped(
    CMemoryPool *mp,
    CExpressionHandle &exprhdl,
    CReqdPropPlan *prppInput,
    ULONG child_index,
    CDrvdPropArray *pdrgpdpCtxt,
    ULONG ulOptReq
) = 0;
```

**用途**: 计算对第n个子节点的分布执行策略

**参数说明**:
- `prppInput`: 输入的计划属性要求
- 其他参数同PdsRequired()

**特点**:
- 返回`CEnfdDistribution`对象，包含分布规格和匹配策略
- 匹配策略包括`EdmExact`(精确匹配)和`EdmSatisfy`(满足即可)
- 更加灵活，可以指定如何处理分布不匹配的情况

**关键区别**:
- `PdsRequired()`返回具体要求，`Ped()`返回执行策略
- `Ped()`可以指定匹配的严格程度

### 3. PosRequired() - 排序规格要求

```cpp
virtual COrderSpec *PosRequired(
    CMemoryPool *mp,
    CExpressionHandle &exprhdl,
    COrderSpec *posRequired,
    ULONG child_index,
    CDrvdPropArray *pdrgpdpCtxt,
    ULONG ulOptReq
) const = 0;
```

**用途**: 计算对第n个子节点的排序要求

**参数说明**:
- `posRequired`: 父操作符要求的排序规格
- 其他参数类似于分布接口

**特点**:
- 用于处理需要特定排序的操作符
- 例如Merge Join需要两个输入都按连接键排序
- Sort操作符会传播具体的排序要求

### 4. PrsRequired() - 可重复扫描要求

```cpp
virtual CRewindabilitySpec *PrsRequired(
    CMemoryPool *mp,
    CExpressionHandle &exprhdl,
    CRewindabilitySpec *prsRequired,
    ULONG child_index,
    CDrvdPropArray *pdrgpdpCtxt,
    ULONG ulOptReq
) const = 0;
```

**用途**: 计算对第n个子节点的可重复扫描要求

**参数说明**:
- `prsRequired`: 父操作符要求的可重复扫描规格
- 其他参数保持一致

**特点**:
- 用于需要多次扫描同一数据集的操作符
- 例如Nested Loop Join可能需要内表支持重复扫描
- Merge Join内表需要支持标记-恢复(Mark-Restore)功能

## 接口调用关系

### 调用顺序
1. **PdsRequired/Ped**: 首先确定分布要求
2. **PosRequired**: 然后确定排序要求
3. **PrsRequired**: 最后确定可重复扫描要求

### 优化请求循环
每个接口都接收`ulOptReq`参数，ORCA通过循环调用不同的优化请求来探索多种执行策略：

```cpp
// 伪代码示例
for (ULONG ulOptReq = 0; ulOptReq < NumOptReqs(); ulOptReq++)
{
    CEnfdDistribution *ped = Ped(mp, exprhdl, prppInput,
                                child_index, pdrgpdpCtxt, ulOptReq);
    // 基于不同的优化请求生成不同的执行策略
}
```

## 特殊处理情况

### Full Join的特殊性

在`CPhysicalFullMergeJoin`和`CPhysicalFullHashJoin`中：

```cpp
// PdsRequired 抛出异常，不应被调用
CDistributionSpec *PdsRequired(...) const
{
    GPOS_RAISE(CException::ExmaInvalid, CException::ExmiInvalid,
               GPOS_WSZ_LIT("PdsRequired should not be called for Full Join"));
    return nullptr;
}

// 使用Ped()来处理分布要求
CEnfdDistribution *Ped(...)
{
    // 检查并拒绝并行分布
    if (CDistributionSpec::EdtWorkerRandom == pdsRequired->Edt())
    {
        return GPOS_NEW(mp) CEnfdDistribution(
            GPOS_NEW(mp) CDistributionSpecSingleton(),
            CEnfdDistribution::EdmExact);
    }
    // ... 其他逻辑
}
```

这种设计是因为Full Join的复杂性：
- 需要保留两个表的所有行
- NULL值处理复杂
- 并行执行可能导致"虚假NULL扩展行"问题

## 最佳实践

### 1. 接口实现原则
- **PdsRequired**: 实现简单明确的分布要求
- **Ped**: 处理复杂的分布策略和特殊情况
- **PosRequired**: 传播排序要求，考虑操作符的排序保持特性
- **PrsRequired**: 根据算法特点确定重复扫描需求

### 2. 性能优化考虑
- 优先使用本地分布，减少数据重分布
- 合理设置匹配策略(`EdmExact` vs `EdmSatisfy`)
- 考虑操作符的并行度和数据量

### 3. 错误处理
- 对于不支持的操作组合，应该抛出明确的异常
- 提供有意义的错误信息便于调试

## 相关文件

### 核心接口定义
- `src/backend/gporca/libgpopt/include/gpopt/operators/CPhysical.h` - 物理操作符基类

### 具体实现示例
- `src/backend/gporca/libgpopt/src/operators/CPhysicalHashJoin.cpp` - Hash Join实现
- `src/backend/gporca/libgpopt/src/operators/CPhysicalFullMergeJoin.cpp` - Full Merge Join实现
- `src/backend/gporca/libgpopt/src/operators/CPhysicalFullHashJoin.cpp` - Full Hash Join实现

### 属性规格类
- `src/backend/gporca/libgpopt/include/gpopt/base/CDistributionSpec.h` - 分布规格
- `src/backend/gporca/libgpopt/include/gpopt/base/COrderSpec.h` - 排序规格
- `src/backend/gporca/libgpopt/include/gpopt/base/CRewindabilitySpec.h` - 可重复扫描规格

## 总结

基于匈牙利命名法，前缀表示返回类型：

| 函数名         | 前缀解析                      | 含义说明                         | 返回类型            |
|----------------|-------------------------------|----------------------------------|---------------------|
| **PdsRequired()** | `P` = Pointer (指针)<br>`ds` = Distribution Spec (分布规格)<br>`Required` = 表示计算要求 | Pointer to Distribution Spec Required | `CDistributionSpec *` |
| **Ped()**        | `P` = Pointer (指针)<br>`ed` = Enforced Distribution (强制分布) | Pointer to Enforced distribution      | `CEnfdDistribution *` |
| **PosRequired()**| `P` = Pointer (指针)<br>`os` = Order Spec (排序规格)<br>`Required` = 表示计算要求 | Pointer to Order Spec Required        | `COrderSpec *`       |
| **PrsRequired()**| `P` = Pointer (指针)<br>`rs` = Rewindability Spec (可重复扫描规格)<br>`Required` = 表示计算要求 | Pointer to Rewindability Spec Required | `CRewindabilitySpec *` |