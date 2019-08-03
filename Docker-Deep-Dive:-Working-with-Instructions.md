- **From**: Initializes a new build stage and sets the base image.
- **RUN**: Will execute any commands in a new layer.
- **CMD**: Provides a default for an executing container. There can only be one `CMD` instruction in a Dockerfile. Its a singleton. 
- **LABEL**: Adds metadata to an image.
- **EXPOSE** - Informs Docker that the container listens to the specified network ports at runtime.
- **ENV** - Sets the environment variable <key> to the value <value>.
- **ADD** - Copies new files, directories or remote file URLs from <src> and adds them to the filesystem of the image at the path <dest>.
- **COPY** - Copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>.
- **ENTRYPOINT** - Allows for configuring a container that will run as an executable. There can be multiple entrypoints. Configures container to be an executable.
- **VOLUME** - Creates a mount point with the specified name and marks it as holding externally mounted volumes from native host or other containers.
- **USER** - Sets the user name(or UID) and optionally the user group(or GID) to use when running the image and for any RUN, CMD, and ENTRYPOINT instructions that follow it in the Dockerfile.
- **WORKDIR** - Sets the working directory for any RUN, CMD, ENTRYPOINT, COPY and ADD instructions that follow in the Dockerfile.
- **ARG** - Defines a variable that users can pass at build-time to the builder with `docker build` command, using `--build-arg <varname>=<value>` flag.
- **ONBUILD** - Adds trigger instruction to the image that will be executed at a later time, when the image is used as the base for another build.
- **HEALTHCHECK** - Tells Docker how to test a container to check that it is still working.
- **SHELL** - Allows the default shell used for the shell form of commands to be overridden.

> Note - When executing a `docker container run` we do have the ability to overwrite the default command, which is not the case with entrypoint. All we have to do is supply the new command at the very end. 



```bash
$ mkdir docker_images
$ cd docker_images/
/docker_images$ mkdir weather-app
/docker_images$ cd weather-app/
/docker_images/weather-app$ git clone https://github.com/linuxacademy/content-weather-app.git src
Cloning into 'src'...
remote: Enumerating objects: 35, done.
remote: Counting objects: 100% (35/35), done.
remote: Compressing objects: 100% (27/27), done.
remote: Total 35 (delta 3), reused 28 (delta 1), pack-reused 0
Unpacking objects: 100% (35/35), done.
Checking connectivity... done.
/docker_images/weather-app$ ls
src
/docker_images/weather-app$ cat Dockerfile
-------------------------
FROM node
LABEL org.label-schema.version=v1.1
RUN mkdir -p /var/node
ADD src/ /var/node/
WORKDIR /var/node
RUN npm install
EXPOSE 3000
CMD ./bin/www
-------------------------
```
Building the image:

- `-t` then name of image:tag
- Here dockerfile is in the current directory else we can provide the path of dockerfile using `-f` flag.
- Each instructions are executed in order.
- Each instructions creates a layer.
- Each layer creates the container.

```bash
/docker_images/weather-app$ docker image build -t linuxacademy/weather-app:v1 .
Sending build context to Docker daemon  174.6kB
Step 1/8 : FROM node
latest: Pulling from library/node
a4d8138d0f6b: Pull complete 
dbdc36973392: Pull complete 
f59d6d019dd5: Pull complete 
aaef3e026258: Pull complete 
6e454d3b6c28: Pull complete 
c717a7c205aa: Pull complete 
d9f6b0e15f1d: Pull complete 
e3648f5f820f: Pull complete 
eb3c4cbb1436: Pull complete 
Digest: sha256:4bb14d2108495d565050a50ed624874dbbb17552ec4adb6f396f9edcdcbcd8d4
Status: Downloaded newer image for node:latest
 ---> 16b062cafbd0
Step 2/8 : LABEL org.label-schema.version=v1.1
 ---> Running in dfdc1586fea5
Removing intermediate container dfdc1586fea5
 ---> 4b962ab9ba1d
Step 3/8 : RUN mkdir -p /var/node
 ---> Running in 4735175aaf13
Removing intermediate container 4735175aaf13
 ---> f4c738c26b1c
Step 4/8 : ADD src/ /var/node/
 ---> 9b9b789ed4ac
Step 5/8 : WORKDIR /var/node
 ---> Running in 02f2cc4b7129
Removing intermediate container 02f2cc4b7129
 ---> f0641457c945
Step 6/8 : RUN npm install
 ---> Running in 25bbf8857ae5
added 169 packages from 223 contributors and audited 310 packages in 13.222s
found 10 vulnerabilities (1 low, 3 moderate, 6 high)
  run `npm audit fix` to fix them, or `npm audit` for details
Removing intermediate container 25bbf8857ae5
 ---> 8248afebba6b
Step 7/8 : EXPOSE 3000
 ---> Running in 1dda35d9840c
Removing intermediate container 1dda35d9840c
 ---> 3adb7105e928
Step 8/8 : CMD ./bin/www
 ---> Running in 16ae1e0c45b8
Removing intermediate container 16ae1e0c45b8
 ---> c0b626242d7e
Successfully built c0b626242d7e
Successfully tagged linuxacademy/weather-app:v1

```


Listing docker images:
```bash
/docker_images/weather-app$ docker image ls
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
linuxacademy/weather-app   v1                  c0b626242d7e        3 minutes ago       929MB
```

Creating container using above image
```bash
/docker_images/weather-app$ docker container run -d --name weather-app1 -p 8081:3000 linuxacademy/weather-app:v1
6599d611ae7b09c66fdf2249c9c1b4896bb39f194bf8daea8e79da843b19307d

/docker_images/weather-app$ docker container ls
CONTAINER ID        IMAGE                         COMMAND                  CREATED             STATUS              PORTS                    NAMES
6599d611ae7b        linuxacademy/weather-app:v1   "docker-entrypoint.s…"   13 seconds ago      Up 10 seconds       0.0.0.0:8081->3000/tcp   weather-app1

/docker_images/weather-app$ curl localhost:8081
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Test</title>
    <link rel="stylesheet" type="text/css" href="/stylesheets/style.css">
    <link href='https://fonts.googleapis.com/css?family=Open+Sans:300' rel='stylesheet' type='text/css'>
  </head>
  <body>
    <div class="container">
      <fieldset>
        <form action="/" method="post">
          <input name="city" type="text" class="ghost-input" placeholder="Enter a City" required>
          <input type="submit" class="ghost-button" value="Get Weather">
        </form>
        

        
      </fieldset>
    </div>
  </body>
</html>
```




[COPY vs ADD](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#add-or-copy)


