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

6. **freezer** subsystem - 
The freezer subsystem suspends or resumes tasks in a cgroup. The sigstop signal is sent to the whole container. 

7. **memory** subsystem - 
  - The memory subsystem sets limits on memory use by tasks in a cgroup and generates automatic reports on memory resources. 
  - Memory is managed in blocks which is known as Pages. 
  - A page is 4096 bytes. 1 mb(MegaByte) of memory is of 256 pages of memory.
  - The memory cgroup allows you to keep track of how much memory being used by a group of processes down to the memory page.
  - Each page is sorted by different group which allows you to track memory to the specific part of the disk.

8. **net_cls** subsystem - 
  - The net_cls subsystem tags network packets with a classid that allows the identification of packets origination from a particular cgroup task.
  - Traffic control could be configured to assign different priorities to different packets that are coming from different cgoups.

9. **net_prio** subsystem - 
The net_prio subsystem provides a way to set the priority of network traffic dynamically for each network interface. 


Checkout HugeTLB - which has updated the default page size.