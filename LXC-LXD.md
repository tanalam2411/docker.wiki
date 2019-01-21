#### LXC - LX-Linux C-Container
- Allows to manage containers.

#### LXD - LX-Linux D-Daemon 
- Daemon that allows us to interact with LXC

```sh
tan@ubuntu:~$ cat /etc/issue
Ubuntu 16.04.5 LTS \n \l

tan@ubuntu:~$ sudo apt install lxd lxd-client -y

tan@ubuntu:~$ sudo lxd init
Do you want to configure a new storage pool (yes/no) [default=yes]? 
Name of the storage backend to use (dir or zfs) [default=dir]: 
Would you like LXD to be available over the network (yes/no) [default=no]? no
Do you want to configure the LXD bridge (yes/no) [default=yes]? 
Warning: Stopping lxd.service, but it can still be activated by:
  lxd.socket
LXD has been successfully configured.

tan@ubuntu:~$ sudo lxc list
+------+-------+------+------+------+-----------+
| NAME | STATE | IPV4 | IPV6 | TYPE | SNAPSHOTS |
+------+-------+------+------+------+-----------+

```

Launch container
```sh
tan@ubuntu:~$ sudo lxc launch ubuntu:16.04

tan@ubuntu:~$ sudo lxc list
[sudo] password for tan: 
+-----------+---------+----------------------+------+------------+-----------+
|   NAME    |  STATE  |         IPV4         | IPV6 |    TYPE    | SNAPSHOTS |
+-----------+---------+----------------------+------+------------+-----------+
| liked-gnu | RUNNING | 10.163.202.63 (eth0) |      | PERSISTENT | 0         |
+-----------+---------+----------------------+------+------------+-----------+

tan@ubuntu:~$ sudo lxc launch images:alphine/3.5 my-alpine

tan@ubuntu:~$ sudo lxc list
+-----------+---------+----------------------+------+------------+-----------+
|   NAME    |  STATE  |         IPV4         | IPV6 |    TYPE    | SNAPSHOTS |
+-----------+---------+----------------------+------+------------+-----------+
| liked-gnu | RUNNING | 10.163.202.63 (eth0) |      | PERSISTENT | 0         |
+-----------+---------+----------------------+------+------------+-----------+
| my-alpine | RUNNING | 10.163.202.40 (eth0) |      | PERSISTENT | 0         |
+-----------+---------+----------------------+------+------------+-----------+

```

Connect to containers:
```sh

tan@ubuntu:~$ sudo lxc exec liked-gnu -- /bin/bash
root@liked-gnu:~# whoami
root
root@liked-gnu:~# cat /etc/issue
Ubuntu 16.04.5 LTS \n \l

root@liked-gnu:~# exit
exit
tan@ubuntu:~$ 
tan@ubuntu:~$ sudo lxc exec my-alpine -- /bin/ash
~ # whoami
root
~ # echo hello > hi.txt
~ # ls
hi.txt
~ # ls -lrt
total 4
-rw-r--r--    1 root     root             6 Jan 21 06:28 hi.txt
~ # exit
```

See available remotes
```sh
tan@ubuntu:~$ sudo lxc remote list
+-----------------+------------------------------------------+---------------+--------+--------+
|      NAME       |                   URL                    |   PROTOCOL    | PUBLIC | STATIC |
+-----------------+------------------------------------------+---------------+--------+--------+
| images          | https://images.linuxcontainers.org       | simplestreams | YES    | NO     |
+-----------------+------------------------------------------+---------------+--------+--------+
| local (default) | unix://                                  | lxd           | NO     | YES    |
+-----------------+------------------------------------------+---------------+--------+--------+
| ubuntu          | https://cloud-images.ubuntu.com/releases | simplestreams | YES    | YES    |
+-----------------+------------------------------------------+---------------+--------+--------+
| ubuntu-daily    | https://cloud-images.ubuntu.com/daily    | simplestreams | YES    | YES    |
+-----------------+------------------------------------------+---------------+--------+--------+
```

List down pulled images:
```sh
tan@ubuntu:~$ sudo lxc image list
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
| ALIAS | FINGERPRINT  | PUBLIC |                 DESCRIPTION                 |  ARCH  |   SIZE   |         UPLOAD DATE          |
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
|       | e9a9032a3603 | no     | Alpine 3.5 amd64 (20190120_13:01)           | x86_64 | 3.05MB   | Jan 21, 2019 at 6:11am (UTC) |
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
|       | e09ab6e15980 | no     | ubuntu 16.04 LTS amd64 (release) (20181223) | x86_64 | 158.20MB | Jan 20, 2019 at 1:57pm (UTC) |
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
```

