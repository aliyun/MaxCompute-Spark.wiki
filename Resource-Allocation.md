<h1 id="1">Resource Allocation</h1>

When submitting Spark jobs, users typically need to pay attention to the following types of resources:

* **Number of Executors**  
* **Executor Memory**  
* **Executor Cores**  
* **Driver Memory**  
* **Driver Cores**  
* **Local SSD Disk (Network-Attached Disk)**  

### Executor-Related Parameters

* `spark.executor.instances`  
  + Total number of executors requested. For typical jobs, a few dozen (e.g., 10–50) are sufficient. For large-scale data processing, you may request more—ranging from 100 to over 2,000.

* `spark.executor.cores`  
  + Number of CPU cores per executor, which determines how many tasks can run concurrently within that executor.  
  + The maximum parallelism of a Spark job equals: `executor count × executor cores`.

* `spark.executor.memory`  
  + Heap memory allocated to each executor (equivalent to the JVM `-Xmx` parameter).

* `spark.executor.memoryOverhead`  
  + Off-heap memory for each executor (default unit: MB), used for JVM overhead, strings, NIO buffers, etc.  
  + Default value: `max(executor memory × 0.1, 384 MB)`.  
  + If you encounter **"Cannot allocate memory"** errors, it’s often due to insufficient off-heap memory—consider increasing this value.  
  + **Note**: Total memory per executor = `spark.executor.memory` + `spark.executor.memoryOverhead`.

### Driver-Related Parameters

* `spark.driver.cores`  
* `spark.driver.memory`  
* `spark.driver.memoryOverhead`  
* `spark.driver.maxResultSize`  
  + Default: `1g`. Controls the maximum amount of data that worker nodes can send back to the driver. If exceeded, the driver will terminate execution.

### Local SSD Disk Parameter

* `spark.hadoop.odps.cupid.disk.driver.device_size`  
  + Size of the local SSD disk (network-attached storage). Default: `20g`.  
  + Spark uses this disk for local storage: both the Driver and each Executor have their own disk, which stores shuffle data and BlockManager overflow data.  
  + If you see **"No space left on device"**, increase this value (maximum supported: `100g`).  
    If the error persists even at 100g, investigate possible causes:
    1. **Data skew**: Data is unevenly distributed during shuffle or caching.
    2. Reduce concurrency per executor (`spark.executor.cores`).
    3. Increase the number of executors (`spark.executor.instances`).  
  + **Note**: This parameter **must be configured in `spark-defaults.conf` or in DataWorks configuration items—it cannot be set in code**.

<h1 id="2">How to Set Resource Parameters Reasonably</h1>

* It is recommended to allocate resources at a **memory-to-CPU ratio of 4:1**, i.e., **4 GB memory per core**. Also, avoid assigning more than **8 cores per executor**.

* Users can monitor real-time memory and CPU usage via the **Sensor** tab for Master (Driver) or Worker (Executor) in LogView:  
  ![sensor](resources/fuxisensor.png)

* Pay special attention to **`mem_rss`**, which shows actual physical memory usage by the Driver or Executor. Use this metric to decide whether to increase or decrease memory allocation:  
  ![sensor](resources/fuxisensor2.png)

<h1 id="3">Resource Waiting</h1>

### Important Notes
* **Do not set `spark.master` in your code** (after local-mode debugging, remove any `spark.master=local[*]` configuration from your code).

### How to Control Job Submission Until Sufficient Resources Are Acquired

* Resource acquisition is an ongoing process. Spark does **not wait** until all requested executors are available before starting task execution. You can control the submission timing using:

  + `spark.scheduler.maxRegisteredResourcesWaitingTime`: Maximum time to wait for resource registration before starting the job (default: `30s`).  
  + `spark.scheduler.minRegisteredResourcesRatio`: Minimum ratio of acquired resources to requested resources before job starts (default: `0.8`).

### Possible Reasons for Failing to Acquire Resources

* **Prepaid users**: Requested resources exceed the quota purchased. Check your resource quota in the Alibaba Cloud Console ("Guanjia").
* **Postpaid users**: Must compete for available cluster resources (best-effort allocation).

### Solutions for Resource Acquisition Failure

* Adjust job resource requests: reduce total executor count or per-executor memory.
* Schedule jobs during off-peak hours to improve resource availability.

### Common Symptoms When Resources Cannot Be Acquired

* Driver logs typically show:
  ```
  WARN YarnClusterScheduler: Initial job has not accepted any resources; 
  check your cluster UI to ensure that workers are registered and have sufficient resources
  ```
  ![](resources/资源申请1.png)

* In **LogView**, only the Driver appears—**zero Executors** are shown.
* In **Spark UI**, only the Driver is visible—**no Executors** are listed.  
  ![](resources/资源申请2.png)
