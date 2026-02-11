## Spark 3.1.1 使用

* 使用Dataworks提交任务，直接选择Spark 3.x即可

* 使用Spark客户端提交任务，添加以下参数指定版本，客户端[下载](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.1.1-odps0.47.0/spark-3.1.1-odps0.47.0-client.tar.gz)
```
# 用于开启kube模式和eventlog
spark.hadoop.odps.kube.mode=true
spark.hadoop.odps.cupid.data.proxy.enable=true
spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
spark.hadoop.odps.spark.version=spark-3.1.1-odps0.47.0
spark.hadoop.odps.spark.libs.public.enable=true
spark.eventLog.enabled=true
spark.eventLog.dir=/workdir/eventlog/

# 用于读写Maxcompute
spark.sql.defaultCatalog = odps
spark.sql.catalog.odps = org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog
spark.sql.sources.partitionOverwriteMode = dynamic
spark.sql.extensions = org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions
```

* 若使用集群模式运行PySpark作业，还需添加以下参数使用Python3
```
spark.hadoop.odps.cupid.resources = public.python-3.7.9-ucs4.tar.gz
spark.pyspark.python = ./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3
```

## Spark 3.1.1 参数配置
* `spark.sql.defaultCatalog`
  + **配置值** `odps`
* `spark.sql.catalog.odps`
  + **配置值** `org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog`
* `spark.sql.sources.partitionOverwriteMode`
  + **配置值** `dynamic`
* `spark.sql.extensions`
  + **配置值** `org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions`
* `spark.sql.catalog.odps.enableNamespaceSchema`
  + **默认值** `false`
  + **配置说明**  `如果MaxCompute项目开启三层模型，需要设置为true`
* `spark.sql.catalog.odps.enableVectorizedReader`
  + **默认值** `true`
  + **配置说明**  `开启向量化读`
* `spark.sql.catalog.odps.enableVectorizedWriter`
  + **默认值** `true`
  + **配置说明**  `开启向量化写`
* `spark.sql.catalog.odps.splitSizeInMB`
  + **默认值** `256`
  + **配置说明**  `该配置可以用来调节读Maxcompute表的并发度，默认每个分区为256MB`