**Working with Non-privileged User**

```bash
$ mkdir non-privileged-user && cd non-privileged-user
/non-privileged-user$ cat Dockerfile 
FROM centos:latest

RUN useradd -ms /bin/bash cloud_user
USER cloud_user

/non-privileged-user$ docker image build -t centos7/nonroot:v1 .

/non-privileged-user$ docker container run -it --name test-build centos7/nonroot:v1 /bin/bash
[cloud_user@8f03249433b0 /]$ whoami
cloud_user
[cloud_user@8f03249433b0 /]$ sudo su
bash: sudo: command not found
[cloud_user@8f03249433b0 /]$ su -
Password: 
[cloud_user@8f03249433b0 /]$ ^C
[cloud_user@8f03249433b0 /]$ exit
exit
```

`0` is the ID of root user

```bash
/non-privileged-user$ docker container ls
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES

/non-privileged-user$ docker container start test-build

/non-privileged-user$ docker container exec -u 0 -it test-build /bin/bash
[root@44cf78394f59 /]# whoami
root
[root@44cf78394f59 /]# exit
exit
```

`RUN useradd -ms /bin/bash node_user`
```bash
$ mkdir node-non-privileged-user  && cd node-non-privileged-user

/node-non-privileged-user$ cat Dockerfile
FROM node
LABEL org.label-schema.version=v1.1
RUN useradd -ms /bin/bash node_user
USER node_user
ADD src/ /home/node_user
WORKDIR /home/node_user
RUN npm install
EXPOSE 3000
CMD ./bin/www

/node-non-privileged-user$ git clone https://github.com/linuxacademy/content-weather-app.git src

/node-non-privileged-user$ docker image build -t linuxacademy/weather-app-nonroot:v1 .

/node-non-privileged-user$ docker container run -d --name weather-app-nonroot -p 8086:3000 linuxacademy/weather-app-nonroot:v1

/node-non-privileged-user$ curl localhost:8086
```

