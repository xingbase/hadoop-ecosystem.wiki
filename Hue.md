# Hue

## Install
```sh
$ yum -y install cyrus-sasl-devel cyrus-sasl-gssapi libxml2-devel el python-devel sqlite-devel openssl-devel gmp-devel openldap-devel mysql-devel libxslt-devel libffi libffi-devel nodejs npm
```

```sh
$ cd /usr/local

# download
$ git clone https://github.com/cloudera/hue

# build
$ cd hue
$ make apps
```

## Configuration
```sh
/usr/local/hue/desktop/conf/

/usr/local/hue/desktop/conf.dist/
```

## Startup
```sh
/usr/local/hue/build/env/bin/runserver

/usr/local/hue/build/env/bin/supervisor
```