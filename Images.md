
Pull alpine latest image
```sh
$ docker image pull alpine:latest
[tan@localhost ~]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
alpine              latest              3f53bb00af94        4 weeks ago         4.41MB

$ docker history alpine
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
3f53bb00af94        4 weeks ago         /bin/sh -c #(nop)  CMD ["/bin/sh"]              0B                  
<missing>           4 weeks ago         /bin/sh -c #(nop) ADD file:2ff00caea4e83dfad…   4.41MB 
```

Pull httpd latest image (https://github.com/docker-library/httpd)
```sh
$ docker image pull httpd
[tan@localhost ~]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED                  SIZE
httpd               latest              dc917399d59d        Less than a second ago   132MB

[tan@localhost ~]$ docker history httpd
IMAGE               CREATED                  CREATED BY                                      SIZE                COMMENT
dc917399d59d        Less than a second ago   /bin/sh -c #(nop)  CMD ["httpd-foreground"]     0B                  
<missing>           Less than a second ago   /bin/sh -c #(nop)  EXPOSE 80                    0B                  
<missing>           Less than a second ago   /bin/sh -c #(nop) COPY file:8b68ac010cb13f58…   133B                
<missing>           Less than a second ago   /bin/sh -c set -eux;   savedAptMark="$(apt-m…   43.1MB              
<missing>           Less than a second ago   /bin/sh -c #(nop)  ENV APACHE_DIST_URLS=http…   0B                  
<missing>           Less than a second ago   /bin/sh -c #(nop)  ENV HTTPD_PATCHES=           0B                  
<missing>           Less than a second ago   /bin/sh -c #(nop)  ENV HTTPD_SHA256=7dc65857…   0B                  
<missing>           Less than a second ago   /bin/sh -c #(nop)  ENV HTTPD_VERSION=2.4.38     0B                  
<missing>           3 weeks ago              /bin/sh -c set -eux;  apt-get update;  apt-g…   33.3MB              
<missing>           3 weeks ago              /bin/sh -c #(nop) WORKDIR /usr/local/apache2    0B                  
<missing>           3 weeks ago              /bin/sh -c mkdir -p "$HTTPD_PREFIX"  && chow…   0B                  
<missing>           3 weeks ago              /bin/sh -c #(nop)  ENV PATH=/usr/local/apach…   0B                  
<missing>           3 weeks ago              /bin/sh -c #(nop)  ENV HTTPD_PREFIX=/usr/loc…   0B                  
<missing>           3 weeks ago              /bin/sh -c #(nop)  CMD ["bash"]                 0B                  
<missing>           3 weeks ago              /bin/sh -c #(nop) ADD file:6d6f6f123e45697d3…   55.3MB

# More unorganized information with --no-trunc
$ docker history httpd --no-trunc 
```