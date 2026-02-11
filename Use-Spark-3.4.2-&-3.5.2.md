## Using Spark 3.4.2 & 3.5.2

### Using Cluster Mode

* **Submitting jobs via DataWorks nodes**: Add the following parameters to specify the Spark version:
  ```
  ## For Spark 3.4.2
  spark.hadoop.odps.spark.version=spark-3.4.2-odps0.48.0

  ## For Spark 3.5.2
  spark.hadoop.odps.spark.version=spark-3.5.2-odps0.48.0
  ```

* **Submitting jobs via Spark client**: Add the following parameters to specify the version.  
  Download the client [spark3.4.2](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.4.2-odps0.48.0/spark-3.4.2-odps0.48.0-client.tar.gz) or [spark-3.5.2](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.5.2-odps0.49.0/spark-3.5.2-odps0.49.0-client.tar.gz)
  ```
  # Enable kube mode and event logging
  spark.hadoop.odps.kube.mode=true
  spark.hadoop.odps.cupid.data.proxy.enable=true
  spark.hadoop.odps.cupid.fuxi.shuffle.enable=true

  ## For Spark 3.4.2
  spark.hadoop.odps.spark.version=spark-3.4.2-odps0.48.0
  ## For Spark 3.5.2
  spark.hadoop.odps.spark.version=spark-3.5.2-odps0.48.0

  spark.hadoop.odps.spark.libs.public.enable=true
  spark.eventLog.enabled=true
  spark.eventLog.dir=/workdir/eventlog/

  # For reading from and writing to MaxCompute
  spark.sql.defaultCatalog=odps
  spark.sql.catalog.odps=org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog
  spark.sql.sources.partitionOverwriteMode=dynamic
  spark.sql.extensions=org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions
  ```

## Parameter Configuration

* `spark.sql.defaultCatalog`  
  + **Value**: `odps`

* `spark.sql.catalog.odps`  
  + **Value**: `org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog`

* `spark.sql.sources.partitionOverwriteMode`  
  + **Value**: `dynamic`

* `spark.sql.extensions`  
  + **Value**: `org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions`

* `spark.sql.catalog.odps.enableNamespaceSchema`  
  + **Default**: `false`  
  + **Description**: Set to `true` if your MaxCompute project has enabled the three-level namespace model (project.schema.table).

* `spark.sql.catalog.odps.enableVectorizedReader`  
  + **Default**: `true`  
  + **Description**: Enables vectorized reading.

* `spark.sql.catalog.odps.enableVectorizedWriter`  
  + **Default**: `true`  
  + **Description**: Enables vectorized writing.

* `spark.sql.catalog.odps.splitSizeInMB`  
  + **Default**: `256`  
  + **Description**: Controls read concurrency for MaxCompute tables. By default, each partition is split into 256 MB chunks.

* `spark.sql.catalog.odps.tableReadProvider`  
  + **Default**: `v1`  
  + **Description**: Must be set to `tunnel` when using local mode.

* `spark.sql.catalog.odps.tableWriteProvider`  
  + **Default**: `v1`  
  + **Description**: Must be set to `tunnel` when using local mode.

* `spark.hadoop.odps.spark.alinux3.enabled`  
  + **Default**: `false`  
  + **Description**: In cluster mode, enables the alinux3 base image with Python 3.11.

* `spark.hadoop.odps.native.engine.enable`  
  + **Default**: `false`  
  + **Description**: In cluster mode, enables Native Engine (Gluten) for accelerated computation. The Native Engine uses the alinux3 base image by default.
