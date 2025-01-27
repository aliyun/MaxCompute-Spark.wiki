## Spark 2.3.0 使用
* 使用Yarn-cluster模式在本地提交任务，添加以下参数指定版本
```
spark.hadoop.odps.spark.libs.public.enable=true
spark.hadoop.odps.spark.version=spark-2.3.0-odps0.34.0
```

* 使用Dataworks提交任务，添加以下参数指定版本
```
spark.hadoop.odps.spark.version=spark-2.3.0-odps0.34.0
```

* 注意：Spark 2.3.0 功能不再迭代，请优先使用Spark 3 以上版本！

## Spark 2.3.0 参数配置

* `spark.sql.catalogImplementation`
  + **配置值** `odps`
* `spark.hadoop.odps.cupid.vectorization.enable`
  + **建议值** `true`
  + **配置说明**   `当设置为true时，会使用批读写优化。
* `spark.hadoop.odps.input.split.size`
  + **默认值** `256`
  + **配置说明**   `该配置可以用来调节读Maxcompute表的并发度，默认每个分区为256MB



