## Using Spark 2.3.0

* **Submitting jobs via DataWorks**: Select **Spark 2.x** and add the following parameter to specify the version:
  ```
  spark.hadoop.odps.spark.version=spark-2.3.0-odps0.47.0
  ```

* **Submitting jobs via Spark client**: Add the following parameters to specify the version.  
  Download the client [here](http://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/2.3.0-odps0.35.0/spark-2.3.0-odps0.35.0-client.tar.gz):
  ```
  # Enable kube mode and event logging
  spark.hadoop.odps.kube.mode=true
  spark.hadoop.odps.cupid.data.proxy.enable=true
  spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
  spark.hadoop.odps.spark.version=spark-2.3.0-odps0.47.0
  spark.hadoop.odps.spark.libs.public.enable=true
  spark.eventLog.enabled=true
  spark.eventLog.dir=/workdir/eventlog/

  # For reading from and writing to MaxCompute
  spark.sql.catalogImplementation=odps
  ```

* **Note**: We strongly recommend using **Spark 3.x or later versions** whenever possible!

## Spark 2.3.0 Parameter Configuration

* `spark.sql.catalogImplementation`  
  + **Value**: `odps`

* `spark.hadoop.odps.cupid.vectorization.enable`  
  + **Recommended**: `true`  
  + **Description**: When set to `true`, enables batch read/write optimizations.

* `spark.hadoop.odps.input.split.size`  
  + **Default**: `256`  
  + **Description**: Controls read concurrency for MaxCompute tables. By default, each partition is split into 256 MB chunks.
