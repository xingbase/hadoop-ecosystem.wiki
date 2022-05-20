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
Export env
```sh
echo 'export MYSQL_HOME=/usr/local/mysql' >> ~/.bashrc
```

```sh
mkdir -p /data/mysql
chown -R irteamsu:irteamsu /data/mysql
```

## Configuration
### my.cnf
```sh
vi /etc/my.cnf
```

```vim
[mysqld]
datadir=/data/mysql
socket=/data/mysql/mysql.sock
#datadir=/var/lib/mysql
#socket=/var/lib/mysql/mysql.sock
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
# Settings user and group are ignored when systemd is used.
# If you need to run mysqld under a different user or group,
# customize your systemd unit file for mariadb according to the
# instructions in http://fedoraproject.org/wiki/Systemd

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

### mysql_ssl_rsa_setup
```sh
cd /usr/local/mysql/bin
./mysql_ssl_rsa_setup
```
