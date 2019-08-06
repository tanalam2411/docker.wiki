**Entrypoint vs Command**

- Container will run as an executable.
- Mostly entrypoint is mostly concrete, but it's not exactly immutable like CMD, you can append things after entrypoint.


```bash
$ mkdir entrypoint && cd entrypoint

/entrypoint$ cat Dockerfile
FROM node
LABEL org.label-schema.version=v1.1
ENV NODE_ENV="production"
ENV PORT 3001

RUN mkdir -p /var/node
ADD src/ /var/node/
WORKDIR /var/node
RUN npm install
EXPOSE $PORT
ENTRYPOINT ./bin/www

/entrypoint$ git clone https://github.com/linuxacademy/content-weather-app.git src

/entrypoint$ docker image build -t linuxacademy/weather-app:v4 .
```

```bash
/entrypoint$ docker container run -d --name weather-app4 linuxacademy/weather-app:v4

/entrypoint$ docker container inspect weather-app4 | grep Cmd
            "Cmd": null,

/entrypoint$ docker container inspect weather-app4 | jq .'[].Config.Cmd'
null

/entrypoint$ docker container inspect weather-app4 | jq .'[].Config.Entrypoint'
[
  "/bin/sh",
  "-c",
  "./bin/www"
]

```

Container having CMD:
```bash
/entrypoint$ docker container inspect nginx-volume | jq .'[].Config.Cmd'
[
  "nginx",
  "-g",
  "daemon off;"
]
```

Try to pass command to append after entrypoint.
```bash
/entrypoint$ docker container run -d --name weather-app5 -p 8083:3001 linuxacademy/weather-app:v4 echo "Hello World!!!"

# Cmd is not null now
/entrypoint$ docker container inspect weather-app5 | jq '.[].Config.Cmd'
[
  "echo",
  "Hello Worlddocker container inspect nginx-volume!"
]

# `echo Hello World!!!` got appended to Args

/entrypoint$ docker container inspect weather-app5 | jq '.[].Args'
[
  "-c",
  "./bin/www",
  "echo",
  "Hello World!!!"
]

```

Trying prometheus container with appending commands to entrypoint.

Default : 
```bash
entrypoint$ docker run -d --name prometheus_default -p 8084:9090 prom/prometheus

/entrypoint$ docker container ls
CONTAINER ID        IMAGE                         COMMAND                  CREATED              STATUS              PORTS                    NAMES
e7b040bbb50a        prom/prometheus               "/bin/prometheus --c…"   About a minute ago   Up About a minute   0.0.0.0:8084->9090/tcp   prometheus_default

/entrypoint$ docker container inspect prometheus_default | jq '.[].Args'
[
  "--config.file=/etc/prometheus/prometheus.yml",
  "--storage.tsdb.path=/prometheus",
  "--web.console.libraries=/usr/share/prometheus/console_libraries",
  "--web.console.templates=/usr/share/prometheus/consoles"
]



/entrypoint$ docker container inspect prometheus_default | jq '.[].Config.Cmd'
[
  "--config.file=/etc/prometheus/prometheus.yml",
  "--storage.tsdb.path=/prometheus",
  "--web.console.libraries=/usr/share/prometheus/console_libraries",
  "--web.console.templates=/usr/share/prometheus/consoles"
]


entrypoint$ docker container inspect prometheus_default | jq '.[].Config.Entrypoint'
[
  "/bin/prometheus"
]

```

Now updating the Command

```bash
/entrypoint$ docker volume create prometheus

/entrypoint$ docker volume create prometheus_data

/entrypoint$ sudo chown -R nobody:nogroup /var/lib/docker/volumes/prometheus/

/entrypoint$ sudo chown -R nobody:nogroup /var/lib/docker/volumes/prometheus_data/


/entrypoint$ docker run --name prometheus -d -p 8087:9090 \
> -v prometheus:/etc/prometheus \
> -v prometheus_data:/prometheus/data \
> prom/prometheus  \
> --config.file=/etc/prometheus/prometheus.yml  
> --storage.tsdb.path=/prometheus/data

0a13ac7bb169d5a9bbea84c488f5804878258d37684c020b9aec6da0e5938105

/entrypoint$ docker inspect prometheus | jq '.[].Args'
[
  "--config.file=/etc/prometheus/prometheus.yml",
  "--storage.tsdb.path=/prometheus/data"
]


/entrypoint$ docker inspect prometheus | jq '.[].Config.Cmd'
[
  "--config.file=/etc/prometheus/prometheus.yml",
  "--storage.tsdb.path=/prometheus/data"
]


/entrypoint$ docker inspect prometheus | jq '.[].Config.Entrypoint'
[
  "/bin/prometheus"
]

```