提交MaxCompute Spark 作业后，客户端会输出LogView Url用户作业诊断，下文介绍LogView如何使用

<h1 id="1">使用LogView工具诊断作业</h1>

以`logview.odps.aliyun.com`开头的Url，称为LogView，这是MaxCompute自研的分布式作业Tracing工具，通过这个工具我们可以:

* 获取该作业状态
* 获取该作业各节点起停调度信息
* 获取该作业各节点的标准输入输出日志 (一般Spark结果输出建议打印到StdOut，Spark的log4j日志则默认输出到StdErr)
  + 通过log插件打印的日志会显示在StdErr中
  + 通过System.out.println()输出到控制台的日志会显示在StdOut中

* **Logview 2.0包含Sensor功能，可以查看master以及每个worker在运行时的内存和cpu使用情况**

* 打开Logview，可以在浏览器看到以下页面，有作业完成状态以及时间等信息
![image1](resources/logview-1.jpg)

* 点击Detail按钮可以查看作业进一步详情，master-0代表Spark Driver所在节点
![image2](resources/logview-2.jpg)

* 点击master-0按钮并选择All Tab可以看到Spark Driver节点的具体信息
![image3](resources/logview-3.jpg)

* 点击StdOut按钮可以看到节点结果输出
![image4](resources/logview-4.jpg)

* 点击StdErr按钮可以看到节点log4j日志
![image5](resources/logview-5.jpg)