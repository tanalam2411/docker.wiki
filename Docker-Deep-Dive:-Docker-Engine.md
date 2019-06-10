Docker Engine:
- Modular in design
  - Batteries included but replaceable
- Based on open-standards outline by the Open Container Initiative(OCI)
- The major components:
  - Docker client
  - Docker daemon
  - contianerd
  - runc
- The components work together to create and run containers

![docker engine](https://github.com/tanalam2411/docker/blob/master/wiki/docker_deep_dive/docker_engine_1.png)
> ---------------------------------------------

*A brief history of Docker Engine*

The first release of Docker:
- The Docker daemon:
  - Monolithic binary
  - Docker client
  - Docker API
  - Container runtime
  - Images builds
  - etc...
- LXC (Linux container- It is LINUX specific):
  - Namespaces
  - Control groups(cgroups)
  - Linux-specific

![docker engine](https://github.com/tanalam2411/docker/blob/master/wiki/docker_deep_dive/docker_engine_2.png)

*Refactoring of the Docker Engine*

LXC was later replaced with libcontainer:
  - Docker 0.9 onwards
  - Platform agnostic

Issues with the monolithic Docker Daemon:
  - Harder to innovate
  - Slow 
  - Not what the ecosystem wanted

Docker became more modular:
  - Smaller more specialized tools
  - Pluggable architecture

Open Container Initiative(OCI): The purpose is to provide lightweight governance structure. Also provide open standards around containers formats and runtime. 
  - Image spec
  - Container runtime spec
  - Version 1.0 release in 2017
  - Docker Inc. heavily contributed
  - Docker 1.11(2016) used the specification as much as possible

`runc`:
  - Implementation of the OCI container-runtime-spec
  - Lightweight CLI wrapper of `libcontainer`
  - Create containers

`containerd`:
  - Manages container lifecycle
    - Start
    - Stop
    - Pause
    - Stop
  - Image management
  - Part of the 1.11 release

`shim`:
  - Implementation of daemonless Containers
  - `conatinerd` forks an instance of `runc` for each new container
  - `runc` process exits after the container is created
  - `shim` process becomes the container parent
    - Responsible for:
      - keep STDIN and STDOUT streams open (this means if daemons get restarted the container doesn't gets terminated due to closed pipes)
      - Reporting exit status to the Docker daemon

> -----------------------------------------------------------
*Running Containers*

```docker run -it --name <NAME> <IMAGE>:<TAG>```

Creating a container:
  - CLI use for executing a command
  - Docker client uses the appropriate API payload
  - POSTs to the correct API endpoint
  - Docker daemon receives instructions
  - Docker daemon calls `containerd` to start a new container
  - Docker daemon uses gRPC(a CRUD style API)
  - `containerd` creates an OCI bundle from the Docker image
  - Tells `runc` to create a container using the OCI bundle
  - `runc` interfaces with the OS kernal to get the constructs needed to create a container
    - This includes namespaces, cgroups, etc.
  - Container process starts as a child process
  - `runc` exits once the container start
  - Process is complete, and container is running

![docker engine](https://github.com/tanalam2411/docker/blob/master/wiki/docker_deep_dive/docker_engine_3.png)
