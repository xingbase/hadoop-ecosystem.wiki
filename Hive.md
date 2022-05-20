## Install
Install and use a Hive binary distribution, the command sequence looks like this
```sh
$ wget https://mirror.navercorp.com/apache/hive/hive-3.1.2/apache-hive-3.1.2-bin.tar.gz

$ tar -zxvf apache-hive-3.1.2-bin.tar.gz -C /usr/local

$ mv /usr/local/apache-hive-3.1.2-bin/ /usr/local/hive
```

Setup env
```sh
echo 'export HIVE_HOME=/usr/local/hive' >> ~/.bashrc
source ~/.bashrc
```

## Reference
- https://hive.apache.org/downloads.html