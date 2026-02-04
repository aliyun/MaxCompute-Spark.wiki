## 一、使用自定义配置（非常重要，设置参数都需要通过该方法，包括livy和spark的参数）
1. 启动的时候设置 SparkConf，例如设置 livy 最长空闲时间(config 表示和 livy 相关的参数）和开启三层模型（spark_conf 表示和 spark 相关的参数），其余参数同理;
```
%%maxcompute_spark
{
    "config": {
        "livy.server.max.idle.time": "10m"
    },
    "spark_conf": {
        "spark.sql.catalog.odps.enableNamespaceSchema": "true"
    }
}
```
3. 然后重启 spark，执行`%maxcompute_spark`

## 二、使用 OSS 存储
1. 停止已存在的 Livy 会话 `%maxcompute spark delete`
2. 配置 OSS 访问参数 (注意：oss_endpoint 必须使用 internal 内网地址，例如：odps-spark-notebook-livy-test.oss-cn-shanghai-internal.aliyuncs.com)
```
%%spark config
{
    "conf": {
        "spark.hadoop.odps.cupid.trusted.services.access.list": "<bucket-name>.<oss-endpoint>",
        "spark.hadoop.fs.oss.accessKeyId": "***",
        "spark.hadoop.fs.oss.accessKeySecret": "***",
        "spark.hadoop.fs.oss.endpoint": "<oss-endpoint>"
    }
}
```
3. 启动新的 Livy 会话`%maxcompute_spark`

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
3. 配置 Spark 使用该包（注意：PYTHONPATH 指向的是 pyodps-pack 自动生成的 packages 子目录）
```
%%spark config
{
    "conf": {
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
%%spark config
{
    "conf": {
        "spark.hadoop.odps.cupid.resources": "<your_project>.<package-name>"
    }
}
```
✅ 可与 Python 包配置合并使用，都填写在 conf 参数中
## 五、高级配置
1. 指定 Spark 版本，支持的版本包括：
```
spark-3.1.1-odps0.47.0
spark-3.4.2-odps0.48.0（默认）
spark-3.5.2-odps0.49.0
```
设置方式如下：
```
%%spark config
{
    "conf": {
        "spark.hadoop.odps.spark.version": "spark-3.4.2-odps0.48.0"
    }
}
```
2. 禁用默认的 Python 3.11 环境（如需自定义）
```
%%spark config
{
    "conf": {
        "spark.hadoop.odps.spark.alinux3.enabled": "false"
    }
}
```
3. 使用 Matplotlib 绘图：先将 matplotlib 打包并上传（参考第二部分），然后在 Notebook 中绘图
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