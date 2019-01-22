
```sh
[tan@localhost ~]$ cat /etc/redhat-release 
CentOS Linux release 7.5.1804 (Core) 
[tan@localhost ~]$ 
[tan@localhost ~]$ 
[tan@localhost ~]$ sudo yum install -y yum-utils lvm2 device-mapper-persistent-data

# lookp for rpm, in case you want to install using rpm
[tan@localhost ~]$ rpm -qa |grep lvm2
lvm2-2.02.180-10.el7_6.2.x86_64
lvm2-libs-2.02.180-10.el7_6.2.x86_64

[tan@localhost ~]$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
Loaded plugins: fastestmirror
adding repo from: https://download.docker.com/linux/centos/docker-ce.repo
grabbing file https://download.docker.com/linux/centos/docker-ce.repo to /etc/yum.repos.d/docker-ce.repo
repo saved to /etc/yum.repos.d/docker-ce.repo
[tan@localhost ~]$ 
[tan@localhost ~]$ ls /etc/yum.repos.d/
CentOS-Base.repo  CentOS-CR.repo  CentOS-Debuginfo.repo  CentOS-fasttrack.repo  CentOS-Media.repo  CentOS-Sources.repo  CentOS-Vault.repo  docker-ce.repo
[tan@localhost ~]$ 

```

Install Docker
```sh
[tan@localhost ~]$ sudo yum install docker-ce
[tan@localhost ~]$ sudo systemctl enable docker
Created symlink from /etc/systemd/system/multi-user.target.wants/docker.service to /usr/lib/systemd/system/docker.service.
[tan@localhost ~]$ sudo systemctl start docker
[tan@localhost ~]$ sudo systemctl status docker
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Sun 2019-01-20 20:24:14 EST; 15s ago
```

Add local user to Docker group
```sh
[tan@localhost ~]$ sudo usermod -a -G docker $USER 
[tan@localhost ~]$ grep docker /etc/group
docker:x:994:tan
```

Test Docker
```sh
[tan@localhost ~]$ docker run hello-world
Hello from Docker!

[tan@localhost ~]$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                      PORTS               NAMES
93e3a6dd0d39        hello-world         "/hello"            18 seconds ago      Exited (0) 17 seconds ago                       dazzling_bassi
```