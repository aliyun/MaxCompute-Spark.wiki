By default, MaxCompute cannot reach public internet services. When accessing a public domain such as `google.com:443` via MaxCompute Spark, you can use one of the following two methods:

# Using SmartNAT

1. Configure a public internet access whitelist for your MaxCompute project. See the [documentation](https://help.aliyun.com/zh/maxcompute/user-guide/network-connection-process?spm=a2c4g.11186623.0.0.7b31568dR4o4IL#6677dad7819fm).

2. Add the following configurations in `spark-defaults.conf` or in the DataWorks configuration section:
   ```
   # Enable SmartNAT
   spark.hadoop.odps.cupid.smartnat.enable=true
   # Add public internet access whitelist
   spark.hadoop.odps.cupid.internet.access.list=google.com:443
   ```

# Using Express Connect (Direct VPC Connection)

1. Set up an Express Connect link (see [documentation](https://help.aliyun.com/zh/maxcompute/user-guide/network-connection-process?spm=a2c4g.11186623.0.0.7b31568dR4o4IL#66170a69dbhqr)) and ensure that the connected VPC has public internet access capability.

2. Add the following configurations in `spark-defaults.conf` or in the DataWorks configuration section:
   ```
   # Configure Express Connect (ENI)
   spark.hadoop.odps.cupid.eni.info=<region>:<vpc-id>
   spark.hadoop.odps.cupid.eni.enable=true
   # Add public internet access whitelist
   spark.hadoop.odps.cupid.internet.access.list=google.com:443
   ```