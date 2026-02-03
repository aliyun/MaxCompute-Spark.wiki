## 参考 spark-3.x/src/main/java/JavaSparkLauncherExample 启动 Maxcompute-Spark 任务
```
// set spark home from env or args                                         
String sparkHome = System.getenv("SPARK_HOME");                            
if (sparkHome == null) {                                                   
    // please set your own spark client path                               
    sparkHome = "/path/to/spark";                                          
}                                                                          
// please set your own AppResource, PropertiesFile and MainClass           
// you can also use setConf to replace setPropertiesFile                   
SparkLauncher launcher = new SparkLauncher()                               
        .setAppName("Spark Launcher Example")                              
        .setSparkHome(sparkHome)                                           
        .setAppResource("./target/spark-examples_2.12-1.0.0-SNAPSHOT.jar") 
        .setPropertiesFile(sparkHome + "/conf/spark-defaults.conf")        
        .setConf("spark.launcher.childProcLoggerName", "launcherLogger")   
        .setMainClass("com.aliyun.odps.spark.examples.SparkPi");           
launcher.launch().waitFor();                                               
```

## 详细说明
1. 下载 [Spark-3.5 客户端](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.5.2-odps0.49.0/spark-3.5.2-odps0.49.0.tar.gz) 并在环境变量或代码中设置 SPARK_HOME（更多 Maxcompute-Spark 版本请参考 [客户端下载](https://github.com/aliyun/MaxCompute-Spark/wiki/%E4%B8%8B%E8%BD%BDSpark%E5%AE%A2%E6%88%B7%E7%AB%AF))
> 注：此时下载的客户端为真实执行的客户端版本，而在pom中引入的 spark launcher 版本只是用于启动
2. 在代码中设置自己的主文件 mainJar，即 `setAppResource(path/to/mainJar)`
3. 在代码中设置自己的配置文件 propertiesFile，即 `setPropertiesFile` 或 `setConf` 。下载的 Maxcompute-Spark 客户端中 `conf/spark-defaults.conf` 有参考示例，更多设置请参考 [通用配置](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE) 和 [Spark Configuration](https://spark.apache.org/docs/3.5.6/configuration.html#spark-configuration)。建议设置 `spark.launcher.childProcLoggerName` 以显示日志。
4. 设置运行的主类 mainClass，即`setMainClass`
5. 调用 `launcher.launch().waitFor()`，其底层实际上是使用一个子进程执行 spark-submit