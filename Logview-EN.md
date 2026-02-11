After submitting a MaxCompute Spark job, the client outputs a **LogView URL** for job diagnostics. The following section explains how to use LogView.

<h1 id="1">Diagnosing Jobs with LogView</h1>

A URL starting with `logview.odps.aliyun.com` is called **LogView**, which provides the following key features:

* Retrieve job type, status, and scheduling information for all nodes (including start/stop times), as shown below:

![image1](resources/logview-1.png)

* View real-time CPU and memory usage of the Driver and each Executor (via the **Sensor** feature in the interface).
* Access standard output and error logs for each node:
  - It is recommended to print Spark job results to **StdOut**.
  - Spark’s log4j logs are output to **StdErr** by default.
  - Specifically:
    + **Driver logs** correspond to **Driver StdOut/StdErr** in LogView.
    + **Executor logs** correspond to **Executor StdOut/StdErr** in LogView.
    + Logs printed via logging frameworks (e.g., log4j) appear in **StdErr**.
    + Logs printed via `System.out.println()` appear in **StdOut**.

![image2](resources/logview-4.png)

### Troubleshooting with LogView

* When opening LogView, first check **Driver StdErr/StdOut** for errors—critical issues usually appear here:
  + **Timeouts when connecting to external services**: Refer to the [VPC access documentation](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91VPC) to verify your job configuration.
  + **"Class or method not found" errors**: Check your job packaging against the [class conflict troubleshooting guide](https://github.com/aliyun/MaxCompute-Spark/wiki/Java-Scala%E7%B1%BB%E5%86%B2%E7%AA%81%E9%97%AE%E9%A2%98).
  + **Executor connection failures or "chunk not found" errors**: Inspect Executor logs for potential **OOM (Out-of-Memory)** issues—see the [OOM troubleshooting guide](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%BF%90%E8%A1%8C%E6%97%B6OOM%E9%97%AE%E9%A2%98).
  + **"System internal error" messages**: These may stem from misconfiguration or platform-side issues; escalate to development teams if needed.

* If an **Executor exits abnormally**, its status in LogView will be **Failed**—prioritize reviewing logs from these workers.

* Use **Sensor** to monitor resource usage:
  + Sensor provides visual monitoring of running Spark processes. Each worker (Executor) and master (Driver) has its own monitoring chart, accessible via LogView as shown below:
    ![image1](resources/logview1.jpg)

  + After opening Sensor, you’ll see CPU and memory usage over the lifecycle of the Driver/Executor:
    + **cpu_plan / mem_plan** (blue lines): Represent the CPU and memory resources requested by the user.
    + **cpu_usage**: Shows actual CPU utilization during job execution.
    + **memory_usage**: Shows actual memory utilization during job execution.
    ![image2](resources/logview2.jpg)

  + **Memory Metrics**:
    + **mem_rss**: Represents the resident memory used by the process—this is the actual physical memory consumed by the Spark task. Users should monitor this closely:
      - If **mem_rss exceeds the allocated memory**, OOM may occur, causing the Driver/Executor to terminate.
      - If **mem_rss is significantly lower than allocated memory**, consider reducing memory requests to optimize resource usage and reduce costs.
    + **mem_cache (page_cache)**: Used by the system to cache disk data in memory, reducing I/O. This is managed automatically by the OS and typically does not require user intervention—even if it consumes large amounts when host memory is abundant.
    ![image2](resources/logview3.jpg)