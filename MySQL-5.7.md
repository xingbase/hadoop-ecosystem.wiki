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
```