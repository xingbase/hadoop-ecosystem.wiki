## Install
```sh
brew install docker
```

## Network
```sh
docker network create --gateway 172.19.0.1 --subnet 172.19.0.0/16 hadoop-cluster-net
```

## CLI Tips
stop active all containers
```sh
docker stop $(docker ps -aq)
```

remove all containers
```sh
docker rm $(docker ps -aq)
```

remove all images
```sh
docker rmi $(docker ps -aq)
```

## Run Containers
NameNode master (primary) server
```sh
docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.10 -p 50070:50070 -p 8088:8088 --hostname master1 --name master1 centos /sbin/init
```

NameNode master (secondary) server
```sh
docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.11 -p 50071:50070 -p 8089:8088 --hostname master2 --name master2 centos /sbin/init
```

DataNode worker1
```sh
docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.12 --hostname worker1 --name worker1 centos /sbin/init
```

DataNode worker2
```sh
docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.13 --hostname worker2 --name worker2 centos /sbin/init
```

## SSH
Connect to centos containers
```sh
docker exec -it master1 /bin/bash

docker exec -it master2 /bin/bash

docker exec -it worker1 /bin/bash

docker exec -it worker2 /bin/bash

cat /etc/hostname
```

[ISSUE] Failed to download metadata for repo ‘AppStream’ [CentOS]
Go to the /etc/yum.repos.d/ directory.
```sh
cd /etc/yum.repos.d/
```

Run the below commands
```sh
sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*
```

Install
```sh
yum install -y openssh-* wget rsync vim net-tools
```

Use `ssh-keygen` command generate ssh key
```sh
ssh-keygen
```

Copy public ssh key to authorized_keys
```sh
cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys
```

Edit authorized_keys for connect all server
```sh
cat ~/.ssh/authorized_keys

ssh-rsa ...fbds= root@master1
ssh-rsa ...tY00= root@master2
ssh-rsa ...Ofc8= root@worker1
ssh-rsa ...PuWU= root@worker2
```

Startup
```sh
systemctl start sshd.service
```

Checks
```sh
systemctl status sshd
```
```sh
● sshd.service - OpenSSH server daemon
   Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2022-04-06 02:21:57 UTC; 34s ago
     Docs: man:sshd(8)
           man:sshd_config(5)
 Main PID: 422 (sshd)
    Tasks: 1 (limit: 11953)
   Memory: 1.1M
   CGroup: /system.slice/sshd.service
           └─422 /usr/sbin/sshd -D -oCiphers=aes256-gcm@openssh.com,chacha20-poly1305@openssh.com,aes256-ctr,aes256-cbc,aes>

Apr 06 02:21:57 master1 systemd[1]: Starting OpenSSH server daemon...
Apr 06 02:21:57 master1 sshd[422]: Server listening on 0.0.0.0 port 22.
Apr 06 02:21:57 master1 sshd[422]: Server listening on :: port 22.
Apr 06 02:21:57 master1 systemd[1]: Started OpenSSH server daemon.
```

Shutdown
```sh
systemctl stop sshd.service
```

Connect to master2 | worker1 | worker2 server on the master1 server
```sh
ssh master1

ssh master2

ssh worker1

ssh worker2
```

Edit chmod
```sh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 644 ~/.ssh/authorized_keys
chmod 644 ~/.ssh/known_hosts
```

## JDK11
Install
```sh
yum install -y java-11-openjdk java-11-openjdk-devel

or 

yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel
```

Setup env
```sh
echo 'export JAVA_HOME=/usr/lib/jvm/java-11-openjdk' >> ~/.bashrc

source ~/.bashrc
```

```sh
update-alternatives --config java
```