## Package依赖
很多情况下pyspark依赖其他python库/插件/项目，由于odps集群无法自由安装python库，需在本地打包后通过spark-submit上传。对于特定依赖，打包环境需跟线上环境保持一致。我们提供了以下多种打包方式：

* 方案一：使用预先打包的Python资源（只能使用默认提供的python环境）

  1. 公共云：直接通过参数引用
  2. 专有云：下载预先打包的Python包，上传到Project中后，再通过参数引用
* 方案二：上传单个wheel包（适用于需要的额外python依赖数量较少、较为简单）
* 方案三：利用pyodps-pack快捷打包
* 方案四：利用脚本一键生成python环境（基于docker提供当前流行的若干版本的python环境，结合用户提供的requirements文件，利用脚本一键生成完整python包）
* 方案五：利用docker容器打包Python环境（可以任意选择python版本，docker容器只是提供了一个linux环境，最终需要把python环境上传到Maxcompute的资源中）

### 1. 使用预先打包的Python资源
#### 公共云默认提供的Python 2.7.13环境配置
```
spark.hadoop.odps.cupid.resources = public.python-2.7.13-ucs4.tar.gz
spark.pyspark.python = ./public.python-2.7.13-ucs4.tar.gz/python-2.7.13-ucs4/bin/python
```
三方库List: [Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py27/py27-default_req.txt)

#### 公共云默认提供的Python 3.7.9环境配置
```
spark.hadoop.odps.cupid.resources = public.python-3.7.9-ucs4.tar.gz
spark.pyspark.python = ./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3
```
三方库List: [Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py37/py37-default_req.txt)

#### 专有云使用Python 3.7.9：
第一步：下载预先打包的Python包 [Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/spark/python/python-3.7.9-ucs4.tar.gz)

第二步：通过odpscmd执行以下命令上传到目标Project中
```
add archive /path/to/python-3.7.9-ucs4.tar.gz;
```
第三步：作业添加参数配置
```
spark.hadoop.odps.cupid.resources = [替换为目标Project].python-3.7.9-ucs4.tar.gz
spark.pyspark.python = ./[替换为目标Project].python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3
```

### 2. 上传单个wheel包
如果依赖较为简单，则可以只上传单个wheel包，通常需要选用manylinux版本，wheel包下载地址：https://pypi.org/
#### 使用方式：
```
（1）需要将wheel包重命名为zip包，例如将pymysql的wheel包重命名为pymysql.zip

（2）将重命名后的zip包上传（文件类型为archive）

（3）在Dataworks spark节点引用（archive类型）

（4）在spark-defaults.conf或dataworks配置项中添加配置以下后即可import
    ## 配置
    spark.executorEnv.PYTHONPATH=pymysql  
    spark.yarn.appMasterEnv.PYTHONPATH=pymysql
    
    ## 代码
    import pymysql
```

### 3. 利用 pyodps-pack 快捷打包

若需要的额外依赖较多且对python版本依赖度较小，可以使用`pyodps-pack` 工具来快速打包，详细打包方式可以参考[制作和使用三方包-PyODPS 0.12.4 文档](https://pyodps.readthedocs.io/zh-cn/latest/pyodps-pack.html)，使用`pyodps-pack`建议安装docker。此处给出打包pandas的具体使用样例（如果需要打包的额外依赖较多，可以使用requirement.txt），当前使用python3.11版本打包（`pyodps-pack`当前只支持3.8到3.14）

如果使用 DataWorks Notebook，也可以直接在 Notebook 中完成 Python 三方包打包，具体请参考 [DataWorks Notebook 使用说明](https://github.com/aliyun/MaxCompute-Spark/wiki/DW-Notebook-PySpark-%E4%BD%BF%E7%94%A8OSS%E5%92%8C%E4%B8%89%E6%96%B9%E5%8C%85%E7%AD%89%E5%B8%AE%E5%8A%A9)。这种方式更加轻量，不需要用户准备或运行 Docker；受当前 Spark Python 环境限制，目前支持 Python `3.6`、`3.7` 和 `3.11`。

> **注意：不建议默认使用本地 pyodps-pack 打包。pyodps-pack 能够选择其他 Python 版本，只代表可以生成依赖包，不代表该版本能在 MaxCompute Spark 集群上成功运行。如果本地 Python 版本、操作系统、glibc、CPU 架构或底层动态库与 Spark 集群不一致，尤其是依赖中包含 `.so` 文件时，可能在实际运行阶段出现导入失败、动态库缺失或二进制不兼容等错误。除非已经明确确认并复刻 Spark 集群环境，否则建议使用 DataWorks Notebook 支持的 `3.6`、`3.7` 或 `3.11` 版本进行打包。**

#### 使用

1. 使用`pyodps-pack`打包
```
# 在开发环境执行
pip install pyodps

# 此处使用的python版本建议和spark作业的python版本保持一致
pyodps-pack pandas --python-version=3.11 -o pyodps-pandas.tar.gz

# 也可以使用 requirements.txt
pyodps-pack -r requirements.txt --python-version=3.11 -o pyodps-pandas.tar.gz
```

2. 上传打包文件
```
# 在odpscmd执行
add archive /path/to/pyodps-pandas.tar.gz -f;
```

3. 设置作业启动配置
```
# 在spark-defaults.conf中设置
spark.hadoop.odps.cupid.resources = {your_project}.pyodps-pandas.tar.gz
spark.executorEnv.PYTHONPATH = ./{your_project}.pyodps-pandas.tar.gz/packages
spark.yarn.appMasterEnv.PYTHONPATH = ./{your_project}.pyodps-pandas.tar.gz/packages

# 如果使用 notebook 的用户打包请忽略以下内容
# 设置spark版本为3.4或3.5
spark.hadoop.odps.spark.version = spark-3.4.2-odps0.48.0
或 spark.hadoop.odps.spark.version = spark-3.5.2-odps0.48.0

# 使用该参数切换到python 3.11版本（可选，需要和pyodps-pack打包指定的python版本一致）
spark.hadoop.odps.spark.alinux3.enabled = true
```

### 4. 利用脚本一键打包
若需要的额外依赖较多，则采取第2个选项`上传单个wheel包`会导致重复操作量倍增。因此这里提供一个脚本（下载地址[Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/scripts/generate_env_pyspark.sh)）,只需提供一个编辑好的requirements文件（格式见[Here](https://pip.pypa.io/en/stable/user_guide/#requirements-files)）,就能够直接生成完整的python环境用于PySpark使用，具体如下。
#### 使用
```
$ chmod +x generate_env_pyspark.sh
$ generate_env_pyspark.sh -h 
Usage:
generate_env_pyspark.sh [-p] [-r] [-t] [-c] [-h]
Description:
-p ARG, the version of python, currently supports python 2.7, 3.5, 3.6 and 3.7 versions.
-r ARG, the local path of your python requirements.
-t ARG, the output directory of the gz compressed package.
-c, clean mode, we will only package python according to your requirements, without other pre-provided dependencies.
-h, display help of this script.
```

#### 示例
```
# 带有预装依赖的打包方式
$ generate_env_pyspark.sh -p 3.7 -r your_path_to_requirements -t your_output_directory

# 不带预装依赖的打包方式（clean mode）
generate_env_pyspark.sh -p 3.7 -r your_path_to_requirements -t your_output_directory -c
```
#### 说明
- 脚本适用于Mac/Linux环境，需要预先安装Docker, 见[官方文档](https://docs.docker.com/engine/install/)。
- 目前仅支持python 2.7、3.5、3.6和3.7版本，若对python版本不敏感，当前强烈推荐使用python 3.7。
- -c选项表示是否开启clean mode，clean mode无法使用预装依赖，但输出的python包更小。
    - 2.7预装依赖：[Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py27/py27_req.txt)
    - 3.5预装依赖：[Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py35/py35_req.txt)
    - 3.6预装依赖：[Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py36/py36_req.txt)
    - 3.7预装依赖：[Here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py37/py37_req.txt)
- 当前MaxCompute对上传资源的大小有500MB的限制，因此如果大部分预装依赖用不到，强烈推荐使用-c选项打包。

#### Spark中使用
generate_env_pyspark.sh脚本的输出为在指定目录下（-t选项）生成指定python版本（-p选项）的gz包，以python3.7为例，将生成py37.tar.gz。后续再将此包上传为archieve资源（以odpscmd执行为例，也可用odps-sdk上传，各种方式上传资源参考：[资源操作](https://help.aliyun.com/document_detail/27831.htm?spm=a2c4g.11186623.2.11.28b21ddbmDbPSM)）：
```
# 在odpscmd中执行
add archive /your/path/to/py37.tar.gz -f;
```
然后在spark配置中增加以下两项配置即可：
```
spark.hadoop.odps.cupid.resources = your_project.py37.tar.gz
spark.pyspark.python = your_project.py37.tar.gz/bin/python
```
若上述两个参数不生效，例如用于zeppelin调试pyspark时notebook中的python环境，还需在spark作业中增加以下两项配置：
```
spark.yarn.appMasterEnv.PYTHONPATH = ./your_project.py37.tar.gz/bin/python
spark.executorEnv.PYTHONPATH = ./your_project.py37.tar.gz/bin/python
```

### 5. 利用docker容器打包Python环境
#### 使用条件
（1）需要引入的依赖包含so文件等，无法通过上述zip文件的方式使用 和 无法进行pip install安装
<br/>（2）确实对除2.7、3.5、3.6、3.7以外的python版本有特殊需求
<br/>针对以上特殊情况，我们基于Docker提供以下步骤进行打包（以Python3.8为例）。
1. Docker镜像制作，在安装了docker环境的宿主机新建一个Dockerfile文件

python3.8 + alinux2 参考如下：
```
FROM alibaba-cloud-linux-2-registry.cn-hangzhou.cr.aliyuncs.com/alinux2/alinux2:latest
RUN curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo
RUN curl -o /etc/yum.repos.d/epel.repo https://mirrors.aliyun.com/repo/epel-7.repo
RUN set -ex \
    # 预安装所需组件
    && yum clean all \
    && yum makecache \
    && yum install -y wget tar libffi-devel zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gcc make initscripts zip\
    && wget https://www.python.org/ftp/python/3.8.20/Python-3.8.20.tgz \
    && tar -zxvf Python-3.8.20.tgz \
    && cd Python-3.8.20 \
    && ./configure prefix=/usr/local/python3 \
    && make \
    && make install \
    && make clean \
    && rm -rf /Python-3.8.20* \
    && yum install -y epel-release \
    && yum install -y python-pip
# 设置默认为python3
RUN set -ex \
    # 备份旧版本python
    && mv /usr/bin/python /usr/bin/python27 \
    && mv /usr/bin/pip /usr/bin/pip-python27 \
    # 配置默认为python3
    && ln -s /usr/local/python3/bin/python3.8 /usr/bin/python \
    && ln -s /usr/local/python3/bin/pip3 /usr/bin/pip
# 修复因修改python版本导致yum失效问题
RUN set -ex \
    && sed -i "s#/usr/bin/python#/usr/bin/python27#" /usr/bin/yum \
    && sed -i "s#/usr/bin/python#/usr/bin/python27#" /usr/libexec/urlgrabber-ext-down \
    && yum install -y deltarpm
# 更新pip版本
RUN pip install --upgrade pip
```
python3.7 + alinux3 参考如下：
```
FROM alibaba-cloud-linux-3-registry.cn-hangzhou.cr.aliyuncs.com/alinux3/alinux3:latest
RUN set -ex \
    && yum clean all \
    && yum makecache \
    && yum install -y \
        wget \
        tar \
        libffi-devel \
        zlib-devel \
        bzip2-devel \
        openssl-devel \
        ncurses-devel \
        sqlite-devel \
        readline-devel \
        tk-devel \
        xz-devel \
        gcc \
        make \
        initscripts \
        zip \
        which
RUN set -ex \
    && wget https://www.python.org/ftp/python/3.7.17/Python-3.7.17.tgz \
    && tar -zxvf Python-3.7.17.tgz \
    && rm -f Python-3.7.17.tgz \
    && cd Python-3.7.17 \
    && ./configure --prefix=/usr/local/python3 \
        --enable-optimizations \
    && make -j$(nproc) \
    && make install \
    && make clean \
    && cd / \
    && rm -rf Python-3.7.17 \
    && yum clean all

RUN ln -sf /usr/local/python3/bin/python3.7 /usr/bin/python \
    && ln -sf /usr/local/python3/bin/pip3 /usr/bin/pip

# 升级pip
RUN pip install --no-cache-dir --upgrade pip
```

2. 构建镜像并运行容器：
```
# 在Dockerfile文件的目录下运行如下命令：
docker build --platform linux/amd64 -t python-centos:3.8 .
docker run --platform linux/amd64 -itd --name python3.8 python-centos:3.8 bash
```
3. 进入容器安装所需的python依赖库：
```
docker attach python3.8
pip install [所需依赖库]
```
4. 打包python环境：
```
cd /usr/local/
zip -r python3.8.zip python3/
```
5. 拷贝容器中的python环境到宿主机：
```
ctrl+P+Q退出容器
在宿主机运行命令：docker cp python3.8:/usr/local/python3.8.zip .
```
6. 上传python3.8.zip包到Maxcompute资源，可以通过[Maxcompute客户端](https://help.aliyun.com/document_detail/27971.html?spm=a2c4g.11186623.6.958.78685b9ci3MYbu)进行上传，上传类型为archive，命令参考[资源操作](https://help.aliyun.com/document_detail/27831.html?spm=5176.11065259.1996646101.searchclickresult.d55650ea0QU1qd&aly_as=45TiiTdO2)
```
add archive /path/to/python3.8.zip -f;
```
7. 提交作业时只需要在spark-default.conf或dataworks配置项中添加以下配置即可（[spark.hadoop.odps.cupid.resources](https://github.com/aliyun/MaxCompute-Spark/wiki/07.-Spark%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3)配置项说明）
```
spark.hadoop.odps.cupid.resources=[project名].python3.8.zip
spark.pyspark.python=./[project名].python3.8.zip/python3/bin/python3.8
```
#### 注意事项：
```
通过Docker容器打包，如果遇到so包找不到的情况，则需要手动将so包放到python环境中（一般so包都能在容器中都能找到），并在spark作业中添加以下环境变量：

spark.executorEnv.LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./[project名].python3.8.zip/python3/[创建的so包目录]
spark.yarn.appMasterEnv.LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./[project名].python3.8.zip/python3/[创建的so包目录]
```

## 引用用户自定义的python包
很多情况下用户需要使用自定义的python文件，可以打包提交，这样避免了上传多个py文件，步骤如下：
1. 打压缩包：在目录下创建一个空白的__init__.py，生成一个zip压缩包
```
cd /path/to/parent_dir
touch __init__.py
zip -r target_dir.zip target_dir/
注意：使用相对路径进行压缩，不要将父目录打入zip包，target_dir.zip解压后不包含 parent_dir路径
```
2. 上传zip压缩包
```
* 方式一：使用dataworks上传为archive类型资源
* 方式二：使用odpscmd上传为archive类型资源
```
3. 任务引用zip包
```
* 方式一：在dataworks任务节点archive资源中引入zip压缩包
* 方式二：通过spark.hadoop.odps.cupid.resources参数引用zip包，并进行重命名，多个资源用逗号隔开
         参数示例：spark.hadoop.odps.cupid.resources=[替换project].target_dir.zip:target_dr 
```
4. 任务配置参数并引入 Python 包（如果对文件位置有疑惑请参考[数据互通配置](https://github.com/aliyun/MaxCompute-Spark/wiki/%E9%80%9A%E7%94%A8%E9%85%8D%E7%BD%AE#maxcompute%E6%95%B0%E6%8D%AE%E4%BA%92%E9%80%9A%E9%85%8D%E7%BD%AE)，所以**请一定要知道自己上传的包内部的目录结构**）:
> 注意：以下的 ./ 就表示当前工作目录 /workdir/。总而言之，请务必清楚自己上传的包的目录结构，并填写合理的 PYTHONPATH 环境变量和对应的 import 路径
```
## 1. 第一种情况：假设当前 target_dir.zip 的子目录结构为 target_dir.zip/sub/target_module
spark.executorEnv.PYTHONPATH=./target_dir
spark.yarn.appMasterEnv.PYTHONPATH=./target_dir
# 引入 Python 包
from sub import target_module.xxx

## 2. 第二种情况：假设当前 target_dir.zip 的子目录结构为 target_dir.zip/target_module
spark.executorEnv.PYTHONPATH=./
spark.yarn.appMasterEnv.PYTHONPATH=./
# 引入 Python 包
from target_module import xxx

## 其余情况类似，不再赘述...
``` 
