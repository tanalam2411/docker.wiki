Also called Subsystem, resource controller etc

A **control group** is a Linux kernel feature that limits and isolates the resource usage of a collection of processes. 

- Cgroup allows each subsystem(processes) to have its own hierarchy. 
  - And each of these hierarchy are allowed to be independent from each other.
  - That means a single process can live in several trees.

Different types of cgroup subsystems:

![cgroup](https://github.com/tanalam2411/docker/blob/master/wiki/essential_container_concepts/cgroup.png)

1. **blkio** (BlockIO) subsystem - 
The blkio subsystem lets you limit and measure the amount of I/Os for each group pf processes. It allows you to set throttle limits for each of the groups.

2. **cpu** subsystem -
The cpu subsystem allows you to monitor CPU usage by a group of processes enabling you to set weights and keep track of usage per CPU.

3. **cpuacct** (CPU account) subsystem -
The cpu account subsystem generates automatic reports on CPU resources used by tasks in a cgroup.

4. **cpuset** subsystem -
The cpuset subsystem allows you to pin groups of processes to one CPU or to groups of a process. Allowing you to allocate cpu to a specific task.

5. **devices** subsystem - 
The device subsystem allows or denies access to devices by tasks in a cgroup. For example allowing read/write permission on a device for each container.