**Using Multi-Stage Builds**

- Multi stage builds allows us to use multiple images to build the final product. 
- Uses multiple image to create the final image.
- The first stage is going to be the `build` stage. This is where we go and install dependencies, download the source code and then compile and test it.
- The second image that's being defined in the dockerfile is gonna be the final product. 
- By going and coping the artifact from the build stage, we eliminate all the intermediate steps(downloading of code, installing of dependencies and testing). All those creates an additional layers which will be eliminated from the final image.

- By default stages are not named, Stages are numbered using integers starting with zero. 
- We can name the stages using `AS $Name`, where $Name is an arbitrary(just for reference with no effect) value. 

Here `COPY --from=build /var/node /var/node` means copy from build stage, which can be also passed as `--from=0`.
```bash
$ mkdir multi-stage-builds && cd multi-stage-builds
/multi-stage-builds$ git clone https://github.com/linuxacademy/content-weather-app.git src

/multi-stage-builds$ cat Dockerfile
# Create an image for the weather-app using multi-stage build
FROM node AS build
RUN mkdir -p /var/node/
ADD src/ /var/node/
WORKDIR /var/node
RUN npm install

FROM node:alpine
ARG version=V1.1
LABEL org.label-schema.version=$VERSION
ENV NODE_ENV="production"
COPY --from=build /var/node /var/node
WORKDIR /var/node
EXPOSE 3000
ENTRYPOINT ["./bin/www"]

```

```bash
/multi-stage-builds$ docker image build -t linuxacademy/weather-app:multi-stage-build --rm --build-arg VERSION=1.5 .
Sending build context to Docker daemon  174.6kB
Step 1/13 : FROM node AS build
 ---> 16b062cafbd0
Step 2/13 : RUN mkdir -p /var/node/
 ---> Running in cc032f98cccf
Removing intermediate container cc032f98cccf
 ---> f30b2d3baef5
Step 3/13 : ADD src/ /var/node/
 ---> 3ba97ff11a7d
Step 4/13 : WORKDIR /var/node
 ---> Running in f4a073571e7a
Removing intermediate container f4a073571e7a
 ---> ed4aca8386d0
Step 5/13 : RUN npm install
 ---> Running in 40da259c8ef2
added 169 packages from 223 contributors and audited 310 packages in 12.846s
found 10 vulnerabilities (1 low, 3 moderate, 6 high)
  run `npm audit fix` to fix them, or `npm audit` for details
Removing intermediate container 40da259c8ef2
 ---> 23612467e135
Step 6/13 : FROM node:alpine
alpine: Pulling from library/node
e7c96db7181b: Pull complete 
72484f09da35: Pull complete 
86bee4bed5f2: Pull complete 
f9e983f0fe2c: Pull complete 
Digest: sha256:300e3d2c19067c1aec9d9b2bd3acbd43d53797a5836d70a23e437a5634bcd33a
Status: Downloaded newer image for node:alpine
 ---> d97a436daee9
Step 7/13 : ARG version=V1.1
 ---> Running in 7d037ad8c5af
Removing intermediate container 7d037ad8c5af
 ---> eeccbaa34003
Step 8/13 : LABEL org.label-schema.version=$VERSION
 ---> Running in 3621911e49b3
Removing intermediate container 3621911e49b3
 ---> c3d83acacb9c
Step 9/13 : ENV NODE_ENV="production"
 ---> Running in 5c45ea5dcf0d
Removing intermediate container 5c45ea5dcf0d
 ---> 9647c0fa6453
Step 10/13 : COPY --from=build /var/node /var/node
 ---> f3d28666efa7
Step 11/13 : WORKDIR /var/node
 ---> Running in d3ce66a6ee55
Removing intermediate container d3ce66a6ee55
 ---> 420f8203b3bf
Step 12/13 : EXPOSE 3000
 ---> Running in c6e095a95ec2
Removing intermediate container c6e095a95ec2
 ---> 245f9dc613c9
Step 13/13 : ENTRYPOINT ["./bin/www"]
 ---> Running in eef82ce87c65
Removing intermediate container eef82ce87c65
 ---> 9b6fd208797f
[Warning] One or more build-args [VERSION] were not consumed
Successfully built 9b6fd208797f
Successfully tagged linuxacademy/weather-app:multi-stage-build
```
