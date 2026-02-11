## Using Spark 2.4.5

* **Submitting jobs via DataWorks**: Add the following parameter to specify the version:
  ```
  spark.hadoop.odps.spark.version=spark-2.4.5-odps0.47.0
  ```

* **Submitting jobs via Spark client**: Add the following parameters to specify the version.  
  Download the client [here](http://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/2.4.5-odps0.47.0/spark-2.4.5-odps0.47.0-client.tar.gz):
  ```
  # Enable kube mode and event logging
  spark.hadoop.odps.kube.mode=true
  spark.hadoop.odps.cupid.data.proxy.enable=true
  spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
  spark.hadoop.odps.spark.version=spark-2.4.5-odps0.47.0
  spark.hadoop.odps.spark.libs.public.enable=true
  spark.eventLog.enabled=true
  spark.eventLog.dir=/workdir/eventlog/

  # For reading from and writing to MaxCompute
  spark.sql.catalogImplementation=hive
  spark.sql.sources.default=hive
  ```

* **Note**: We strongly recommend using **Spark 3.x or later versions** whenever possible!

## Spark 2.4.5 Parameter Configuration

* `spark.sql.catalogImplementation`  
  + **Value**: `hive`

* `spark.sql.sources.default`  
  + **Value**: `hive`

* `spark.sql.odps.columnarReaderBatchSize`  
  + **Default**: `4096`  
  + **Description**: Number of rows per batch in vectorized reading.

* `spark.sql.odps.enableVectorizedReader`  
  + **Default**: `true`  
  + **Description**: Enables vectorized reading.

* `spark.sql.odps.enableVectorizedWriter`  
  + **Default**: `true`  
  + **Description**: Enables vectorized writing.

* `spark.sql.odps.split.size`  
  + **Default**: `256m`  
  + **Description**: Controls read concurrency for MaxCompute tables. By default, each partition is split into 256 MB chunks.

* `spark.hadoop.odps.cupid.vnet.capacity`  
  + **Default**: `256`  
  + **Description**: Sets the maximum number of instances allowed. It is recommended to set this value to `spark.executor.instances + 2`; otherwise, you may encounter a "create virtual net failed" error.  
    **Note**: This parameter must be configured in `spark-defaults.conf` or in the DataWorks configuration items.
