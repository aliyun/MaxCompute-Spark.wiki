Quick Navigation (Unless there is a specific reason, we recommend using the latest version, as many new features are only supported in newer versions and cannot be fully listed here)
+ [Spark 3.5.2](#spark-352)
+ [Spark 3.4.2](#spark-342)
+ [Spark 3.1.1](#spark-311)
+ [Spark 2.4.5](#spark-245)
+ [Spark 2.3.0](#spark-230)

## Spark-3.5.2
### spark-3.5.2-odps0.49.0
Same as spark-3.4.2-odps0.48.0

## Spark-3.4.2
### spark-3.4.2-odps0.48.0
* Concurrent read support
* Full data type support for vectorized read/write of tables
* Support for reading/writing three-layer model Projects
* Kubernetes (K8s) scheduling support
* Shuffle Service support

## Spark-3.1.1
### spark-3.1.1-odps0.47.0
* Full data type support for vectorized read/write of tables
* Support for reading/writing three-layer model Projects
* Support for reading schema evolution tables
* Support for reading external OSS/OTS tables
* Dynamic resource scaling support

## Spark-2.4.5
### spark-2.4.5-odps0.47.0
* Full data type support for vectorized table reads
* Support for reading schema evolution tables
* Support for reading external OSS/OTS tables
* Dynamic resource scaling support

## Spark-2.3.0
### spark-2.3.0-odps0.47.0
* Full data type support for vectorized table reads
* Improved table read performance
* Upgraded odps-sdk from 0.30.12 to 0.35.9
  + Support for submitting jobs using STS Account
  + Overwrite support in local mode
  + Removed fastjson dependency
* Partition column type support
  + Partition columns support STRING, VARCHAR, CHAR, TINYINT, SMALLINT, INT, and BIGINT data types
