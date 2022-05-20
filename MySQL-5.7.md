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

Generate mysql data dir
```sh
# data dir
mkdir -p /usr/local/mysql/data/mysql
chown -R mysql:mysql /usr/local/mysql/data/mysql

# socket
touch /tmp/mysql.sock
chwon mysql:mysql /tmp/mysql.sock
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

### Init with mysqld
```sh
mysqld --defaults-file=/etc/my.cnf --user=mysql
```

```sh
mysql -u root -p
```

### reset root password
```sh
alter user 'root'@'localhost' identified by 'sa';
flush privileges;
exit
```

### connect mysql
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
