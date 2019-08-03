**Environment Variables**

Config and constants - https://12factor.net/config

Config shouldn't be part of code.


```bash
$ mkdir env
$ cd env
/env$ git clone https://github.com/linuxacademy/content-weather-app.git src
/env$ cat Dockerfile
FROM node
LABEL org.label-schema.version=v1.1
ENV NODE_ENV="development"
ENV PORT 3000

RUN mkdir -p /var/node
WORKDIR /var/node
ADD src/ .
RUN npm install
EXPOSE $PORT
CMD ./bin/www
```

ENV variables can be overwritten while creating the container

```bash
/env$ docker image build -t linuxacademy/weather-app:v2 .
/env$ docker image ls
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
linuxacademy/weather-app   v2                  3d4c55db9e46        2 minutes ago       929MB


/env$ docker image inspect linuxacademy/weather-app:v2 | jq '.[0].Config.Env'
[
  "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
  "NODE_VERSION=12.7.0",
  "YARN_VERSION=1.17.3",
  "NODE_ENV=development",
  "PORT=3000"
]
```

```bash
/env$ docker container run -d --name weather-dev -p 8082:3001 --env PORT=3001 linuxacademy/weather-app:v2
ebf431e7c9d6e82a2fd2c6d45a20779f4c0a62ceb48ab8fe89ec6d15cb4ef3f2

/env$ docker container ls
CONTAINER ID        IMAGE                         COMMAND                  CREATED             STATUS              PORTS                              NAMES
ebf431e7c9d6        linuxacademy/weather-app:v2   "docker-entrypoint.s…"   17 seconds ago      Up 13 seconds       3000/tcp, 0.0.0.0:8082->3001/tcp   weather-dev

/env$ curl localhost:8082

/env$ docker container inspect weather-dev | jq '.[].Config.Env'
[
  "PORT=3001",
  "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
  "NODE_VERSION=12.7.0",
  "YARN_VERSION=1.17.3",
  "NODE_ENV=development"
]

```

```bash
/env$ docker container run -d --name weather-app2 -p 8083:3001 --env PORT=3001 --env NODE_ENV=production linuxacademy/weather-app:v2
cc95894a7652c0c5750c8f22b6fab551e85716903100f4a955fbdab75661f19b

/env$ docker container inspect weather-app2 | jq '.[].Config.Env'
[
  "PORT=3001",
  "NODE_ENV=production",
  "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
  "NODE_VERSION=12.7.0",
  "YARN_VERSION=1.17.3"
]

/env$ docker container logs weather-app2
Listening on port 3001

```



