## Using Spark 3.1.1

* **Submitting jobs via DataWorks**: Simply select **Spark 3.x** when creating the node.

* **Submitting jobs via Spark client**: Add the following parameters to specify the version.  
  Download the client [here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.1.1-odps0.47.0/spark-3.1.1-odps0.47.0-client.tar.gz):
  ```
  # Enable kube mode and event logging
  spark.hadoop.odps.kube.mode=true
  spark.hadoop.odps.cupid.data.proxy.enable=true
  spark.hadoop.odps.cupid.fuxi.shuffle.enable=true
  spark.hadoop.odps.spark.version=spark-3.1.1-odps0.47.0
  spark.hadoop.odps.spark.libs.public.enable=true
  spark.eventLog.enabled=true
  spark.eventLog.dir=/workdir/eventlog/

  # For reading from and writing to MaxCompute
  spark.sql.defaultCatalog = odps
  spark.sql.catalog.odps = org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog
  spark.sql.sources.partitionOverwriteMode = dynamic
  spark.sql.extensions = org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions
  ```

* **For PySpark jobs in cluster mode**, additionally configure the following to use Python 3:
  ```
  spark.hadoop.odps.cupid.resources = public.python-3.7.9-ucs4.tar.gz
  spark.pyspark.python = ./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3
  ```

## Spark 3.1.1 Parameter Configuration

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
