Quick Navigation
  + [Download MaxCompute Spark Client](#1)
  + [Set Environment Variables](#2)
  + [Set spark-defaults.conf](#3)
  + [Prepare Project Workspace](#4)
  + [SparkPi Smoke Test](#5)
-----------------

<h1 id="1">Dwonload MaxCompute Spark Client</h1>

see [Download Spark Client](https://github.com/aliyun/MaxCompute-Spark/wiki/Download-Spark-Client)

<h1 id="2">Set Environment Variables</h1>

* Set JAVA_HOME

```
# use JDK 1.8
export JAVA_HOME=/path/to/jdk
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$JAVA_HOME/bin:$PATH
```

* Set SPARK_HOME

```
# Download and extract the MaxCompute Spark client to any local directory  
# DO NOT set SPARK_HOME directly to the example path below
# adjust to your actual path  
export SPARK_HOME=/path/to/spark_extracted_package
export PATH=$SPARK_HOME/bin:$PATH
```

* Set HADOOP_CONF_DIR (required for Spark 2.4 and Spark 3.x)

```
export HADOOP_CONF_DIR=$SPARK_HOME/conf
```

<h1 id="3">Set spark-defaults.conf</h1>

+ After first downloading the MaxCompute Spark client, configure spark-defaults.conf located in $SPARK_HOME/conf/.
+ Set Endpoints according to your MaxCompute project’s region. Refer to [MaxCompute EndPoint](https://help.aliyun.com/zh/maxcompute/user-guide/endpoints)
  + spark.hadoop.odps.end.point: Endpoint for job submission. Use VPC Endpoint if the Spark client runs in a VPC; otherwise, use Public Endpoint.
  + spark.hadoop.odps.runtime.end.point: Endpoint for job execution. Set to the Intranet Endpoint.
+ For full configuration details, see [General Configuration](https://github.com/aliyun/MaxCompute-Spark/wiki/General-Configuration) and version-specific guides.
```
# spark-defaults.conf
# Typically, only MaxCompute account information needs to be filled in the default template  
spark.hadoop.odps.project.name = [Set to the MaxCompute project name where the job will run]  
spark.hadoop.odps.access.id = [Set your AccessKey ID]  
spark.hadoop.odps.access.key = [Set your AccessKey Secret]  
spark.hadoop.odps.end.point = [Set the MaxCompute endpoint for job submission]  
spark.hadoop.odps.runtime.end.point = [Set the MaxCompute endpoint for job execution]  

#########-------Ensure Kube mode Enabled-------##########  
spark.hadoop.odps.kube.mode=true  
spark.hadoop.odps.cupid.data.proxy.enable=true  
spark.hadoop.odps.cupid.fuxi.shuffle.enable=true  
spark.hadoop.odps.spark.version=<Specify based on your Spark version; if omitted, it defaults to the client's built-in version>  
spark.hadoop.odps.spark.libs.public.enable=true  
spark.eventLog.enabled=true  
spark.eventLog.dir=/workdir/eventlog/

#########-------Catalog Configuration Notes-------##########
## spark 2.3.0, set this parameter to 'odps'  
spark.sql.catalogImplementation=odps

## spark 2.4.5, set this parameter to 'hive'  
spark.sql.catalogImplementation=hive

## spark 3.x catalog settings
spark.sql.defaultCatalog=odps
spark.sql.catalog.odps=org.apache.spark.sql.execution.datasources.v2.odps.OdpsTableCatalog 
spark.sql.sources.partitionOverwriteMode=dynamic
spark.sql.extensions=org.apache.spark.sql.execution.datasources.v2.odps.extension.OdpsExtensions
```

<h1 id="4">Prepare Project Workspace</h1>

+ MaxCompute Spark provides project templates. Developers are advised to clone the template repository and develop directly within the copied template.

+ Critical: Dependencies for Spark in the template POM have scope=provided. **DO NOT CHANGE this setting;** otherwise, submitted jobs will fail.

Template for Spark 2.x and build:

```
git clone https://github.com/aliyun/MaxCompute-Spark.git
cd spark-2.x
mvn clean package
```

Template for Spark 3.x and build:

```
git clone https://github.com/aliyun/MaxCompute-Spark.git
cd spark-3.x
mvn clean package
```

<h1 id="5">SparkPi Smoke Test</h1>

After completing the steps above, run a SparkPi smoke test to verify end-to-end functionality. Example for Spark 3.x:

```
# /path/to/MaxCompute-Spark should point to the compiled application JAR  

# in bash environment
cd $SPARK_HOME
bin/spark-submit --master yarn-cluster --class com.aliyun.odps.spark.examples.SparkPi \
/path/to/MaxCompute-Spark/spark-3.x/target/spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar

# in windows environment
cd $SPARK_HOME/bin
spark-submit.cmd --master yarn-cluster --class com.aliyun.odps.spark.examples.SparkPi
\path\to\MaxCompute-Spark\spark-3.x\target\spark-examples_2.12-1.0.0-SNAPSHOT-shaded.jar

# If you see logs similar to the following, the smoke test succeeded:
19/06/11 11:57:30 INFO Client: 
         client token: N/A
         diagnostics: N/A
         ApplicationMaster host: 11.222.166.90
         ApplicationMaster RPC port: 38965
         queue: queue
         start time: 1560225401092
         final status: SUCCEEDED
```