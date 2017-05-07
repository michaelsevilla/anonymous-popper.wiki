# Running Ceph

For these directions, please replace "<CONTAINER>" with the name of the container I started for you (either "cudelefs-dev" or "ceph-plfs-dev"). 

Log into our cluster:

```bash
$ ssh minion@piha.soe.ucsc.edu
minion@piha:~$ ssh minion@192.168.140.85
```

Now go inside the container:

```bash
minion@pl3:~$ docker exec -it <CONTAINER> /bin/bash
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
