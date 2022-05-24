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
echo 'export HIVE_CONF_DIR=$HIVE_HOME/conf' >> ~/.bashrc
echo 'export PATH=$PATH:$HIVE_HOME/bin' >> ~/.bashrc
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

guave-27.0 for hadoop 3.x
```sh
wget https://repo1.maven.org/maven2/com/google/guava/guava/27.0-jre/guava-27.0-jre.jar
cp guava-27.0-jre.jar /usr/local/hive/lib/guava-19.0.jar
```

## Configuration
copy of template
```sh
pwd 
/usr/local/hive/conf

cp hive-default.xml.template hive-site.xml
cp hive-env.sh.template hive-env.sh
```

### hive-site.xml (setup jdbc connection)
```xml
...
<configuration>
  <property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
    <description>Driver class name for a JDBC metastore</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>hive</value>
    <description>Username to use against metastore database</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>secret</value>
    <description>password to use against metastore database</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://localhost:3306/metastore?createDatabaseIfNotExist=true&amp;useSSL=false&amp;characterEncoding=UTF-8&amp;serverTimezone=UTC</value>
    <description>
      JDBC connect string for a JDBC metastore.
      To use SSL to encrypt/authenticate the connection, provide database-specific SSL flag in the connection URL.
      For example, jdbc:postgresql://myhost/db?ssl=true for postgres database.
    </description>
  </property>
  <property>
    <name>hive.metastore.db.type</name>
    <value>mysql</value>
    <description>
      Expects one of [derby, oracle, mysql, mssql, postgres].
      Type of database used by the metastore. Information schema &amp; JDBCStorageHandler depend on it.
    </description>
  </property>
  <property>
    <name>hive.metastore.warehouse.dir</name>
    <value>/user/hive/warehouse</value>
    <description>location of default database for the warehouse</description>
  </property>
  <property>
    <name>hive.metastore.uris</name>
    <value>thrift://127.0.0.1:9083</value>
    <description>Thrift URI for the remote metastore. Used by metastore client to connect to remote metastore.</description>
  </property>
  <property>
    <name>hive.txn.xlock.iow</name>
    <value>true</value>
    <description>
      Ensures commands with OVERWRITE (such as INSERT OVERWRITE) acquire Exclusive locks for transactional tables.  This ensures that inserts (w/o overwrite) running concurrently
      are not hidden by the INSERT OVERWRITE.
    </description>
  </property>
  <property>
    <name>hive.metastore.schema.verification</name>
    <value>false</value>
    <description>
      Enforce metastore schema version consistency.
      True: Verify that version information stored in is compatible with one from Hive jars.  Also disable automatic
            schema migration attempt. Users are required to manually migrate schema after Hive upgrade which ensures
            proper metastore schema migration. (Default)
      False: Warn if the version information stored in metastore doesn't match with one from in Hive jars.
    </description>
  </property>
</configuration>
```

## Init Metastore
```sh
/usr/local/hive/bin/schematool -dbType mysql -initSchema
```

## start metastore
```sh
hive --service metastore &
```

## hiveserver
```sh
hive --service hiveserver2 &>/dev/null &
```

## hive
```sh
hive

hive > show databases;
```

## Reference
- https://hive.apache.org/downloads.html
- https://downloads.mysql.com/archives/c-j/
- https://cwiki.apache.org/confluence/display/Hive//GettingStarted