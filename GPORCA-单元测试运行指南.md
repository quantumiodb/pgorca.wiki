
## 概述

GPORCA (Greenplum Optimizer) 是 Cloudberry 数据库的高级查询优化器。本文档介绍如何构建和运行 GPORCA 的单元测试。

**关键特点:**
- GPORCA 测试使用 CMake + CTest 构建系统（与 Cloudberry 主项目的 Make/autotools 不同）
- 测试独立于 Cloudberry 集群运行，无需启动数据库
- 主要测试数据来自 "minidump" 文件（XML 格式的查询计划快照）
- 支持 Debug、Release、RelWithDebInfo 等多种构建类型

## 环境要求

### 必需工具
- CMake 3.1 或更高版本
- Ninja（推荐）或 Make
- Xerces-C 库
- C++ 编译器（支持 C++14）

### 安装 Ninja（CentOS Stream 9）

```bash
sudo dnf install -y ninja-build
```

验证安装：
```bash
ninja --version  # 应显示版本号，如 1.10.2
```

## 快速开始

### 1. 基本构建和测试流程

```bash
# 进入 GPORCA 目录
cd /path/to/cloudberry/src/backend/gporca

# 配置 CMake（首次运行或更改配置时需要）
cmake -GNinja -H. -Bbuild

# 编译
ninja -C build

# 运行所有测试
cd build
ctest -j8 --output-on-failure
```

### 2. 增量构建

代码修改后，只需重新编译和测试：

```bash
# 在 GPORCA 目录下
ninja -C build
cd build && ctest -j8 --output-on-failure
```

## 测试运行方式

### 方式一：使用 CTest 运行所有测试（推荐）

```bash
cd /path/to/cloudberry/src/backend/gporca/build

# 运行所有测试
ctest

# 并行运行（更快，推荐）
ctest -j8

# 显示失败测试的详细输出
ctest -j8 --output-on-failure

# 仅重新运行失败的测试
ctest -j8 --rerun-failed --output-on-failure

# 查看可用的测试列表
ctest -N
```

**输出示例：**
```
Test project /path/to/cloudberry/src/backend/gporca/build
      Start  1: gporca_test_CCostTest
 1/150 Test  #1: gporca_test_CCostTest ........................   Passed    0.12 sec
      Start  2: gporca_test_CExternalTableTest
 2/150 Test  #2: gporca_test_CExternalTableTest ...............   Passed    0.08 sec
...
100% tests passed, 0 tests failed out of 150
```

### 方式二：运行特定测试套件

```bash
cd /path/to/cloudberry/src/backend/gporca/build

# 运行特定的测试类
./server/gporca_test -U CAggTest
./server/gporca_test -U CJoinTest
./server/gporca_test -U CIndexScanTest
./server/gporca_test -U CPredicateTest
./server/gporca_test -U CPhysicalParallelUnionAllTest
```

**常用测试套件：**
- `CSemiJoinTest`, `CAntiSemiJoinTest` - Semi/Anti Join 测试
- `COuterJoin1Test`, `CFullJoinTest`, `CRightJoinTest` - 外连接测试
- `CIndexScanTest`, `CBitmapScanTest`, `CIndexApplyTest` - 索引扫描测试
- `CDynamicIndexScanTest` - 动态索引扫描（分区表）
- `CPartTbl1Test` ~ `CPartTbl6Test` - 分区表测试
- `CPartTblDPETest` - 动态分区消除测试
- `CStatsTest`, `CCorrelatedStatsTest` - 统计信息测试
- `CPredicateTest`, `CJoinPredTest` - 谓词处理测试
- `CICGMiscTest` - 综合测试
- `CCTETest` - CTE (Common Table Expression) 测试
- `CSetop1Test` ~ `CSetop4Test` - 集合操作测试

### 方式三：运行特定的 Minidump 测试

```bash
cd /path/to/cloudberry/src/backend/gporca/build

# 运行单个 minidump 文件
./server/gporca_test -d ../data/dxl/minidump/TVFRandom.mdp
./server/gporca_test -d ../data/dxl/minidump/IndexApply1.mdp
./server/gporca_test -d ../data/dxl/minidump/PartTbl-DPE.mdp
```

## 不同构建类型

### Debug 构建（开发推荐!!!）

Debug 模式包含更严格的断言检查，更容易发现问题：

```bash
cd /path/to/cloudberry/src/backend/gporca

# 配置 Debug 构建
cmake -GNinja   -D CMAKE_BUILD_TYPE=Debug   -D CMAKE_POLICY_VERSION_MINIMUM=3.5   -H. -Bbuild.debug

# 编译
ninja -C build.debug

# 运行测试
cd build.debug
ctest -j8 --output-on-failure
```

**特点：**
- 定义 `GPOS_DEBUG` 宏
- 包含完整调试符号（-g3）
- 启用所有断言检查
- 编译速度较慢，运行速度较慢，但更容易发现 bug

### Release 构建（性能测试）

```bash
cmake -GNinja -D CMAKE_BUILD_TYPE=RelWithDebInfo -H. -Bbuild.release
ninja -C build.release
cd build.release && ctest -j8
```

**特点：**
- 启用优化（-O2/-O3）
- 包含调试符号（-g3）
- 禁用大部分断言
- 运行速度快，适合性能测试

### 使用 Make 代替 Ninja

如果不使用 Ninja，可以使用传统的 Make：

```bash
# 配置使用 Unix Makefiles
cmake -H. -Bbuild

# 编译
make -C build -j8

# 测试
cd build && ctest -j8 --output-on-failure
```

## 测试架构

### Minidump 文件

Minidump 是 GPORCA 测试的核心，它是一个 XML 文件，包含：
- 查询文本
- 表结构和元数据
- 统计信息
- 数据类型和函数定义
- 预期的查询计划

**优势：**
- 测试完全独立，无需数据库实例
- 可重现性好，测试数据版本化
- 快速运行，适合 CI/CD

### 测试组织结构

```
src/backend/gporca/
├── build/                    # CMake 构建目录
│   └── server/
│       └── gporca_test      # 测试可执行文件
├── data/dxl/minidump/       # Minidump 测试文件
│   ├── IndexApply1.mdp
│   ├── PartTbl-DPE.mdp
│   └── ...
├── server/                   # 测试代码
│   ├── CMakeLists.txt       # 测试配置（定义测试套件）
│   ├── include/
│   └── src/
│       └── unittest/
│           ├── gpopt/       # GPORCA 优化器测试
│           └── dxl/         # DXL 解析和统计测试
└── CMakeLists.txt           # 主 CMake 配置
```

## 创建新的 Minidump 测试

### 1. 在 Cloudberry 数据库中生成 Minidump

```sql
-- 在 psql 会话中设置参数
SET client_min_messages='log';
SET optimizer=on;
SET optimizer_enumerate_plans=on;
SET optimizer_minidump=always;
SET optimizer_enable_constant_expression_evaluation=off;

-- 运行你的测试查询
SELECT * FROM my_table WHERE ...;
```

### 2. 查找生成的 Minidump

```bash
ls -lt $MASTER_DATA_DIRECTORY/minidumps/
# 输出示例：
# -rw------- 1 user user 10818 Oct 14 10:30 Minidump_20251014_103022_4_14.mdp
```

### 3. 格式化并添加到测试套件

```bash
# 格式化 XML
xmllint --format $MASTER_DATA_DIRECTORY/minidumps/Minidump_20251014_103022_4_14.mdp \
  > /path/to/cloudberry/src/backend/gporca/data/dxl/minidump/MyNewTest.mdp
```

### 4. 将测试添加到配置

编辑 `src/backend/gporca/server/CMakeLists.txt`，在相应的测试组中添加：

```cmake
CMyTestGroup:
ExistingTest1 ExistingTest2
MyNewTest;
```

### 5. 重新配置并测试

```bash
cd /path/to/cloudberry/src/backend/gporca
rm -rf build
cmake -GNinja -H. -Bbuild
ninja -C build
cd build && ctest -j8 --output-on-failure
```

## 更新失败的测试

有时测试失败是因为优化器改进导致计划变化，而非真正的 bug。可以使用脚本批量更新：

```bash
# 1. 运行测试并保存输出
cd /path/to/cloudberry/src/backend/gporca/build
ctest -j8 --rerun-failed --output-on-failure | tee /tmp/failures.out

# 2. 使用脚本更新 minidump 文件
cd ..
./scripts/fix_mdps.py --logFile /tmp/failures.out

# 3. 查看变更（dry-run 模式）
./scripts/fix_mdps.py --logFile /tmp/failures.out --dryRun

# 4. 验证变更
cd build && ctest -j8 --rerun-failed
```

**注意：** 更新前最好先提交现有代码，以便通过 git diff 查看变化。

## 调试技巧

### 1. 运行单个测试查看详细输出

```bash
cd /path/to/cloudberry/src/backend/gporca/build
./server/gporca_test -U CIndexScanTest
```

### 2. 使用 GDB 调试

```bash
cd /path/to/cloudberry/src/backend/gporca/build
gdb --args ./server/gporca_test -U CIndexScanTest
```

### 3. 查看 Minidump 内容

```bash
# Minidump 是 XML 文件，可以直接查看
less ../data/dxl/minidump/IndexApply1.mdp

# 或使用 xmllint 格式化
xmllint --format ../data/dxl/minidump/IndexApply1.mdp | less
```

### 4. 启用详细日志

编译 Debug 版本并运行测试可以看到更详细的输出：

```bash
cmake -GNinja -D CMAKE_BUILD_TYPE=Debug -H. -Bbuild.debug
ninja -C build.debug
cd build.debug
./server/gporca_test -U CIndexScanTest 2>&1 | less
```

## 常见问题

### 1. CMake 找不到 Xerces

```bash
# 确保 Xerces 已安装
sudo dnf install xerces-c-devel

# 或手动指定 Xerces 路径
cmake -GNinja \
  -D XERCES_INCLUDE_DIR=/opt/gp_xerces/include \
  -D XERCES_LIBRARY=/opt/gp_xerces/lib/libxerces-c.so \
  -H. -Bbuild
```

### 2. 测试失败但本地无法重现

确保使用相同的构建类型（Debug vs Release）：

```bash
# 查看当前构建类型
cd build
cmake -LA | grep CMAKE_BUILD_TYPE
```

### 3. 清理构建目录

```bash
cd /path/to/cloudberry/src/backend/gporca
rm -rf build build.debug build.release
```

### 4. 增量构建失败

有时需要完全重新构建：

```bash
ninja -C build -t clean
ninja -C build
```

## 性能对比

| 工具 | 首次构建时间 | 增量构建时间 | 测试运行时间 |
|------|------------|------------|------------|
| Ninja | ~3-5 分钟 | ~10-30 秒 | ~2-3 分钟 |
| Make  | ~5-8 分钟 | ~20-60 秒 | ~2-3 分钟 |

**推荐：** 使用 Ninja + 并行测试 (`ctest -j8`) 可以显著提升开发效率。

## 与 Cloudberry 主项目集成

GPORCA 虽然独立测试，但在 Cloudberry 主项目编译时会自动构建：

```bash
# 在 Cloudberry 根目录
./configure --with-perl --with-python --with-libxml --with-gssapi
make -j8

# GPORCA 会作为 libgpopt.a 库被编译并链接到 postgres
```

如果只想测试 GPORCA 而不重新编译整个 Cloudberry：

```bash
# 仅重新编译 GPORCA
cd src/backend/gporca
ninja -C build

# 运行 GPORCA 单元测试
cd build && ctest -j8

# 如果需要测试集成效果，重新编译 postgres 主程序
cd ../..
make -C backend postgres
```

## 参考资料

- [GPORCA README](../src/backend/gporca/README.md)
- [CMakeLists.txt 配置](../src/backend/gporca/server/CMakeLists.txt) - 查看所有测试套件定义
- [Minidump 目录](../src/backend/gporca/data/dxl/minidump/) - 所有测试用例
- [GPORCA 代码风格指南](../src/backend/gporca/StyleGuide.md)

## 总结

GPORCA 单元测试系统特点：
- ✅ **快速迭代**：无需启动数据库，秒级反馈
- ✅ **独立运行**：完全独立于 Cloudberry 集群
- ✅ **可重现性**：所有测试数据版本化（minidump 文件）
- ✅ **易于调试**：可单独运行任意测试用例
- ✅ **并行执行**：ctest 支持并行运行多个测试

**推荐开发工作流：**
1. 修改 GPORCA 代码
2. `ninja -C build` 编译
3. `ctest -j8 --output-on-failure` 运行测试
4. 如有失败，使用 `./server/gporca_test -U FailedTest` 单独调试
5. 修复后重复步骤 2-4
6. 最后运行完整的 Cloudberry 集成测试验证
