## Install
Download
```sh
wget https://dlcdn.apache.org/spark/spark-3.2.1/spark-3.2.1-bin-hadoop3.2.tgz
```

Unzip file to `/usr/local` path
```sh
tar -xzvf spark-3.2.1-bin-hadoop3.2.tgz -C /usr/local
```

Rename spark folder
```sh
mv /usr/local/spark-3.2.1-bin-hadoop3.2 /usr/local/spark
```

```sh
echo 'export SPARK_HOME=/usr/local/spark' >> ~/.bashrc
echo 'export PATH=$PATH:$SPARK_HOME/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$SPARK_HOME/sbin' >> ~/.bashrc

source ~/.bashrc
```
Python3
```sh
yum install -y python3
```

pyspark
```sh
pip3 install pyspark findspark
```

## Setup
### spark-env.sh
```sh
cp -f $SPARK_HOME/conf/spark-env.sh.template $SPARK_HOME/conf/spark-env.sh 
```

```sh
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_CONF_DIR=/usr/local/hadoop/etc
export SPARK_HOME=/usr/local/spark
export SPARK_CONF_DIR=/usr/local/spark/conf
export SPARK_MASTER_WEBUI_PORT=18080
```

### spark-defaults.conf 
```sh
cp -f $SPARK_HOME/conf/spark-defaults.conf.template $SPARK_HOME/conf/spark-defaults.conf
```

```sh
spark.master              yarn
spark.eventLog.enabled    true
spark.eventLog.dir        /usr/local/spark/logs
```
### workers
```sh
cp -f $SPARK_HOME/conf/workers.template $SPARK_HOME/conf/workers
```

```
#localhost
worker1
worker2
```

### Spark log dir
```sh
mkdir -p $SPARK_HOME/logs
```

## Startup

## Shutdown
