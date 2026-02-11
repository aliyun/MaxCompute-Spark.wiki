<h1 id="1">DataWorks Node Usage Workflow</h1>

* Create a resource

![image2](resources/dataworks-1.png)

* Upload the JAR package built from your template project

![image2](resources/dataworks-2.png)

* After uploading, you **must click the Publish button** (highlighted in the red box); otherwise, the resource will not be recognized.

![image3](resources/dataworks-3.png)

* Create a MaxCompute Spark node

![image4](resources/dataworks-4.png)

* Select the resource you just uploaded and fill in the configuration fields on the page according to the settings in `spark-defaults.conf`. Specify your main class and its corresponding arguments in the "Main Class" and "Parameters" fields, then submit.

![image5](resources/dataworks-5.png)

* Click the red box to run a test (currently in the Operation Center of the development environment). After testing, click into the test instance to view detailed information.

![image6](resources/dataworks-6.png)

* Runtime logs: the red box highlights the Logview link, which allows you to inspect detailed job information and logs for troubleshooting purposes.

![image7](resources/dataworks-7.png)


<h1 id="1">DataWorks Spark Node Configuration</h1>

### Introduction to ODPS Spark Nodes

Fundamentally, the configuration of an ODPS Spark node corresponds directly to the parameters and options of the `spark-submit` command. Specifically:

| DataWorks Node Field        | Equivalent `spark-submit` Option      |
| --------------------------- | ------------------------------------- |
| Main Java/Python Resource   | app JAR or Python file                |
| Configuration Items         | `--conf PROP=VALUE`                   |
| Main Class                  | `--class CLASS_NAME`                  |
| Parameters                  | `[app arguments]`                     |
| Select JAR Resources        | `--jars JARS`                         |
| Select Python Resources     | `--py-files PY_FILES`                 |
| Select File Resources       | `--files FILES`                       |
| Select Archive Resources    | `--archives ARCHIVES`                 |

### Configuration Items

Configuration items correspond to the `--conf` option in `spark-submit`. Note the following:

* `accessId`, `accessKey`, `projectName`, and `endpoint` do **not** need to be explicitly configured—they default to the production account credentials. (You may explicitly configure them only if necessary; doing so will override the defaults.)

* All other configurations from `spark-defaults.conf` must be added individually as configuration items in DataWorks.

### How to Pass Parameters (e.g., `bizdate`)

* Similar to SQL nodes, first add the parameter under **Scheduling → Parameters**.

![image8](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/e9bcf652514ef95f463039c224d22771.png#alt=image.png)<br />

* Then reference this parameter in the **Parameters** field of the Spark node. The parameter will be passed to your main class, where you can parse it in your code.

**Java/Scala:**

![image9](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/68c282f810d83d3efb9cf2ce2654ad10.png#alt=image.png)<br />

**Python:**

![image10](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/42b4f596eac16f2eb55186f98d02352c.png#alt=image.png)


### Resource Upload

* You must add all required resources for your job in DataWorks. These resources will be uploaded to your working directory at runtime. Supported resource types include:
```
1. JAR/Python resources: correspond to `--jars` and `--py-files` in spark-submit.
2. File resources: correspond to `--files`.
3. Archive resources: correspond to `--archives`. Archives are automatically decompressed, and the extracted directory name matches the resource name without its file extension. For example, if you upload a resource named `mnist.zip`, it will be extracted into a directory named `mnist`.
```

* DataWorks imposes a **50 MB size limit** on uploaded resources. If you need to use larger resources, you must first upload them as MaxCompute resources using [odpscmd](https://help.aliyun.com/document_detail/27971.html?spm=a2c4g.11174283.6.990.3158590eUSc7JU), then add those resources in DataStudio. See the [official documentation](https://help.aliyun.com/document_detail/137575.html?spm=a2c4g.11186623.6.813.665b1861iN9oa8) for details.
