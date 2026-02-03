## Spark 2.3.0 使用
* 使用Dataworks提交任务，使用Dataworks提交任务，直接选择Spark 2.x然后添加以下参数指定版本
```
spark.hadoop.odps.spark.version=spark-2.3.0-odps0.47.0
```

* 使用Spark客户端提交任务，添加以下参数指定版本，客户端[下载](http://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/2.3.0-odps0.35.0/spark-2.3.0-odps0.35.0-client.tar.gz)
```
# 用于开启kube模式和eventlog
spark.hadoop.odps.kube.mode=true
spark.hadoop.odps.cupid.data.proxy.enable=true
spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
spark.hadoop.odps.spark.version=spark-2.3.0-odps0.47.0
spark.hadoop.odps.spark.libs.public.enable=true
spark.eventLog.enabled=true
spark.eventLog.dir=/workdir/eventlog/

# 用于读写Maxcompute
spark.sql.catalogImplementation=odps
```

* 注意：请优先使用Spark 3 以上版本！

## Spark 2.3.0 参数配置

* `spark.sql.catalogImplementation`
  + **配置值** `odps`
* `spark.hadoop.odps.cupid.vectorization.enable`
  + **建议值** `true`
  + **配置说明**   `当设置为true时，会使用批读写优化。
* `spark.hadoop.odps.input.split.size`
  + **默认值** `256`
  + **配置说明**   `该配置可以用来调节读Maxcompute表的并发度，默认每个分区为256MB



