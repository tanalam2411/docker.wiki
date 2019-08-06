**Using .dockerignore**


```bash
$ mkdir dockerignore && cd dockerignore
/dockerignore$ git clone https://github.com/linuxacademy/content-weather-app.git src
/dockerignore$ cd src/
/src$ git checkout dockerignore
/dockerignore/src$ ls
app.js  bin  config.js  docs  package.json  package-lock.json  public  README.md  routes  tests  views

/dockerignore/src$ cd ..
/dockerignore$ cat .dockerignore
# Ignore these files
*/*.md
*/.git
src/docs/
*/tests/


/dockerignore$ cat Dockerfile
# Create an image for the weather-app
FORM node
LABEL org.label-schema.version=v1.1
ENV NODE_ENV="production"
ENV PORT 3000

RUN mkdir -p /var/node
ADD src/ /var/node/
WORKDIR /var/node
RUN npm install
EXPOSE $PORT
ENTRYPOINT ["./bin/www"]

/dockerignore$ docker image build -t linuxacademy/weather-app:v5 .

/dockerignore$ docker container exec weather-app-ignore ls -la /var/node
total 84
drwxr-xr-x   1 root root  4096 Aug  6 22:59 .
drwxr-xr-x   1 root root  4096 Aug  6 22:59 ..
-rw-rw-r--   1 root root  1191 Aug  6 22:52 app.js
drwxrwxr-x   2 root root  4096 Aug  6 22:52 bin
-rw-rw-r--   1 root root   166 Aug  6 22:52 config.js
drwxr-xr-x 161 root root  4096 Aug  6 22:59 node_modules
-rw-rw-r--   1 root root 44174 Aug  6 22:59 package-lock.json
-rw-rw-r--   1 root root   378 Aug  6 22:52 package.json
drwxrwxr-x   3 root root  4096 Aug  6 22:52 public
drwxrwxr-x   2 root root  4096 Aug  6 22:52 routes
drwxrwxr-x   2 root root  4096 Aug  6 22:52 views


```