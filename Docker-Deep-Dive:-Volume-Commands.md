Volume Commands

> Docker volume help

```bash
$ docker volume --help

Usage:	docker volume COMMAND

Manage volumes

Commands:
  create      Create a volume
  inspect     Display detailed information on one or more volumes
  ls          List volumes
  prune       Remove all unused local volumes
  rm          Remove one or more volumes

Run 'docker volume COMMAND --help' for more information on a command.
```

> Listing docker volumes
```bash
$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324
```

> Creating docker volume
```bash
tan@tan-ThinkPad-E450:~$ docker volume create test-volume1
test-volume1
tan@tan-ThinkPad-E450:~$ docker volume create test-volume2
test-volume2
tan@tan-ThinkPad-E450:~$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324
local               test-volume1
local               test-volume2
```

> Options for creating docker volume
```bash
$ docker volume create --help

Usage:	docker volume create [OPTIONS] [VOLUME]

Create a volume

Options:
  -d, --driver string   Specify volume driver name (default "local")
      --label list      Set metadata for a volume
  -o, --opt map         Set driver specific options (default map[])
```

> Inspecting docker volume

If name is not given it creates volume with an uuid and the mount point within `/var/lib/docker/volumes/` has id as the volume dir name.

```bash
$ docker volume inspect test-volume1
[
    {
        "CreatedAt": "2019-07-24T20:10:00+05:30",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/test-volume1/_data",
        "Name": "test-volume1",
        "Options": {},
        "Scope": "local"
    }
]

$ docker volume inspect 47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324
[
    {
        "CreatedAt": "2019-07-19T16:28:53+05:30",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324/_data",
        "Name": "47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324",
        "Options": null,
        "Scope": "local"
    }
]
```

> Deleting docker volume

Docker volume prune deletes all the volumes which are not in use(not attached to any container even if the container is stopped)
```bash

$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324
local               test-volume1
local               test-volume2


$ docker volume create test-volume3
test-volume3

$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324
local               test-volume1
local               test-volume2
local               test-volume3

$ docker volume rm test-volume1
test-volume1

$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324
local               test-volume2
local               test-volume3

$ docker volume prune -f
Deleted Volumes:
test-volume2
test-volume3

Total reclaimed space: 0B
tan@tan-ThinkPad-E450:~$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324

$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                                             NAMES
f150c30da37d        rabbitmq            "docker-entrypoint.s…"   5 days ago          Up 5 days           4369/tcp, 5671/tcp, 25672/tcp, 0.0.0.0:5672->5672/tcp, 0.0.0.0:15762->15672/tcp   rmq

$ docker stop f150c30da37d
f150c30da37d
tan@tan-ThinkPad-E450:~$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                     PORTS               NAMES
f150c30da37d        rabbitmq            "docker-entrypoint.s…"   5 days ago          Exited (0) 9 seconds ago                       rmq

$ docker volume prune -f
Total reclaimed space: 0B
tan@tan-ThinkPad-E450:~$ docker volume ls
DRIVER              VOLUME NAME
local               47afe0625a083164806590c8d9eade5cee66f9d3bc8552579c882159ba709324

```