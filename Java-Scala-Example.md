## Download the Template Project

Download the [template project](https://github.com/aliyun/MaxCompute-Spark).

The template project provides sample code for Spark 1.x, 2.x, and 3.x. This document will primarily use **Spark 3.x** for demonstration purposes.

## Example Overview

<h3 id="1">WordCount</h3>

[Full source code](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/WordCount.scala)  
Submission command:

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --class \
    com.aliyun.odps.spark.examples.WordCount \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="2">GraphX PageRank</h3>

[Full source code](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/graphx/PageRank.scala)  
Submission command:

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --class \
    com.aliyun.odps.spark.examples.graphx.PageRank \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="3">Reading from and Writing to MaxCompute Tables</h3>

[Full source code](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/sparksql/SparkSQL.scala)  
Submission command:

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --class \
    com.aliyun.odps.spark.examples.sparksql.SparkSQL \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="4">Alibaba Cloud OSS</h3>

For instructions on adding OSS dependencies, refer to [Accessing Alibaba Cloud OSS](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91OSS).

[Full source code](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/oss/JindoFsDemo.scala)  
Submission command:

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --class \
    com.aliyun.odps.spark.examples.oss.JindoFsDemo \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar \
    ${oss-bucket} ${oss-path}
```
