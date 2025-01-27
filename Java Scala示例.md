## 下载模版项目工程

参考 [模板项目工程下载](https://github.com/aliyun/MaxCompute-Spark)

模板项目工程提供了spark-1.x, spark-2.x, spark-3.x的样例代码，提交方式和代码接口比较相仿，本文将以spark-2.x为主做案例演示。

## 案例说明

<h3 id="1">WordCount</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-2.x/src/main/scala/com/aliyun/odps/spark/examples/WordCount.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-2.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.WordCount \
    /path/to/MaxCompute-Spark/spark-2.x/target/spark-examples_2.11-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="2">GraphX PageRank</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-2.x/src/main/scala/com/aliyun/odps/spark/examples/graphx/PageRank.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-2.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.graphx.PageRank \
    /path/to/MaxCompute-Spark/spark-2.x/target/spark-examples_2.11-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="4">MaxCompute Table读写</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-2.x/src/main/scala/com/aliyun/odps/spark/examples/sparksql/SparkSQL.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-2.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.sparksql.SparkSQL \
    /path/to/MaxCompute-Spark/spark-2.x/target/spark-examples_2.11-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="3">阿里云OSS</h3>

`spark.hadoop.fs.AbstractFileSystem.oss.impl` `spark.hadoop.fs.oss.impl` `spark.hadoop.fs.jfs.cache.oss.credentials.provider` `spark.hadoop.aliyun.oss.provider.url`

如何填写请参考 [Jindo sdk接入说明](https://github.com/aliyun/MaxCompute-Spark/wiki/08.-Jindo-sdk%E6%8E%A5%E5%85%A5%E8%AF%B4%E6%98%8E)

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-2.x/src/main/scala/com/aliyun/odps/spark/examples/oss/JindoFsDemo.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-2.x
mvn clean package

# 环境变量 spark-defaults.conf 等等参考下面链接配置完毕
# https://github.com/aliyun/MaxCompute-Spark/wiki/02.-%E4%BD%BF%E7%94%A8Spark%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%8F%90%E4%BA%A4%E4%BB%BB%E5%8A%A1(Yarn-Cluster%E6%A8%A1%E5%BC%8F)
# 以及 https://github.com/aliyun/MaxCompute-Spark/wiki/08.-Jindo-sdk%E6%8E%A5%E5%85%A5%E8%AF%B4%E6%98%8E

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.oss.JindoFsDemo \
    /path/to/MaxCompute-Spark/spark-2.x/target/spark-examples_2.11-1.0.0-SNAPSHOT-shaded.jar \
    ${aliyun-uid} ${role} ${oss-bucket} ${oss-path}
```