## Spark 2.4.5 使用
* 使用Dataworks提交任务，添加以下参数指定版本
```
spark.hadoop.odps.spark.version=spark-2.4.5-odps0.47.0
```

* 使用Spark客户端提交任务，添加以下参数指定版本，客户端[下载](http://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/2.4.5-odps0.47.0/spark-2.4.5-odps0.47.0-client.tar.gz)
```
# 用于开启kube模式和eventlog
spark.hadoop.odps.kube.mode=true
spark.hadoop.odps.cupid.data.proxy.enable=true
spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
spark.hadoop.odps.spark.version=spark-2.4.5-odps0.47.0
spark.hadoop.odps.spark.libs.public.enable=true
spark.eventLog.enabled=true
spark.eventLog.dir=/workdir/eventlog/

# 用于读写Maxcompute
spark.sql.catalogImplementation=hive
spark.sql.sources.default=hive
```

* 注意：请优先使用Spark 3 以上版本！

## Spark 2.4.5 参数配置

* `spark.sql.catalogImplementation`
  + **配置值** `hive`
* `spark.sql.sources.default`
  + **配置值** `hive`
* `spark.sql.odps.columnarReaderBatchSize`
  + **默认值** `4096`
  + **配置说明**  `向量化读每个batch包含的行数`
* `spark.sql.odps.enableVectorizedReader`
  + **默认值** `true`
  + **配置说明**  `开启向量化读`
* `spark.sql.odps.enableVectorizedWriter`
  + **默认值** `true`
  + **配置说明**  `开启向量化写`
* `spark.sql.odps.split.size`
  + **默认值** `256m`
  + **配置说明**  `该配置可以用来调节读Maxcompute表的并发度，默认每个分区为256MB`
* `spark.hadoop.odps.cupid.vnet.capacity`
  + **默认值** `256`
  + **配置说明**  `该配置用于设置最大的instance数量，建议配置值为spark.executor.instances + 2，否则可能会遇到create virtual net failed错误。该参数需要设置到spark-defaults.conf或Dataworks配置项中`



