Scenarios requiring external files include:
+ Your job needs to read configuration files.
+ Your job requires additional JAR packages or Python libraries.

<h1 id="1">How to Upload Files</h1>

There are two ways to upload files:

* Uploading via Spark parameters  
* Uploading via MaxCompute Resources

### Spark Parameters

MaxCompute Spark supports native Apache Spark options such as `--jars` and `--py-files`. These parameters allow you to upload files at job submission time, and the files will be placed in the working directory of both the Driver and Executors during execution.

**Uploading files in different runtime modes:**

* **Via Spark client**: Use `spark-submit` command-line arguments directly.

<pre>
**Important Notes**
* The `--jars` option uploads specified JAR files to the current working directory of both Driver and Executors. Multiple files are comma-separated. These JARs are automatically added to the classpath, and can be referenced in your Spark application as `"./your_jar_name"`, consistent with open-source Spark behavior.
* The `--files` and `--py-files` options upload regular files or Python files to the current working directory of Driver and Executors (comma-separated). They can be referenced directly as `"./your_file_name"`, consistent with open-source Spark.
* The `--archives` option behaves <b>slightly differently</b> from open-source Spark:  
  - Format: `xxx#yyy` (multiple archives separated by commas).  
  - Specified archive files (e.g., `.zip`) are extracted into a <b>subdirectory</b> under the current working directory of Driver and Executors.  
  - Example: If configured as `xx.zip#yy`, access contents via `"./yy/..."`.  
    If configured as just `xx.zip`, access via `"./xx.zip/..."`.  
  - ⚠️ If you need the archive contents extracted **directly into the current working directory** (so you can reference `"./xxx/..."`), use the <b>`spark.hadoop.odps.cupid.resources`</b> configuration described below instead.
</pre>

* **Via DataWorks**: Add required resources to your node. See [documentation](https://github.com/aliyun/MaxCompute-Spark/wiki/Spark-on-Dataworks-EN).

### MaxCompute Resource

MaxCompute Spark provides the `spark.hadoop.odps.cupid.resources` parameter to directly reference resources stored in MaxCompute. These resources are downloaded to the working directory of the Driver and Executors at runtime.

**Usage Steps:**
```
1. Upload your file using the MaxCompute client (maximum file size: 500 MB).
2. In your Spark job configuration, add the `spark.hadoop.odps.cupid.resources` parameter.
   Format: <projectname>.<resourcename>
   For multiple files, separate them with commas.
```

#### Details of `spark.hadoop.odps.cupid.resources`

+ **Description**: Specifies [MaxCompute resources](https://help.aliyun.com/document_detail/27831.html?spm=5176.11065259.1996646101.searchclickresult.d55650ea0QU1qd&aly_as=45TiiTdO2) required by the job.
+ **Example**:  
  `spark.hadoop.odps.cupid.resources=public.python-python-2.7-ucs4.zip,public.myjar.jar`
+ **Behavior**: Specified resources are downloaded to the current working directory (`/workdir`) of both Driver and Executor, with the default filename `<projectname>.<resourcename>`.
+ **Renaming**: Use `<projectname>.<resourcename>:<newresourcename>` to rename upon download.
+ **Renaming Example**:  
  `spark.hadoop.odps.cupid.resources=public.myjar.jar:myjar.jar`
+ **Note**: This parameter **must be configured in `spark-defaults.conf` or in DataWorks configuration items—it will not work if set in code**.

<h1 id="2">How to Reference Uploaded Files in Code</h1>

Files uploaded via either method are available in the job’s current working directory. Example of reading a file:

```scala
val targetFile = "filename"
val file = Source.fromFile(targetFile)
for (line <- file.getLines)
    println(line)
file.close()
```
