#### Brief History of Containers

> 1 . chroot - Change Root

* It changes root
* It changes root directory of a process and all of its child processes
* So all the processes would be limited to that chrooted environment 

![chroot](https://github.com/tanalam2411/docker/blob/master/wiki/essential_container_concepts/chroot.jpg)

```sh
[root@localhost ~]# cat /etc/redhat-release
CentOS Linux release 7.5.1804 (Core) 

[root@localhost ~]# mkdir /home/newenv
[root@localhost ~]# mkdir -p /home/newenv/{bin,lib64}
[root@localhost ~]# groupadd newgroup
[root@localhost ~]# useradd -g newgroup newuser
[root@localhost ~]# groups newuser
newuser : newgroup
[root@localhost ~]# cd /home/newenv/bin   
[root@localhost bin]# cp /usr/bin/ls .
[root@localhost bin]# cp /usr/bin/bash .

[root@localhost bin]# ldd /bin/bash
	linux-vdso.so.1 =>  (0x00007ffffedea000)
	libtinfo.so.5 => /lib64/libtinfo.so.5 (0x00007f1753904000)
	libdl.so.2 => /lib64/libdl.so.2 (0x00007f1753700000)
	libc.so.6 => /lib64/libc.so.6 (0x00007f1753333000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f1753b2e000)
[root@localhost bin]# 
[root@localhost bin]# cp -v /lib64/libselinux.so.1 /lib64/libcap.so.2 /lib64/libacl.so.1 /lib64/libc.so.6 /lib64/libpcre.so.1 /lib64/libdl.so.2 /lib64/libpthread.so.0 /home/newenv/lib64
‘/lib64/libselinux.so.1’ -> ‘/home/newenv/lib64/libselinux.so.1’
‘/lib64/libcap.so.2’ -> ‘/home/newenv/lib64/libcap.so.2’
‘/lib64/libacl.so.1’ -> ‘/home/newenv/lib64/libacl.so.1’
‘/lib64/libc.so.6’ -> ‘/home/newenv/lib64/libc.so.6’
‘/lib64/libpcre.so.1’ -> ‘/home/newenv/lib64/libpcre.so.1’
‘/lib64/libdl.so.2’ -> ‘/home/newenv/lib64/libdl.so.2’
‘/lib64/libpthread.so.0’ -> ‘/home/newenv/lib64/libpthread.so.0’

[root@localhost bin]# ldd /bin/ls
	linux-vdso.so.1 =>  (0x00007ffc3a54d000)
	libselinux.so.1 => /lib64/libselinux.so.1 (0x00007fadcd4a0000)
	libcap.so.2 => /lib64/libcap.so.2 (0x00007fadcd29b000)
	libacl.so.1 => /lib64/libacl.so.1 (0x00007fadcd092000)
	libc.so.6 => /lib64/libc.so.6 (0x00007fadcccc5000)
	libpcre.so.1 => /lib64/libpcre.so.1 (0x00007fadcca63000)
	libdl.so.2 => /lib64/libdl.so.2 (0x00007fadcc85f000)
	/lib64/ld-linux-x86-64.so.2 (0x00007fadcd6c7000)
	libattr.so.1 => /lib64/libattr.so.1 (0x00007fadcc65a000)
	libpthread.so.0 => /lib64/libpthread.so.0 (0x00007fadcc43e000)
[root@localhost bin]# 
[root@localhost bin]# cp -v /lib64/libattr.so.1 /lib64/ld-linux-x86-64.so.2 /lib64/libtinfo.so.5 /home/newenv/lib64 
‘/lib64/libattr.so.1’ -> ‘/home/newenv/lib64/libattr.so.1’
‘/lib64/ld-linux-x86-64.so.2’ -> ‘/home/newenv/lib64/ld-linux-x86-64.so.2’
‘/lib64/libtinfo.so.5’ -> ‘/home/newenv/lib64/libtinfo.so.5’

```
Create new chrooted environment
```sh
[root@localhost bin]# cd ..
[root@localhost newenv]# vi samplefile.txt
[root@localhost newenv]# chroot /home/newenv/ /bin/bash
bash-4.2# ls
bin  lib64  samplefile.txt
bash-4.2# cat samplefile.txt 
bash: cat: command not found
bash-4.2# pwd
/
bash-4.2# cd ..
bash-4.2# pwd
/
bash-4.2# exit
exit

```

Enable ssh to the chrooted environment
```sh
# add these lines to file /etc/ssh/sshd_config
---------------------------------------
Match group newgroup
        ChrootDirectory /home/newenv/
        X11Forwarding no
        AllowTcpForwarding no
----------------------------------------
[root@localhost newenv]# vi /etc/ssh/sshd_config

[root@localhost newenv]# systemctl restart sshd
[root@localhost newenv]# 
[root@localhost newenv]# passwd newuser
Changing password for user newuser.
New password: 
BAD PASSWORD: The password is a palindrome
Retype new password: 
passwd: all authentication tokens updated successfully.


$ ssh newuser@172.16.205.138
newuser@172.16.205.138's password: 
-bash-4.2$ pwd
/
```