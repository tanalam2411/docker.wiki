1) Running the container
```sh
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
[tan@localhost run]$ 
[tan@localhost run]$ docker run -d --name=lifeCycle1 nginx:latest
617c11f434dc3d3004ade4d5c846a08b42024dbfa5b9e7713f51c25d5050db4b
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
617c11f434dc        nginx:latest        "nginx -g 'daemon of…"   2 seconds ago       Up 1 second         80/tcp              lifeCycle1
```

2) Attach to running container
```sh
[tan@localhost run]$ docker attach lifeCycle1

```
It will attach but not connect to any shell or terminal pr prompt
Because the nginx container didn't get started with /bin/bash or bash the attach will just get connected to the container process. 

And not if you interrupt the attached process it will also kill the running container.
```sh
[tan@localhost run]$ docker attach lifeCycle1
^C[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
[tan@localhost run]$
```

So we can start the stopped container(lifeCycle1)
```sh
[tan@localhost run]$ docker start lifeCycle1
lifeCycle1
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
617c11f434dc        nginx:latest        "nginx -g 'daemon of…"   37 minutes ago      Up 2 seconds        80/tcp              lifeCycle1
```

So we can use docker's exec command to execute something inside a running container and exit without affecting the original container process.
```
[tan@localhost run]$ docker exec -it lifeCycle1 /bin/bash
root@617c11f434dc:/# apt-get update && apt-get install procps
root@617c11f434dc:/# ps aux | grep nginx
root          1  0.0  0.3  32640  3240 ?        Ss   12:42   0:00 nginx: master process nginx -g daemon off;
nginx         6  0.0  0.1  33096  1596 ?        S    12:42   0:00 nginx: worker process
root        266  0.0  0.0  11104   704 pts/0    S+   12:49   0:00 grep nginx
```

And now if we exit the container will still be up and running
```sh
root@617c11f434dc:/# exit
exit

[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
617c11f434dc        nginx:latest        "nginx -g 'daemon of…"   About an hour ago   Up 8 minutes        80/tcp              lifeCycle1
```


3) You can restart the running container if required
```sh
[tan@localhost run]$ docker restart lifeCycle1
lifeCycle1
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
617c11f434dc        nginx:latest        "nginx -g 'daemon of…"   About an hour ago   Up 2 seconds        80/tcp              lifeCycle1
```

4) Stopping the container
```sh
[tan@localhost run]$ docker stop lifeCycle1
lifeCycle1
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```