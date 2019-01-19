
> Namespaces 

A global system wrap, means it takes a global resource such as mount point and wraps it in such a way that a process feels it has a isolated environment of that resource. 

Namespaces allow the partitioning of kernel resources, ensuring that one set of processes sees only the resources allocated to it; while another set of process see a different set of resources.

Namespace vs cgroup - Namespace limits how a process can see resource and cgroup limits the access of resource by a process.