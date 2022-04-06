### Install
- download zookeeper
```sh
wget https://dlcdn.apache.org/zookeeper/zookeeper-3.8.0/apache-zookeeper-3.8.0-bin.tar.gz
```

- unzip file to `/usr/local` path
```sh
tar -zxvf apache-zookeeper-3.8.0-bin.tar.gz -C /usr/local
```

- rename zookeeper folder
```sh
mv /usr/local/apache-zookeeper-3.8.0-bin /usr/local/zookeeper
```

- setup env
```sh
echo 'export export ZK_HOME=/usr/local/zookeeper' >> ~/.bashrc
echo 'export PATH=$PATH:$ZK_HOME/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$ZK_HOME/sbin' >> ~/.bashrc
```

```sh
source ~/.bashrc
```

### Setup
```sh
mkdir -p $ZK_HOME/data
mkdir -p $ZK_HOME/logs

cp -f $ZK_HOME/conf/zoo_sample.cfg $ZK_HOME/conf/zoo.cfg
```

- edit zoo.cfg
```sh
vim $ZK_HOME/conf/zoo.cfg
```

- zoo.cfg
```
...
dataDir=/usr/local/zookeeper/data
dataLogDir=/usr/local/zookeeper/logs
...
server.1=master1:2888:3888
server.2=master2:2888:3888
server.3=worker1:2888:3888
```

- make myid (master1, master2, worker1)
```sh
# master1
echo '1' > $ZK_HOME/data/myid
```

```sh
# master2
echo '2' > $ZK_HOME/data/myid
```

```sh
# worker1
echo '3' > $ZK_HOME/data/myid
```

- edit `/etc/hosts` file
```sh
vim /etc/hosts
```

```sh
172.19.0.10     master1
172.19.0.11     master2
172.19.0.12     worker1
```

#### Startup
```sh
zkServer.sh start
```

#### Status (leader, follower)
```sh
zkServer.sh status
```

#### Shutdown
```sh
zkServer.sh stop
```

