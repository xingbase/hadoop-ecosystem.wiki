### Install
```sh
$ brew install docker
```

### Network
```sh
$ docker network create --gateway 172.19.0.1 --subnet 172.19.0.0/16 hadoop-cluster-net
```

### CLI Tips
```sh
# stop active all containers
$ docker stop $(docker ps -aq)

# remove all containers
$ docker rm $(docker ps -aq)

# remove all images
$ docker rmi $(docker ps -aq)
```

### Run Containers
```sh
# NameNode master(primary) server
$ docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.10 -p 50070:50070 -p 8088:8088 --hostname master1 --name master1 centos /sbin/init

# NameNode master(secondary) server
$ docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.11 -p 50071:50070 -p 8089:8088 --hostname master2 --name master2 centos /sbin/init

# DataNode worker1
$ docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.12 --hostname worker1 --name worker1 centos /sbin/init

# DataNode worker2
$ docker run -d --privileged --network hadoop-cluster-net --ip 172.19.0.13 --hostname worker2 --name worker2 centos /sbin/init
```

### SSH
#### Connect to centos containers
```sh
$ docker exec -it master1 /bin/bash

$ docker exec -it master2 /bin/bash

$ docker exec -it worker1 /bin/bash

$ docker exec -it worker2 /bin/bash


$ cat /etc/hostname
```

#### yum
[ISSUE] Failed to download metadata for repo ‘AppStream’ [CentOS]
```sh
# Go to the /etc/yum.repos.d/ directory.
$ cd /etc/yum.repos.d/
# Run the below commands
$ sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
$ sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*

# Install S/W
$ yum install -y openssh-* wget rsync vim net-tools
```

#### ssh-keygen
```sh
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Created directory '/root/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:vo0I5N0ahfKUQIxKbUId0u8Wq+a5tb/HN6LeceN5hH0 root@master1
The key's randomart image is:
+---[RSA 3072]----+
|.o++o            |
| oo*.            |
|..o o            |
|.    + o         |
|    + * S   o    |
|   o O +   . o E |
|    =.+ +. o. .  |
|   oo..+.B+oo.   |
|  o+..==*.+oo    |
+----[SHA256]-----+
```

#### authorized_keys
```sh
# Copy public ssh key to authorized_keys
$ cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys

# Edit authorized_keys for connect all server
$ cat ~/.ssh/authorized_keys
ssh-rsa ...fbds= root@master1
ssh-rsa ...tY00= root@master2
ssh-rsa ...Ofc8= root@worker1
ssh-rsa ...PuWU= root@worker2
```

#### Start ssh service
```sh
$ systemctl start sshd.service
```

#### Check ssh service
```sh
$ systemctl status sshd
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

#### Connect to master2 | worker1 | worker2 server on the master1 server
```
root@master1$ ssh master2
root@master1$ ssh worker1
root@master1$ ssh worker2
```
```sh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 644 ~/.ssh/authorized_keys
chmod 644 ~/.ssh/known_hosts
```

#### JDK11
```sh
# install jdk
$ yum install -y java-11-openjdk java-11-openjdk-devel

# setup env
$ echo 'export JAVA_HOME=/usr/lib/jvm/java-11-openjdk' >> ~/.bashrc

$ source ~/.bashrc

$ echo $JAVA_HOME
/usr/lib/jvm/java-11-openjdk

# check java process
$ jps
562 Jps
```