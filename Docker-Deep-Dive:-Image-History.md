**Image History**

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