**Distributing Images on Docker Hub**

Sign up to https://hub.docker.com/

Docker Push:
```bash
docker image push <USERNAME>/<IMAGENAME>:<TAG>
```

Creating an image for Docker Hub:
```bash
docker image tag <IMAGE_NAME>:<TAG> <USERNAME>/<IMAGENAME>:<TAG>
```

Example:
```bash
/dockerhub$ cat Dockerfile 
# Create an image for the weather-app using multi-stage build
FROM node AS build
RUN mkdir -p /var/node/
ADD src/ /var/node/
WORKDIR /var/node
RUN npm install

FROM node:alpine
ARG VERSION=V1.1
LABEL org.label-schema.version=$VERSION
ENV NODE_ENV="production"
COPY --from=build /var/node /var/node
WORKDIR /var/node
EXPOSE 3000
ENTRYPOINT ["./bin/www"]


/dockerhub$ git clone https://github.com/linuxacademy/content-weather-app.git src
/dockerhub$ cd src/
/dockerhub/src$ git log -1 --pretty=%H
b301a90001b1524de26f9fdd92694e61cf2d3724

/dockerhub/src$ cd ..

/dockerhub$ docker image build -t linuxacademy/weather-app:b301a90001b1524de26f9fdd92694e61cf2d3724 --build-arg VERSION=1.5 .

```

```bash
/dockerhub$ docker login
Username: on2411
Password: 
WARNING! Your password will be stored unencrypted in /home/tan/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```

```bash
/dockerhub$ docker image tag linuxacademy/weather-app:b301a90001b1524de26f9fdd92694e61cf2d3724 on2411/weather-app:b301a90001b1524de26f9fdd92694e61cf2d3724 

/dockerhub$ docker image push on2411/weather-app:b301a90001b1524de26f9fdd92694e61cf2d3724
```

Tag our image as latest and push it.
```bash
/dockerhub$ docker image push on2411/weather-app:latest
```

Visit https://cloud.docker.com/u/on2411/repository/docker/on2411/weather-app to see the images

