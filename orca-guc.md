## orca guc



```shell
SET client_min_messages=log;
SET optimizer_print_memo_after_optimization=on;
SET optimizer_print_optimization_context=on;
SET optimizer_print_optimization_stats=on;

SET optimizer_print_memo_after_exploration=on;
SET optimizer_print_memo_after_implementation=on;

set optimizer_print_query=on;
SET optimizer_trace_fallback=on;
set optimizer_print_plan=on;

set optimizer_print_xform=on; (!!!)
set client_min_messages='log';
set optimizer=on;
set optimizer_enumerate_plans=on;
set optimizer_plan_id=1; (!!!重要)

set client_min_messages='log';
set optimizer_trace_fallback=on;

set optimizer_minidump=always;
set optimizer_enable_constant_expression_evaluation=off;
```



## 交互流程

![img](https://pic3.zhimg.com/80/v2-cd9b07e95c9c1d054630e96ea347e8c6_1440w.jpg)

1. Query进入DB后，要经过parser转换为AST，然后通过Query2DXL这个模块，将AST描述为DXL可以表述的标准形式（DXL Query）
2. Orca接收到query后开始优化，在过程中会获取必要的元信息（如表/列的schema信息，统计信息等），这通过MD Provider实现，并转换为DXL MD传递给Orca，Orca内部是有MD cache的，来避免频繁获取metadata，metadata维护一个version信息，来判断是否过时。
3. Orca完成优化流程，确定最优plan后，以DXL Plan的形式，传递给DB端，DB端使用DXL2Plan这个模块转换为内部可识别的physical plan，交由Executor执行。



## 总体框架

**给定query和代价模型等元信息的前提下，搜索计划空间的所有可能，得到代价最低的执行计划**

![img](https://pic3.zhimg.com/80/v2-dbf884bc49ba3d7319488873620530ca_1440w.jpg)





![arch](https://img-blog.csdnimg.cn/20201228231259914.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2FzbWFydGtpbGxlcg==,size_16,color_FFFFFF,t_70)





## orca test

* gporca_test -d $COORDINATOR_DATA_DIRECTORY/minidumps/Minidump_20220508_135045_1613_28.mdp -T 103026
* cd build.debug && ctest

## 参考资料

https://www.slideshare.net/XinShinZhang/the-internals-of-gporca-optimizer

https://github.com/greenplum-db/gpdb/wiki/ORCA-Training-Boot-Camp
