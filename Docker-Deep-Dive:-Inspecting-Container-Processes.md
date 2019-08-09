**Inspecting Container Processes**

*Docker Top*: Display the running processes of a container.

`docker container top <name>`

*Docker Stats*: Display a live stream of container(s) resource usage statistics:

`docker container stats <NAME>`


`itd` - Interactive, tty is attached and deamonized(running in background). 

```bash
$ docker container run -itd --name container_process centos /bin/bash

$ docker container ls
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
db38f22331c9        centos              "/bin/bash"         9 seconds ago       Up 4 seconds                            container_process

$ docker container top container_process
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                25555               25533               0                   06:58               pts/0               00:00:00            /bin/bash

```

3 process are running the first `/bin/bash` when container got started, 2nd `/bin/bash` when we attached to container using `docker container exec` and third process is the `top`.
```bash
$ docker container exec -it container_process /bin/bash
[root@db38f22331c9 /]# top

    1 root      20   0   11832   2948   2676 S   0.0  0.0   0:00.22 bash                                                                                           
   16 root      20   0   11832   2804   2528 S   0.0  0.0   0:00.19 bash                                                                                           
   31 root      20   0   56208   3780   3224 R   0.0  0.0   0:00.01 top  

[root@db38f22331c9 /]# exit
exit

$ docker container top container_process
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                25555               25533               0                   06:58               pts/0               00:00:00            /bin/bash

```

Now attach using `docker container attach`
```bash
$ docker container attach container_process
[root@db38f22331c9 /]# top

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND                                                                                        
    1 root      20   0   11832   2948   2676 S   0.0  0.0   0:00.22 bash                                                                                           
   32 root      20   0   56208   3720   3168 R   0.0  0.0   0:00.00 top   
```

This time only one `/bin/bash` process is running because we attached to the main process of the running docker container.

Here we used `exit` command which stopped to container.

To detach from container without stopping it - https://stackoverflow.com/questions/25267372/correct-way-to-detach-from-a-container-without-stopping-it

