MaxCompute Spark can integrate with **Jindo SDK** to access Alibaba Cloud OSS.  
[JindoSDK](https://github.com/aliyun/alibabacloud-jindodata/blob/master/docs/user/3.x/spark/jindosdk_on_spark.md) is a simple and easy-to-use OSS client designed for the Hadoop/Spark ecosystem. It provides a highly optimized Hadoop FileSystem implementation for Alibaba Cloud OSS. Follow the steps below to use it:

## 1. Configure OSS Implementation Class and Endpoint

Use the **public endpoint** of the corresponding region when running in **local mode**, and the **internal (VPC) endpoint** in **cluster mode**. Refer to [OSS Endpoints](https://help.aliyun.com/document_detail/31837.html?spm=a2c4g.11174283.6.585.5f2d7da2svYAQx#title-qvx-r3a-xr4).

**For Spark 3.5+** (JindoSDK 6.5 is integrated by default):
```
spark.hadoop.fs.AbstractFileSystem.oss.impl=com.aliyun.jindodata.oss.JindoOSS
spark.hadoop.fs.oss.impl=com.aliyun.jindodata.oss.JindoOssFileSystem
spark.hadoop.fs.oss.endpoint=oss-${RegionId}-internal.aliyuncs.com
```

**For other versions** (e.g., using JindoSDK 3.7):
```
spark.hadoop.fs.AbstractFileSystem.oss.impl=com.aliyun.emr.fs.oss.OSS
spark.hadoop.fs.oss.impl=com.aliyun.emr.fs.oss.JindoOssFileSystem
spark.hadoop.fs.oss.endpoint=oss-${RegionId}-internal.aliyuncs.com
```

## 2. Configure Authentication Credentials

**Option 1: Use AccessKey ID and AccessKey Secret directly**
```
spark.hadoop.fs.oss.accessKeyId=${AccessId}
spark.hadoop.fs.oss.accessKeySecret=${AccessKey}
```

**Option 2: Use STS Token**

Follow the [STS-based role authorization for OSS](https://help.aliyun.com/zh/maxcompute/security-and-compliance/sts-authorization) to set up permissions.

**For Spark 3.5+** (JindoSDK 6.5):
```
## Add the following configurations in spark-defaults.conf or DataWorks configuration items:
spark.hadoop.fs.oss.credentials.provider=com.aliyun.jindodata.oss.auth.CustomCredentialsProvider
spark.hadoop.aliyun.oss.provider.url=http://localhost:10011/sts-token-info?user_id=${AliyunUid}&role=${RoleName}
```

**For other versions** (e.g., JindoSDK 3.7):
```
## Add the following configurations in spark-defaults.conf or DataWorks configuration items:
spark.hadoop.odps.cupid.http.server.enable=true
spark.hadoop.fs.jfs.cache.oss.credentials.provider=com.aliyun.emr.fs.auth.CustomCredentialsProvider
spark.hadoop.aliyun.oss.provider.url=http://localhost:10011/sts-token-info?user_id=${AliyunUid}&role=${RoleName}
```

## 3. Include JindoSDK Dependencies (Skip this step for Spark 3.5+)

**Local Mode**: Download [JindoSDK](https://github.com/aliyun/alibabacloud-jindodata/blob/master/docs/user/3.x/jindosdk_download.md) and add it to your classpath.

**Cluster Mode**: Modify `spark-defaults.conf` to include the following public resource:
```text
spark.hadoop.odps.cupid.resources = public.jindofs-sdk-3.7.2.jar

## Note: If you need a different JindoSDK version, download it, upload it as a MaxCompute resource to your project, and reference it via spark.hadoop.odps.cupid.resources.
```

## 4. Configure Network Whitelist

Add the following configuration in `spark-defaults.conf` or DataWorks configuration items:
```
spark.hadoop.odps.cupid.trusted.services.access.list=${BucketName}.oss-${RegionId}-internal.aliyuncs.com
```

## 5. Submit the Job

```shell
./bin/spark-submit --class xxx spark-app.jar
```