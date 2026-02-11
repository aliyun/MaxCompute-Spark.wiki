## Launch a MaxCompute-Spark Job Referencing spark-3.x/src/main/java/JavaSparkLauncherExample
```
// Set Spark home from environment variable or arguments
String sparkHome = System.getenv("SPARK_HOME");
if (sparkHome == null) {
    // Please specify your own Spark client path
    sparkHome = "/path/to/spark";
}
// Please specify your own AppResource, PropertiesFile, and MainClass
// Alternatively, you can use setConf instead of setPropertiesFile
SparkLauncher launcher = new SparkLauncher()
        .setAppName("Spark Launcher Example")
        .setSparkHome(sparkHome)
        .setAppResource("./target/spark-examples_2.12-1.0.0-SNAPSHOT.jar")
        .setPropertiesFile(sparkHome + "/conf/spark-defaults.conf")
        .setConf("spark.launcher.childProcLoggerName", "launcherLogger")
        .setMainClass("com.aliyun.odps.spark.examples.SparkPi");
launcher.launch().waitFor();
```

## Detailed Explanation
1. Download the [Spark 3.5 client](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.5.2-odps0.49.0/spark-3.5.2-odps0.49.0.tar.gz) and set `SPARK_HOME` either as an environment variable or directly in your code. (For other MaxCompute-Spark versions, refer to [Client Downloads](https://github.com/aliyun/MaxCompute-Spark/wiki/%E4%B8%8B%E8%BD%BDSpark%E5%AE%A2%E6%88%B7%E7%AB%AF).)  
> **Note**: The downloaded client represents the actual runtime version used for job execution, whereas the Spark Launcher dependency included in your `pom.xml` is only used to initiate the launch process.

2. Specify your main application JAR file in the code via `setAppResource(path/to/mainJar)`.

3. Configure your properties file in code using either `setPropertiesFile` or `setConf`. The downloaded MaxCompute-Spark client includes a reference example in `conf/spark-defaults.conf`. For additional configuration options, consult [General Configuration](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE) and [Spark Configuration](https://spark.apache.org/docs/3.5.6/configuration.html#spark-configuration). It is recommended to set `spark.launcher.childProcLoggerName` to enable log output.

4. Set the main class to be executed using `setMainClass`.

5. Invoke `launcher.launch().waitFor()`, which internally spawns a child process to execute `spark-submit`.
