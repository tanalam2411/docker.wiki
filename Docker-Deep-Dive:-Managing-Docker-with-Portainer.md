**Managing Docker with Portainer**

https://www.portainer.io/


```bash
$ docker volume create portainer_data
$ docker volume ls
DRIVER              VOLUME NAME
local               portainer_data

$ docker container run -d --name portainer -p 8080:9000 \
> --restart=always \
> -v /var/run/docker.sock:/var/run/docker.sock \
> -v portainer_data:/data portainer/portainer


$ docker container ls
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                         NAMES                                                         
00422c554e3f        portainer/portainer     "/portainer"             29 seconds ago      Up 25 seconds       0.0.0.0:8080->9000/tcp        portainer


```


![portainer](https://dockerswarm.rocks/img/portainer.png)