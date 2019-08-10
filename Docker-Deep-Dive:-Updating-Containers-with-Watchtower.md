**Updating Containers with Watchtower**

> Watchtower monitors the containers for any change in the image. And if there is any change, it will restart the container with the updated image.

> Watchtower checks for changes in Image in the docker registry.

Create a Watchtower container:

```bash
docker run -d --name watchtower --restart always -v /var/run/docker.sock:/var/run/docker.sock v2tec/watchtower - i 15
```

```bash
$ git clone https://github.com/linuxacademy/content-express-demo-app.git watchtower
$ cd watchtower/
/watchtower$ git checkout dockerfile

watchtower$ ls -a -1
.
..
app.js
bin
Dockerfile
.git
.gitignore
package.json
public
routes
views

```

As you can see we're adding all files from current directory including `Dockerfile, .git. gitignore` which is not right.
```bash
$ cat Dockerfile 
FROM node

RUN mkdir -p /var/node
ADD . /var/node/
WORKDIR /var/node
RUN npm install
CMD ./bin/www

```

Now lets build the image:
```bash
$ docker login
$ /watchtower$ docker image build -t on2411/my-express .
$ docker image push on2411/my-express
/watchtower$ docker container run -d --name watched-app -p 80:3000 --restart always on2411/my-express
```

Run watchtower container which will monitor for interval passed with interval `-i` flag.
```bash
$ docker container run -d --name watchtower \
> --restart always \
> -v /var/run/docker.sock:/var/run/docker.sock \
> v2tec/watchtower -i 15
```

```bash
/watchtower$ docker container ls
CONTAINER ID        IMAGE                       COMMAND                  CREATED             STATUS              PORTS                                                                                        NAMES
3616986ad852        v2tec/watchtower            "/watchtower -i 15"      32 minutes ago      Up 32 minutes                                                                                                    watchtower
561dbc3b7dcd        on2411/my-express           "docker-entrypoint.s…"   37 minutes ago      Up 37 minutes       0.0.0.0:80->3000/tcp  
```

Lets edit the image by adding `.dockerignore` file and push it to dockerhub. Will use the `--no-cache` flag to ignore any of the previous layer.
```bash
/watchtower$ cat .dockerignore
Dockerfile
.git
.gitignore

/watchtower$ docker image build -t on2411/my-express --no-cache .

/watchtower$ docker image push on2411/my-express


```