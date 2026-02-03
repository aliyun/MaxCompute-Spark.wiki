快速导航
  + [下载MaxCompute Spark客户端](#1)
  + [设置环境变量](#2)
  + [配置spark-defaults.conf](#3)
  + [准备项目工程](#4)
  + [SparkPi 冒烟测试](#5)
-----------------

<h1 id="1">下载MaxCompute Spark客户端</h1>

详见 [Spark客户端下载](https://github.com/aliyun/MaxCompute-Spark/wiki/%E4%B8%8B%E8%BD%BDSpark%E5%AE%A2%E6%88%B7%E7%AB%AF)

<h1 id="2">设置环境变量</h1>

* JAVA_HOME设置

```
# 推荐使用JDK 1.8
export JAVA_HOME=/path/to/jdk
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$JAVA_HOME/bin:$PATH
```

* SPARK_HOME设置

```
# 下载上文提到的MaxCompute Spark客户端并解压到本地任意路径
# 请不要直接设置SPARK_HOME等于以下路径下述路径仅做展示用途
# 请指向正确的路径
export SPARK_HOME=/path/to/spark_extracted_package
export PATH=$SPARK_HOME/bin:$PATH
```

* HADOOP_CONF_DIR设置：注意Spark 2.4和Spark 3.x必须要设置该参数

```
export HADOOP_CONF_DIR=$SPARK_HOME/conf
```

<h1 id="3">配置spark-defaults.conf</h1>

+ 第一次下载MaxCompute Spark客户端后，需要配置spark-defaults.conf，该文件位于$SPARK_HOME/conf/目录下
+ EndPoint需要按照Project所在Region进行设置，请参考[MaxCompute EndPoint](https://help.aliyun.com/zh/maxcompute/user-guide/endpoints)
  + spark.hadoop.odps.end.point 为提交任务所需的MaxCompute EndPoint，若任务Spark Client处于VPC环境，则需要设置为VPC Endpoint，否则需要设置为公网Endpoint。
  + spark.hadoop.odps.runtime.end.point 为任务运行所需的MaxCompute EndPoint，需要设置为云产品互联Endpoint。
+ 详细配置说明请查看[通用配置](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE)以及对应Spark版本的配置说明
```
# spark-defaults.conf
# 一般来说默认的template只需要再填上MaxCompute相关的账号信息即可
spark.hadoop.odps.project.name = [设置为运行任务的MaxCompute项目名]
spark.hadoop.odps.access.id = [设置账号AccessId]
spark.hadoop.odps.access.key = [设置账号AccessKey]
spark.hadoop.odps.end.point = [设置为提交任务所需的MaxCompute EndPoint]
spark.hadoop.odps.runtime.end.point = [设置为运行任务所需的MaxCompute EndPoint]

#########-------确保使用Kube模式-------##########
spark.hadoop.odps.kube.mode=true
spark.hadoop.odps.cupid.data.proxy.enable=true
spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
spark.hadoop.odps.spark.version=<根据具体的spark-version决定，不填写默认跟随client版本>
spark.hadoop.odps.spark.libs.public.enable=true
spark.eventLog.enabled=true
spark.eventLog.dir=/workdir/eventlog/

#########-------注意catalog设置-------##########
## spark 2.3.0请将该参数设置为odps
spark.sql.catalogImplementation=odps

## spark 2.4.5请将该参数设置为hive
spark.sql.catalogImplementation=hive

## spark 3.x catalog设置
spark.sql.defaultCatalog=odps
spark.sql.catalog.odps=org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog 
spark.sql.sources.partitionOverwriteMode=dynamic
spark.sql.extensions=org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions
```

<h1 id="4">准备项目工程</h1>

+ MaxCompute Spark提供了项目工程模版，建议开发者下载模版复制后直接在模版里开发

+ 模版工程中关于spark的依赖的scope都是provided的，**请务必不要更改**，否则提交的作业无法正常运行

spark-2.x 模板及编译

```
git clone https://github.com/aliyun/MaxCompute-Spark.git
cd spark-2.x
mvn clean package
```

spark-3.x 模板及编译

```
git clone https://github.com/aliyun/MaxCompute-Spark.git
cd spark-3.x
mvn clean package
```

<h1 id="5">SparkPi 冒烟测试</h1>

在完成了以上的工作后，可以来进行冒烟测试，验证MaxCompute Spark是否E2E走通。以 spark-3.x 为例，我们可以提交一个SparkPi来验证功能是否正常，提交命令如下:

```
# /path/to/MaxCompute-Spark 请指向正确的编译出来后的application jar包

# bash环境
cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class com.aliyun.odps.spark.examples.SparkPi \
/path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar

# 在windows环境提交
cd $SPARK_HOME/bin
spark-submit.cmd --master yarn-cluster --class com.aliyun.odps.spark.examples.SparkPi
\path\to\MaxCompute-Spark\spark-3.x\target\spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar

# 当看到以下日志则表明冒烟作业成功
19/06/11 11:57:30 INFO Client: 
         client token: N/A
         diagnostics: N/A
         ApplicationMaster host: 11.222.166.90
         ApplicationMaster RPC port: 38965
         queue: queue
         start time: 1560225401092
         final status: SUCCEEDED
```