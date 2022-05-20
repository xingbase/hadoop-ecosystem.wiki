## Install
Download
```sh
wget https://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.38-el7-x86_64.tar.gz
```

Unzip file to `/usr/local` path
```sh
tar -zxvf mysql-5.7.38-el7-x86_64.tar.gz -C /usr/local
```

Rename mysql folder
```sh
mv /usr/local/mysql-5.7.38-el7-x86_64/ /usr/local/mysql
```

Add user group (option)
```sh
groupadd mysql

useradd -r -g mysql -s /bin/false mysql
```

Export mysql env
```sh
echo 'export MYSQL_HOME=/usr/local/mysql' >> ~/.bashrc
```

## Configuration
### my.cnf
```sh
vi /etc/my.cnf
```

```sh
[mysqld]
# datadir=/var/lib/mysql
# socket=/var/lib/mysql/mysql.sock
datadir=/usr/local/mysql/data/mysql
socket=/tmp/mysql.sock

# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
# Settings user and group are ignored when systemd is used.
# If you need to run mysqld under a different user or group,
# customize your systemd unit file for mariadb according to the
# instructions in http://fedoraproject.org/wiki/Systemd

# engine
default-storage-engine=InnoDB

explicit_defaults_for_timestamp=true

[mysqld_safe]
#log-error=/var/log/mariadb/mariadb.log
#pid-file=/var/run/mariadb/mariadb.pid
log-error=/var/log/mysql/mysql.log
pid-file=/var/run/mysql/mysql.pid

#
# include all files from the config directory
#
!includedir /etc/my.cnf.d
```

## Initializing the Data Directory
Make mysql data directory
```sh
mkdir -p /usr/local/mysql/data/mysql
chown -R mysql:mysql /usr/local/mysql/data/mysql

# for socket
touch /tmp/mysql.sock
chwon mysql:mysql /tmp/mysql.sock
```

Initializing the mysql server
```sh
mysqld --defaults-file=/etc/my.cnf --initialize --user=mysql
```
```sh
2022-05-20T07:55:53.874358Z 0 [Warning] InnoDB: New log files created, LSN=45790
2022-05-20T07:55:54.010631Z 0 [Warning] InnoDB: Creating foreign key constraint system tables.
2022-05-20T07:55:54.076095Z 0 [Warning] No existing UUID has been found, so we assume that this is the first time that this server has been started. Generating a new UUID: 46387c9f-d812-11ec-89aa-fa163e87546a.
2022-05-20T07:55:54.078344Z 0 [Warning] Gtid table is not ready to be used. Table 'mysql.gtid_executed' cannot be opened.
2022-05-20T07:55:54.663185Z 0 [Warning] A deprecated TLS version TLSv1 is enabled. Please use TLSv1.2 or higher.
2022-05-20T07:55:54.663223Z 0 [Warning] A deprecated TLS version TLSv1.1 is enabled. Please use TLSv1.2 or higher.
2022-05-20T07:55:54.664660Z 0 [Warning] CA certificate ca.pem is self signed.
2022-05-20T07:55:54.767913Z 1 [Note] A temporary password is generated for root@localhost: VepeRsrk8M*S
```

Start the mysql server
```sh
$ mysqld &>/dev/null &
[2] 130788
```

Connect the mysql
```sh
mysql -u root -p
```

Reset password of root
```sh
alter user 'root'@'localhost' identified by 'sa';
flush privileges;
exit
```

reconnect the mysql
```sh
mysql -uroot -psa
```
```sh
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)
```

## Reference
- https://dev.mysql.com/downloads/mysql/
- https://dev.mysql.com/doc/refman/5.7/en/installing.html

