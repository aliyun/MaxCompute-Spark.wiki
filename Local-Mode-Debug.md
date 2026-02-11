<h1 id="1">Local Mode Usage</h1>

MaxCompute Spark allows users to leverage native Spark local mode, facilitating small-batch data validation and job debugging. Below, we demonstrate two usage approaches—IDEA and Shell—using Spark 3.1 as an example.

<h2 id="2">Debugging with IDEA</h2>

#### Step 1. Download and extract the Spark client  
See [Spark Client Download](https://github.com/aliyun/MaxCompute-Spark/wiki/02.-%E4%B8%8B%E8%BD%BD%E5%AE%A2%E6%88%B7%E7%AB%AF)
```
wget https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/3.1.1-odps0.47.0/spark-3.1.1-odps0.47.0-client.tar.gz
tar zxvf spark-3.1.1-odps0.47.0-client.tar.gz
```
![image1](resources/idea-local-1.png)

#### Step 2. Create an `odps.conf` file under `spark-3.1.1-odps0.47.0-client/conf` and add configurations
```
touch odps.conf
vim odps.conf

Add the following configurations to odps.conf:
odps.project.name = [Replace with your actual project]
odps.end.point = [Replace with your actual endpoint]
odps.access.id = [Replace with your actual Access ID]
odps.access.key = [Replace with your actual Access Key]
```
![image2](resources/idea-local-2.png)
![image3](resources/idea-local-3.png)

#### Step 3. Open the following sample project in IDEA
```
https://github.com/aliyun/MaxCompute-Spark/tree/master/spark-3.x
```

#### Step 4. Add MC Spark JARs dependencies
- File → Project Structure

![image4](resources/local-4.jpg)

- Modules: Click **+** to add **JARs or Directories**

![image5](resources/local-5.jpg)

- Select the `spark/jars` directory extracted in Step 1

![image6](resources/idea-local-6.png)

- Click **OK** to confirm the addition

![image7](resources/idea-local-7.png)

#### Step 5. Add the `ODPS_CONF_FILE` environment variable
- Click **Edit Configurations**

![image7.9](resources/local-8.jpg)
![image8](resources/idea-local-8.png)

- Add `ODPS_CONF_FILE`: set **Name** to `ODPS_CONF_FILE` and **Value** to the path of the `odps.conf` file created in Step 2

![image9](resources/idea-local-9.png)

#### Step 6. Run the job
![image10](resources/local-10.jpg)
![image11](resources/local-11.jpg)


<h2 id="2">Debugging with Shell</h2>

#### Step 1. Download and extract the Spark package [Same as Step 1 in IDEA debugging]

#### Step 2. Create an `odps.conf` file under `spark-3.1.1-odps0.47.0-client/conf` and add configurations [Same as Step 2 in IDEA debugging]

#### Step 3. Modify `spark-defaults.conf`
```
cd spark-3.1.1-odps0.47.0-client/conf
vim spark-defaults.conf

Uncomment the following lines:
#spark.master = yarn
#spark.submit.deployMode = cluster
#spark.eventLog.enabled = true

Add the following configuration:
spark.master = local[*]
```
![image12](resources/local-12.jpg)

#### Step 4. Set the `HADOOP_CONF_DIR` environment variable to `spark-3.1.1-odps0.47.0-client/conf`
```
export HADOOP_CONF_DIR=/PATH/TO/spark-3.1.1-odps0.47.0-client/conf
```

#### Step 5. Launch the PySpark shell
```
cd spark-3.1.1-odps0.47.0-client
./bin/pyspark
```
![image13](resources/local-13.jpg)

#### Step 6. Execute Spark SQL
```
spark.sql("select * from xxxx").show();
```
![image14](resources/local-14.jpg)
