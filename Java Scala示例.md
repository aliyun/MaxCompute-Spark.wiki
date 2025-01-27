## 下载模版项目工程

下载 [模板项目工程](https://github.com/aliyun/MaxCompute-Spark)

模板项目工程提供了spark-1.x, spark-2.x, spark-3.x的样例代码，本文将以spark-3.x为主做案例演示。

## 案例说明

<h3 id="1">WordCount</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/WordCount.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.WordCount \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="2">GraphX PageRank</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/graphx/PageRank.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.graphx.PageRank \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="3">MaxCompute Table读写</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/sparksql/SparkSQL.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.sparksql.SparkSQL \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar
```

<h3 id="4">阿里云OSS</h3>

OSS依赖请参考 [访问阿里云OSS](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91OSS)

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/scala/com/aliyun/odps/spark/examples/oss/JindoFsDemo.scala)
提交方式

```
cd /path/to/MaxCompute-Spark/spark-3.x
mvn clean package

cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class \
    com.aliyun.odps.spark.examples.oss.JindoFsDemo \
    /path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar \
    ${oss-bucket} ${oss-path}
```