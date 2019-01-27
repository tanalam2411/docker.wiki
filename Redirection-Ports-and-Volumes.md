> 1 . Ports
Note - partial search on container ID is possible but not on container's name
```sh
[tan@localhost ~]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
nginx               latest              42b4762643dc        4 days ago          109MB
centos              latest              1e1148e4cc2c        7 weeks ago         202MB
[tan@localhost ~]$ 
[tan@localhost ~]$ docker run -d nginx:latest
bf69e84866ead0044f1e38bbca02f433c4abf1474b498a99b61845055b9f7670
[tan@localhost ~]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
bf69e84866ea        nginx:latest        "nginx -g 'daemon of…"   3 seconds ago       Up 2 seconds        80/tcp              thirsty_hofstadter
[tan@localhost ~]$ docker inspect bf | grep IPAddr
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAddress": "172.17.0.2",
[tan@localhost ~]$ elinks http://172.17.0.2
```
So nginx works on container's ip i.e 172.17.0.2:80 but doesn't work on localhost:80

> **-P** - maps a random port to port a inside the container within a range 32768-65000

hostPort:containerPort
```
[tan@localhost ~]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
bf69e84866ea        nginx:latest        "nginx -g 'daemon of…"   4 minutes ago       Up 4 minutes        80/tcp              thirsty_hofstadter
[tan@localhost ~]$ docker stop bf
bf
[tan@localhost ~]$ docker rm `docker ps -a -q`
bf69e84866ea
[tan@localhost ~]$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
[tan@localhost ~]$ 
[tan@localhost ~]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
nginx               latest              42b4762643dc        4 days ago          109MB
centos              latest              1e1148e4cc2c        7 weeks ago         202MB
[tan@localhost ~]$ 
[tan@localhost ~]$ docker run -d --name=webServer1 -P nginx:latest
30b52b5f0a899f5e02563091a87cf78c1347546b9da337ae5d2f9e8889db4a77
[tan@localhost ~]$ 
[tan@localhost ~]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                   NAMES
30b52b5f0a89        nginx:latest        "nginx -g 'daemon of…"   5 seconds ago       Up 4 seconds        0.0.0.0:32768->80/tcp   webServer1
```
Now open localhost:32768 and it will work
```sh
[tan@localhost ~]$ elinks http://localhost:32768
```

Check port mapping between container and host
```sh
[tan@localhost ~]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                   NAMES
30b52b5f0a89        nginx:latest        "nginx -g 'daemon of…"   7 minutes ago       Up 7 minutes        0.0.0.0:32768->80/tcp   webServer1

[tan@localhost ~]$ docker port webServer1 $CONTAINERPORT
80/tcp -> 0.0.0.0:32768
[tan@localhost ~]$ docker port 30b $CONTAINERPORT
80/tcp -> 0.0.0.0:32768
```

> Explicitly mapping port between host and container using **-p** flag
```sh
[tan@localhost ~]$ docker run -d --name=webServer2 -p 8080:80 nginx:latest
1c2d361aa939af8763ae544348e7651b44af37ec759625c2cdb01b63aa5654f0
[tan@localhost ~]$ 
[tan@localhost ~]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                  NAMES
1c2d361aa939        nginx:latest        "nginx -g 'daemon of…"   4 seconds ago       Up 3 seconds        0.0.0.0:8080->80/tcp   webServer2
[tan@localhost ~]$ 
[tan@localhost ~]$ docker port 1c2
80/tcp -> 0.0.0.0:8080
```
----------------------------------------------------------------------------------------------------------
> 2 . Volumes

Mounting Volume between host and container
```sh
[tan@localhost ~]$ mkdir www
[tan@localhost ~]$ cd www/
[tan@localhost www]$ pwd
/home/tan/www

--------------------------------------Create a html page
[tan@localhost www]$ vi index.html
<html>

<head> <title>Docker Worl </title> </head>

<body>
<p> This page is mounted within host and container. </p>
</doby>

</html>
------------------------------------- 


[tan@localhost www]$ docker run -d --name=webServer4 -p 8080:80 -v /home/tan/www:/usr/share/nginx/html nginx:latest
75b18227c976ff8286fa8dfd74463ea495c3734d2ef3c5b3ae67cc878b25e2ec
```
Now hit
```sh
[tan@localhost www]$ elinks http://localhost:8080
```

Noe change file index.html and browse again localhost:8080 it will show updated page without doing anything to the running container.
```sh
[tan@localhost www]$ elinks http://localhost:8080
```


