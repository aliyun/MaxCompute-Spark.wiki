当通过MaxCompute Spark 访问VPC网络中的目标服务时，默认情况下，MaxCompute与目标服务之间的网络不可达。您需要开通网络连接以便访问VPC中的目标服务（例如指定IP或域名、RDS、HBase集群、Hadoop集群等）。

# 使用步骤
### 1.开通专线直连
详见[文档](https://help.aliyun.com/zh/maxcompute/user-guide/network-connection-process?spm=a2c4g.11186623.0.0.7b31568dR4o4IL#66170a69dbhqr)

### 2.用户作业配置
在spark-defaults.conf或Dataworks配置项中提加以下配置项
```
spark.hadoop.odps.cupid.eni.enable = true
# 配置格式为region:vpcid，其中vpcid就是前面打通ENI专线的那个vpcid
spark.hadoop.odps.cupid.eni.info = regionid:vpc-**********
```

# 注意事项
### 访问多个VPC
专线直连可以打通一个VPC，如果用户作业需要同时访问多个VPC，则可以将 **已经通过ENI专线打通的Vpc** 与 **其他Vpc** 之间再做打通即可，详情咨询**阿里云专有网络相关的技术支持**。

### 权限控制
Spark作业运行所在 MaxCompute Project 的主账号 Uid 与目标 vpc 所属的主账号Uid必须一致，否则作业运行时会提示以下报错信息："You are not allowed to use this vpc - vpc owner and project owner must be the same person"。
