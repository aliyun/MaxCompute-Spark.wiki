## Python Package Dependencies

In many cases, PySpark jobs depend on additional Python libraries, plugins, or custom modules. Since the MaxCompute cluster does not allow arbitrary installation of Python packages, you must package these dependencies locally and upload them via `spark-submit`. The packaging environment should match the runtime environment as closely as possible. We provide the following packaging approaches:

* **Option 1**: Use public resources directly (no extra upload required; limited to the default Python environments provided).
* **Option 2**: Upload a single `.whl` package (suitable for simple cases with few additional dependencies).
* **Option 3**: Use `pyodps-pack` for quick packaging.
* **Option 4**: Use a script to auto-generate a full Python environment (based on Docker, supporting popular Python versions; combines your `requirements.txt` to produce a complete package in one command).
* **Option 5**: Package a Python environment using a Docker container (allows arbitrary Python version selection; Docker only provides a Linux build environment—the final package must be uploaded as a MaxCompute resource).

### 1. Using Public Resources Directly (No Packaging)

#### Default Python 2.7.13 Environment
```
spark.hadoop.odps.cupid.resources = public.python-2.7.13-ucs4.tar.gz
spark.pyspark.python = ./public.python-2.7.13-ucs4.tar.gz/python-2.7.13-ucs4/bin/python
```
Pre-installed packages: [List](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py27/py27-default_req.txt)

#### Default Python 3.6.12 Environment
```
spark.hadoop.odps.cupid.resources = public.python-3.6.12.tar.gz
spark.pyspark.python = ./public.python-3.6.12.tar.gz/python-3.6.12/bin/python3
```

#### Default Python 3.7.9 Environment
```
spark.hadoop.odps.cupid.resources = public.python-3.7.9-ucs4.tar.gz
spark.pyspark.python = ./public.python-3.7.9-ucs4.tar.gz/python-3.7.9-ucs4/bin/python3
```
Pre-installed packages: [List](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py37/py37-default_req.txt)

### 2. Uploading a Single Wheel Package

For simple dependencies, upload a single `.whl` file (preferably a `manylinux`-compatible wheel from https://pypi.org/).

#### Usage:
```
(1) Rename the .whl file to a .zip file (e.g., rename pymysql.whl to pymysql.zip).
(2) Upload the renamed .zip file as an "archive"-type resource.
(3) Reference it in your DataWorks Spark node (as an archive resource).
(4) Add the following configurations in spark-defaults.conf or DataWorks to enable import:

    ## Configuration
    spark.executorEnv.PYTHONPATH=pymysql  
    spark.yarn.appMasterEnv.PYTHONPATH=pymysql
    
    ## Code
    import pymysql
```

### 3. Quick Packaging with `pyodps-pack`

When you have many dependencies and are flexible about the Python version, use the `pyodps-pack` tool. See the official guide: [Creating and Using Third-Party Packages – PyODPS 0.12.4](https://pyodps.readthedocs.io/zh-cn/latest/pyodps-pack.html). Docker is recommended for this method.

> Note: `pyodps-pack` currently supports Python 3.8–3.14. The example below uses Python 3.11.

#### Steps:

1. **Package with `pyodps-pack`**
   ```bash
   # Install pyodps in your dev environment
   pip install pyodps

   # Package a single library (e.g., pandas)
   pyodps-pack pandas --python-version=3.11 -o pyodps-pandas.tar.gz

   # Or package from requirements.txt
   pyodps-pack -r requirements.txt --python-version=3.11 -o pyodps-pandas.tar.gz
   ```

2. **Upload the package**
   ```sql
   -- In odpscmd
   ADD ARCHIVE /path/to/pyodps-pandas.tar.gz -f;
   ```

3. **Configure job startup**
   ```
   # In spark-defaults.conf
   spark.hadoop.odps.cupid.resources = {your_project}.pyodps-pandas.tar.gz
   spark.executorEnv.PYTHONPATH = ./{your_project}.pyodps-pandas.tar.gz/packages
   spark.yarn.appMasterEnv.PYTHONPATH = ./{your_project}.pyodps-pandas.tar.gz/packages

   # Optional: specify Spark 3.4/3.5 and Python 3.11
   spark.hadoop.odps.spark.version = spark-3.4.2-odps0.48.0
   # OR
   spark.hadoop.odps.spark.version = spark-3.5.2-odps0.48.0
   spark.hadoop.odps.spark.alinux3.enabled = true
   ```

### 4. One-Click Packaging with Script

For complex dependency sets, uploading individual wheels becomes impractical. We provide a script ([download here](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/scripts/generate_env_pyspark.sh)) that generates a complete Python environment from a `requirements.txt` file.

#### Usage:
```bash
$ chmod +x generate_env_pyspark.sh
$ ./generate_env_pyspark.sh -h 
Usage:
generate_env_pyspark.sh [-p] [-r] [-t] [-c] [-h]
Description:
-p ARG: Python version (supports 2.7, 3.5, 3.6, 3.7)
-r ARG: Local path to your requirements.txt
-t ARG: Output directory for the .tar.gz package
-c    : Clean mode—only include your requirements, no pre-installed deps
-h    : Show help
```

#### Examples:
```bash
# With pre-installed dependencies
./generate_env_pyspark.sh -p 3.7 -r your_requirements.txt -t ./output

# Clean mode (smaller package)
./generate_env_pyspark.sh -p 3.7 -r your_requirements.txt -t ./output -c
```

#### Notes:
- Requires **Docker** on macOS/Linux ([install guide](https://docs.docker.com/engine/install/)).
- Only supports Python 2.7, 3.5, 3.6, and 3.7. **Python 3.7 is strongly recommended**.
- `-c` (clean mode) excludes pre-installed packages → smaller output.
  - Pre-installed dependency lists:
    - [Python 2.7](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py27/py27_req.txt)
    - [Python 3.5](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py35/py35_req.txt)
    - [Python 3.6](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py36/py36_req.txt)
    - [Python 3.7](https://odps-repo.oss-cn-hangzhou.aliyuncs.com/pyspark/py37/py37_req.txt)
- MaxCompute has a **500 MB resource size limit**—use `-c` if you don’t need pre-installed packages.

#### Using in Spark:
The script outputs a `.tar.gz` file (e.g., `py37.tar.gz`). Upload it as an archive:
```sql
-- In odpscmd
ADD ARCHIVE /your/path/to/py37.tar.gz -f;
```

Then configure your job:
```
spark.hadoop.odps.cupid.resources = your_project.py37.tar.gz
spark.pyspark.python = your_project.py37.tar.gz/bin/python
```

If the above doesn’t take effect (e.g., in Zeppelin notebooks), also set:
```
spark.yarn.appMasterEnv.PYTHONPATH = ./your_project.py37.tar.gz/bin/python
spark.executorEnv.PYTHONPATH = ./your_project.py37.tar.gz/bin/python
```

### 5. Packaging Python Environment with Docker Container

Use this method when:
- Your dependencies include `.so` files that can’t be installed via `pip`.
- You require a Python version outside 2.7/3.5–3.7.

#### Example: Building Python 3.8 on Alibaba Cloud Linux 2

1. **Create a Dockerfile**
   ```dockerfile
   FROM alibaba-cloud-linux-2-registry.cn-hangzhou.cr.aliyuncs.com/alinux2/alinux2:latest
   RUN curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo
   RUN curl -o /etc/yum.repos.d/epel.repo https://mirrors.aliyun.com/repo/epel-7.repo
   RUN set -ex \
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
   RUN set -ex \
       && mv /usr/bin/python /usr/bin/python27 \
       && mv /usr/bin/pip /usr/bin/pip-python27 \
       && ln -s /usr/local/python3/bin/python3.8 /usr/bin/python \
       && ln -s /usr/local/python3/bin/pip3 /usr/bin/pip
   RUN set -ex \
       && sed -i "s#/usr/bin/python#/usr/bin/python27#" /usr/bin/yum \
       && sed -i "s#/usr/bin/python#/usr/bin/python27#" /usr/libexec/urlgrabber-ext-down \
       && yum install -y deltarpm
   RUN pip install --upgrade pip
   ```

   *(A similar Dockerfile for Python 3.7 on Alibaba Cloud Linux 3 is also provided in the original text.)*

2. **Build and run the container**
   ```bash
   docker build --platform linux/amd64 -t python-centos:3.8 .
   docker run --platform linux/amd64 -itd --name python3.8 python-centos:3.8 bash
   ```

3. **Install dependencies inside the container**
   ```bash
   docker attach python3.8
   pip install your-required-packages
   ```

4. **Package the Python environment**
   ```bash
   cd /usr/local/
   zip -r python3.8.zip python3/
   ```

5. **Copy to host machine**
   ```bash
   # Exit container (Ctrl+P+Q)
   docker cp python3.8:/usr/local/python3.8.zip .
   ```

6. **Upload to MaxCompute**
   ```sql
   ADD ARCHIVE /path/to/python3.8.zip -f;
   ```

7. **Configure Spark job**
   ```
   spark.hadoop.odps.cupid.resources=[project_name].python3.8.zip
   spark.pyspark.python=./[project_name].python3.8.zip/python3/bin/python3.8
   ```

#### Handling `.so` Files:
If `.so` files are missing at runtime, manually place them in the package and set:
```
spark.executorEnv.LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./[project].python3.8.zip/python3/[so_dir]
spark.yarn.appMasterEnv.LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./[project].python3.8.zip/python3/[so_dir]
```

## Referencing Custom Python Packages

To use your own Python modules without uploading multiple `.py` files:

1. **Create a ZIP package**
   ```bash
   cd /path/to/parent_dir
   touch __init__.py
   zip -r target_dir.zip target_dir/
   # Important: Use relative paths; the ZIP should unpack directly into target_dir/, not parent_dir/target_dir/
   ```

2. **Upload the ZIP**
   - Via DataWorks (as archive resource), or
   - Via `odpscmd`: `ADD ARCHIVE target_dir.zip -f;`

3. **Reference in job**
   - In DataWorks node (add as archive), or
   - Via config: `spark.hadoop.odps.cupid.resources=[project].target_dir.zip:target_dr`

4. **Set PYTHONPATH and import**

   > **Note**: `./` refers to `/workdir/`. Always know your package’s internal structure!

   **Case 1**: ZIP contains `target_dir.zip/sub/target_module`
   ```
   spark.executorEnv.PYTHONPATH=./target_dir
   spark.yarn.appMasterEnv.PYTHONPATH=./target_dir
   # In code:
   from sub import target_module.xxx
   ```

   **Case 2**: ZIP contains `target_dir.zip/target_module`
   ```
   spark.executorEnv.PYTHONPATH=./
   spark.yarn.appMasterEnv.PYTHONPATH=./
   # In code:
   from target_module import xxx
   ```

   Adjust accordingly based on your actual directory layout.
