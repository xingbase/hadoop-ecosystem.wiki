## Install
Download
```sh
wget https://dlcdn.apache.org/spark/spark-3.2.1/spark-3.2.1-bin-hadoop3.2.tgz
```

```sh
tar -xzvf spark-3.2.1-bin-hadoop3.2.tgz -C /usr/local
```

```sh
mv /usr/local/spark-3.2.1-bin-hadoop3.2 /usr/local/spark
```

```sh
echo 'export SPARK_HOME=/usr/local/spark' >> ~/.bashrc
echo 'export PATH=$PATH:$SPARK_HOME/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$SPARK_HOME/sbin' >> ~/.bashrc

source ~/.bashrc
```

## Setup
### spark-env.sh
```sh
export SPARK_HOME=/usr/local/spark
export SPARK_CONF_DIR=/usr/local/spark/conf
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_CONF_DIR=/usr/local/hadoop/etc/hadoop
export SPARK_MASTER_WEBUI_PORT=18080
```

### spark-defaults.conf 
```sh
spark.master              yarn
spark.eventLog.enabled    true
spark.eventLog.dir        /usr/local/spark/logs
```

## Startup

## Shutdown
