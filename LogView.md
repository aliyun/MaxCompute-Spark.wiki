提交MaxCompute Spark 作业后，客户端会输出LogView Url用户作业诊断，下文介绍LogView如何使用

<h1 id="1">使用LogView工具诊断作业</h1>

以`logview.odps.aliyun.com`开头的Url，称为LogView，主要包含以下功能:
* 获取该作业类型和状态、各节点起停调度信息，如图所示：

![image1](resources/logview-1.png)

* 查看Driver以及每个Executor在运行时的内存和cpu使用情况（查看图中的 sensor）
* 获取该作业各节点的标准输入输出日志 (一般Spark结果输出建议打印到StdOut，Spark的log4j日志则默认输出到StdErr)，如下图所示
  + Spark Driver节点日志对应于LogView Driver StdOut/Stderr
  + Spark Executor节点日志对应于LogView Executor StdOut/Stderr
  + 通过log插件打印的日志会显示在StdErr中
  + 通过System.out.println()输出到控制台的日志会显示在StdOut中

![image2](resources/logview-4.png)
  
### 利用LogView排查问题
* 打开LogView，一般首先看Driver Stderr/Stdout 报错，Driver一般会包含关键性的错误
  + 出现连接外部服务出现Time out，需要参考[文档](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91VPC)检查任务配置。
  + 出现类或者方法找不到的问题，需要参考[文档](https://github.com/aliyun/MaxCompute-Spark/wiki/Java-Scala%E7%B1%BB%E5%86%B2%E7%AA%81%E9%97%AE%E9%A2%98)检查作业打包。
  + 出现Executor连接失败，或找不到Chunk等错误，需要进一步查看Executor的报错，是否有OOM问题，参考[文档](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%BF%90%E8%A1%8C%E6%97%B6OOM%E9%97%AE%E9%A2%98)
  + 出现System internal error相关的报错日志，可能是配置导致问题，也有可能是平台问题导致，可能需要转给开发进一步排查
* 若Executor异常退出，在LogView中的状态为Failed，可以优先查看这些Worker的日志
* 使用Sensor 查看资源使用情况：
  + Sensor提供了一种可视化的方式监控运行中的Spark进程，每个worker（Executor）及master（Driver）都具有各自的状态监控图，可以通过LogView中找到入口，如下图所示：
    ![image1](resources/logview1.jpg)
  + 打开Sensor之后，可以看到下图提供了Driver/Executor在其生命周期内的CPU和内存的使用情况：
     + cpu_plan/mem_plan（蓝线）代表了用户申请的CPU和内存计划量
     + 用户可以直观地从cpu_usage图中看出任务运行中的CPU利用率, 从memory_usage图中看出任务运行中的Memory利用率
    ![image2](resources/logview2.jpg)
  + Memory Metrics
     + mem_rss 代表了进程所占用了常驻内存，这部分内存也就是Spark任务运行所使用的实际内存，通常需要用户关注，如果该内存超过用户申请的内存量，就可能会发生OOM，导致Driver/Executor进程终止。此外，该曲线也可以用于指导用户进行内存优化，如果实际使用量远远小于用户申请量，则可以减少内存申请，极大化利用资源，降低成本。
     + mem_cache（page_cache）用于将磁盘中的数据缓存到内存中，从而减少磁盘I/O操作，通常由系统进行管理，如果物理机内存充足，那么mem_cache可能会使用很多，用户可以不必关心该内存的分配和回收。
     ![image2](resources/logview3.jpg)