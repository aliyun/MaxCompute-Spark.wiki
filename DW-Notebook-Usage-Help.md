## 1. Using Custom Configurations  
**(Very important — all parameter settings, including Livy and Spark parameters, must be done through this method.)**

> ⚠️ If you receive a message after running `%%maxcompute_spark` indicating that the `dataworks-magic` version needs to be upgraded, **please upgrade first** before using the features below; otherwise, they may not take effect!

1. Set `SparkConf` at startup. For example, configure Livy’s maximum idle time (`config` for Livy-related parameters) and enable the three-level namespace model (`spark_conf` for Spark-related parameters). Other parameters follow the same pattern:
   ```json
   %%maxcompute_spark
   {
       "config": {
           "livy.server.max.idle.time": "10m"
       },
       "spark_conf": {
           "spark.sql.catalog.odps.enableNamespaceSchema": "true"
       }
   }
   ```

2. To modify configurations later, simply re-execute the above code block.  
   > **Note**: Restarting the Spark session will **lose all previous session state**.

## 2. Using OSS Storage

1. Configure OSS access parameters.  
   > **Important**: The `oss_endpoint` **must** use an internal VPC endpoint (e.g., `oss-cn-shanghai-internal.aliyuncs.com`).

   + ❗ **Do NOT set `spark.hadoop.fs.oss.impl` or `spark.hadoop.fs.AbstractFileSystem.oss.impl` in your Notebook**, as this may break OSS access.
   ```json
   %%maxcompute_spark
   {
       "spark_conf": {
           "spark.hadoop.odps.cupid.trusted.services.access.list": "<bucket-name>.<oss-endpoint>",
           "spark.hadoop.fs.oss.accessKeyId": "***",
           "spark.hadoop.fs.oss.accessKeySecret": "***",
           "spark.hadoop.fs.oss.endpoint": "<oss-endpoint>"
       }
   }
   ```

## 3. Using Third-Party Python Packages

1. **Package dependencies** (recommended: use `pyodps-pack`).  
   > **Strongly recommend specifying Python 3.11**, as the Livy Spark Session uses Python 3.11 by default—matching versions avoids compatibility issues.  
   See: [PySpark Python Version and Dependency Support](https://github.com/aliyun/MaxCompute-Spark/wiki/PySpark-Python%E7%89%88%E6%9C%AC%E5%92%8C%E4%BE%9D%E8%B5%96%E6%94%AF%E6%8C%81#3-%E5%88%A9%E7%94%A8-pyodps-pack-%E5%BF%AB%E6%8D%B7%E6%89%93%E5%8C%85)

   ```bash
   # Install pyodps
   pip install pyodps
   ```

   ```bash
   # Prepare requirements.txt, then package
   pyodps-pack -r requirements.txt --python-version=3.11 -o <package-name>
   ```

2. **Upload the package to your MaxCompute project**
   ```sql
   -- Run in odpscmd
   ADD ARCHIVE /path/to/<package-name> -f;
   ```

3. **Configure Spark to use the package**  
   > **Note**:  
   > - Multiple resources in `cupid.resources` are separated by `,`.  
   > - Multiple paths in `PYTHONPATH` are separated by `:`.  
   > - **Critical**: The `packages` subdirectory in `PYTHONPATH` is **specific to `pyodps-pack` output**. If you use other packaging methods, inspect your ZIP structure and adjust `PYTHONPATH` accordingly.  
   >   - Reference: [Data Interoperability Configuration](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE#maxcompute%E6%95%B0%E6%8D%AE%E4%BA%92%E9%80%9A%E9%85%8D%E7%BD%AE)  
   >   - Reference: [Using Custom Python Packages](https://github.com/aliyun/MaxCompute-Spark/wiki/PySpark-Python%E7%89%88%E6%9C%AC%E5%92%8C%E4%BE%9D%E8%B5%96%E6%94%AF%E6%8C%81#%E5%BC%95%E7%94%A8%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89%E7%9A%84python%E5%8C%85)

   ```json
   %%maxcompute_spark
   {
       "spark_conf": {
           "spark.hadoop.odps.cupid.resources": "<your_project>.<package-name>",
           "spark.executorEnv.PYTHONPATH": "./<your_project>.<package-name>/packages",
           "spark.yarn.appMasterEnv.PYTHONPATH": "./<your_project>.<package-name>/packages"
       }
   }
   ```

## 4. Using JAR or Other Resource Packages

1. Upload the resource (e.g., `.tar.gz`):  
   ```sql
   ADD ARCHIVE /path/to/<package-name> -f;
   ```

2. Configure Spark to load the resource (multiple resources separated by `,`):
   ```json
   %%maxcompute_spark
   {
       "spark_conf": {
           "spark.hadoop.odps.cupid.resources": "<your_project>.<package-name>"
       }
   }
   ```
   ✅ This can be **combined with Python package configurations**—just include all in the same `spark_conf`.

## 5. Advanced Configurations

1. **Specify Spark version** (supported versions):
   ```
   spark-3.1.1-odps0.47.0
   spark-3.4.2-odps0.48.0 (default)
   spark-3.5.2-odps0.49.0
   ```
   Example:
   ```json
   %%maxcompute_spark
   {
       "spark_conf": {
           "spark.hadoop.odps.spark.version": "spark-3.4.2-odps0.48.0"
       }
   }
   ```

2. **Disable the default Python 3.11 environment** (if using a custom one):
   ```json
   %%maxcompute_spark
   {
       "spark_conf": {
           "spark.hadoop.odps.spark.alinux3.enabled": "false"
       }
   }
   ```

3. **Use Matplotlib for plotting**:  
   First, package and upload `matplotlib` (see [Section 3](https://github.com/aliyun/MaxCompute-Spark/wiki/DW-Notebook-PySpark-%E4%BD%BF%E7%94%A8OSS%E5%92%8C%E4%B8%89%E6%96%B9%E5%8C%85%E7%AD%89%E5%B8%AE%E5%8A%A9#%E4%B8%89%E4%BD%BF%E7%94%A8%E7%AC%AC%E4%B8%89%E6%96%B9-python-%E5%8C%85)), then plot in your Notebook:
   ```python
   %%spark

   import matplotlib.pyplot as plt
   import io, base64, json
   import matplotlib
   # Optional (recommended for headless environments)
   matplotlib.use('Agg')

   # MUST create figure here (critical step!)
   fig = plt.figure()

   # Example plot
   x = [1, 2, 3, 4]
   y = [20, 22, 19, 23]

   plt.plot(x, y, marker='o', linestyle='--', color='b')
   plt.title("Temperature Change Over Time")
   plt.xlabel("Time")
   plt.ylabel("Temperature")

   # Render plot in Notebook (required Livy magic command)
   %matplot plt
   ```

## 6. Livy-Related Configurations

You may refer to [Apache Livy conf](https://github.com/apache/incubator-livy/tree/master/conf), but **most parameters should not be modified**. The following are safe to adjust:

+ `livy.server.access-control.enabled`  
  + **Default**: `true`  
  + **Description**: Enables access control (recommended to keep enabled).

+ `livy.server.max.alive.time`  
  + **Default**: `3d`  
  + **Description**: Maximum lifetime of the Livy server (supports `s`, `m`, `h`, `d` units).

+ `livy.server.max.idle.time`  
  + **Default**: `1h`  
  + **Description**: Maximum idle time for Livy server. If no Spark sessions exist beyond this time, the server shuts down automatically.

+ `livy.server.session.timeout`  
  + **Default**: `12h`  
  + **Description**: Maximum idle time for a Spark session. If no tasks run within this period, the session is terminated.

+ `livy.server.session.state-retain.sec`  
  + **Default**: `12h`  
  + **Description**: How long a terminated session’s state is retained before being permanently destroyed.

+ `livy.server.session.max-creation`  
  + **Default**: `50`  
  + **Description**: Maximum number of concurrent Spark sessions allowed per Livy server.
