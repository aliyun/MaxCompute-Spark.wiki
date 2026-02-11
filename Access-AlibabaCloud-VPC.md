When accessing services within a VPC network via MaxCompute Spark, the network connection between MaxCompute and the target service is **not reachable by default**. You must explicitly enable network connectivity to access services in the VPC (e.g., specific IPs or domain names, ApsaraDB RDS, HBase clusters, Hadoop clusters, etc.).

# Usage Steps

### 1. Enable Express Connect (Direct VPC Connection)  
See the official [documentation](https://help.aliyun.com/zh/maxcompute/user-guide/network-connection-process?spm=a2c4g.11186623.0.0.7b31568dR4o4IL#66170a69dbhqr) for details.

### 2. Configure Your Job  
Add the following configurations in `spark-defaults.conf` or in the DataWorks configuration section:

```
spark.hadoop.odps.cupid.eni.enable = true
# Format: region:vpcid
# vpcid is the target VPC ID used when enabling Express Connect in Step 1
spark.hadoop.odps.cupid.eni.info = regionid:vpc-**********
```

# Important Notes

### Accessing Multiple VPCs  
Express Connect can connect to **one VPC**. If your job needs to access **multiple VPCs**, you can further interconnect the **VPC already connected via ENI** with the **other VPCs**. For implementation details, please contact **Alibaba Cloud VPC technical support**.

### Permission Control  
The **primary account UID** of the MaxCompute project where the Spark job runs **must be the same** as the **primary account UID** that owns the target VPC. Otherwise, the job will fail with the following error:  
`"You are not allowed to use this vpc - vpc owner and project owner must be the same person"`.
