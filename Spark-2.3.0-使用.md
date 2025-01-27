## Spark 2.3.0 使用
Spark 2.3.0 功能不再迭代，请优先使用Spark 3 以上版本！

## Spark 2.3.0 参数配置

* `spark.sql.catalogImplementation`
  + **配置值** `odps`
* `spark.hadoop.odps.cupid.vectorization.enable`
  + **建议值** `true`
  + **配置说明**   `当设置为true时，会使用批读写优化。
* `spark.hadoop.odps.input.split.size`
  + **默认值** `256`
  + **配置说明**   `该配置可以用来调节读Maxcompute表的并发度，默认每个分区为256MB



