Using Bind Mounts

When we use a bind mount the file or the directory that has been used on the host machine is going to be mounted into the container. 

Volumes is the preferred method for maintaining persistent data, binds mount do have their use cases specifically, if you want to go and mount a single file into our container(example: configuration files).


There are two ways to create a bind mount

1) Using bind flag
2) Using volume flag

> Using bind flag

type could be `bind` or `volume`

Docker bind mounts are not managed by docker volume sub command, so `docker volume ls` won't list any bind mounts.

If the directory that we want to mount doesn't exists it will throw an error.

```bash
$ mkdir target1
$ docker container run -d \
>  --name nginx-bind-mount1 \
>  --mount type=bind,source="$(pwd)"/target1,target=/app \
>  nginx
e019d7abc27a5efb5de4004313893a1fc626f72f4978021f63a52c0ea3a97963

$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
e019d7abc27a        nginx               "nginx -g 'daemon of…"   3 minutes ago       Up 3 minutes        80/tcp              nginx-bind-mount1

$ docker volume ls
DRIVER              VOLUME NAME

$ docker container inspect nginx-bind-mount1 | jq '.[].Mounts'
[
  {
    "Type": "bind",
    "Source": "/home/tan/tmp/bind_mount_example/target1",
    "Destination": "/app",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]

```

See how bind mount works
```bash
$ cd target1/
~/target1$ touch file1.txt
~/target1$ ls
file1.txt
~/target1$ docker container exec -it nginx-bind-mount1 /bin/bash 
root@e019d7abc27a:/# ls
app  bin  boot	dev  etc  home	lib  lib64  media  mnt	opt  proc  root  run  sbin  srv  sys  tmp  usr	var
root@e019d7abc27a:/# cd app/
root@e019d7abc27a:/app# ls
file1.txt
root@e019d7abc27a:/app# touch file2.txt
root@e019d7abc27a:/app# ls
file1.txt  file2.txt
root@e019d7abc27a:/app# exit
exit
~/target1$ ls
file1.txt  file2.txt
```

> Creating bind mount using volume flag

It will create the source directory(target2) if not exists.

```bash
$ docker container run -d \
>  --name nginx-bind-mount2 \
>  -v "$(pwd)"/target2:/app \
>  nginx  
f4862f0991683b310402b6f3a909036fe6a682da8c54dd750956effc95bf3ef3

$ ls
target1  target2

$ docker container exec -it nginx-bind-mount2 touch /app/file3.txt
$ ls target2
file3.txt

```

> Binding files using bind mount
It a great way for managing configuration files.

```bash
$ mkdir nginx && touch nginx/nginx.conf
$ docker container run -d \
>  --name nginx-bind-mount3 \
>  -v "$(pwd)"/nginx/nginx.conf:/etc/nginx/nginx.conf \
>  nginx
2021939db07891d296c8b5e304598209e50a56497a9ffc7472f83fa2b34174f2

$ docker inspect nginx-bind-mount3 | jq '.[].Mounts'
[
  {
    "Type": "bind",
    "Source": "/home/tan/tmp/bind_mount_example/nginx/nginx.conf",
    "Destination": "/etc/nginx/nginx.conf",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]

```

So if we need any change in configuration file, we can just change it within the mount location of host and restart container and it will pick it up.
If there are multiple configuration files then making volume make sense but in case of single file, a mount is sufficient. 
