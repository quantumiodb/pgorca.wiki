# 

## 概述

pg_hint_plan 是一个 PostgreSQL 扩展，允许用户通过 SQL 注释的方式提供查询优化提示（hints），强制优化器选择特定的执行计划。在 Cloudberry 中，ORCA 优化器通过 hook 机制集成了 pg_hint_plan 的支持。

**为什么需要 pg_hint_plan？**
- ORCA 的 hint 功能依赖于 pg_hint_plan 扩展
- 扩展未加载时，所有 hint 都会被忽略
- 用于控制连接顺序、扫描方式、连接类型等

## ORCA Hint 架构

### Hook 机制

ORCA 通过 `plan_hint_hook` 与 pg_hint_plan 扩展交互：

**关键代码位置**: `src/backend/gpopt/utils/COptTasks.cpp:630-634`

```cpp
if (plan_hint_hook != nullptr)
{
    // 调用 pg_hint_plan 的 hint 解析器
    hintstate = (HintState *) plan_hint_hook(query);
}

if (nullptr == hintstate)
{
    return nullptr;  // 没有 hints，跳过处理
}
```

**工作流程**:
1. 扩展加载时设置 `plan_hint_hook`
2. ORCA 检查 hook 是否为空
3. 如果为空，所有 hint 被忽略
4. 如果不为空，调用扩展解析 hint

### Hint 类型

ORCA 支持以下 4 种 hint 类型：

1. **Scan Hints** - 控制表扫描方式
   - SeqScan, NoSeqScan
   - IndexScan, NoIndexScan
   - IndexOnlyScan, NoIndexOnlyScan
   - BitmapScan, NoBitmapScan

2. **Row Hints** - 调整行数估计
   - Rows(表名 行数)

3. **Join Order Hints** - 控制连接顺序
   - Leading(表名列表)

4. **Join Type Hints** - 控制连接类型
   - NestLoop, NoNestLoop
   - HashJoin, NoHashJoin
   - MergeJoin, NoMergeJoin

### 预处理阶段

Join Order Hints 在预处理阶段应用：

**关键代码**: `src/backend/gporca/libgpopt/src/operators/CJoinOrderHintsPreprocessor.cpp`

**工作原理**:
1. 在 `CExpressionPreprocessor` 阶段处理
2. 将 NAry Join ��换为符合 hint 的 Binary Join 树
3. 递归地应用 hint 到子表达式
4. 未使用的子节点追加到新的 NAry Join

## 安装和配置

### 步骤 1: 检查扩展是否已编译

```bash
ls /home/jyang102/work/cloudberry/gpcontrib/pg_hint_plan/pg_hint_plan.so
```

如果文件存在，说明扩展已编译。

### 步骤 2: 使用 gpconfig 配置

```bash
# 设置 shared_preload_libraries
gpconfig -c shared_preload_libraries -v 'pg_hint_plan'
```

### 步骤 3: 重启集群

```bash
gpstop -ra
```

### 步骤 4: 验证扩展已加载

```bash
psql -c "SHOW shared_preload_libraries;"
```

应该显示:
```
 shared_preload_libraries
--------------------------
 pg_hint_plan
(1 row)
```

### 临时加载方式（仅当前会话）

如果不想重启集群，可以在每个会话中临时加载：

```sql
LOAD 'pg_hint_plan';
```

**注意**: 这种方式需要在每次连接时执行，不适合生产环境。

## Leading Hint 使用方法

### 语法格式

Leading hint 用于控制表的连接顺序，有两种格式：

#### 1. 有向格式（推荐）

使用括号明确指定连接树结构：

```sql
/*+ Leading((outer inner)) */
```

**示例**:
```sql
-- 指定 t1 作为外表，t2 作为内表
/*+ Leading((t1 t2)) */
SELECT * FROM t1 JOIN t2 ON t1.a = t2.a;

-- 复杂的多表连接
/*+ Leading((t5 (((t4 t3) t2) t1))) */
SELECT * FROM t1, t2, t3, t4, t5 WHERE ...;
```

**连接树解释**:
- `(t5 (((t4 t3) t2) t1))` 表示：
  1. 先连接 t4 和 t3
  2. 结果与 t2 连接
  3. 结果与 t1 连接
  4. 最后与 t5 连接

#### 2. 无向格式

只指定连接顺序，不指定哪个是外表/内表：

```sql
/*+ Leading(t1 t2 t3) */
```

ORCA 会自动决定每个连接的外表/内表关系。

### 完整示例

**问题场景**: ORCA 选择了 `foo` (outer) JOIN `joinme` (inner)，但我们想要相反的顺序。

**解决方案**:
```sql
-- 加载扩展（如果未在 shared_preload_libraries 中配置）
LOAD 'pg_hint_plan';

-- 使用 Leading hint 指定连接顺序
EXPLAIN VERBOSE
SELECT /*+ Leading((joinme foo)) */
  foo.*, other
FROM foo JOIN joinme ON (f2 = f2j);
```

**预期结果**:
- ORCA 应该选择 `joinme` 作为外表
- `foo` 作为内表
- EXPLAIN 输出会显示调整后的连接顺序

### Outer Join 的特殊考虑

对于 LEFT/RIGHT JOIN，hint 也会影响连接类型：

```sql
-- 原始查询: t1 LEFT JOIN t2
/*+ Leading((t1 t2)) */  -- 保持 LEFT JOIN
/*+ Leading((t2 t1)) */  -- 转换为 RIGHT JOIN
```

## 故障排查

### 问题 1: Hint 不生效

**症状**:
- SQL 中写了 hint，但 EXPLAIN 显示的计划没��变化
- ORCA 仍然选择原来的连接顺序

**原因**: pg_hint_plan 扩展未加载

**验证方法**:
```sql
SHOW shared_preload_libraries;
```

如果不包含 `pg_hint_plan`，说明扩展未加载。

**解决方案**:
1. 使用 `gpconfig -c shared_preload_libraries -v 'pg_hint_plan'`
2. 重启集群: `gpstop -ra`
3. 或临时加载: `LOAD 'pg_hint_plan';`

### 问题 2: Hint 语法错误

**常见错误**:
```sql
-- 错误：缺少括号
/*+ Leading(t1 t2) */

-- 正确：有向格式需要括号
/*+ Leading((t1 t2)) */
```

### 问题 3: Hint 与 LOJ/ROJ 冲突

对于包含 LEFT/RIGHT OUTER JOIN 的查询，某些连接顺序可能无法重排，因为：
- Predicate 不可传递
- NULL 值的生成位置受连接顺序影响

**检查方法**: 查看 ORCA 日志中的 hint 状态。

## 关键代码位置

### 1. Hook 检查和 Hint 解析
**文件**: `src/backend/gpopt/utils/COptTasks.cpp`
- **函数**: `COptTasks::GetPlanHints()`
- **行号**: 626-644
- **作用**: 检查 `plan_hint_hook` 是否设置，调用 pg_hint_plan 解析器

### 2. Join Order Hint 预处理器
**文件**: `src/backend/gporca/libgpopt/src/operators/CJoinOrderHintsPreprocessor.cpp`
- **函数**: `CJoinOrderHintsPreprocessor::PexprPreprocess()`
- **行号**: 607-747
- **作用**: 递归地将 hint 应用到表达式树

**函数**: `CJoinOrderHintsPreprocessor::RecursiveApplyJoinOrderHintsOnNAryJoin()`
- **行号**: 341-588
- **作用**: 将 NAry Join 转换为 Binary Join 树

### 3. Hint 容器
**文件**: `src/backend/gporca/libgpopt/include/gpopt/hints/CPlanHint.h`
- **类**: `CPlanHint`
- **作用**: 存储所有解析后的 hints

### 4. Join Hint 结构
**文件**: `src/backend/gporca/libgpopt/include/gpopt/hints/CJoinHint.h`
- **类**: `CJoinHint`
- **作用**: 表示 Leading hint 的连接树结构

### 5. pg_hint_plan 扩展
**目录**: `gpcontrib/pg_hint_plan/`
- **源码**: `pg_hint_plan.c`
- **编译产物**: `pg_hint_plan.so`
- **文档**: `doc/pg_hint_plan.html`

### 6. ORCA Hint README
**文件**: `src/backend/gporca/libgpopt/src/hints/README`
- **作用**: 详细说明 ORCA hint 架构和工作原理

## 测试用例

### ORCA Leading Hint 测试
**位置**: `src/backend/gporca/data/dxl/minidump/`
- `Hint-Leading-Directed.mdp` - 有向 hint 测试
- `Hint-Leading-NonDirected.mdp` - 无向 hint 测试
- `Hint-Leading-Multiple.mdp` - 多个 hint 测试

### pg_hint_plan SQL 测试
**位置**: `gpcontrib/pg_hint_plan/sql/`
- 包含各种 hint 类型的测试用例
- 测试 hint 语法和边界条件

## 最佳实践

1. **生产环境配置**: 使用 `shared_preload_libraries` 而不是临时 LOAD
2. **Hint 格式**: 优先使用有向格式 `Leading((outer inner))`，更明确
3. **逐步调试**: 先用简单的两表连接测试 hint 是否生效
4. **查看日志**: 启用 ORCA trace flags 查看 hint 应用情况
5. **验证计划**: 使用 `EXPLAIN` 确认 hint 确实改变了执行计划


