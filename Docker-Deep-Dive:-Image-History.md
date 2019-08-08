**Image History**

Syntax:
```bash
docker image history <IMAGE>

docker image history --no-trunc <IMAGE>

docker image history --quiet <IMAGE>

docker image history --quiet --no-trunc <IMAGE>
```

```bash
$ docker image history node
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
16b062cafbd0        13 days ago         /bin/sh -c #(nop)  CMD ["node"]                 0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  ENTRYPOINT ["docker-entry…   0B                  
<missing>           13 days ago         /bin/sh -c #(nop) COPY file:238737301d473041…   116B                
<missing>           13 days ago         /bin/sh -c set -ex   && for key in     6A010…   5.47MB              
<missing>           13 days ago         /bin/sh -c #(nop)  ENV YARN_VERSION=1.17.3      0B                  
<missing>           13 days ago         /bin/sh -c ARCH= && dpkgArch="$(dpkg --print…   66.3MB              
<missing>           13 days ago         /bin/sh -c #(nop)  ENV NODE_VERSION=12.7.0      0B                  
<missing>           3 weeks ago         /bin/sh -c groupadd --gid 1000 node   && use…   333kB               
<missing>           4 weeks ago         /bin/sh -c set -ex;  apt-get update;  apt-ge…   562MB               
<missing>           4 weeks ago         /bin/sh -c apt-get update && apt-get install…   142MB               
<missing>           4 weeks ago         /bin/sh -c set -ex;  if ! command -v gpg > /…   7.81MB              
<missing>           4 weeks ago         /bin/sh -c apt-get update && apt-get install…   23.2MB              
<missing>           4 weeks ago         /bin/sh -c #(nop)  CMD ["bash"]                 0B                  
<missing>           4 weeks ago         /bin/sh -c #(nop) ADD file:f615b611820773fd6…   101MB  
```

```bash
$ docker image history --quiet --no-trunc node
sha256:16b062cafbd018671666ea75c0557e7d08b63bf2fb230cd8467c139355f95313
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>
<missing>


$ docker image ls | grep 16b062cafbd0
node                               latest                                     16b062cafbd0        13 days ago         908MB
```


`Linuxacademy weather-app` image history.

```bash
$ docker image history on2411/weather-app:latest
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
4c8d9f954000        19 hours ago        /bin/sh -c #(nop)  ENTRYPOINT ["./bin/www"]     0B                  
d35f36d8de9d        19 hours ago        /bin/sh -c #(nop)  EXPOSE 3000                  0B                  
9c49cd08b05a        19 hours ago        /bin/sh -c #(nop) WORKDIR /var/node             0B                  
b047c0aa5ef9        19 hours ago        /bin/sh -c #(nop) COPY dir:5edc1ff7783e1e413…   16.7MB              
c28acc09a116        19 hours ago        /bin/sh -c #(nop)  ENV NODE_ENV=production      0B                  
0fcf220cdc5e        19 hours ago        /bin/sh -c #(nop)  LABEL org.label-schema.ve…   0B                  
e577394b805f        19 hours ago        /bin/sh -c #(nop)  ARG VERSION=V1.1             0B                  
d97a436daee9        13 days ago         /bin/sh -c #(nop)  CMD ["node"]                 0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  ENTRYPOINT ["docker-entry…   0B                  
<missing>           13 days ago         /bin/sh -c #(nop) COPY file:238737301d473041…   116B                
<missing>           13 days ago         /bin/sh -c apk add --no-cache --virtual .bui…   5.5MB               
<missing>           13 days ago         /bin/sh -c #(nop)  ENV YARN_VERSION=1.17.3      0B                  
<missing>           13 days ago         /bin/sh -c addgroup -g 1000 node     && addu…   68.2MB              
<missing>           13 days ago         /bin/sh -c #(nop)  ENV NODE_VERSION=12.7.0      0B                  
<missing>           2 months ago        /bin/sh -c #(nop)  CMD ["/bin/sh"]              0B                  
<missing>           2 months ago        /bin/sh -c #(nop) ADD file:a86aea1f3a7d68f6a…   5.53MB   

$ docker image history e577394b805f
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
e577394b805f        19 hours ago        /bin/sh -c #(nop)  ARG VERSION=V1.1             0B                  
d97a436daee9        13 days ago         /bin/sh -c #(nop)  CMD ["node"]                 0B                  
<missing>           13 days ago         /bin/sh -c #(nop)  ENTRYPOINT ["docker-entry…   0B                  
<missing>           13 days ago         /bin/sh -c #(nop) COPY file:238737301d473041…   116B                
<missing>           13 days ago         /bin/sh -c apk add --no-cache --virtual .bui…   5.5MB               
<missing>           13 days ago         /bin/sh -c #(nop)  ENV YARN_VERSION=1.17.3      0B                  
<missing>           13 days ago         /bin/sh -c addgroup -g 1000 node     && addu…   68.2MB              
<missing>           13 days ago         /bin/sh -c #(nop)  ENV NODE_VERSION=12.7.0      0B                  
<missing>           2 months ago        /bin/sh -c #(nop)  CMD ["/bin/sh"]              0B                  
<missing>           2 months ago        /bin/sh -c #(nop) ADD file:a86aea1f3a7d68f6a…   5.53MB  
```

```bash
$ docker image ls | grep d97a436daee9
node                               alpine                                     d97a436daee9        13 days ago         79.3MB
```

Lists all tagged images also:
```bash
$ docker image ls | grep 4c8d9f954000
linuxacademy/weather-app           b301a90001b1524de26f9fdd92694e61cf2d3724   4c8d9f954000        19 hours ago        95.9MB
on2411/weather-app                 b301a90001b1524de26f9fdd92694e61cf2d3724   4c8d9f954000        19 hours ago        95.9MB
on2411/weather-app                 latest                                     4c8d9f954000        19 hours ago        95.9MB
```