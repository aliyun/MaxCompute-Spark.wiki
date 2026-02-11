After opening the MaxCompute Spark LogView URL, you can obtain the **Spark UI** link. Spark UI is a critical tool from open-source Spark for job diagnostics. The following section explains how to use Spark UI.

<h1 id="2">Diagnosing Jobs with Spark UI</h1>

### Spark Web UI and Spark History Server

You can find links to the **Spark UI** and **History Server** in the **Summary** module of LogView:

* **Spark Web UI**: Only accessible while the job is running. It provides real-time information such as job progress and thread stacks.
* **Spark History Server**: Accessible after the job completes, with a slight delay.  
  + **Note**: In **kube mode**, to view the History Server, you must configure the following event log parameters:
    ```
    (Required) spark.eventLog.enabled = true 
    (Required) spark.eventLog.dir = /workdir/eventlog/
    (Optional) spark.eventLog.compress = true
    (Optional) spark.eventLog.overwrite = true
    ```

![image6](resources/logview-3.png)

* Opening this link displays the **Spark Web UI** in your browser:  
  ![image7](resources/jobview-1.jpg)

* Click the **Environment** tab to verify that all Spark configurations are correctly applied:  
  ![image8](resources/jobview-2.jpg)

* Click the **Executors** tab to check for **dead nodes** or perform **thread dumps**:  
  ![image9](resources/sparkui-1.jpg)

* Click the **StdOut** button to view the node’s standard output (e.g., job results):  
  ![image10](resources/jobview-4.jpg)

* Click the **StdErr** button to view the node’s log4j logs:  
  ![image11](resources/jobview-5.jpg)

### Diagnosing Stuck or Slow Jobs Using Spark UI

Spark UI allows you to inspect running tasks and their states. On the Executors page, you can capture thread stack snapshots via the **Thread Dump** button for each Executor.

* Open the live Spark UI and navigate to the **Executors** tab:  
  ![image12](resources/sparkui-2.jpg)

* Determine whether the **Driver** or an **Executor** thread is stuck:
  - As shown in the example above, **Executor 59** still has one **Active Task**, indicating a task is still running. In this case, click **Thread Dump** on that Executor to inspect its thread stack.
  - If **all Active Tasks are 0**, all Executors are idle, and the job is likely stuck in the **Driver’s execution logic**. Click **Thread Dump** on the **Driver** to examine its thread stack.

* A typical **Driver main thread** looks like this:  
  ![image13](resources/sparkui-3.jpg)

* A typical **Executor task execution thread** looks like this:  
  ![image14](resources/sparkui-4.jpg)
