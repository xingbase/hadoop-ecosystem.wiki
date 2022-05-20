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

Create metastore database for hive
```sh
create database metastore character set utf8mb4 collate utf8mb4_bin;
create user 'hive'@'%' identified by 'secret';
grant all privileges on metastore.* to 'hive'@'%';
flush privileges;
```

Install mysql connect java library
```sh
wget https://downloads.mysql.com/archives/get/p/3/file/mysql-connector-java-5.1.46.tar.gz

tar -zxvf mysql-connector-java-5.1.46.tar.gz

cp mysql-connector-java-5.1.46* /usr/local/hive/lib/
```

```sh
ll /usr/local/hive/lib/mysql*
-rw-r--r-- 1 root root 1004840 May 20 17:44 /usr/local/hive/lib/mysql-connector-java-5.1.46-bin.jar
-rw-r--r-- 1 root root 1004838 May 20 17:44 /usr/local/hive/lib/mysql-connector-java-5.1.46.jar
-rw-r--r-- 1 root root   10476 Nov 16  2018 /usr/local/hive/lib/mysql-metadata-storage-0.12.0.jar
```

## Configuration
cd `/usr/local/hive/conf` path
```sh
```
### hive-site.xml
```xml

```

## Reference
- https://hive.apache.org/downloads.html
- https://downloads.mysql.com/archives/c-j/