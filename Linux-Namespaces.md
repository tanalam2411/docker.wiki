
> Namespaces 

A global system wrap, means it takes a global resource such as mount point and wraps it in such a way that a process feels it has a isolated environment of that resource. 

Namespaces allow the partitioning of kernel resources, ensuring that one set of processes sees only the resources allocated to it; while another set of process see a different set of resources.

![Linux namespace](https://github.com/tanalam2411/docker/blob/master/wiki/essential_container_concepts/linux_namespace.png)

Namespace vs cgroup - Namespace limits how a process can see resource and cgroup limits the access of resource by a process.

1. **User Namespace** - 
* The user namespace is a key to security feature; as each namespace can be given its own distinct set of UIDs and GUIDs.
* User Namespace can be nested 32 times. Meaning PID-1 can exists inside a container which is mapped to PID-2000 inside a VM which then is mapped to PID-5000 inside the host.

2. **IPC Namespace** (Inter-Process Communications) -
* This namespace isolates system resources from a process, while giving processes created in an IPC namespace visibility to each other allowing for inter-process communication. 
* IPC gives way to exchange data between multiple processes, IPC creates separate message queue for each namespace which allows separate container to communicate with each other by sending and receiving messages still offering the layer of isolation for security. 

3. **UTS Namespace** (Unix Time Sharing) -
* Allows a single system to appear to have different host and domain names to different process.
* Allows isolation of hostname for each container. 

4. **Mount Namespace** - 
* The Mount namespace controls the mountpoints that are visible to each container. 

5. **PID Namespace** - 
* The PID namespace provides processes with an independent set of process IDs(PIDs).
* PID namespace allows to create new process tree for each container. This ability helps to satisfy the init need to be PID-1 inside that container.
* It also gives the ability to suspend a process, move that container to another host with the process still in place which once gets up will not have any process id conflict.

6. **Network Namespace** -
* Allows each container to have its own network stack. 
* Every single container can have its routing table, its firewall rules and its network devices. 


![Building blocks of docker container](https://github.com/tanalam2411/docker/blob/master/wiki/essential_container_concepts/the-building-blocks-of-docker.jpg)