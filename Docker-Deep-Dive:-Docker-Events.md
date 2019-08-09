**Docker Events**

- Gives real time data about containers.

Get real-time events from the server:

```bash
docker system events

docker system events --since `<TIME_PERIOD>`
```

Filter events:
```bash
docker system events --filter <FILTER_NAME>=<FILTER>
```

Run `$ docker system events` to see live events, I did `docker rm ed15181b5dd3` and this event got generated.

```bash
$ docker system events
2019-08-09T21:46:58.314980762+05:30 container destroy ed15181b5dd35bfa2bfb2b9307497b96d504cd79296786afe040edcf29dbc71f (image=rabbitmq, name=priceless_herschel)

```

See events from certain interval and keep on listening for future events:

Here I ran `$ docker run -d --name weather-app on2411/weather-app:latest` command three events got generated `1) Create 2) Connect 3) Start
```bash
$ docker system events --since '1h'
2019-08-09T21:46:58.314980762+05:30 container destroy ed15181b5dd35bfa2bfb2b9307497b96d504cd79296786afe040edcf29dbc71f (image=rabbitmq, name=priceless_herschel)

2019-08-09T21:51:49.145997589+05:30 container create b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)

2019-08-09T21:51:49.637463291+05:30 network connect 39ba01e305c048a5c17092aff0ca7eb4dc30f82abc70118022bd00f1738bfbb8 (container=b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad, name=bridge, type=bridge)

2019-08-09T21:51:50.694271787+05:30 container start b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)
```

Filter events using `filter` flag.
If you see only `container's destroy, create and start` events got populated.
```bash
$ docker system events --filter type=container --since '1h'

2019-08-09T21:46:58.314980762+05:30 container destroy ed15181b5dd35bfa2bfb2b9307497b96d504cd79296786afe040edcf29dbc71f (image=rabbitmq, name=priceless_herschel)

2019-08-09T21:51:16.076129147+05:30 container destroy db38f22331c9cb5696deb37667ec04a242c031405fe1721cace3f6500a73595a (image=centos, name=container_process, org.label-schema.build-date=20190305, org.label-schema.license=GPLv2, org.label-schema.name=CentOS Base Image, org.label-schema.schema-version=1.0, org.label-schema.vendor=CentOS)

2019-08-09T21:51:49.145997589+05:30 container create b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)

2019-08-09T21:51:50.694271787+05:30 container start b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)

```

Filter by type as well as an event(start, stop, exec, attach etc):
```bash
$ docker system events --filter type=container --filter event=start --since '1h'
2019-08-09T21:51:50.694271787+05:30 container start b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)
```

Another example with multiple events filter:

```bash
$ docker container stop b259d5b33130
```

```bash
$ docker system events --filter type=container --filter event=attach --filter event=die --filter event=stop

2019-08-09T23:58:35.841091758+05:30 container die b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (exitCode=137, image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)

2019-08-09T23:58:37.323518020+05:30 container stop b259d5b331304d24171fbbb655688dd558223cb399f36c65b3b60925f0d9e3ad (image=on2411/weather-app:latest, name=weather-app, org.label-schema.version=1.5)

```
















_________________________________________________________________________________________________________



Extra system commands

```bash
$ docker system -h
Usage:	docker system COMMAND

Commands:
  df          Show docker disk usage
  events      Get real time events from the server
  info        Display system-wide information
  prune       Remove unused data


$ docker system df
TYPE                TOTAL               ACTIVE              SIZE                RECLAIMABLE
Images              30                  4                   4.895GB             4.848GB (99%)
Containers          5                   2                   199B                76B (38%)
Local Volumes       13                  2                   29.82MB             25.4MB (85%)
Build Cache         0                   0                   0B                  0B

```

```bash
$ docker system info 
Containers: 5
 Running: 2
 Paused: 0
 Stopped: 3
Images: 120
Server Version: 18.09.0
Storage Driver: overlay2
 Backing Filesystem: extfs
 Supports d_type: true
 Native Overlay Diff: true
Logging Driver: json-file
Cgroup Driver: cgroupfs
Plugins:
 Volume: local
 Network: bridge host macvlan null overlay
 Log: awslogs fluentd gcplogs gelf journald json-file local logentries splunk syslog
Swarm: inactive
Runtimes: runc
Default Runtime: runc
Init Binary: docker-init
containerd version: c4446665cb9c30056f4998ed953e6d4ff22c7c39
runc version: 4fc53a81fb7c994640722ac585fa9ca548971871
init version: fec3683
Security Options:
 apparmor
 seccomp
  Profile: default
Kernel Version: 4.15.0-55-generic
Operating System: Ubuntu 16.04.5 LTS
OSType: linux
Architecture: x86_64
CPUs: 4
Total Memory: 15.41GiB
Name: tan-ThinkPad-E450
ID: D2RF:HGTX:M4WH:LM2I:UUXS:SOUL:5LAK:23Q5:7FP5:5O5A:WPKM:7VVU
Docker Root Dir: /var/lib/docker
Debug Mode (client): false
Debug Mode (server): false
Username: on2411
Registry: https://index.docker.io/v1/
Labels:
Experimental: false
Insecure Registries:
 127.0.0.0/8
Live Restore Enabled: false
Product License: Community Engine

WARNING: No swap limit support
```


___________________________________________________________________________________________

https://docs.docker.com/engine/reference/commandline/events/


https://docs.docker.com/develop/sdk/


https://docs.docker.com/engine/api/v1.40/

