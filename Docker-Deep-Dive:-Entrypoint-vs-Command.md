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




