MaxCompute Spark可集成Jindo SDK访问阿里云OSS。[JindoSDK](https://github.com/aliyun/alibabacloud-jindodata/blob/master/docs/user/3.x/spark/jindosdk_on_spark.md) 是一个简单易用面向Hadoop/Spark生态的OSS客户端，为阿里云OSS提供高度优化的Hadoop FileSystem实现，使用步骤如下：

## 配置Oss Id/Key/Endpoint
使用本地模式时应使用对应Region的外网Endpoint，集群模式下应使用内网Endpoint，参考[OSS Endpoint](https://help.aliyun.com/document_detail/31837.html?spm=a2c4g.11174283.6.585.5f2d7da2svYAQx#title-qvx-r3a-xr4)

作业需要配置以下参数：
```
spark.hadoop.fs.oss.endpoint
spark.hadoop.fs.oss.accessKeyId
spark.hadoop.fs.oss.accessKeySecret
spark.hadoop.fs.oss.impl
spark.hadoop.fs.AbstractFileSystem.oss.impl
```
spark3.5样例代码如下：
```scala
val conf = new SparkConf()
  .setAppName("jindo-sdk-demo")
  .set("spark.hadoop.fs.AbstractFileSystem.oss.impl", "com.aliyun.jindodata.oss.JindoOSS")
  .set("spark.hadoop.fs.oss.impl", "com.aliyun.jindodata.oss.JindoOssFileSystem")

  // 配置endpoint
  .set("spark.hadoop.fs.oss.endpoint", "oss-xxxxxx-internal.aliyuncs.com")

  // 配置access-key鉴权参数
  .set("spark.hadoop.fs.oss.accessKeyId", "xxx")
  .set("spark.hadoop.fs.oss.accessKeySecret", "xxx")
```
其他版本spark样例代码如下：
```scala
val conf = new SparkConf()
  .setAppName("jindo-sdk-demo")
  .set("spark.hadoop.fs.AbstractFileSystem.oss.impl", "com.aliyun.emr.fs.oss.OSS")
  .set("spark.hadoop.fs.oss.impl", "com.aliyun.emr.fs.oss.JindoOssFileSystem")

  // 配置endpoint
  .set("spark.hadoop.fs.oss.endpoint", "oss-xxxxxx-internal.aliyuncs.com")

  // 配置access-key鉴权参数
  .set("spark.hadoop.fs.oss.accessKeyId", "xxx")
  .set("spark.hadoop.fs.oss.accessKeySecret", "xxx")
```

## 引用jindo-sdk
本地模式：本地模式需[下载JindoSDK](https://github.com/aliyun/alibabacloud-jindodata/blob/master/docs/user/3.x/jindosdk_download.md) ，并添加到类路径中。

集群模式：(如果是spark3.5，服务端自带jindo-sdk，无需添加）修改spark-defaults.conf增加配置项，用户可直接使用以下公共资源，配置如下
```text
spark.hadoop.odps.cupid.resources = public.jindofs-sdk-3.7.2.jar

## 注意：若用户需要使用其他版本JindoSDK，请下载对应版本SDK后上传到Project中，再通过spark.hadoop.odps.cupid.resources引用。
```

## 网络白名单配置
1. 默认情况下无需设置可以直接访问

2. 集群模式下，如发现无法访问，需要将目标Bucket域名添加到作业白名单中，在spark-defaults.conf或Dataworks配置项中添加以下配置项：
```
spark.hadoop.odps.cupid.trusted.services.access.list=[yourbucketname].oss-xxxxxx-internal.aliyuncs.com（yarn-cluster模式使用，该配置项必须放在配置文件或是命令行提交参数里）
```

## 提交任务

```shell
./bin/spark-submit --class xxx spark-app.jar
```