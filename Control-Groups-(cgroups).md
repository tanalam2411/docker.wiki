Also called Subsystem, resource controller etc

A **control group** is a Linux kernel feature that limits and isolates the resource usage of a collection of processes. 

- Cgroup allows each subsystem(processes) to have its own hierarchy. 
  - And each of these hierarchy are allowed to be independent from each other.
  - That means a single process can live in several trees.

Different types of cgroup subsystems:

![cgroup](https://github.com/tanalam2411/docker/blob/master/wiki/essential_container_concepts/cgroup.png)
