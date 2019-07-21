Docker Storage 101

Categories of data storage

- Non-persistent (local storage)
  - Data that is ephemeral (lasting for a very short time or temporary)
  - Every container has it
  - Tied to the lifecycle of the container
- Persistent
  - Volumes (are non ephemeral)
  - Volumes are decoupled from containers

- Non-persistent data:
  - By default all container use local storage(graph driver storage or snapshotters driver storage(Advance version of graph storage))
  - Storage locations:
    - linux: /var/lib/docker/<STORAGE-DRIVER>/ e.g - /var/lib/docker/overlay2/
    - Windows: c:\ProgramData\Docker\windowsfilter\
  - Storage Drivers:
    - RHEL uses overlay2
    - Ubuntu used overlay2 or aufs
    - SUSE uses btrfs
    - Windows uses it's own

Persistent Data using Volumes

There are two ways:
  - Bind mounts
  - Volumes

Volumes
  - Use a volume for persistent data
    1. First ceate the volume
    2. Then create your container
  - Mounted to a directory in the container
  - Data is written to the volume
  - Deleting a container does not delete the volume
  - First-class citizens(have their own object, own apis as well sub commands)
  - Uses the local driver by default

Volumes:
  - Third party drivers
    - Block storage(is good for high performance or small block random access workloads)(AWS's EBS, Openstack's cinder)
    - File storage - uses protocol such as NFS pr SMB. (is good for high performance or small block random access workloads)(Netapp FAS, Azure file storage, AWS EFS)
    - Object storage - is large data blobs that don't change all that often. (AWS S3, Ceph, MinIO, Openstack Swift)
   
  - Storage locations
    - Linux - /var/lib/docker/volumes/
    - windows - c:\ProgramData\Docker\volumes


