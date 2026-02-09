<h1 id="1">本地模式使用</h1>

MaxCompute Spark支持用户使用原生的Spark本地模式，便于用户进行小批量数据验证和任务调试。下文以Spark 3.1为例介绍IDEA和Shell两种使用方式。

<h2 id="2">使用IDEA调试</h2>

#### 步骤1. 下载并解压spark客户端
详见[Spark客户端下载](https://github.com/aliyun/MaxCompute-Spark/wiki/02.-%E4%B8%8B%E8%BD%BD%E5%AE%A2%E6%88%B7%E7%AB%AF)
```
wget https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.1.1-odps0.47.0/spark-3.1.1-odps0.47.0-client.tar.gz
tar zxvf spark-3.1.1-odps0.47.0-client.tar.gz
```
![image1](resources/idea-local-1.png)
#### 步骤2. 在spark-3.1.1-odps0.47.0-client/conf下创建odps.conf文件，并添加配置
```
touch odps.conf
vim odps.conf

在odps.conf添加以下配置
odps.project.name = [替换为实际project]
odps.end.point = [替换为实际endpoint]
odps.access.id = [替换为实际access id]
odps.access.key = [替换为实际access key]
```
![image2](resources/idea-local-2.png)
![image3](resources/idea-local-3.png)

#### 步骤3. 通过IDEA打开以下示例项目
```
https://github.com/aliyun/MaxCompute-Spark/tree/master/spark-3.x
```

#### 步骤4. 添加MC Spark Jars依赖
- File-> Project Structure

![image4](resources/local-4.jpg)

- Modules：点击 + 添加JARS or Directories

![image5](resources/local-5.jpg)

- 选择步骤1解压的spark/jars目录

![image6](resources/idea-local-6.png)

- 点击OK确认添加

![image7](resources/idea-local-7.png)

#### 步骤5. 添加ODPS_CONF_FILE环境变量
- 点击Edit Configurations

![image7.9](resources/local-8.jpg)
![image8](resources/idea-local-8.png)

- 添加ODPS_CONF_FILE，Name为ODPS_CONF_FILE，Value为步骤2创建的odps.conf文件位置

![image9](resources/idea-local-9.png)

#### 步骤6. 运行任务
![image10](resources/local-10.jpg)
![image11](resources/local-11.jpg)


<h2 id="2">使用Shell调试</h2>

#### 步骤1. 下载并解压spark包 [同IDEA调试步骤1]

#### 步骤2. 在spark-3.1.1-odps0.47.0-client/conf下创建odps.conf文件，并添加配置 [同IDEA调试步骤2]

#### 步骤3. 修改spark-defaults.conf
```
cd spark-3.1.1-odps0.47.0-client/conf
vim spark-defaults.conf

去掉以下配置注释
#spark.master = yarn
#spark.submit.deployMode = cluster
#spark.eventLog.enabled = true

添加配置
spark.master = local[*]
```
![image12](resources/local-12.jpg)

#### 步骤4. 添加HADOOP_CONF_DIR环境变量为spark-3.1.1-odps0.47.0-client/conf
```
export HADOOP_CONF_DIR=/PATH/TO/spark-3.1.1-odps0.47.0-client/conf
```

#### 步骤5. 打开pyspark shell
```
cd spark-3.1.1-odps0.47.0-client
./bin/pyspark
```
![image13](resources/local-13.jpg)
#### 步骤6. 执行spark sql
```
spark.sql("select * from xxxx").show();
```
![image14](resources/local-14.jpg)