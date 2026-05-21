## 一、使用自定义配置（非常重要，设置参数都需要通过该方法，包括livy和spark的参数）
> 如果执行 %%maxcompute_spark 后提示 dataworks-magic 版本需要升级，请确保升级后再使用以下功能，否则可能不生效！！！
1. 启动的时候设置 SparkConf，例如设置 livy 最长空闲时间（config 表示和 livy 相关的参数，quota 表示 livy 的 quota）和开启三层模型（spark_conf 表示和 spark 相关的参数），其余参数同理（cpu 和 memory 默认为1核4G）;
```
%%maxcompute_spark
{
    "name": "xxx",
    "config": {
        "cpu": 1,
        "memory": "4096M",
        "livy.server.max.idle.time": "10m"
    },
    "quota": "XXX",
    "spark_conf": {
        "spark.sql.catalog.odps.enableNamespaceSchema": "true"
    }
}
```
2. 如果需要修改conf，只需要重新执行上述代码即可（需要注意的是重启 spark session 会丢失之前的会话状态）

## 二、使用 OSS 存储
1. 配置 OSS 访问参数 (注意：oss_endpoint 必须使用 internal 内网地址，例如：oss-cn-shanghai-internal.aliyuncs.com)

+ **注意：请不要在 Notebook 中设置`spark.hadoop.fs.oss.impl`和`spark.hadoop.fs.AbstractFileSystem.oss.impl`这两个参数，否则可能会导致无法访问 OSS**
```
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

## 三、使用第三方 Python 包
1. 打包依赖（推荐使用 pyodps-pack），强烈建议指定 Python 版本为 3.11，因为 Livy Spark Session 默认使用 Python 3.11，保持一致可避免兼容性问题。参考文档：[PySpark Python 版本和依赖支持](https://github.com/aliyun/MaxCompute-Spark/wiki/PySpark-Python%E7%89%88%E6%9C%AC%E5%92%8C%E4%BE%9D%E8%B5%96%E6%94%AF%E6%8C%81#3-%E5%88%A9%E7%94%A8-pyodps-pack-%E5%BF%AB%E6%8D%B7%E6%89%93%E5%8C%85)
```
# 安装 pyodps
pip install pyodps
```
```
# 准备 requirements.txt，然后打包
pyodps-pack -r requirements.txt --python-version=3.11 -o <package-name>
```
2. 上传包到 MaxCompute Project
```
-- 在 odpscmd 中执行
add archive /path/to/<package-name> -f;
```
3. 配置 Spark 使用该包
> 注意：cupid.resources 如果有多个用 , 隔开，PYTHONPATH 如果有多个路径用 : 隔开
+ **重要说明** cupid.resources 参数的具体效果请参考[数据互通配置](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE#maxcompute%E6%95%B0%E6%8D%AE%E4%BA%92%E9%80%9A%E9%85%8D%E7%BD%AE)，对 PYTHONPATH 有疑惑请参考[引用自定义 Python 包](https://github.com/aliyun/MaxCompute-Spark/wiki/PySpark-Python%E7%89%88%E6%9C%AC%E5%92%8C%E4%BE%9D%E8%B5%96%E6%94%AF%E6%8C%81#%E5%BC%95%E7%94%A8%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89%E7%9A%84python%E5%8C%85)（****当前示例中 PYTHONPATH 带 packages 子目录是因为 pyodps-pack 打包会自动包含该子目录，如果是其他方式请明确你上传的包的目录结构再填写 PYTHONPATH****）
```
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.cupid.resources": "<your_project>.<package-name>",
        "spark.executorEnv.PYTHONPATH": "./<your_project>.<package-name>/packages",
        "spark.yarn.appMasterEnv.PYTHONPATH": "./<your_project>.<package-name>/packages"
    }
}
```
## 四、使用 JAR 或其他资源包
1. 上传资源（以 tar.gz 为例）`add archive /path/to/<package-name> -f;`
2. 配置 Spark 加载资源，多个资源用英文逗号 "," 分隔。
```
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.cupid.resources": "<your_project>.<package-name>"
    }
}
```
✅ 可与 Python 包配置合并使用，都填写在 spark_conf 参数中
## 五、高级配置
1. 指定 Spark 版本，支持的版本包括：
```
spark-3.1.1-odps0.47.0
spark-3.4.2-odps0.48.0（默认）
spark-3.5.2-odps0.49.0
```
设置方式如下：
```
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.spark.version": "spark-3.4.2-odps0.48.0"
    }
}
```
2. 禁用默认的 Python 3.11 环境（如需自定义）
```
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.spark.alinux3.enabled": "false"
    }
}
```
3. 使用 Matplotlib 绘图：先将 matplotlib 打包并上传（参考[第三部分](https://github.com/aliyun/MaxCompute-Spark/wiki/DW-Notebook-PySpark-%E4%BD%BF%E7%94%A8OSS%E5%92%8C%E4%B8%89%E6%96%B9%E5%8C%85%E7%AD%89%E5%B8%AE%E5%8A%A9#%E4%B8%89%E4%BD%BF%E7%94%A8%E7%AC%AC%E4%B8%89%E6%96%B9-python-%E5%8C%85)），然后在 Notebook 中绘图
```
%%spark

import matplotlib.pyplot as plt
import io, base64, json
import matplotlib
# 非必须
matplotlib.use('Agg')

# 必须在此处先创建 figure（关键步骤！）
fig = plt.figure()

# 示例绘图
x = [1, 2, 3, 4]
y = [20, 22, 19, 23]

plt.plot(x, y, marker='o', linestyle='--', color='b')
plt.title("Temperature Change Over Time")
plt.xlabel("Time")
plt.ylabel("Temperature")

# 渲染图像到 Notebook（必须使用此命令，为 livy 的魔法命令）
%matplot plt
```

### 六、Livy相关配置
可以参考 [apache-livy conf](https://github.com/apache/incubator-livy/tree/master/conf) 查看，但是大部分参数都不推荐改动，以下列出可以控制的参数：
+ `livy.server.access-control.enabled`
  + **默认** true
  + **配置说明** 是否开启权限控制，默认开启，不推荐关闭
+ `livy.server.max.alive.time`
  + **默认** 3d
  + **配置说明** livy server 最长存活时间，默认3天，可以修改，单位分别为 s,m,h,d
+ `livy.server.max.idle.time`
  + **默认** 1h
  + **配置说明** livy server 最长空闲时间，默认1小时，超过该时间没有任何 spark session 就会自动关闭，单位同上
+ `livy.server.session.timeout`
  + **默认** 12h
  + **配置说明** spark session 最长空闲时间，默认12小时，超过该时间没有任何 spark 任务执行就会自动关闭，单位同上
+ `livy.server.session.state-retain.sec`
  + **默认** 12h
  + **配置说明** spark session 过期后最长保留时间，默认12小时，关闭后超过该时间没有重启就会彻底销毁，单位同上
+ `livy.server.session.max-creation`
  + **默认** 50
  + **配置说明** 单个 livy server 可以同时存在的 session 数量上线，默认 50 个
