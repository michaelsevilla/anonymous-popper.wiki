Welcome to the anonymous-popper wiki!

## Running Ceph
Log into our cluster:

```bash
ssh minion@piha.soe.ucsc.edu
ssh minion@192.168.140.85
```

Now go inside the container:

```bash
minion@pl3:~$ docker exec -it cudelefs-dev /bin/bash
root@68407c1d87a5:/ceph# cd build
```

Stop any Ceph processes that may be running:

```bash
root@f6f6597a307b:/ceph/build# ../src/stop.sh all
```

Start Ceph:

```bash
root@f6f6597a307b:/ceph/build# ../src/vstart.sh -n 
[...snip...]
root@f6f6597a307b:/ceph/build# bin/ceph -s
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
    cluster 064821ec-c39c-470f-8f6a-627f1f7dc005
     health HEALTH_OK
     monmap e2: 3 mons at {a=172.17.0.2:6789/0,b=172.17.0.2:6790/0,c=172.17.0.2:6791/0}
            election epoch 10, quorum 0,1,2 a,b,c
      fsmap e7: 1/1/1 up {0=b=up:active}, 2 up:standby
        mgr active: x 
     osdmap e24: 3 osds: 3 up, 3 in
            flags sortbitwise,require_jewel_osds,require_kraken_osds,require_luminous_osds
      pgmap v80: 24 pgs, 3 pools, 2238 bytes data, 21 objects
            953 GB used, 231 GB / 1185 GB avail
                  24 active+clean
```

## Building Ceph

Assuming you are in the container, go to the build directory and build:

```bash
root@68407c1d87a5:/ceph# cd build
root@68407c1d87a5:/ceph/build# cmake ..
[...snip...]
root@68407c1d87a5:/ceph/build# make -j24
```

## If something goes wrong

Check to see if a build container is running:

```bash
minion@pl3:~$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
```

If there is nothing under these headings, then the container is not running. If that is the case, start a container to compile Ceph:

```bash
minion@pl3:~$ cd ceph
minion@pl3:~/ceph$ docker run -d -it --name cudelefs-dev -v `pwd`:/ceph -v /dev:/dev -v /run:/run -v /sys:/sys --privileged --entrypoint=/bin/bash cephbuilder/ceph:jewel
68407c1d87a5810a8086279880e77641068c728596945d1fc5f4b561aa180d56
```

