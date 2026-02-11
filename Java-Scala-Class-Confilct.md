## Overview of Class Conflict Issues

* These errors typically manifest as `java.lang.NoClassDefFoundError` or "method not found" exceptions. You should inspect your `pom.xml` and exclude conflicting dependencies.
* **Root cause**: Your JAR package likely bundles certain dependencies that conflict with JARs already present in Spark’s runtime classpath. Due to version mismatches, the JVM loads classes from your user JAR first (instead of Spark’s built-in ones), leading to incompatibilities.

## Key Considerations

#### Difference Between `provided` and `compile` Scopes

* **`provided`**:  
  Your code depends on this JAR during compilation, but **not at runtime**—the cluster environment already provides it. Many JARs (especially those in Spark’s `jars/` directory) should be marked as `provided`. If you fail to do so, your job might work sometimes but fail unpredictably with class/method conflicts or missing symbols.

* **`compile`** (default):  
  Your code depends on this JAR both at compile time **and runtime**. These libraries are **not available in the cluster**, so they must be bundled into your final JAR. This typically includes third-party libraries unrelated to Spark’s core runtime but essential to your application logic.

#### The Main JAR Must Be a Fat JAR

* All dependencies with `compile` scope **must be included** in your final (fat) JAR. Otherwise, your code will fail at runtime due to missing classes.

## POM Self-Checklist

#### Dependencies That **Must** Be Set to `provided`

* **`groupId = org.apache.spark`**  
  + **Reason**: These are standard Apache Spark libraries already present in the Spark client’s `jars/` directory. They are automatically uploaded to the MaxCompute cluster during job submission—**do not bundle them** in your JAR.

* **`cupid-sdk`**  
  + **Reason**: Automatically uploaded to the MaxCompute cluster during job submission.

* **`odps-sdk`**  
  + **Reason**: Automatically uploaded to the MaxCompute cluster during job submission.

* **`hadoop-yarn-client`**  
  + **Reason**: Used only for job submission.  
  + **Note**: This dependency is often pulled in transitively. **Explicitly exclude it** before packaging to avoid conflicts.

#### Dependencies That **Must NOT** Be Set to `provided`

* **JARs used to access external services**  
  + **Examples**: MySQL JDBC driver, or any third-party client libraries for external systems (e.g., Kafka, Redis, etc.).  
  + **Reason**: These are **not provided by the cluster** and must be included in your fat JAR.
