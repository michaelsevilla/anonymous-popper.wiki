# Quickstart

Get the code and build it:
```bash
apt-get install -y liboost-python-dev
git clone https://github.com/michaelsevilla/anonymous-popper.git cudelefs-popper
git clone https://github.com/michaelsevilla/ceph.git cudelefs
cd cudelefs
git checkout cudele
git submodule update --init --recursive
docker run -d -it \
  --name cudelefs-dev \
  -v `pwd`:/ceph \
  -v /dev:/dev \
  -v run:/run \
  -v /sys:/sys \
  --privileged \
  -v /mnt/cephfs:/mnt/cephfs:shared \
  --entrypoint=/bin/bash \
  cephbuilder/ceph:jewel
docker exec -it cudelefs-dev /bin/bash
mkdir build
cd build
cmake ..
make -j24
```

Start Ceph and mount the file system:
```bash
../src/vstart.sh -n
[... snip ...]
bin/ceph -s
[... snip ...]
    cluster 37f8a919-d6e9-4812-bfb4-748427279f90
     health HEALTH_WARN
            3 near full osd(s)
     monmap e2: 3 mons at {a=172.17.0.3:6789/0,b=172.17.0.3:6790/0,c=172.17.0.3:6791/0}
            election epoch 6, quorum 0,1,2 a,b,c
      fsmap e7: 1/1/1 up {0=a=up:active}, 2 up:standby
        mgr no daemons active 
     osdmap e11: 3 osds: 3 up, 3 in
            flags nearfull,sortbitwise,require_jewel_osds,require_kraken_osds
      pgmap v22: 24 pgs, 3 pools, 702 bytes data, 15 objects
            1026 GB used, 159 GB / 1185 GB avail
                  24 active+clean
  client io 0 B/s wr, 0 op/s rd, 3 op/s wrbin/ceph daemon mds.a git_version
```

## Caps

### Attempt 1: set `I_COMPLETE`

This flag indicates that a directory is a complete cached copy. We need to clear this on the client's cache. Here we hope that by setting the flag on the parent directory when we merge the updates. We can't do it when we write it into the log because the log event is already there.x The client renews caps every 20 seconds -- so it should at least pull a new copy then. The flag guards:

> The only way we set the I_COMPLETE flag is when we create an empty directory, or when we do a complete listdir on one. That makes it pretty difficult to get the flag back (and so do the optimal create path) once you lose it. :( I'd love a better way to do so, but we'll have to look at what's involved in a bit of depth.

-- Greg Farnum on the [mailing list](https://www.spinics.net/lists/ceph-devel/msg22074.html)

FAIL: the I_COMPLETE flag is only part of the client headers. We need to clear it from the client's cache by sending it a message.

### Attempt 2: trigger client cache trim for this inode

There is a function `issue_caps()` that will send out messages to clients if their capability is revoked. This function is shared functionality for the mds to give the client its requested capability. For each capability, figure out what the client has pending, wants, and allows. If the file is deleted, revoke the capability. If the mds needs to revoke existing capabilities, it pushes the capability on a list. 

This should work because the client doing a read with a clean cache is:

```bash
1 issued pAsLsXsFs
```

The client doing a read with a dirty cache is:

```bash
0 issued pAsLsXsFsx
```

The new capability is client can read and update (x) the file (F). This is not what we want. Instead we want I_COMPLETE to be set. But I_COMPLETE is only managed by the client. We need a way for the mds to tell the client to drop its capability for the decoupled directory.

Ugh -- read the cap code for debugging

