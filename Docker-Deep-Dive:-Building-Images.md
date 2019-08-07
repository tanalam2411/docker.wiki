**Building Images**

look `docker image build --help`

- `.` Period - Is the location of the Dockerfile.


```bash

$ cd weather-app/
/weather-app$ cp Dockerfile Dockerfile.test

/weather-app$ docker image build -t linuxacademy/weather-app:path-example1 -f Dockerfile.test .

/weather-app$ docker image build -t linuxacademy/weather-app:path-example2 --label com.linuxacademy.version=v1.8 -f Dockerfile.test .


```

> `--ulimit` - can be used to set the ulimit of container

> `--rm` - Remove intermediate containers after a successful build (default true)

____________________________________________________________________________________________

*Building an image by Piping the Dockerfile through stdin*

Syntax :
```bash
$ docker build image -t <NAME>:<TAG> -<<EOF
Build instructions
EOF
```
```bash
$ docker image build -t linuxacademy/nginx:stdin --rm -<<EOF
> FROM nginx:latest
> VOLUME ["/usr/share/nginx/html/"]
> EOF
Sending build context to Docker daemon  2.048kB
Step 1/2 : FROM nginx:latest
 ---> e445ab08b2be
Step 2/2 : VOLUME ["/usr/share/nginx/html/"]
 ---> Running in ab04b52e4d0e
Removing intermediate container ab04b52e4d0e
 ---> 35a2f6133f03
Successfully built 35a2f6133f03
Successfully tagged linuxacademy/nginx:stdin
```

____________________________________________________________________________________________

*Using remote Dockerfile*

Syntax
```bash
$ docker image build -t <NAME>:<TAG> <GIT_URL>#<REF>

$ docker image build -t <NAME>:<TAG> <GIT_URL>#:<DIRECTORY>

$ docker image build -t <NAME>:<TAG> <GIT_URL>#<REF>:<DIRECTORY>
```

```bash
$ docker image build -t linuxacademy/weather-app:github https://github.com/linuxacademy/content-weather-app.git#remote-build
```

____________________________________________________________________________________________

*Building an Image using a `tar` file*

- Tar file should have everything including Dockerfile, srouce code etc.

Syntax:
```bash
$ docker image build -t <NAME>:<TAG> - < <FILE>.tar.gz
```

```bash
$ mkdir tar_image && cd tar_image
/tar_image$ git clone https://github.com/linuxacademy/content-weather-app.git
/tar_image$ cd content-weather-app/
/tar_image/content-weather-app$ git checkout remote-build
/content-weather-app$ ll
total 20
drwxrwxr-x 4 tan tan 4096 Aug  7 20:00 ./
drwxrwxr-x 3 tan tan 4096 Aug  7 19:59 ../
-rw-rw-r-- 1 tan tan  253 Aug  7 20:00 Dockerfile
drwxrwxr-x 8 tan tan 4096 Aug  7 20:00 .git/
drwxrwxr-x 6 tan tan 4096 Aug  7 20:00 src/


/content-weather-app$ tar -zcvf weather-app-tar.gz Dockerfile src
Dockerfile
src/
src/routes/
src/routes/index.js
src/config.js
src/app.js
src/views/
src/views/index.ejs
src/views/error.ejs
src/public/
src/public/stylesheets/
src/public/stylesheets/style.css
src/package-lock.json
src/bin/
src/bin/www
src/package.json


/content-weather-app$ ll
total 36
drwxrwxr-x 4 tan tan  4096 Aug  7 23:07 ./
drwxrwxr-x 3 tan tan  4096 Aug  7 19:59 ../
-rw-rw-r-- 1 tan tan   253 Aug  7 20:00 Dockerfile
drwxrwxr-x 8 tan tan  4096 Aug  7 20:00 .git/
drwxrwxr-x 6 tan tan  4096 Aug  7 20:00 src/
-rw-rw-r-- 1 tan tan 14609 Aug  7 23:07 weather-app-tar.gz



/content-weather-app$ docker image build -t linuxacademy/weather-app:from-tar - < weather-app-tar.gz
Sending build context to Docker daemon  14.61kB
Step 1/11 : FROM node
 ---> 16b062cafbd0
Step 2/11 : LABEL org.label-schema.version=v1.1
 ---> Using cache
 ---> 4b962ab9ba1d
Step 3/11 : ENV NODE_ENV="production"
 ---> Using cache
 ---> c452d0faae5a
Step 4/11 : ENV PORT 3001
 ---> Using cache
 ---> d46683cb232c
Step 5/11 : ARG SRC_DIR=/var/node
 ---> Using cache
 ---> 7050bbfb5034
Step 6/11 : RUN mkdir -p $SRC_DIR
 ---> Using cache
 ---> edcd2fdb3920
Step 7/11 : ADD src/ $SRC_DIR
 ---> ffacb9835f38
Step 8/11 : WORKDIR $SRC_DIR
 ---> Running in c5b3c1c2272e
Removing intermediate container c5b3c1c2272e
 ---> d2b7fb2cff65
Step 9/11 : RUN npm install
 ---> Running in 496bd2caafd5
added 169 packages from 223 contributors and audited 310 packages in 13.181s
found 10 vulnerabilities (1 low, 3 moderate, 6 high)
  run `npm audit fix` to fix them, or `npm audit` for details
Removing intermediate container 496bd2caafd5
 ---> 7e7338eb8e0f
Step 10/11 : EXPOSE $PORT
 ---> Running in 6d718f4b1765
Removing intermediate container 6d718f4b1765
 ---> a15e4437ba0b
Step 11/11 : ENTRYPOINT ./bin/www
 ---> Running in 8df1b0b4b0a4
Removing intermediate container 8df1b0b4b0a4
 ---> ee5783f5a208
Successfully built ee5783f5a208
Successfully tagged linuxacademy/weather-app:from-tar
```
