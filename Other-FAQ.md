This document lists common issues and error codes. Users can quickly search this page by keywords to find corresponding solutions. If your issue isn’t covered, please contact the development team for support.

Refer to: [How to View Driver ERROR Logs](https://github.com/aliyun/MaxCompute-Spark/wiki/05.-%E4%BD%9C%E4%B8%9A%E8%AF%8A%E6%96%AD)

## Project Self-Checklist !!! (Highly Recommended) !!!

* **Check `pom.xml`**

  ```xml
  <dependency>
      <groupId>org.apache.spark</groupId>
      <artifactId>spark-core_${scala.binary.version}</artifactId>
      <version>${spark.version}</version>
      <scope>provided</scope> <!-- Dependencies like spark-xxxx_${scala.binary.version} MUST use 'provided' scope -->
  </dependency>
  ```

* **Hard-coded `spark.master` in main class**

  ```scala
  val spark = SparkSession
        .builder()
        .appName("SparkPi")
        .config("spark.master", "local[4]") // ❌ Error if submitting via yarn-cluster mode—remove this line!
        .getOrCreate()
  ```

* **Main Scala class must be an `object`, not a `class`**

  ```scala
  object SparkPi { // ✅ Must be 'object'. Some users accidentally create a 'class' in IDEs, causing the main method to fail loading.
    def main(args: Array[String]) {
      val spark = SparkSession
        .builder()
        .appName("SparkPi")
        .getOrCreate()
  ```

* **Hard-coded configurations in main class**

  ```scala
  val spark = SparkSession
        .builder()
        .appName("SparkPi")
        .config("key1", "value1")
        .config("key2", "value2")
        .config("key3", "value3")
        ... // ❌ Avoid hard-coding MaxCompute configs in code—they may not take effect!
        .getOrCreate()

  // ✅ Strongly recommend: Place all configs in spark-defaults.conf when using yarn-cluster mode.
  ```

## User signature does not match

```
Stack trace:
Invalid signature value - User signature does not match

Solution:
Usually caused by incorrect values for:
  spark.hadoop.odps.access.id
  spark.hadoop.odps.access.key
in spark-defaults.conf. Recheck your AccessKey in the Alibaba Cloud console and ensure no copy-paste errors occurred.
```

## You have NO privilege 'odps:CreateResource'

```
Stack trace:
com.aliyun.odps.OdpsException: ODPS-0420095: 
Access Denied - Authorization Failed [4019], You have NO privilege 'odps:CreateResource' on {acs:odps:*:projects/*}

Solution:
The AccessKey used lacks required permissions. Ask the project owner to grant privileges:

GRANT CreateInstance, CreateResource, ReadResource ON PROJECT <projectName> TO USER <userId>;

See authorization syntax:  
https://help.aliyun.com/document_detail/27935.html?spm=a2c4g.11186623.6.847.29642ab5zftWuB
```

## The task is not in release range: CUPID

```
Stack trace:
The task is not in release range: CUPID

Solution:
Scan the QR code above via DingTalk. This usually means MaxCompute Spark isn’t enabled in your region—contact developers to activate it.
```

## No space left on device

```
Stack trace:
No space left on device

Solution:
Spark uses local SSD disks for storage (one per Driver/Executor) for shuffle and BlockManager overflow data.  
Disk size is controlled by `spark.hadoop.odps.cupid.disk.driver.device_size` (default: 20 GB, max: 100 GB).  

If the error persists at 100 GB, investigate:
1. **Data skew**: Uneven data distribution during shuffle/cache.
2. Reduce per-executor concurrency (`spark.executor.cores`) and increase executor count (`spark.executor.instances`).
```

## ClassNotFoundException

```
Stack trace:
java.lang.ClassNotFoundException: xxxx.xxx.xxxxx

Solution:
1. Run `jar -tf <your-job.jar> | grep <ClassName>` to check if the class exists in your JAR.
2. Typically caused by incorrect `pom.xml` dependencies or not using a shaded JAR.

💡 When submitting Spark jobs, **always use the JAR with "shaded" in its name**—this ensures all dependencies are bundled.
```

## JAR Version Conflict Errors

```
Stack trace:
User class threw exception: java.lang.NoSuchMethodError

Solution:
1. Locate the conflicting class in `$SPARK_HOME/jars/` (e.g., `grep <ClassName> $SPARK_HOME/jars/*.jar`).
2. In your project root, run `mvn dependency:tree` to inspect all dependencies.
3. Use Maven exclusions to remove conflicting transitive dependencies.
4. Recompile and resubmit.

(Search online for Maven exclusion examples if needed.)
```

## Shutdown hook called before final status was reported

```
Symptom:
Job fails immediately after submission:  
"App Status: SUCCEEDED, diagnostics: Shutdown hook called before final status was reported."

Solution:
Your main method exited without requesting cluster resources. Common causes:
- Forgot to create a `SparkContext`.
- Hard-coded `spark.master=local` in code.
```

## Chinese Character Encoding Issues

```
Symptom:
Garbled Chinese output in Spark job logs.

Solution:
Add these configurations:
  --conf "spark.executor.extraJavaOptions=-Dfile.encoding=UTF-8 -Dsun.jnu.encoding=UTF-8"
  --conf "spark.driver.extraJavaOptions=-Dfile.encoding=UTF-8 -Dsun.jnu.encoding=UTF-8"

For PySpark jobs, also set:
  spark.yarn.appMasterEnv.PYTHONIOENCODING=utf8
  spark.executorEnv.PYTHONIOENCODING=utf8

And add this to the top of your Python script:
  # -*- coding: utf-8 -*-
  import sys
  reload(sys)
  sys.setdefaultencoding('utf-8')
```

## Table or View Not Found

```
Symptom:
Table or view not found: xxx

Solution:
1. Verify the table exists in the project.
2. If it exists, check if Hive catalog is accidentally enabled.  
   ❌ Remove `.enableHiveSupport()` from your SparkSession builder:
     spark = SparkSession.builder.appName(...).getOrCreate()  // ✅ Correct
```

## com.aliyun.odps.cupid.CupidException: Row Not Found

```
Cause:
Mismatch between the configured `spark.hadoop.odps.project.name` and the actual project where the job runs.  
✅ Note: This parameter must be the **job-running project**, not the table’s source project.
```

## How to Reference a JAR as a Resource?

**Answer**: Use `spark.hadoop.odps.cupid.resources` to reference JARs as MaxCompute resources. Example:  
`spark.hadoop.odps.cupid.resources = projectname.xx0.jar,projectname.xx1.jar`  
(Resources can be shared
