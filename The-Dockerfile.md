**Dockerfile** - contains list of instructions in yaml format using which we can build our image.

> RUN vs CMD

Instructions after RUN is executed when we build our base image.

Instructions after CMD is executed when we launch container using that image.

Dockerfile
```sh
[tan@localhost build]$ cat Dockerfile 
FROM debian:stable
MAINTAINER on2411 <on2411@gmail.com>

RUN apt-get update && apt-get upgrade -y && apt-get install -y apache2 telnet elinks openssh-server

ENV MYVALUE my-value

EXPOSE 80

CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]
```

Build the image
```sh
[tan@localhost build]$ docker build -t on2411/myapache:0.1 .

[tan@localhost build]$ docker images
REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
on2411/myapache      0.1                 8f11f8233f79        10 minutes ago      273MB

```
Create container using build image
```sh
[tan@localhost build]$ docker run -d on2411/myapache:0.1
b04be66206661af891fcedde683a70aa313e31abc88a7daae53901758e7153a6

[tan@localhost build]$ docker ps
CONTAINER ID        IMAGE                 COMMAND                  CREATED              STATUS              PORTS               NAMES
b04be6620666        on2411/myapache:0.1   "/usr/sbin/apache2ct…"   About a minute ago   Up About a minute   80/tcp              stupefied_archimedes

[tan@localhost build]$ docker inspect b04be6620666 | grep IPAddr
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAddress": "172.17.0.2",

[tan@localhost build]$ elinks http://172.17.0.2
```

![apache container](https://github.com/tanalam2411/docker/blob/master/wiki/docker_quick_start/apache_container.png)

```sh
[tan@localhost build]$ docker exec -it b04be6620666 /bin/bash
root@b04be6620666:/# env
HOSTNAME=b04be6620666
PWD=/
HOME=/root
MYVALUE=my-value
TERM=xterm
SHLVL=1
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
_=/usr/bin/env
root@b04be6620666:/# exit
exit
```