# Running PLFS

Go inside the container:

```bash
minion@pl3:~$ docker exec -it ceph-plfs-dev /bin/bash
```

Check to the configuration:

```bash
root@2930592153e2:/plfs-core# vim /etc/plfsrc
```

Verify the configuration file and create the necessary directories:

```bash
root@2930592153e2:/plfs-core# plfs_check_config -mkdir
Config file /etc/plfsrc correctly parsed:
Num Hostdirs: 32
Threadpool size: 64
Write index buffer size (mbs): 64
Read index buffer size (mbs): 64
Num Mountpoints: 1
Lazy Stat: 1
Lazy Droppings: 1
Compress Contiguous: 1
Test Metalink: 0
Mount Point /mnt/plfs :
	Expected Workload shared_file (N-1)
	Backends: total=1 (no restrictions)
	Backend: ///mnt/cephfs
	Glib buffer size (mbs): 16
	Checksum: 4066632443
SUCCESS
```

Start PLFS!

```bash
root@2930592153e2:/plfs-core# plfs /mnt/plfs/ 
```

Make sure that everything is mounted and works

```bash
root@2930592153e2:/plfs-core# mount | grep "plfs\|ceph-fuse"
ceph-fuse on /mnt/cephfs type fuse.ceph-fuse (rw,nosuid,nodev,relatime,user_id=0,group_id=0,default_permissions,allow_other)
plfs on /mnt/plfs type fuse.plfs (rw,nosuid,nodev,relatime,user_id=0,group_id=0)
root@2930592153e2:/plfs-core# ls /mnt/plfs/
test
root@2930592153e2:/plfs-core# ls /mnt/cephfs
test
root@2930592153e2:/plfs-core# ls /mnt/cephfs/test
hostdir.18  meta  version-tag.2.5.1-dat.1.0-chk.4066632443
```

Yay!

# Building PLFS

Here are some notes for setting up PLFS, assuming you are already in the container.

```bash
root@2930592153e2:/# git clone --recursive https://github.com/plfs/plfs-core.git
root@2930592153e2:/# cd plfs-core
root@2930592153e2:/plfs-core# cmake .
root@2930592153e2:/plfs-core# make -j24
root@2930592153e2:/plfs-core# make install
```


