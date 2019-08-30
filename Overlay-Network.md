Overlay Network

- Creating overlay network
```bash
/master$ docker network create --driver overlay --internal --attachable --subnet 192.168.0.0/24 dockercon

/master$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
e5e54a13e963        bridge              bridge              local
a651d5200e30        docker_gwbridge     bridge              local
pfajclsq1zkb        dockercon           overlay             swarm
939ab6b0f4bf        host                host                local
j4248dy5t902        ingress             overlay             swarm
91136bc70e7a        none                null                local

```

Creating a container
```bash
/master$ docker run -d --ip 192.168.0.100 --net dockercon --name C0 debian sleep 3600
```

Ping from worker node:
```bash





ln -s /var/run/docker/netns  /var/run/netns 

