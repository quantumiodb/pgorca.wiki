SET enable_parallel=on 完整执行流程
```c++
  以下是通过 GDB 调试得到的 Apache Cloudberry (基于 PostgreSQL 14.4) 中 SET enable_parallel=on; 的完整调用链：

  调用栈（从上到下）

  main()                                          — main.c:269
   └─ PostmasterMain()                            — postmaster.c:1680
       └─ ServerLoop()                            — postmaster.c:2055
           └─ BackendStartup()                    — postmaster.c:4797
               └─ BackendRun()                    — postmaster.c:5093
                   └─ PostgresMain()              — postgres.c:5701
                       └─ exec_simple_query("SET enable_parallel=on;")  — postgres.c:1938
                           └─ PortalRun()         — pquery.c:999
                               └─ PortalRunMulti() — pquery.c:1531
                                   └─ PortalRunUtility()  — pquery.c:1374
                                       └─ ProcessUtility()  — utility.c:601
                                           └─ standard_ProcessUtility()  — utility.c:1074
                                               └─ ExecSetVariableStmt()  — guc.c:9077
                                                   ├─ set_config_option()  — guc.c:7622
                                                   └─ DispatchSetPGVariable()  — guc.c:9254 (Cloudberry特有)

```
### 关键数据流

#### 核心路径说明

  1. exec_simple_query — 接收 SQL 字符串，调用 parser 生成 VariableSetStmt
  2. standard_ProcessUtility — 识别 T_VariableSetStmt 节点类型，路由到 ExecSetVariableStmt
  3. ExecSetVariableStmt — 对 VAR_SET_VALUE 类型，将 args 列表转为字符串 "on"，调用 set_config_option
  4. set_config_option — 核心 GUC 设置函数：查找 GUC record → 权限验证 → 类型转换（"on" → true） → 写入全局变量 enable_parallel
  5. DispatchSetPGVariable — Cloudberry 特有：通过 interconnect 将 SET 命令同步到所有 segment 进程