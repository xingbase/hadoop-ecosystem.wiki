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
$ /usr/local/hue/build/env/bin/runserver

$ /usr/local/hue/build/env/bin/supervisor
[14/Jun/2022 19:06:07 +0000] runcherrypyserver INFO     Starting server with options:
{'daemonize': False,
 'host': '10.30.26.61',
 'pidfile': None,
 'port': 8089,
 'server_group': 'hadoop',
 'server_name': 'localhost',  <-?
 'server_user': 'hadoop',
 'ssl_certificate': None,
 'ssl_certificate_chain': None,
 'ssl_cipher_list': 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES256-GCM-SHA384:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA',
 'ssl_no_renegotiation': False,
 'ssl_private_key': None,
 'threads': 50,
 'workdir': None}
```