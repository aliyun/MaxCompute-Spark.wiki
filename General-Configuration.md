# Configuration for Each Spark Version

- [Spark-2.3.0](https://github.com/aliyun/MaxCompute-Spark/wiki/Use-Spark-2.3.0)  
- [Spark-2.4.5](https://github.com/aliyun/MaxCompute-Spark/wiki/Use-Spark-2.4.5)  
- [Spark-3.1.1](https://github.com/aliyun/MaxCompute-Spark/wiki/Use-Spark-3.1.1)  
- [Spark-3.4.2 & 3.5.2](https://github.com/aliyun/MaxCompute-Spark/wiki/Use-Spark-3.4.2-&-3.5.2)

## MaxCompute Account-Related Configurations

* `spark.hadoop.odps.project.name`  
  + **Default**: None  
  + **Description**: MaxCompute project name. When submitting jobs via DataWorks, the default value is sufficient—no explicit configuration needed.

* `spark.hadoop.odps.access.id`  
  + **Default**: None  
  + **Description**: MaxCompute Access ID. No configuration required when submitting via DataWorks.

* `spark.hadoop.odps.access.key`  
  + **Default**: None  
  + **Description**: MaxCompute Access Key. No configuration required when submitting via DataWorks.

* `spark.hadoop.odps.access.security.token`  
  + **Default**: None  
  + **Description**: MaxCompute STS token. No configuration required when submitting via DataWorks.

* `spark.hadoop.odps.end.point`  
  + **Recommended**: Use the region-specific public or VPC endpoint. See documentation:  
    [Endpoint Reference (Public Network)](https://help.aliyun.com/zh/maxcompute/user-guide/endpoints?spm=a2c4g.11186623.0.i2#section-f2d-51y-5db) and  
    [Endpoint Reference (VPC Network)](https://help.aliyun.com/zh/maxcompute/user-guide/endpoints?spm=a2c4g.11186623.0.i2#section-oit-45y-23z)  
  + **Example**: `Hangzhou Region: https://service.cn-hangzhou-vpc.maxcompute.aliyun-inc.com/api`  
  + **Description**: Must be set to either a public or VPC endpoint based on the network environment of your Spark client. No configuration needed for DataWorks submissions.

* `spark.hadoop.odps.runtime.end.point`  
  + **Recommended**: Use the region-specific inter-cloud-product endpoint. See:  
    [Endpoint Reference (Inter-Cloud-Product Connection)](https://help.aliyun.com/zh/maxcompute/user-guide/endpoints?spm=a2c4g.11186623.0.i2#ac5711feda0wk:~:text=%E4%BA%A7%E5%93%81%E4%BA%92%E8%81%94-,EndPoint,-%E9%99%84%E5%BD%95%EF%BC%9A%E6%8E%A7%E5%88%B6%E5%8F%B0%E6%9F%A5%E7%9C%8B)  
  + **Example**: `Hangzhou Region: https://service.cn-hangzhou-intranet.maxcompute.aliyun-inc.com/api`  
  + **Description**: Must be set to the inter-cloud-product endpoint. No configuration needed for DataWorks submissions.

## Special Configurations for MaxCompute Spark (Submission, Version, Logging, etc.)

* `spark.hadoop.odps.kube.mode`  
  + **Default**: `false`  
  + **Description**: Indicates whether to submit jobs in Kubernetes (k8s) mode. MaxCompute Spark has fully migrated to kube mode; the legacy Cupid mode will be deprecated.  
  + **Note**: **New users must enable this option.**

* `spark.hadoop.odps.cupid.data.proxy.enable`  
  + **Default**: `false`  
  + **Description**: Enables MaxStorage for data read/write interfaces.  
  + **Note**: **Must be enabled when using kube mode; otherwise, kube mode may not function properly.**

* `spark.hadoop.odps.cupid.fuxi.shuffle.enable`  
  + **Default**: `false`  
  + **Description**: Enables Fuxi Shuffle Service during shuffle operations to avoid local disk overflow.  
  + **Note**: **Recommended for large-scale jobs or when encountering "disk full" issues.**

* `spark.hadoop.odps.spark.version`  
  + **Default**: None  
  + **Description**: Specifies the Spark version used for job submission. Available versions are listed in [Feature Releases](https://github.com/aliyun/MaxCompute-Spark/wiki/%E5%8A%9F%E8%83%BD%E5%8F%91%E5%B8%83).  
  + **Example**: `spark-3.1.1-odps0.35.0`  
  + **Note**: **When submitting via Spark client, you must also set `spark.hadoop.odps.spark.libs.public.enable` to `true`.**

* `spark.hadoop.odps.spark.libs.public.enable`  
  + **Default**: `false`  
  + **Description**: When set to `true`, Spark libraries are fetched from the server instead of being uploaded, accelerating job startup.  
  + **Note**: **Requires `spark.hadoop.odps.spark.version` to be explicitly configured to take effect.**

* `spark.eventLog.enabled`  
  + **Default**: `false`  
  + **Description**: Enables event logging for Spark UI history viewing.  
  + **Note**: **Recommended for troubleshooting. In kube mode, must be used with `spark.eventLog.dir`.**

* `spark.eventLog.dir`  
  + **Default**: `/tmp/spark-events/` or `/workdir/eventlog` (varies by version)  
  + **Description**: Specifies the storage path for event logs. Without proper configuration, event logs cannot be uploaded for history viewing.  
  + **Note**: **In kube mode, it is recommended to explicitly set this to `/workdir/eventlog/`.**

## Spark Resource Allocation Configurations

* `spark.executor.instances`  
  + **Default**: `1`  
  + **Description**: Number of executor workers.

* `spark.executor.cores`  
  + **Default**: `1`  
  + **Description**: CPU cores per executor.

* `spark.executor.memory`  
  + **Default**: `2g`  
  + **Description**: Memory per executor.

* `spark.driver.cores`  
  + **Default**: `1`  
  + **Description**: CPU cores for the driver.

* `spark.driver.memory`  
  + **Default**: `2g`  
  + **Description**: Memory for the driver.

* `spark.executor.memoryOverhead`  
  + **Default**: Refer to Apache Spark community defaults  
  + **Description**: Off-heap memory overhead per executor. Increase this value if off-heap usage is high to prevent OOM kills.  
  + **Note**: **Total executor memory = `spark.executor.memory` + `spark.executor.memoryOverhead`.**

* `spark.driver.memoryOverhead`  
  + **Default**: Refer to Apache Spark community defaults  
  + **Description**: Off-heap memory overhead for the driver. Increase if off-heap usage is high to prevent OOM kills.  
  + **Note**: **Total driver memory = `spark.driver.memory` + `spark.driver.memoryOverhead`.**

* `spark.hadoop.odps.cupid.disk.driver.device_size`  
  + **Default**: `20g`  
  + **Description**: Size of the local SSD disk. Increase if encountering "No space left on device" errors (maximum supported: 100g).  
  + **Note**: **Must be configured in `spark-defaults.conf` or DataWorks configuration items—cannot be set in code.**

## MaxCompute Read/Write Related Configurations

> **Note**: The following configurations prefixed with `spark.sql.catalog.odps` are **only available in Spark 3.x**!

* `spark.sql.catalog.odps.tableReadProvider`  
  + **Default**: `v1`  
  + **Description**: Must be set to `tunnel` when using local mode.

* `spark.sql.catalog.odps.tableWriteProvider`  
  + **Default**: `v1`  
  + **Description**: Must be set to `tunnel` when using local mode.

* `spark.sql.catalog.odps.metaCacheSize`  
  + **Default**: `100`  
  + **Description**: Maximum number of metadata entries cached (including project, schema, and table metadata). Not recommended to change.

* `spark.sql.catalog.odps.metaCacheExpireSeconds`  
  + **Default**: `30`  
  + **Description**: Metadata cache expiration time in seconds. Increasing may cause stale reads unless tables are static and frequently accessed.

* `spark.sql.catalog.odps.viewCacheExpireSeconds`  
  + **Default**: `3600`  
  + **Description**: View metadata cache expiration time in seconds. Not recommended to modify.

* `spark.sql.catalog.odps.enableVectorizedReader`  
  + **Default**: `true`  
  + **Description**: Enables vectorized reading. Not recommended to change.

* `spark.sql.catalog.odps.enableVectorizedWriter`  
  + **Default**: `true`  
  + **Description**: Enables vectorized writing. Not recommended to change.

* `spark.sql.catalog.odps.columnarReaderBatchSize`  
  + **Default**: `4096`  
  + **Description**: Number of rows per batch during reading.

* `spark.sql.catalog.odps.columnarWriterBatchSize`  
  + **Default**: `4096`  
  + **Description**: Number of rows per batch during writing.

* `spark.sql.catalog.odps.splitParallelism`  
  + **Default**: `-1`  
  + **Description**: Parallelism for storage splits. Only takes effect if > 0.  
  + **Note**: **Do not set this option casually!** By default, `splitByRowOffset` or `splitByByteSize` is used, which produces more appropriate split sizes.

* `spark.sql.catalog.odps.splitSizeInMB`  
  + **Default**: `256`  
  + **Description**: Split size in MB. Decrease to increase read concurrency; increase to reduce it.

* `spark.sql.catalog.odps.enableExternalProject`  
  + **Default**: `false`  
  + **Description**: Enables support for external projects.

* `spark.sql.catalog.odps.enableExternalTable`  
  + **Default**: `false`  
  + **Description**: Enables support for external tables.

* `spark.sql.catalog.odps.tableCompressionCodec`  
  + **Default**: `none`  
  + **Description**: Compression codec for tables. Supported values: `lz4_frame`, `zstd`.

* `spark.sql.catalog.odps.enableNamespaceSchema`  
  + **Default**: `false`  
  + **Description**: Enables MaxCompute schema support.

* `spark.sql.catalog.odps.defaultSchema`  
  + **Default**: `default`  
  + **Description**: Default schema name. Not recommended to change.

* `spark.sql.catalog.odps.writerChunkSize`  
  + **Default**: `4194304` (4 MB)  
  + **Description**: Chunk size in bytes for writing.

* `spark.sql.catalog.odps.writerMaxRetries`  
  + **Default**: `10`  
  + **Description**: Maximum number of write retries on failure.

* `spark.sql.catalog.odps.writerRetrySleepIntervalMs`  
  + **Default**: `10000`  
  + **Description**: Retry interval in milliseconds after a write failure.

* `spark.sql.catalog.odps.writerBlocks`  
  + **Default**: `20000`  
  + **Description**: Maximum number of blocks allowed for writing.

* `spark.sql.catalog.odps.splitSessionParallelismEnable`  
  + **Default**: `true`  
  + **Description**: Enables parallel data reading at the partition level.

* `spark.sql.catalog.odps.splitSessionParallelism`  
  + **Default**: `1`  
  + **Description**: Number of parallel threads for partition-level reading.  
  + **Note**: **Generally not a performance bottleneck. Only adjust if the number of pruned partitions remains very high.**

* `spark.sql.catalog.odps.splitMaxFileNum`  
  + **Default**: `0` (unlimited)  
  + **Description**: Maximum number of files per split.  
  + **Note**: **If too many small files cause long split read times, set this to increase split count and improve read parallelism.**

* `spark.sql.catalog.odps.splitMaxWaitTime`  
  + **Default**: `15` (minutes)  
  + **Description**: Maximum wait time for split generation. Increase if split creation takes too long.

* `spark.sql.catalog.odps.enableFilterPushDown`  
  + **Default**: `false`  
  + **Description**: Enables predicate pushdown at the Spark layer.

* `spark.sql.catalog.odps.enableDeltaInsertDeduplicate`  
  + **Default**: `false`  
  + **Description**: Enables deduplication within partitions. Automatically enabled for transactional overwrite writes.

* `spark.sql.catalog.odps.maxFieldSizeInMB`  
  + **Default**: `-1` (equivalent to 8 MB)  
  + **Description**: Maximum field size (in MB) for `varchar`/`char`/`string`/`binary` types.  
  + **Note**: **Hard upper limit is governed by the project-level parameter `odps.sql.cfile2.field.maxsize`.**

> **Note**: The following settings are **only recommended for Spark ≥ 3.4**; they have no effect in earlier versions.

* `spark.sql.catalog.odps.splitReaderNum`  
  + **Default**: `1`  
  + **Description**: Number of concurrent readers. Can improve read speed when CPU is not the bottleneck.  
  + **Note**: **Not recommended to exceed 4. Optimal value should be near CPU saturation point—higher values may degrade performance. Effective regardless of `asyncRead` or `batchReused` settings.**

* `spark.sql.catalog.odps.enableBatchReused`  
  + **Default**: `true`  
  + **Description**: Reuses batches to reduce memory consumption during reads.  
  + **Note**: **When `asyncRead=true` and `readNum=1`, this is ignored and batch reuse is disabled to simulate buffer reading. If set to `false`, enable async read to trade memory for speed—but monitor memory usage carefully.**

* `spark.sql.catalog.odps.enableAsyncRead`  
  + **Default**: `false`  
  + **Description**: Enables asynchronous reading to accelerate I/O at the cost of additional memory.  
  + **Note**: **Best used in combination with `readerNum` and `batchReused` for optimal efficiency. See `asyncQueueSize` for detailed tuning guidance.**

* `spark.sql.catalog.odps.asyncQueueSize`  
  + **Default**: `8`  
  + **Description**: Buffer size for async reading. Monitor memory usage.  
  + **Note**:  
    - If `asyncRead=true` and `batchReused=false`, this is the actual queue size (**ensure `queueSize ≥ readerNum`**).  
    - If `batchReused=true`, the effective queue size equals `readerNum`.  
    - **Do not enable `batchReused` when `asyncRead=true` and `readNum=1`** (see `enableBatchReused` note for rationale).

* `spark.sql.catalog.odps.enhanceWriteCheck`  
  + **Default**: `false`  
  + **Description**: Enables correctness validation during writes.

* `spark.sql.catalog.odps.dynamicPartitionLimit`  
  + **Default**: `512`  
  + **Description**: Maximum number of dynamic partitions allowed during write.

* `spark.sql.catalog.odps.streamingWriteLimit`  
  + **Default**: `60` (seconds)  
  + **Description**: Throttling interval (in seconds) for creating write sessions in streaming writes. Minimum allowed: 30 seconds.

## MaxCompute Data Interoperability Configurations

* `spark.hadoop.odps.cupid.resources`  
  + **Description**: Specifies [MaxCompute resources](https://help.aliyun.com/document_detail/27831.html?spm=5176.11065259.1996646101.searchclickresult.d55650ea0QU1qd&aly_as=45TiiTdO2) required by the job, formatted as `<projectname>.<resourcename>`. Multiple resources can be specified, separated by commas.  
  + **Example**: `spark.hadoop.odps.cupid.resources=public.python-python-2.7-ucs4.zip,public.myjar.jar`  
  + **Usage**: Resources must first be uploaded to the target project (see [Upload Resources](https://github.com/aliyun/MaxCompute-Spark/wiki/Spark-on-Dataworks#%E8%B5%84%E6%BA%90%E4%B8%8A%E4%BC%A0)). Once specified, they are automatically downloaded to the `/workdir` directory of both driver and executors.  
    - If the resource is named `examples.tar.gz` (without renaming), it will be extracted to `/workdir/examples.tar.gz/sub/...`.  
    - If renamed to `examples`, it will be extracted to `/workdir/examples/sub/...`.  
    The final path depends on the resource filename and internal directory structure.  
  + **Renaming Syntax**: Use `<projectname>.<resourcename>:<newresourcename>`  
  + **Renaming Example**: `spark.hadoop.odps.cupid.resources=public.myjar.jar:myjar.jar`  
  + **Note**: **This configuration must be placed in `spark-defaults.conf` or DataWorks configuration items—it will not work if set in code.**

## Other MaxCompute Configurations

* `spark.hadoop.odps.cupid.eni.enable` & `spark.hadoop.odps.cupid.eni.info`  
  + **Description**: Used for VPC configuration. See [Accessing Alibaba Cloud VPC](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91VPC).

* `spark.hadoop.odps.cupid.trusted.services.access.list`  
  + **Default**: None  
  + **Description**: Configure this if network connectivity fails when accessing inter-cloud-product endpoints from Spark clusters. See [Accessing OSS](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91OSS#%E7%BD%91%E7%BB%9C%E7%99%BD%E5%90%8D%E5%8D%95%E9%85%8D%E7%BD%AE).

* `spark.hadoop.odps.cupid.smartnat.enable`  
  + **Default**: `false`  
  + **Description**: Enables public internet access.

* `spark.hadoop.odps.cupid.internet.access.list`  
  + **Default**: None  
  + **Description**: When public internet access is enabled, a whitelist must be configured to allow access. See [Accessing Public Internet](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E5%85%AC%E7%BD%91).

* `spark.hadoop.odps.spark.alinux3.enabled`  
  + **Default**: `false`  
  + **Description**: In cluster mode, enables the use of alinux3 base image with Python 3.11.

* `spark.hadoop.odps.native.engine.enable`  
  + **Default**: `false`  
  + **Description**: In cluster mode, enables Native Engine (Gluten) for accelerated computation. Uses alinux3 base image by default.

* `spark.hadoop.odps.spark.metrics.enable`  
  + **Default**: `false`  
  + **Description**: Enables internal metric collection in Spark for more accurate monitoring data.
