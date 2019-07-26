
Using Volumes for Persistent Storage

1) Volumes are easier to back up or migrate than bind mounts.
2) Volumes work on both Linux and Windows containers.
3) Volumes can be shared among multiple containers.
4) Volume drivers let you store volumes on remote hosts or cloud providers(Rex Ray driver), to encrypt the contents of volumes, or to add other functionality.
5) When we create a volume and were mounting into a directory that has files pre existing, those files will get pre populated into the volume.


```bash
$ docker volume create html-volume
html-volume
$ docker container run -d \
>  --name nginx-volume1 \
>  --mount type=volume,source=html-volume,target=/usr/share/nginx/html/ \
>  nginx
cddf19122e1ad777e00964f10bb4730f61e723d428551d0e5502bf995a38d0ac
$ docker volume inspect html-volume
[
    {
        "CreatedAt": "2019-07-26T10:03:18+05:30",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/html-volume/_data",
        "Name": "html-volume",
        "Options": {},
        "Scope": "local"
    }
]
$ sudo ls /var/lib/docker/volumes/html-volume/_data
[sudo] password for tan: 
50x.html  index.html
$ docker container run -d \
>  --name nginx-volume2 \
>  -v html-volume:/usr/share/nginx/html \
>  nginx
dfd888e08f6e1d42ce13b937a64936ffcec571e2f223d256aa9b7f22a7282788

$ docker container inspect nginx-volume2 | jq '.[].Mounts'
[
  {
    "Type": "volume",
    "Name": "html-volume",
    "Source": "/var/lib/docker/volumes/html-volume/_data",
    "Destination": "/usr/share/nginx/html",
    "Driver": "local",
    "Mode": "z",
    "RW": true,
    "Propagation": ""
  }
]

```

Make some changes
```bash
$ sudo vi /var/lib/docker/volumes/html-volume/_data/index.html

```
Get the IP Address of the container and curl it, to see the changes.
```bash
$ docker container inspect nginx-volume2 | jq '.[].NetworkSettings.Networks.bridge.IPAddress'
"192.168.18.5"
$ curl 192.168.18.5
```

Get inside nginx-volume1 container and edit `index.html`
```bash
$ docker container exec -it nginx-volume1 /bin/bash
root@cddf19122e1a:/# cd /usr/share/nginx/html/
root@cddf19122e1a:/usr/share/nginx/html# ls
50x.html  index.html
root@cddf19122e1a:/usr/share/nginx/html# cat index.html

root@cddf19122e1a:/usr/share/nginx/html# apt-get update -y
root@cddf19122e1a:/usr/share/nginx/html# apt-get install vim -y
root@cddf19122e1a:/usr/share/nginx/html# vi index.html
root@cddf19122e1a:/usr/share/nginx/html# exit
exit
$ curl 192.168.18.5
```

> Making volume read only
```bash
$ docker container run -d \
>  --name=nginx-volume3 \
>  --mount source=html-volume,target=/usr/share/nginx/html,readonly \
>  nginx
fdde93a8febc339c0c92207b2b353db776deb7f065b989876deaf11a0d6c5c0a
$ docker container exec -it nginx-volume3 /bin/bash
root@fdde93a8febc:/# cd /usr/share/nginx/html
root@fdde93a8febc:/usr/share/nginx/html# cat index.html 
root@fdde93a8febc:/usr/share/nginx/html# apt-get update -y
root@fdde93a8febc:/usr/share/nginx/html# apt-get install vim -y
root@fdde93a8febc:/usr/share/nginx/html# vi index.html 
root@fdde93a8febc:/usr/share/nginx/html# ls -lrt
total 8
-rw-r--r-- 1 root root 494 Jun 25 12:19 50x.html
-rw-r--r-- 1 root root 292 Jul 26 04:59 index.html
```