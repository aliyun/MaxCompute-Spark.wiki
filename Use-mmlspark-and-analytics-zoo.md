# Using MMLSpark

### Background
- MMLSpark open-source repository: https://github.com/microsoft/SynapseML  
- Due to network access restrictions in MaxCompute Spark, the following approach is provided to use MMLSpark within MaxCompute Spark.

### Usage Steps

**Step 1: Download JAR packages**  
First, download all required MMLSpark JARs on your local machine:

```bash
1. Download a local Spark client.

2. Configure spark-defaults.conf with:
   spark.master = local[*]
   spark.jars.repositories=https://mmlspark.azureedge.net/maven

3. Run the following command in local mode to trigger dependency download:
   $SPARK_HOME/bin/pyspark --packages com.microsoft.ml.spark:mmlspark_2.11:1.0.0-rc1

4. JARs are typically downloaded to:
   $HOME/.ivy2/jars

5. Compress all JARs into a single ZIP archive:
   cd $HOME/.ivy2/jars
   zip -r mml_spark.zip .
```

**Step 2: Modify spark-defaults.conf**
```properties
spark.executor.extraClassPath=./mml_spark.zip/*
spark.driver.extraClassPath=./mml_spark.zip/*
```

**Step 3: Submit the job in YARN-cluster mode**  
Make sure to include `--py-files`:
```bash
./bin/spark-submit \
  --archives mml_spark.zip \
  --py-files mml_spark/com.microsoft.ml.spark_mmlspark_2.11-1.0.0-rc1.jar,mml_spark/com.microsoft.ml.lightgbm_lightgbmlib-2.3.100.jar \
  spark_mml.py
```

# Using Analytics-Zoo

### Related Open-Source Libraries
- https://github.com/intel-analytics/analytics-zoo  
- https://github.com/intel-analytics/BigDL  
- https://analytics-zoo.github.io/master/#release-download/

### Reference Usage (using Analytics-Zoo v0.11.0)

**Step 1: Package Python dependencies**
```bash
1. Install Analytics-Zoo via pip (using Alibaba Cloud mirror):
   ./bin/pip3 install analytics-zoo -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com

2. Note: The Python package is large. Since PySpark is already included in MaxCompute Spark, uninstall it locally to reduce size:
   ./bin/pip3 uninstall pyspark

3. Create a compressed archive (named below as an example):
   python-3.6.14-big-dl.tar.gz
```

**Step 2: Upload the Python package to MaxCompute resources**

**Step 3: Extract the required JAR files**  
Locate them under:
```
$python_home/lib/python3.6/site-packages/zoo/share/lib
  ○ analytics-zoo-bigdl_0.13.0-spark_2.4.6-0.11.1-jar-with-dependencies.jar

$python_home/lib/python3.6/site-packages/bigdl/share/lib
  ○ bigdl-0.13.0-jar-with-dependencies.jar
  ○ bigdl-0.13.0-python-api.zip
```

**Step 4: Rebuild BigDL (to resolve log4j class conflicts)**

```bash
1. Identify the correct BigDL version: Analytics-Zoo 0.11.0 uses BigDL 0.13.0.

2. Clone the BigDL source code:
   git clone https://github.com/intel-analytics/BigDL.git

3. Switch to the 0.13 branch:
   git checkout branch-0.13

4. Build the package:
   cd BigDL/spark/dl/
   mvn clean package -DskipTests

5. Replace the original JAR:
   Use the newly built file `target/bigdl-0.13.1-SNAPSHOT-jar-with-dependencies.jar`
   to replace the `bigdl-0.13.0-jar-with-dependencies.jar` from Step 3.
```

**Step 5: Configure the Python environment in spark-defaults.conf**
```properties
spark.hadoop.odps.cupid.resources = [projectname].python-3.6.14-big-dl.tar.gz
spark.pyspark.python = ./[projectname].python-3.6.14-big-dl.tar.gz/python-3.6.14-big-dl/bin/python3
```

**Step 6: Submit the job with the rebuilt JARs**
```bash
./bin/spark-submit \
  --jars analytics-zoo-bigdl_0.13.0-spark_2.4.6-0.11.1-jar-with-dependencies.jar,bigdl-0.13.1-SNAPSHOT-jar-with-dependencies.jar,bigdl-0.13.0-python-api.zip \
  spark_test.py
```
