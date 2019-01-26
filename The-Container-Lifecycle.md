1) Running the container
```sh
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
[tan@localhost run]$ 
[tan@localhost run]$ docker run -d --name=lifeCycle1 nginx:latest
617c11f434dc3d3004ade4d5c846a08b42024dbfa5b9e7713f51c25d5050db4b
[tan@localhost run]$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
617c11f434dc        nginx:latest        "nginx -g 'daemon of…"   2 seconds ago       Up 1 second         80/tcp              lifeCycle1
```