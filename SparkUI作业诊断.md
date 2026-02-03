打开MaxCompute Spark LogView Url后，可获取SparkUI链接，SparkUI是开源Spark作业诊断的重要工具，下文介绍SparkUI如何使用

<h1 id="2">使用Spark-UI诊断作业</h1>

### Spark Web UI和Spark History Server
用户可以在logivew的summary模块下找到Spark UI链接和History Server链接：

* Spark Web UI：仅在作业运行时才能打开，包含当前作业进度及线程栈等信息
* Spark History Server：作业结束后可以打开，有一定延迟
  + **注意：在 kube 模式下想查看 history 需要设置 eventlog 的相关参数，如下**：

    ```
    （必须）spark.eventLog.enabled = true 
    （必须）spark.eventLog.dir = /workdir/eventlog/
    （可选）spark.eventLog.compress = true
    （可选）spark.eventLog.overwrite = true
    ```

![image6](resources/logview-3.png)

* 打开该链接，可以在浏览器看到 Spark-Web-UI
  ![image7](resources/jobview-1.jpg)

* 点击environment tab确认设置的spark参数是否全部正确
  ![image8](resources/jobview-2.jpg)

* 点击executors tab重点关注是否有`Dead节点`及`Thread Dump`
  ![image9](resources/sparkui-1.jpg)

* 点击StdOut按钮可以看到节点结果输出
  ![image10](resources/jobview-4.jpg)

* 点击StdErr按钮可以看到节点log4j日志
  ![image11](resources/jobview-5.jpg)

### 利用SparkUI排查卡住/慢的作业
Spark UI提供了查看正在运行的任务及其状态的功能。在Executor的页面中，可以查看每个Executor的线程栈快照。这由每个Executor的线程转储（thread dump）按钮提供。

* 打开运行中的Spark UI，切换到Executors Tab
  ![image12](resources/sparkui-2.jpg)

* 确认是Driver线程卡住还是Executor线程卡住
  - 如上图示例，可以看到Executor 59还有一个Active Tasks，说明此时还有一个Task未完成，因此点击该Executor “Thread Dump”来查看该Executor的线程栈信息。
  - 若Active Tasks数量均为0，说明此时Executor均处于空闲状态，当前任务大概率卡在Driver执行逻辑，因此点击Driver的 “Thread Dump”来查看Driver的线程栈信息。

* Driver的主线程通常如下
  ![image13](resources/sparkui-3.jpg)

* Executor执行线程通常如下
  ![image14](resources/sparkui-4.jpg)


