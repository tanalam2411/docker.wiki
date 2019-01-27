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

CMD ["/use/sbin/apache2ctl", "-D", "FOREGROUND"]
```

Build the image
```sh
[tan@localhost build]$ docker build -t on2411/myapache:0.1 .

[tan@localhost build]$ docker images
REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
on2411/myapache      0.1                 8f11f8233f79        10 minutes ago      273MB

```