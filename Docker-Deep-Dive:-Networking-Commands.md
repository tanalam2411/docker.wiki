
- docker0 is the default network which is a bridge network.
- Its binds itself to eth0 and loopback device.

Help
```bash
$ docker network -h
```

Default networks
```
$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
0c84d464e56b        bridge              bridge              local
7236e7bce5ef        host                host                local
7f79d641e684        none                null                local
```

