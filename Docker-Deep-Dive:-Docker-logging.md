Container Logging


Create a container using the weather-app image.

```
docker container run --name weather-app -d -p 80:3000 linuxacademycontent/weather-app
```

Show information logged by a running container:

```
docker container logs [NAME]
```

Show information logged by all containers participating in a service:

```
docker service logs [SERVICE]
```

Logs need to be output to STDOUT and STDERR

Nginx Example:

```
RUN ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log
```

Debug failed container deploy:
```
docker container run -d --name ghost_blog \
-e database__client=mysql \
-e database__connection__host=mysql \
-e database__connection__user=root \
-e database__connection__password=P2d0l3q! \
-e database__connection__database=ghost \
-p 8080:2368 \
ghost:1-alpine
```

https://12factor.net/logs