## 下载模版项目工程

下载 [模板项目工程](https://github.com/aliyun/MaxCompute-Spark)

## 案例说明

<h3 id="1">MaxCompute Table读写</h3>

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/python/spark_sql.py)
提交方式

```
cd $SPARK_HOME
bin/spark-submit /path/to/MaxCompute-Spark/spark-3.x/src/main/python/spark_sql.py
```

<h3 id="2">阿里云OSS</h3>

添加OSS依赖请参考 [访问阿里云OSS](https://github.com/aliyun/MaxCompute-Spark/wiki/%E8%AE%BF%E9%97%AE%E9%98%BF%E9%87%8C%E4%BA%91OSS)

[详细代码](https://github.com/aliyun/MaxCompute-Spark/blob/master/spark-3.x/src/main/python/spark_oss.py)
提交方式

```
cd $SPARK_HOME
bin/spark-submit /path/to/MaxCompute-Spark/spark-3.x/src/main/python/spark_oss.py
```