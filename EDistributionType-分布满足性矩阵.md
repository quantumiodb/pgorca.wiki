
## 分布满足性矩阵

下表展示了各种**派生分布**(实际数据分布)是否能满足**要求分布**(需求)。行表示派生分布(数据现在的分布方式)，列表示要求分布(操作符需要的分布方式)。

**符号说明**:
- ✅ **总是满足** - 派生分布总是满足要求
- ⚠️ **条件满足** - 在特定条件下满足
- ❌ **不满足** - 派生分布不满足要求
- ➖ **N/A** - 不适用(仅要求类型不能被派生)

### 主要满足性矩阵

| 派生分布 ↓ \ 要求分布 → | Hashed | Singleton | StrictSingleton | Random | WorkerRandom | Replicated | Any | NonSingleton | NonReplicated |
|:----------------------|:------:|:---------:|:---------------:|:------:|:------------:|:----------:|:---:|:------------:|:-------------:|
| **Hashed** | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Singleton** | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **StrictSingleton** | ❌ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **Random** | ❌ | ❌ | ❌ | ⚠️ | ❌ | ❌ | ✅ | ✅ | ✅ |
| **WorkerRandom** | ❌ | ❌ | ❌ | ⚠️ | ⚠️ | ❌ | ✅ | ✅ | ✅ |
| **StrictReplicated** | ❌ | ⚠️ | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ | ❌ |
| **TaintedReplicated** | ❌ | ⚠️ | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ | ❌ |
| **Universal** | ❌ | ✅ | ❌ | ⚠️ | ❌ | ✅ | ✅ | ❌ | ✅ |
| **Any** | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **NonSingleton** | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **NonReplicated** | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |

## 条件满足详解

### Hashed → Hashed ⚠️
- **满足条件**: 哈希键必须相同或等价
- **示例**: `Hash(id)` 满足 `Hash(id)`，但不满足 `Hash(name)`
- **检查逻辑**: 比较哈希表达式和列引用
- **代码位置**: `CDistributionSpecHashed::FSatisfies()`

```cpp
// 伪代码
if (要求.Edt() == EdtHashed) {
    return 当前哈希键 == 要求哈希键;
}
```

---

### Singleton → Hashed ⚠️
- **满足条件**: Hashed 规范允许被 singleton 满足
- **原因**: Singleton 上所有数据哈希值相同(都在一个节点)
- **使用场景**: 罕见，特定优化器策略
- **代码位置**: [CDistributionSpecSingleton.cpp:81-86](../src/backend/gporca/libgpopt/src/base/CDistributionSpecSingleton.cpp#L81)

```cpp
if (EdtHashed == pds->Edt() &&
    CDistributionSpecHashed::PdsConvert(pds)->FSatisfiedBySingleton()) {
    return true;
}
```

---

### Singleton → Singleton ⚠️
- **满足条件**: 两者的 `Est`(执行段类型)必须相同
- **`Est` 类型**:
  - `EstMaster`: 在 master 节点执行
  - `EstSegment`: 在特定 segment 节点执行
- **示例**:
  - `Singleton(Master)` 满足 `Singleton(Master)` ✅
  - `Singleton(Master)` **不**满足 `Singleton(Segment)` ❌
  - `Singleton(Segment)` **不**满足 `Singleton(Master)` ❌

```cpp
return (EdtSingleton == pds->Edt() &&
        m_est == ((CDistributionSpecSingleton *) pds)->Est());
```

---

### StrictSingleton → Singleton ⚠️
- **满足条件**: `Est` 必须相同
- **更严格**: StrictSingleton 只与其他 singleton 类型兼容
- **代码位置**: [CDistributionSpecStrictSingleton.cpp:62-64](../src/backend/gporca/libgpopt/src/base/CDistributionSpecStrictSingleton.cpp#L62)

```cpp
return ((EdtSingleton == pdss->Edt() || EdtStrictSingleton == pdss->Edt()) &&
        m_est == static_cast<const CDistributionSpecSingleton *>(pdss)->Est());
```

---

### StrictSingleton → StrictSingleton ⚠️
- **满足条件**: `Est` 必须相同
- **严格性**: 比 Singleton 更严格的兼容性规则
- **用途**: 防止不正确的分布式执行

---

### Random → Random ⚠️
- **满足条件**: 重复敏感性兼容
- **满足规则**:

| 派生 Random | 要求 Random | 是否满足? | 原因 |
|-----------|-----------|---------|------|
| `duplicate_sensitive=true` | `duplicate_sensitive=true` | ✅ 是 | 精确匹配 |
| `duplicate_sensitive=true` | `duplicate_sensitive=false` | ✅ 是 | **强保证满足弱保证** |
| `duplicate_sensitive=false` | `duplicate_sensitive=true` | ❌ 否 | **弱保证无法满足强保证** |
| `duplicate_sensitive=false` | `duplicate_sensitive=false` | ✅ 是 | 精确匹配 |

- **代码位置**: [CDistributionSpecRandom.cpp:121-129](../src/backend/gporca/libgpopt/src/base/CDistributionSpecRandom.cpp#L121)

```cpp
if (EdtRandom == pds->Edt()) {
    const CDistributionSpecRandom *pdsRandom = CDistributionSpecRandom::PdsConvert(pds);

    // 我重复敏感 OR 要求不重复敏感
    if (IsDuplicateSensitive() || !pdsRandom->IsDuplicateSensitive()) {
        return true;
    }
}
```

**关键理解**:
- `duplicate_sensitive=true`: 保证每行只出现一次(强保证)
- `duplicate_sensitive=false`: 可能有重复行(弱保证)
- 强保证可以用在需要弱保证的地方，反之不行

---

### StrictReplicated → Singleton ⚠️
- **满足条件**: Singleton 必须是 `EstSegment` (不是 master)
- **原因**: Replicated 数据在所有 segment 上，可以满足任意 segment 的 singleton 要求
- **为什么不满足 Master**: 可能导致重复数据问题
- **代码**: 检查 `Est == EstSegment`

```cpp
// Replicated 满足 segment-only singleton
if (EdtSingleton == pdss->Edt()) {
    return CDistributionSpecSingleton::PdssConvert(pdss)->Est() ==
           CDistributionSpecSingleton::EstSegment;
}
```

---

### StrictReplicated → NonSingleton ⚠️
- **满足条件**: `NonSingleton` 允许复制分布 (`FAllowReplicated()`)
- **默认行为**: 通常允许
- **特殊情况**: 某些操作可能需要非复制的非单节点分布
- **代码位置**: [CDistributionSpecReplicated.cpp:85-91](../src/backend/gporca/libgpopt/src/base/CDistributionSpecReplicated.cpp#L85)

```cpp
if (EdtNonSingleton == pdss->Edt()) {
    return CDistributionSpecNonSingleton::PdsConvert(pdss)->FAllowReplicated();
}
```

---

### TaintedReplicated → Singleton ⚠️
- **满足条件**: Singleton 必须是 `EstSegment`
- **原因**: 同 StrictReplicated
- **污染意味**: 虽然被污染，但仍然在所有 segment 上有数据
- **代码位置**: [CDistributionSpecReplicated.cpp:70-74](../src/backend/gporca/libgpopt/src/base/CDistributionSpecReplicated.cpp#L70)

```cpp
case CDistributionSpec::EdtSingleton:
    return CDistributionSpecSingleton::PdssConvert(pdss)->Est() ==
           CDistributionSpecSingleton::EstSegment;
```

---

### TaintedReplicated → NonSingleton ⚠️
- **满足条件**: `NonSingleton.FAllowReplicated() == true`
- **行为**: 同 StrictReplicated
- **代码位置**: [CDistributionSpecReplicated.cpp:65-69](../src/backend/gporca/libgpopt/src/base/CDistributionSpecReplicated.cpp#L65)

```cpp
case CDistributionSpec::EdtNonSingleton:
    return CDistributionSpecNonSingleton::PdsConvert(pdss)->FAllowReplicated();
```

---

### Universal → Random ⚠️
- **通常不满足**
- **特例**: 如果 `Random` 不要求重复敏感，Universal 可能满足
- **原因**: Universal 数据在所有地方，类似复制，不符合随机分区语义
- **代码位置**: [CDistributionSpecUniversal.cpp:28-33](../src/backend/gporca/libgpopt/src/base/CDistributionSpecUniversal.cpp#L28)

```cpp
if (CDistributionSpec::EdtRandom == pds->Edt() &&
    (CDistributionSpecRandom::PdsConvert(pds))->IsDuplicateSensitive()) {
    return false;  // Universal 不满足重复敏感的 Random
}
```

---

### WorkerRandom → Random ⚠️
- **满足条件**: 基础 segment 分布必须满足要求，且重复敏感性兼容
- **原因**: Worker 级别的随机分布仍然是随机的，只是在节点内进一步分区
- **检查逻辑**:
  1. 基础分布 (`m_pdsSegmentBase`) 必须满足 Random 要求
  2. 重复敏感性规则同 Random → Random
- **代码位置**: [CDistributionSpecWorkerRandom.cpp:151-160](../src/backend/gporca/libgpopt/src/base/CDistributionSpecWorkerRandom.cpp#L151)

```cpp
if (EdtRandom == pds->Edt()) {
    const CDistributionSpecRandom *pdsRandom = CDistributionSpecRandom::PdsConvert(pds);

    // Worker 级别可以满足 segment 级别要求，如果基础 segment 分布满足它
    return (nullptr != m_pdsSegmentBase &&
            m_pdsSegmentBase->FSatisfies(pds) &&
            (IsDuplicateSensitive() || !pdsRandom->IsDuplicateSensitive()));
}
```

---

### WorkerRandom → WorkerRandom ⚠️
- **满足条件**: Worker 数量必须相同，基础分布兼容，重复敏感性兼容
- **检查逻辑**:
  1. `m_ulWorkers` 必须相等
  2. 基础 segment 分布必须兼容
  3. 重复敏感性规则同 Random
- **代码位置**: [CDistributionSpecWorkerRandom.cpp:139-150](../src/backend/gporca/libgpopt/src/base/CDistributionSpecWorkerRandom.cpp#L139)

```cpp
if (EdtWorkerRandom == pds->Edt()) {
    const CDistributionSpecWorkerRandom *pdsWorkerRandom =
        CDistributionSpecWorkerRandom::PdsConvert(pds);

    // Worker 级别满足另一个 worker 级别需要相同 worker 数量且基础 segment 分布兼容
    return (m_ulWorkers == pdsWorkerRandom->m_ulWorkers &&
            (nullptr == m_pdsSegmentBase || nullptr == pdsWorkerRandom->m_pdsSegmentBase ||
             m_pdsSegmentBase->FSatisfies(pdsWorkerRandom->m_pdsSegmentBase)) &&
            (IsDuplicateSensitive() || !pdsWorkerRandom->IsDuplicateSensitive()));
}
```

---

## 特殊分布类型的满足性

### EdtWorkerRandom (Worker 随机分布)

**概念**: 在每个 segment 内，数据在并行 worker 之间随机分布。这是**两级并行性**:
1. **Segment 级别**: 数据跨 segment 分布(基础分布)
2. **Worker 级别**: 每个 segment 内数据跨 worker 分布

**关键属性**:
- `m_ulWorkers`: Worker 数量
- `m_pdsSegmentBase`: 基础 segment 级别分布(通常是 Random 或 Hashed)
- `m_is_duplicate_sensitive`: 继承自 `CDistributionSpecRandom`

**满足性规则**:

| 要求分布 | 是否满足? | 条件 |
|---------|---------|------|
| `EdtWorkerRandom` | ⚠️ 条件满足 | Worker 数量相同 + 基础分布兼容 + 重复敏感性兼容 |
| `EdtRandom` | ⚠️ 条件满足 | 基础分布满足 Random + 重复敏感性兼容 |
| `EdtAny` | ✅ 总是满足 | 接受任何分布 |
| `EdtNonSingleton` | ✅ 总是满足 | WorkerRandom 是分区的 |
| `EdtNonReplicated` | ✅ 总是满足 | WorkerRandom 不是复制的 |
| 其他 | ❌ 不满足 | Hashed, Singleton, Replicated 等 |

**代码逻辑** ([CDistributionSpecWorkerRandom.cpp:131-165](../src/backend/gporca/libgpopt/src/base/CDistributionSpecWorkerRandom.cpp#L131)):
```cpp
BOOL CDistributionSpecWorkerRandom::FSatisfies(const CDistributionSpec *pds) const {
    if (Matches(pds)) {
        return true;  // 精确匹配
    }

    if (EdtWorkerRandom == pds->Edt()) {
        // Worker → Worker: 检查 worker 数量和基础分布
        const CDistributionSpecWorkerRandom *pdsWorkerRandom =
            CDistributionSpecWorkerRandom::PdsConvert(pds);

        return (m_ulWorkers == pdsWorkerRandom->m_ulWorkers &&
                (nullptr == m_pdsSegmentBase || nullptr == pdsWorkerRandom->m_pdsSegmentBase ||
                 m_pdsSegmentBase->FSatisfies(pdsWorkerRandom->m_pdsSegmentBase)) &&
                (IsDuplicateSensitive() || !pdsWorkerRandom->IsDuplicateSensitive()));
    }
    else if (EdtRandom == pds->Edt()) {
        // Worker → Random: 基础分布必须满足
        const CDistributionSpecRandom *pdsRandom = CDistributionSpecRandom::PdsConvert(pds);

        return (nullptr != m_pdsSegmentBase &&
                m_pdsSegmentBase->FSatisfies(pds) &&
                (IsDuplicateSensitive() || !pdsRandom->IsDuplicateSensitive()));
    }

    // 标准满足性逻辑
    return EdtAny == pds->Edt() || EdtNonSingleton == pds->Edt() ||
           EdtNonReplicated == pds->Edt();
}
```

**使用场景**:
```sql
-- PostgreSQL 并行查询示例
SET max_parallel_workers_per_gather = 4;

SELECT COUNT(*) FROM large_table;

-- 执行计划可能包含:
-- Finalize Aggregate
--   -> Gather
--      -> Partial Aggregate
--         -> Parallel Seq Scan  (WorkerRandom 分布)
--            Workers: 4 per segment
```

**两级并行性示例**:
```
数据总量: 1TB
Segments: 8 个
Workers per segment: 4 个
Total parallelism: 8 × 4 = 32 路并行

数据流:
1TB 数据
  ├─ Segment 0: 125GB (基础分布: Random/Hashed)
  │   ├─ Worker 0: ~31GB (WorkerRandom)
  │   ├─ Worker 1: ~31GB
  │   ├─ Worker 2: ~31GB
  │   └─ Worker 3: ~31GB
  ├─ Segment 1: 125GB
  │   └─ 4 Workers...
  └─ ...
```

**与 Random 的区别**:

| 特性 | EdtRandom | EdtWorkerRandom |
|-----|-----------|-----------------|
| **分布级别** | Segment 级别 | Segment + Worker 两级 |
| **并行度** | Segment 数量 | Segment × Worker 数量 |
| **使用场景** | 跨节点分布 | 节点内并行查询 |
| **基础分布** | 无 | 有 `m_pdsSegmentBase` |
| **Worker 数量** | 无 | 有 `m_ulWorkers` |

---

### EdtUniversal (通用分布)

**总是满足的要求**:
- ✅ `EdtSingleton` - 数据在所有地方，可以作为任意节点的 singleton
- ✅ `EdtReplicated` - 满足一般复制要求
- ✅ `EdtStrictReplicated` - 匹配严格复制
- ✅ `EdtAny` - 接受任何分布
- ✅ `EdtNonReplicated` - 虽然看似矛盾，但 Universal 不是"复制"的

**不满足的要求**:
- ❌ `EdtHashed` - Universal 不是分区的
- ❌ `EdtRandom(duplicate_sensitive=true)` - 会导致重复
- ❌ `EdtNonSingleton` - Universal 可以被视为 singleton
- ❌ `EdtStrictSingleton` - Universal 不是严格单节点

**代码逻辑** ([CDistributionSpecUniversal.cpp](../src/backend/gporca/libgpopt/src/base/CDistributionSpecUniversal.cpp)):
```cpp
BOOL CDistributionSpecUniversal::FSatisfies(const CDistributionSpec *pds) const {
    // 拒绝重复敏感的 Random
    if (CDistributionSpec::EdtRandom == pds->Edt() &&
        (CDistributionSpecRandom::PdsConvert(pds))->IsDuplicateSensitive()) {
        return false;
    }

    // 拒绝 NonSingleton
    if (CDistributionSpec::EdtNonSingleton == pds->Edt()) {
        return false;
    }

    // 满足其他所有要求
    return true;
}
```

---

### EdtAny (任意分布)

- **类型**: **仅要求** (不能被派生)
- **作用**: 表示"接受任何分布"
- **满足性**: 所有派生分布都满足 `EdtAny` 要求
- **使用场景**: 操作符不关心数据分布时
- **特殊性**: `FSatisfies()` 不会被调用，因为它不能被派生

**示例**:
```cpp
// 某个操作符不关心分布
CDistributionSpec *PdsRequired() {
    return GPOS_NEW(mp) CDistributionSpecAny(this->Eopid());
}

// 任何派生分布都满足 Any
// Hash -> Any ✅
// Random -> Any ✅
// Singleton -> Any ✅
// 等等...
```

---

### EdtNonSingleton (非单节点)

- **类型**: **仅要求** (不能被派生)
- **作用**: 拒绝单节点分布，强制并行执行
- **满足性**: `EdtNonSingleton` 不会被派生，所以没有派生侧满足性

**被以下分布满足**:
- ✅ `EdtHashed` - 跨节点分区
- ✅ `EdtRandom` - 跨节点分区
- ⚠️ `EdtReplicated` - 如果 `FAllowReplicated() == true`
- ⚠️ `EdtStrictReplicated` - 如果允许
- ⚠️ `EdtTaintedReplicated` - 如果允许
- ❌ `EdtSingleton` - 违反要求
- ❌ `EdtStrictSingleton` - 违反要求
- ❌ `EdtUniversal` - 可被视为单节点

**用途示例**:
```cpp
// 强制并行执行序列操作
if (需要并行执行) {
    return GPOS_NEW(mp) CDistributionSpecNonSingleton();
}
```

---

### EdtNonReplicated (非复制)

- **类型**: **仅要求** (不能被派生)
- **作用**: 拒绝复制分布，确保数据唯一性
- **满足性**: 不能被派生

**被以下分布满足**:
- ✅ `EdtHashed` - 分区，非复制
- ✅ `EdtRandom` - 分区，非复制
- ✅ `EdtSingleton` - 单节点，非复制
- ✅ `EdtStrictSingleton` - 单节点，非复制
- ✅ `EdtUniversal` - 虽然"到处都有"，但不是复制的
- ❌ `EdtReplicated` - 违反要求
- ❌ `EdtStrictReplicated` - 违反要求
- ❌ `EdtTaintedReplicated` - 违反要求

**用途**: 确保每行数据只出现一次，防止重复导致的聚合错误

---

## 实际应用场景

### 场景 1: Hash Join 优化

```sql
SELECT * FROM t1 JOIN t2 ON t1.id = t2.id;
```

| t1 派生分布 | t2 派生分布 | Join 要求分布 | t1 是否满足? | t2 是否满足? | 结果 |
|-----------|-----------|------------|-----------|-----------|------|
| Hash(id) | Hash(id) | Hash(id) | ✅ 是 | ✅ 是 | 本地化 join，无 Motion |
| Hash(id) | Hash(name) | Hash(id) | ✅ 是 | ❌ 否 | t2 需要 Redistribute Motion on id |
| Random | Hash(id) | Hash(id) | ❌ 否 | ✅ 是 | t1 需要 Redistribute Motion on id |
| Hash(id) | Random | Hash(id) | ✅ 是 | ❌ 否 | t2 需要 Redistribute Motion on id |
| Random | Random | Hash(id) | ❌ 否 | ❌ 否 | 两者都需要 Redistribute Motion |

**优化器决策**:
1. 检查两表派生分布
2. 确定 join 需要的分布(通常是其中一个表的哈希键)
3. 对不满足的表插入 Redistribute Motion

---

### 场景 2: 广播 Join

```sql
SELECT * FROM large_table JOIN small_dim ON large_table.key = small_dim.key;
```

| 小表分布 | 大表分布 | 小表要求 | 大表要求 | 是否满足? | Motion |
|---------|---------|---------|---------|---------|--------|
| StrictReplicated | Hash(key) | Any | Any | ✅ 都满足 | 无 Motion，本地 join |
| Hash(id) | Hash(key) | StrictReplicated | Any | 小表 ❌ | 小表 Broadcast Motion |
| Singleton | Hash(key) | StrictReplicated | Any | 小表 ❌ | 小表 Broadcast Motion |

**优化策略**:
- 小表(<10K 行): 广播到所有节点 → `StrictReplicated`
- 大表: 保持分区 → `Hash` 或其他分区方式
- 好处: 避免大表的 Redistribute Motion

---

### 场景 3: 全局聚合

```sql
SELECT COUNT(*) FROM large_table;
```

**两阶段聚合**:

| 阶段 | 输入分布 | 要求分布 | 是否满足? | Motion | 说明 |
|-----|---------|---------|---------|--------|------|
| 1. 部分聚合 | Hash(id) | Any | ✅ 是 | 无 | 各节点并行计算部分结果 |
| 2. 最终聚合 | Hash(结果) | Singleton(Master) | ❌ 否 | Gather Motion | 收集到 master 计算最终结果 |

**执行计划**:
```
Finalize Aggregate  (在 Master 上)
  ->  Gather Motion
      ->  Partial Aggregate  (在各 Segment 上)
          ->  Seq Scan on large_table  (Hash 分布)
```

---

### 场景 4: DML 插入常量

```sql
INSERT INTO random_table VALUES (1), (2), (3);
```

| 常量派生分布 | 表要求分布 | 是否满足? | 处理方式 |
|------------|----------|---------|---------|
| Universal | Random(duplicate_sensitive=true) | ❌ 否 | Motion + 哈希过滤去重 |
| Universal | Hash(id) | ❌ 否 | Redistribute Motion + 哈希 |
| Universal | Singleton | ✅ 是 | 无 Motion，直接插入 |

**重复敏感性的重要性**:
```
常量 (1), (2), (3) → Universal (所有节点都有)
              ↓
       Random Motion (duplicate_sensitive=true)
              ↓
     每个常量只去一个节点 → 无重复
              ↓
        插入到 random_table
```

如果不重复敏感:
```
Universal → 每个节点都有 (1), (2), (3)
         → 所有节点都插入
         → 产生重复数据! ❌
```

---

### 场景 5: 窗口函数

```sql
SELECT *, ROW_NUMBER() OVER (PARTITION BY dept) FROM employees;
```

| 输入分布 | 窗口要求分布 | 是否满足? | Motion | 说明 |
|---------|------------|---------|--------|------|
| Hash(dept) | Hash(dept) | ✅ 是 | 无 | 分区本地计算 ROW_NUMBER |
| Random | Hash(dept) | ❌ 否 | Redistribute Motion on dept | 需要按 dept 重分布 |
| Singleton(Master) | Singleton | ✅ 是 | 无 | 在 master 上计算 |
| Hash(id) | Hash(dept) | ❌ 否 | Redistribute Motion on dept | 哈希键不匹配 |

**关键点**: 窗口函数的 PARTITION BY 决定了所需的分布

---


## 满足性检查流程

### 优化器工作流程

```
1. 获取子节点派生分布
   ↓
2. 确定父节点要求分布
   ↓
3. 调用 derived->FSatisfies(required)
   ↓
4. 判断结果
   ├─ true → 传递派生分布，无 Motion
   └─ false → 调用 required->AppendEnforcers()
              插入 Motion 节点
```

### 代码示例

```cpp
// 典型的分布检查代码
CDistributionSpec *pdsDerived =
    CDrvdPropPlan::Pdpplan(exprhdl.Pdp(0))->Pds();  // 从子节点获取

CDistributionSpec *pdsRequired =
    prpp->Ped()->PdsRequired();  // 从父节点获取

if (pdsDerived->FSatisfies(pdsRequired)) {
    // 满足，无需 Motion
    return GPOS_NEW(mp) CEnfdDistribution(
        pdsDerived,
        CEnfdDistribution::EdmSatisfy  // 满足模式
    );
} else {
    // 不满足，需要插入 Motion
    return GPOS_NEW(mp) CEnfdDistribution(
        pdsRequired,
        CEnfdDistribution::EdmExact  // 精确强制执行模式
    );
}
```

### AppendEnforcers 调用

当不满足时，优化器会调用 `AppendEnforcers()` 创建 Motion 节点:

```cpp
// pdsRequired->AppendEnforcers() 内部逻辑
void CDistributionSpecHashed::AppendEnforcers(...) {
    // 创建 Redistribute Motion
    CExpression *pexprMotion = GPOS_NEW(mp) CExpression(
        mp,
        GPOS_NEW(mp) CPhysicalMotionHashDistribute(mp, this),  // Hash Motion
        pexpr  // 子节点表达式
    );
    pdrgpexpr->Append(pexprMotion);
}

void CDistributionSpecSingleton::AppendEnforcers(...) {
    // 创建 Gather Motion
    CExpression *pexprMotion = GPOS_NEW(mp) CExpression(
        mp,
        GPOS_NEW(mp) CPhysicalMotionGather(mp, m_est),  // Gather Motion
        pexpr
    );
    pdrgpexpr->Append(pexprMotion);
}
```

---

## 关键设计原则

### 1. 不对称性 (Asymmetry)

`A->FSatisfies(B)` **不**意味着 `B->FSatisfies(A)`

**示例**:
```
Universal -> FSatisfies(Singleton) = ✅ true
Singleton -> FSatisfies(Universal) = ❌ false

原因:
- Universal 数据在所有地方，可以满足 Singleton 要求(选一个节点即可)
- Singleton 数据只在一个节点，不能满足 Universal 要求(不是到处都有)
```

---

### 2. 非传递性 (Non-Transitivity)

`A->FSatisfies(B)` 且 `B->FSatisfies(C)` **不**意味着 `A->FSatisfies(C)`

**示例**:
```
设:
A = Hash(id)
B = Any (接受任何分布)
C = Singleton

检查:
Hash(id) -> FSatisfies(Any) = ✅ true
Any -> FSatisfies(Singleton) = N/A (Any 不能被派生)
Hash(id) -> FSatisfies(Singleton) = ❌ false

结论: 满足性不具有传递性
```

---

### 3. 强弱保证关系

更强的保证可以满足更弱的要求，反之不行。

**示例 1: Random 重复敏感性**
```
强保证: Random(duplicate_sensitive=true) - 保证无重复
弱保证: Random(duplicate_sensitive=false) - 可能有重复

Random(dup_sens=true) -> FSatisfies(Random(dup_sens=false)) = ✅ true
Random(dup_sens=false) -> FSatisfies(Random(dup_sens=true)) = ❌ false
```

**示例 2: Singleton 类型**
```
强约束: StrictSingleton - 严格单节点，只与 singleton 兼容
弱约束: Singleton - 单节点，但兼容性更灵活

StrictSingleton 更严格，但在满足性上更受限
```

---

### 4. 约束表达 (Constraint Expression)

仅要求类型表达**负约束**(what it's NOT)，而非正属性(what it IS)。

| 类型 | 约束表达 | 满足它的分布 | 不满足它的分布 |
|-----|---------|------------|--------------|
| `EdtNonSingleton` | "不是单节点" | Hash, Random, Replicated | Singleton, StrictSingleton, Universal |
| `EdtNonReplicated` | "不是复制" | Hash, Random, Singleton | Replicated, StrictReplicated, TaintedReplicated |
| `EdtAny` | "无要求" | 所有分布 | 无 |

**设计意图**:
- 正约束: 明确指定分布属性(如 `EdtHashed(id)`)
- 负约束: 排除某些分布(如 `EdtNonSingleton`)
- 这种设计允许优化器灵活选择满足约束的分布

---

## 总结

### 满足性矩阵核心规则

1. **仅要求类型**(Any, NonSingleton, NonReplicated)不出现在派生侧
2. **仅派生类型**(Universal, StrictSingleton, TaintedReplicated)不出现在要求侧
3. **Universal** 是最"宽容"的派生分布，满足大多数要求
4. **Any** 是最"宽容"的要求分布，被所有派生分布满足
5. **相同类型**的分布可能因参数不同而不满足(如 Hash 键不同，Est 不同)
6. **重复敏感性**遵循"强满足弱"原则
7. **Replicated** 只满足 segment singleton，不满足 master singleton

### 实践建议

1. **优化 Hash Join**: 确保 join 键匹配哈希分布键
2. **小表广播**: 对小表使用 `EdtStrictReplicated` 避免大表 Motion
3. **DML 操作**: 注意 `duplicate_sensitive` 标志防止重复插入
4. **窗口函数**: 确保 PARTITION BY 列与哈希分布键一致
5. **全局聚合**: 接受两阶段聚合(Partial + Gather + Finalize)的成本

---

**文档版本**: 1.0
**最后更新**: 2025-10-05
**作者**: 基于 Cloudberry GPORCA 源代码分析
