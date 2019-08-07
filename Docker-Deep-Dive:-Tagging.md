**Tagging**

> Easiest way to maintain tag with source code is to use `commit hash` as tag.

Syntax:
```bash
`-t, --tag` add a name and an optional tag in the `name:tag` format:

docker image build -t <name>:<tag>
docker image build --tag <name>:<tag>
```

```bash
/weather-app/src$ git log -1 --pretty=%H
b301a90001b1524de26f9fdd92694e61cf2d3724

/weather-app$ docker image build -t linuxacademy/weather-app:b301a90001b1524de26f9fdd92694e61cf2d3724 .
```
  
Using docker image tag to create a new tagged image:

Syntax
```bash
docker image tag <src_image>:<tag> <target_image>:<tag>
```


```bash
$ docker image tag linuxacademy/weather-app:b301a90001b1524de26f9fdd92694e61cf2d3724 linuxacademy/weather-app:latest


/weather-app$ docker image ls
REPOSITORY                         TAG                                        IMAGE ID            CREATED             SIZE

linuxacademy/weather-app           b301a90001b1524de26f9fdd92694e61cf2d3724   c0b626242d7e        4 days ago          929MB
linuxacademy/weather-app           latest                                     c0b626242d7e        4 days ago          929MB

```