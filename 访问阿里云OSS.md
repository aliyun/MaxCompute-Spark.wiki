MaxCompute Spark可集成Jindo SDK访问阿里云OSS。[JindoSDK](https://github.com/aliyun/alibabacloud-jindodata/blob/master/docs/user/3.x/spark/jindosdk_on_spark.md) 是一个简单易用面向Hadoop/Spark生态的OSS客户端，为阿里云OSS提供高度优化的Hadoop FileSystem实现，使用步骤如下：

## 1. 配置Oss实现类/Endpoint
使用本地模式时应使用对应Region的外网Endpoint，集群模式下应使用内网Endpoint，参考[OSS Endpoint](https://help.aliyun.com/document_detail/31837.html?spm=a2c4g.11174283.6.585.5f2d7da2svYAQx#title-qvx-r3a-xr4)

**使用Spark 3.5+**【默认集成JindoSDK 6.5版本】配置如下：
```
spark.hadoop.fs.AbstractFileSystem.oss.impl=com.aliyun.jindodata.oss.JindoOSS
spark.hadoop.fs.oss.impl=com.aliyun.jindodata.oss.JindoOssFileSystem
spark.hadoop.fs.oss.endpoint=oss-${RegionId}-internal.aliyuncs.com
```

**使用其他版本**【若使用JindoSDK 3.7版本】配置如下：
```
spark.hadoop.fs.AbstractFileSystem.oss.impl=com.aliyun.emr.fs.oss.OSS
spark.hadoop.fs.oss.impl=com.aliyun.emr.fs.oss.JindoOssFileSystem
spark.hadoop.fs.oss.endpoint=oss-${RegionId}-internal.aliyuncs.com
```

## 2. 配置鉴权信息

**方式一：直接使用Access Id/Aceess Key**
```
spark.hadoop.fs.oss.accessKeyId=${AccessId}
spark.hadoop.fs.oss.accessKeySecret=${AccessKey}
```

**方式二：使用StsToken**

参考[OSS的STS模式普通角色授权](https://help.aliyun.com/zh/maxcompute/security-and-compliance/sts-authorization)执行授权

**使用Spark 3.5+**【默认集成JindoSDK 6.5版本】配置如下：
```
## 在spark-defaults.conf或Dataworks配置项中添加以下配置项：
spark.hadoop.fs.oss.credentials.provider=com.aliyun.jindodata.oss.auth.CustomCredentialsProvider
spark.hadoop.aliyun.oss.provider.url=http://localhost:10011/sts-token-info?user_id=${AliyunUid}&role=${RoleName}
```

**使用其他版本**【若使用JindoSDK 3.7版本】配置如下：
```
## 在spark-defaults.conf或Dataworks配置项中添加以下配置项：
spark.hadoop.odps.cupid.http.server.enable=true
spark.hadoop.fs.jfs.cache.oss.credentials.provider=com.aliyun.emr.fs.auth.CustomCredentialsProvider
spark.hadoop.aliyun.oss.provider.url=http://localhost:10011/sts-token-info?user_id=${AliyunUid}&role=${RoleName}
```

## 3. 引用JindoSDK依赖（Spark 3.5+可跳过该步骤）
**本地模式**：本地模式需[下载JindoSDK](https://github.com/aliyun/alibabacloud-jindodata/blob/master/docs/user/3.x/jindosdk_download.md) ，并添加到类路径中。

**集群模式**：修改spark-defaults.conf增加配置项，用户可直接使用以下公共资源，配置如下
```text
spark.hadoop.odps.cupid.resources = public.jindofs-sdk-3.7.2.jar

## 注意：若用户需要使用其他版本JindoSDK，请下载对应版本SDK后上传到Project中，再通过spark.hadoop.odps.cupid.resources引用。
```

## 4. 网络白名单配置
在spark-defaults.conf或Dataworks配置项中添加以下配置项：
```
spark.hadoop.odps.cupid.trusted.services.access.list=${BucketName}.oss-${RegionId}-internal.aliyuncs.com
```

## 5. 提交任务

```shell
./bin/spark-submit --class xxx spark-app.jar
```