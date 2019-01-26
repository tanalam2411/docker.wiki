
```sh
[tan@localhost ~]$ uname -r
3.10.0-862.el7.x86_64
[tan@localhost ~]$ cd /etc/yum.repos.d/
[tan@localhost yum.repos.d]$ sudo vi docker.repo
[dockerrepo]
name=Docker repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
```

```sh
[tan@localhost ~]$ sudo yum update -y
[tan@localhost ~]$ sudo yum install docker-engine -y
[tan@localhost ~]$ sudo systemctl enable docker
[tan@localhost ~]$ sudo systemctl start docker
[tan@localhost ~]$ sudo docker --version
Docker version 18.09.1, build 4c52b90
```
Adding user to docker group as docker.sock file is under docker group
```sh

[tan@localhost ~]$ cd /var/run/
[tan@localhost run]$ sudo ls -al dock*
-rw-r--r--. 1 root root     4 Jan 25 23:50 docker.pid
srw-rw----. 1 root docker   0 Jan 25 23:50 docker.sock
[tan@localhost run]$ sudo cat /etc/group | grep docker
[sudo] password for tan: 
docker:x:994
[tan@localhost run]$ sudo usermod -a -G docker $USER
[tan@localhost run]$ sudo cat /etc/group | grep docker
docker:x:994:tan
```

Now $USER can use docker without sudo
```sh
[tan@localhost run]$ docker --version
Docker version 18.09.1, build 4c52b90

[tan@localhost run]$ docker version
Client:
 Version:           18.09.1
 API version:       1.39
 Go version:        go1.10.6
 Git commit:        4c52b90
 Built:             Wed Jan  9 19:35:01 2019
 OS/Arch:           linux/amd64
 Experimental:      false

Server: Docker Engine - Community
 Engine:
  Version:          18.09.1
  API version:      1.39 (minimum version 1.12)
  Go version:       go1.10.6
  Git commit:       4c52b90
  Built:            Wed Jan  9 19:06:30 2019
  OS/Arch:          linux/amd64
  Experimental:     false


```