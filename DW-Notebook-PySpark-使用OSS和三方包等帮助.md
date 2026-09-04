# DataWorks Notebook MaxCompute Spark 使用帮助

> **重要：升级 `dataworks-magic` 是使用本文功能的必要条件，不是可选操作。为了完整使用本文中的配置和 Python 打包功能，请先将 `dataworks-magic` 升级到 `0.1.19.0` 或更高版本，并重新启动 Notebook Kernel。低版本即使能执行 `%%maxcompute_spark`，相关配置也可能不识别或不生效。**

各功能要求的最低版本如下：

| 功能 | dataworks-magic 最低版本 | 说明 |
| --- | --- | --- |
| `spark_conf` | `0.1.15.2` | 低于该版本不能使用本文中的 Spark 配置方式 |
| `livy_server_conf` | `0.1.19.0` | 旧版本使用功能等效的 `config`；`0.1.19.0` 起推荐使用职责更清晰的新名称 `livy_server_conf` |
| `maxcompute_spark package` | `0.1.19.0` | 低于该版本不支持 Notebook 内的 Python 三方包打包命令 |

因此，使用本文全部功能时，必须满足：`dataworks-magic >= 0.1.19.0`。

可以在 Notebook Python Cell 中确认当前版本：

```python
import dataworks

print(dataworks.__version__)
```

## 一、使用自定义配置

不要跳过版本检查。如果版本不满足上述要求，请先在 DataWorks 个人开发环境中完成升级；升级后必须重新启动 Notebook Kernel，确保当前 Kernel 实际加载的是新版本。

当前 Cell 配置按用途分为以下几部分：

| 配置段 | 用途 |
| --- | --- |
| `livy_server_conf` | Livy Server 规格、生命周期和镜像等配置 |
| `spark_conf` | Spark Driver、Executor 和作业相关配置 |
| `client_conf` | dataworks-magic 本地等待、重试和日志配置 |
| `quota` | Livy 使用的 MaxCompute quota |

`livy_server_conf` 专门用于 Livy Server 规格、生命周期和镜像等配置。旧版本使用的 `config` 与它功能等效，两者只是字段名称不同，并不影响 Livy 参数本身的含义。`0.1.19.0` 引入 `livy_server_conf` 这个新名称，是为了让它与 Spark 参数 `spark_conf`、客户端参数 `client_conf` 的职责区分更加清晰、易懂。

为兼容已有 Notebook，当前版本仍然接受旧名称 `config`，但新代码建议统一使用 `livy_server_conf`。如果两者同时出现，以 `livy_server_conf` 为准，`config` 会被忽略。

下面的例子设置 Livy 规格和最长空闲时间，并为 Spark 开启三层模型：

```python
%%maxcompute_spark
{
    "livy_server_conf": {
        "cpu": 1,
        "memory": "4096M",
        "livy.server.max.idle.time": "10m"
    },
    "quota": "<your_quota>",
    "spark_conf": {
        "spark.sql.catalog.odps.enableNamespaceSchema": "true"
    }
}
```

通常不需要手动指定 Livy `name`。`maxcompute_spark` 默认启用 LivyPool，会根据 Project、quota、Livy 配置、Spark 配置及语言等条件复用合适的 Livy 和 Spark Session；没有可复用资源时会自动创建。

重新执行配置后，如果配置与缓存中的 Session 不一致，会申请或复用另一个匹配的 Session。切换 Session 会丢失原 Session 中已经创建的变量、临时视图等运行状态。

其他常用参数：

- `--force`：跳过已有 Session 的缓存匹配，强制申请新的 Session。
- `--no-use-pool`：关闭 LivyPool，使用旧的 Livy 管理流程；一般不建议使用。
- `client_conf`：只控制 Notebook 客户端行为，不会作为 Livy 或 Spark 配置提交。例如：

```python
%%maxcompute_spark
{
    "client_conf": {
        "wait_for_running_timeout_seconds": 900,
        "livy_session_startup_timeout_seconds": 900,
        "retry_seconds_to_sleep_list": [5, 10, 15]
    },
    "spark_conf": {
        "spark.executor.instances": "4"
    }
}
```

## 二、使用 OSS 存储

OSS Endpoint 必须使用 internal 内网地址，例如 `oss-cn-shanghai-internal.aliyuncs.com`。

请不要在 Notebook 中设置 `spark.hadoop.fs.oss.impl` 和 `spark.hadoop.fs.AbstractFileSystem.oss.impl`，否则可能导致 OSS 无法访问。

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.cupid.trusted.services.access.list": "<bucket-name>.<oss-endpoint>",
        "spark.hadoop.fs.oss.accessKeyId": "***",
        "spark.hadoop.fs.oss.accessKeySecret": "***",
        "spark.hadoop.fs.oss.endpoint": "<oss-endpoint>"
    }
}
```

## 三、使用第三方 Python 包

### 3.1 使用 `maxcompute_spark package` 打包（推荐）

`package` 命令会在服务端调用 pyodps-pack，将依赖打成 `.tar.gz`，并直接上传为 MaxCompute Archive Resource，不再需要在 Notebook 本地安装 pyodps、执行 pyodps-pack 或使用 odpscmd 上传。

相比本地 pyodps-pack，DataWorks Notebook 打包更加轻量，不需要用户准备或运行 Docker；受当前 Spark Python 环境限制，目前支持 Python `3.6`、`3.7` 和 `3.11`。

> **注意：不建议默认使用本地 pyodps-pack 打包。pyodps-pack 能够选择其他 Python 版本，只代表可以生成依赖包，不代表该版本能在 MaxCompute Spark 集群上成功运行。如果本地 Python 版本、操作系统、glibc、CPU 架构或底层动态库与 Spark 集群不一致，尤其是依赖中包含 `.so` 文件时，可能在实际运行阶段出现导入失败、动态库缺失或二进制不兼容等错误。除非已经明确确认并复刻 Spark 集群环境，否则建议使用 DataWorks Notebook 支持的 `3.6`、`3.7` 或 `3.11` 版本进行打包。**

建议使用 Python 3.11。当前支持 `3.6`、`3.7` 和 `3.11`，命令会自动为打包任务选择相应的 Livy 镜像；Python 3.11 对应 Alinux3 镜像。

> **最重要的兼容要求：`pack_conf.pythonVersion` 必须与最终运行 Spark Session 所使用的 Python 版本一致。`package` 命令只决定使用哪个 Python 版本打包依赖，不会自动切换后续 Spark Session 的 Python 环境。版本不一致时，即使打包成功，也可能在 Spark Driver 或 Executor 中出现无法导入、动态库不兼容等运行时错误。**

Notebook 中 Spark 默认使用 Python 3.11。不同版本的对应关系如下：

| 打包时的 `pythonVersion` | 最终 Spark Python | Spark Session 需要的版本配置 |
| --- | --- | --- |
| `3.11` | 默认 Python 3.11 | 不需要切换 Python 环境 |
| `3.6` | Python 3.6.8 | 设置 `spark.hadoop.odps.spark.alinux3.enabled=false`；非 Alinux3 环境默认使用 Python 3.6.8，无需设置其他 Python 环境参数 |
| `3.7` | Python 3.7.9 | 设置 `spark.hadoop.odps.spark.alinux3.enabled=false`、`spark.hadoop.odps.cupid.resources=public.python-3.7.9-ucs4.tar.gz`、`spark.pyspark.python=./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3` |

使用 Python 3.6.8 时，启动最终 Spark Session 至少需要：

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.spark.alinux3.enabled": "false"
    }
}
```

使用 Python 3.7.9 时，启动最终 Spark Session 需要：

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.spark.alinux3.enabled": "false",
        "spark.hadoop.odps.cupid.resources": "public.python-3.7.9-ucs4.tar.gz",
        "spark.pyspark.python": "./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3"
    }
}
```

更多 Python 环境参数请参考 [PySpark Python 版本和依赖支持](https://help.aliyun.com/zh/maxcompute/user-guide/pyspark-python-version-and-dependencies#204b64f2c212w)。加载本次打包生成的依赖 Resource 时，还需要按 3.4 节配置 `cupid.resources` 和 `PYTHONPATH`。

最简单的用法如下。多个依赖必须使用换行分隔，不能使用逗号或空格分隔：

```python
%%maxcompute_spark package
{
    "pack_conf": {
        "pythonVersion": "3.11",
        "requirements": "requests==2.32.3\nnumpy==1.26.4\npandas==2.2.3\npyarrow==17.0.0",
        "packName": "py311-deps.tar.gz"
    }
}
```

也可以把 requirements 直接写成多行文本，并将后续行缩进到与第一行内容对齐。dataworks-magic 会自动处理换行并去掉每行首尾的缩进空白，因此这些用于排版的空格不会进入最终 requirements 内容：

```python
%%maxcompute_spark package
{
    "pack_conf": {
        "pythonVersion": "3.11",
        "requirements": "requests==2.32.3
                         numpy==1.26.4
                         pandas==2.2.3
                         pyarrow==17.0.0",
        "packName": "py311-deps.tar.gz"
    }
}
```

`pack_conf` 字段说明：

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `pythonVersion` | 是 | 支持 `3.6`、`3.7`、`3.11`，也支持对应的完整版本号 |
| `requirements` | 至少提供一种依赖来源 | requirements.txt 格式的多行字符串 |
| `sources` | 至少提供一种依赖来源 | 使用已有 requirements Resource 或 Python 项目；单来源可直接传一个对象，多来源再传数组 |
| `packProject` | 否 | 打包产物上传到的 MaxCompute Project；不填时使用当前 DataWorks 计算资源对应的 MaxCompute Project |
| `packName` | 否 | 输出 Archive Resource 名称；不填时自动生成并打印在日志中，显式指定时必须以 `.tar.gz` 结尾 |
| `overwrite` | 否 | 是否覆盖同名 Resource；默认覆盖，通常无需填写 |
| `timeout` | 否 | 服务端打包超时；默认 `1h`，预计耗时超过 1 小时时再显式设置，例如 `2h` |

`packProject` 决定打包产物上传到哪个 MaxCompute Project。不填写时，默认使用当前 DataWorks 计算资源对应的 MaxCompute Project。

`packName` 不填写时会自动生成，生成的名称会打印在打包日志中。建议显式指定一个以 `.tar.gz` 结尾的名称，便于后续引用打包产物以及使用同一个名称重新打包。

`overwrite` 主要用于使用相同的 `packName` 重新打包。上传时默认覆盖同名 Resource，一般无需显式填写。

`timeout` 默认是 `1h`。只有预计打包时间超过 1 小时时才需要显式配置，例如 `"timeout": "2h"`。

不要把打包超时写到 `client_conf.package_timeout_seconds`，该字段会被忽略；服务端打包超时只能通过 `pack_conf.timeout` 设置。`package` 命令也不会使用 `spark_conf`。

一般场景只使用一种依赖来源：直接填写三方包时使用 `requirements`，引用已有文件或项目时使用单个 `sources` 对象。只有高级组合场景才需要同时填写 `requirements` 和 `sources`，或在 `sources` 中提供数组；所有依赖最终仍会合并到同一个输出包中。

### 3.2 使用已有 Resource 打包（单来源优先）

大多数任务只需要一个依赖来源。单来源时，`sources` 可以直接填写一个对象，不需要为了一个来源再套一层数组。

常见场景的选择方式如下：

| 场景 | 推荐写法 |
| --- | --- |
| 直接填写 PyPI 三方包 | 使用 3.1 节的 `pack_conf.requirements` |
| 已经在 MaxCompute 中上传了 requirements.txt | 使用 `sources.type: "requirements"` |
| 需要安装自己的 Python 项目 | 使用 `sources.type: "project"` |

这里有两个名字相近但用途不同的字段：

- `pack_conf.requirements`：内容就是直接填写的 requirements 文本，例如 `pandas==2.2.3`。
- `sources.type: "requirements"`：`resource` 填写 MaxCompute 中已有 requirements 文件的 Resource 名称。

#### 使用 requirements Resource

假设 MaxCompute Project 中已有一个名为 `requirements.txt` 的 FILE Resource，可以这样打包：

```python
%%maxcompute_spark package
{
    "pack_conf": {
        "pythonVersion": "3.11",
        "sources": {
            "type": "requirements",
            "resource": "<your_project>.requirements.txt"
        },
        "packName": "py311-requirements.tar.gz"
    }
}
```

`type: "requirements"` 表示读取一个已有的 requirements 文件。`resource` 必须使用 `<project>.<resourceName>` 格式，文件内容遵循 requirements.txt 语法，每个依赖占一行。

#### 使用 Python project Resource

如果需要把自己的 Python 项目连同其依赖一起打包，先将项目上传为 MaxCompute FILE 或 ARCHIVE Resource，然后使用 `type: "project"`：

```python
%%maxcompute_spark package
{
    "pack_conf": {
        "pythonVersion": "3.11",
        "sources": {
            "type": "project",
            "resource": "<your_project>.my_python_project.tar.gz"
        },
        "packName": "py311-project.tar.gz"
    }
}
```

项目 Resource 必须是 `.zip` 或 `.tar.gz`，解压后的项目目录中必须包含 `setup.py` 或 `pyproject.toml`。如果真正的项目位于压缩包内的某个子目录，再增加 `subdir`：

```json
"sources": {
    "type": "project",
    "resource": "<your_project>.my_python_project.tar.gz",
    "subdir": "python"
}
```

#### 多来源打包（高级用法）

只有确实需要同时合并多个 requirements 文件或 Python 项目时，才把 `sources` 写成数组。所有来源会在同一个任务中处理，最终只生成一个 `packName` 对应的 Archive Resource：

```python
%%maxcompute_spark package
{
    "pack_conf": {
        "pythonVersion": "3.11",
        "sources": [
            {
                "type": "requirements",
                "resource": "<your_project>.requirements.txt"
            },
            {
                "type": "project",
                "resource": "<your_project>.my_python_project.tar.gz"
            }
        ],
        "packName": "py311-all-deps.tar.gz"
    }
}
```

多个来源中的版本约束和 Python 包名不能互相冲突。直接填写依赖文本时，一般优先使用 3.1 节的顶层 `requirements`；`type: "inline"` 仍然兼容，但通常没有必要使用。完整的 Livy 类型 `requirements_text`、`requirements_resource`、`project_resource` 也继续兼容。

### 3.3 打包任务使用的 Livy

默认情况下，`package` 会优先复用同一 Project 下镜像类型匹配的 Running Livy。Python 3.11 只匹配 Alinux3 Livy，Python 3.6/3.7 只匹配非 Alinux3 Livy。

如果没有可复用的 Livy，命令会创建一个 `pydeps-*` Livy。默认不会自动删除新创建或复用的 Livy，以便后续任务继续复用。

如果希望强制创建一次性的临时 Livy，并在打包结束或失败后清理，可使用：

```python
%%maxcompute_spark package --force
{
    "pack_conf": {
        "pythonVersion": "3.11",
        "requirements": "requests==2.32.3\nnumpy==1.26.4",
        "packName": "py311-deps.tar.gz"
    }
}
```

打包过程会输出 Livy Logview、任务 ID、进度和目标 Resource；详细日志可以查看对应 Livy Logview 的 Driver stderr。

### 3.4 在 Spark Session 中使用打包结果

打包成功后，将生成的 Archive Resource 配置到 Spark。下面是 Notebook 默认 Python 3.11 的配置示例。多个 `cupid.resources` 使用英文逗号分隔，多个 `PYTHONPATH` 使用英文冒号分隔。

pyodps-pack 的依赖位于归档内的 `packages` 子目录，因此配置如下：

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.cupid.resources": "<your_project>.py311-deps.tar.gz",
        "spark.executorEnv.PYTHONPATH": "./<your_project>.py311-deps.tar.gz/packages",
        "spark.yarn.appMasterEnv.PYTHONPATH": "./<your_project>.py311-deps.tar.gz/packages"
    }
}
```

如果打包时使用 `pythonVersion: "3.6"`，最终 Spark Session 还必须在上述 `spark_conf` 中增加：

```json
"spark.hadoop.odps.spark.alinux3.enabled": "false"
```

非 Alinux3 环境默认使用 Python 3.6.8，除加载打包产物所需的 `cupid.resources` 和 `PYTHONPATH` 外，无需设置其他 Python 环境参数。

如果打包时使用 `pythonVersion: "3.7"`，公共 Python 3.7.9 环境和本次生成的依赖包都需要加载，完整示例如下：

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.spark.alinux3.enabled": "false",
        "spark.hadoop.odps.cupid.resources": "public.python-3.7.9-ucs4.tar.gz,<your_project>.py37-deps.tar.gz",
        "spark.pyspark.python": "./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3",
        "spark.executorEnv.PYTHONPATH": "./<your_project>.py37-deps.tar.gz/packages",
        "spark.yarn.appMasterEnv.PYTHONPATH": "./<your_project>.py37-deps.tar.gz/packages"
    }
}
```

这里不能只保留其中一个 `cupid.resources`：`public.python-3.7.9-ucs4.tar.gz` 提供 Python 3.7.9 运行环境，`<your_project>.py37-deps.tar.gz` 提供本次打包的三方依赖。

`cupid.resources` 的具体效果可参考[数据互通配置](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE#maxcompute%E6%95%B0%E6%8D%AE%E4%BA%92%E9%80%9A%E9%85%8D%E7%BD%AE)，PYTHONPATH 可参考[引用自定义 Python 包](https://github.com/aliyun/MaxCompute-Spark/wiki/PySpark-Python%E7%89%88%E6%9C%AC%E5%92%8C%E4%BE%9D%E8%B5%96%E6%94%AF%E6%8C%81#%E5%BC%95%E7%94%A8%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89%E7%9A%84python%E5%8C%85)。如果归档不是由 pyodps-pack 生成，请根据实际目录结构设置 PYTHONPATH。

### 3.5 手工打包（不推荐，仅作为备用方式）

无法使用 `maxcompute_spark package`，并且能够确保本地打包环境与目标 Spark 集群环境一致时，才考虑手工执行：

```bash
pip install pyodps
pyodps-pack -r requirements.txt --python-version=3.11 -o py311-deps.tar.gz
```

然后在 odpscmd 中上传：

```sql
add archive /path/to/py311-deps.tar.gz -f;
```

## 四、使用 JAR 或其他资源包

以 tar.gz 为例，在 odpscmd 中上传：

```sql
add archive /path/to/<package-name> -f;
```

配置 Spark 加载资源，多个资源使用英文逗号分隔：

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.cupid.resources": "<your_project>.<package-name>"
    }
}
```

该配置可以与 Python 包合并，统一填写在 `spark_conf` 中。

## 五、高级配置

### 5.1 指定 Spark 版本

当前支持的版本包括：

```text
spark-3.1.1-odps0.47.0
spark-3.4.2-odps0.48.0（默认）
spark-3.5.2-odps0.49.0
```

具体可用版本以当前 MaxCompute 环境为准。设置方式：

```python
%%maxcompute_spark
{
    "spark_conf": {
        "spark.hadoop.odps.spark.version": "spark-3.4.2-odps0.48.0"
    }
}
```

### 5.2 选择 Spark Python 环境

Notebook 中 Spark 默认使用 Python 3.11。切换到 Python 3.6.8 或 Python 3.7.9 时，需要在 `spark_conf` 中设置 `spark.hadoop.odps.spark.alinux3.enabled=false`；Python 3.7.9 还需要加载 `public.python-3.7.9-ucs4.tar.gz` 并设置 `spark.pyspark.python`。完整配置见 3.1 和 3.4 节。

`livy_server_conf` 管理的是 Livy Server 参数，不能替代 Spark Python 环境切换所需的 `spark_conf`。打包使用的 `pack_conf.pythonVersion`、Spark Session 实际使用的 Python 版本和依赖包二进制环境必须保持一致。

更多说明请参考 [PySpark Python 版本和依赖支持](https://help.aliyun.com/zh/maxcompute/user-guide/pyspark-python-version-and-dependencies#204b64f2c212w)。

### 5.3 使用 Matplotlib 绘图

先通过第三部分的方法打包并加载 matplotlib，然后在 Notebook 中绘图：

```python
%%spark
import matplotlib
import matplotlib.pyplot as plt

matplotlib.use("Agg")

fig = plt.figure()
x = [1, 2, 3, 4]
y = [20, 22, 19, 23]

plt.plot(x, y, marker="o", linestyle="--", color="b")
plt.title("Temperature Change Over Time")
plt.xlabel("Time")
plt.ylabel("Temperature")

%matplot plt
```

## 六、Livy 相关配置

可以参考 [Apache Livy 配置](https://github.com/apache/incubator-livy/tree/master/conf)，但大部分参数不建议自行修改。以下是当前常用配置：

- `livy.server.access-control.enabled`
  - 平台默认：`true`
  - 是否开启权限控制，不建议关闭。
- `livy.server.max.alive.time`
  - 默认：`3d`
  - Livy Server 最长存活时间；设置为 `0` 可关闭该限制。
- `livy.server.max.alive.session.wait.time`
  - 默认：`1d`
  - Livy 达到最长存活时间后，等待现有 Session 和 Python 打包任务结束的最长时间；等待期间不再接收新任务。
- `livy.server.max.idle.time`
  - 默认：`1h`
  - Livy Server 没有 Session 时允许保持空闲的最长时间。
- `livy.server.session.timeout`
  - 默认：`1h`
  - Spark Session 无活动后的超时时间。
- `livy.server.session.timeout-check.skip-busy`
  - 默认：`false`
  - 为 `true` 时，仍有任务运行的 busy Session 不执行空闲超时。
- `livy.server.session.state-retain.sec`
  - 默认：`300s`
  - 已结束 Session 的状态在 Livy 内存中继续保留、供查询的时间；它不是 Session 重启保留时间。
- `livy.server.session.max-creation`
  - 默认：`50`
  - 单个 Livy Server 允许同时创建或存在的 Session 数量上限。

时间参数通常支持 `s`、`m`、`h`、`d`，例如 `30m`、`12h`、`3d`。
