## Spark 3.1.1 使用

* 若使用集群模式从本地提交任务，需添加环境变量 export HADOOP_CONF_DIR=$SPARK_HOME/conf

* 若通过DataWorks平台提交任务，需选择Spark 3.x选项

* 若使用集群模式提交PySpark作业，需添加以下参数使用Python3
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
* `spark.sql.catalog.odps.enableVectorizedReader`
  + **默认值** `true`
  + **配置说明**  `开启向量化读`
* `spark.sql.catalog.odps.enableVectorizedWriter`
  + **默认值** `true`
  + **配置说明**  `开启向量化写`
* `spark.sql.catalog.odps.splitSizeInMB`
  + **默认值** `256`
  + **配置说明**  `该配置可以用来调节读Maxcompute表的并发度，默认每个分区为256MB`