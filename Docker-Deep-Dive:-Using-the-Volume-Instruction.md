**Using the Volume Instruction**

```bash
/volumes$ cat Dockerfile
FROM nginx:latest
VOLUME ["/usr/share/nginx/html"]

/volumes$ docker image build -t linuxacademy/nginx:v1 .

/volumes$ docker image inspect linuxacademy/nginx:v1 | jq '.[].Config.Volumes'
{
  "/usr/share/nginx/html": {}
}

```

```bash

/volumes$ docker container run -d --name nginx-volume linuxacademy/nginx:v1

/volumes$ docker container inspect nginx-volume | jq '.[].Mounts'
[
  {
    "Type": "volume",
    "Name": "b69cd9c1474efb210105b1fb9f933a774f7271262cea3496cf5a6f6976e4d495",
    "Source": "/var/lib/docker/volumes/b69cd9c1474efb210105b1fb9f933a774f7271262cea3496cf5a6f6976e4d495/_data",
    "Destination": "/usr/share/nginx/html",
    "Driver": "local",
    "Mode": "",
    "RW": true,
    "Propagation": ""
  }
]


/volumes$ docker volume inspect b69cd9c1474efb210105b1fb9f933a774f7271262cea3496cf5a6f6976e4d495
[
    {
        "CreatedAt": "2019-08-04T15:42:57+05:30",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/b69cd9c1474efb210105b1fb9f933a774f7271262cea3496cf5a6f6976e4d495/_data",
        "Name": "b69cd9c1474efb210105b1fb9f933a774f7271262cea3496cf5a6f6976e4d495",
        "Options": null,
        "Scope": "local"
    }
]

/volumes$ sudo ls -la /var/lib/docker/volumes/b69cd9c1474efb210105b1fb9f933a774f7271262cea3496cf5a6f6976e4d495/_data
[sudo] password for tan: 
total 16
drwxr-xr-x 2 root root 4096 Aug  4 15:42 .
drwxr-xr-x 3 root root 4096 Aug  4 15:42 ..
-rw-r--r-- 1 root root  494 Jul 23 17:15 50x.html
-rw-r--r-- 1 root root  612 Jul 23 17:15 index.html

```


