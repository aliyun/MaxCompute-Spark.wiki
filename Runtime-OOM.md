<h1 id="1">Common OOM Scenarios</h1>

### How to Monitor Memory Usage of Workers and Master

LogView 2.0 includes the **Sensor** feature, which allows you to monitor real-time memory and CPU usage for both the **Master (Driver)** and each **Worker (Executor)**.

### "Cannot allocate memory"

1. If this error occurs on certain **Executors**, it usually indicates **insufficient off-heap memory**. In this case, increase the `spark.executor.memoryOverhead` parameter.
2. If it occurs on the **Driver**, adjust the `spark.driver.memoryOverhead` parameter.  
   ![image1](resources/OOM1.png)

### `java.lang.OutOfMemoryError: Java heap space`

This error in an **Executor** typically means **insufficient heap memory**. Solutions include:
- Increasing executor heap memory (`spark.executor.memory`), or  
- Reducing the number of cores per executor (`spark.executor.cores`) to lower concurrent task pressure.

### "No route to host: workerd*********" or "Could not find CoarseGrainedScheduler"

These errors often indicate that **certain Executors have crashed due to OOM**, causing the Driver to lose connection with them.

<h1 id="2">OOM Resolution Strategies</h1>

1. **Reduce executor parallelism**: Lower `spark.executor.cores`. Since multiple concurrent tasks share the same executor memory, reducing parallelism increases available memory per task and alleviates memory pressure.
2. **Increase memory per executor**: Raise `spark.executor.memory` (and optionally `memoryOverhead`).
3. **Increase partition count**: More partitions reduce data load per task/executor, distributing memory usage more evenly.
4. **Address data skew**: Skewed data can cause a single task to consume excessive memory while others remain idle. Use techniques like salting or custom partitioning to balance data distribution.
