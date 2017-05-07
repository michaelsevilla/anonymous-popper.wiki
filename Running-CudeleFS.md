# Running CudeleFS

First, build my branch for [CudeleFS](https://github.com/michaelsevilla/ceph/compare/ae087232816c57692e3ee8de1ca82e23416bee9d...michaelsevilla:8adf01b98af39502aa7fe3d10c4b19935508eaa7) and start Ceph. These notes were adapted from the deploy code for the [decoupled namespace experiments](https://github.com/michaelsevilla/anonymous-popper/blob/master/experiments/fuse/batchfs/workloads/journal-vapply.yml), which is launched using the [`run.sh`](https://github.com/michaelsevilla/anonymous-popper/blob/master/experiments/fuse/batchfs/run.sh) script.

Assuming you are in the container, at the correct directory, your setup should look like this:

```bash
root@f6f6597a307b:/ceph/build# bin/ceph -s
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
    cluster a43c2184-e20d-400f-aa32-3e1299c85c73
     health HEALTH_OK
     monmap e2: 3 mons at {a=172.17.0.2:6789/0,b=172.17.0.2:6790/0,c=172.17.0.2:6791/0}
            election epoch 6, quorum 0,1,2 a,b,c
      fsmap e6: 1/1/1 up {0=b=up:active}, 2 up:standby
        mgr no daemons active 
     osdmap e11: 3 osds: 3 up, 3 in
            flags sortbitwise,require_jewel_osds,require_kraken_osds
      pgmap v4375: 24 pgs, 3 pools, 2148 bytes data, 20 objects
            959 GB used, 226 GB / 1185 GB avail
                  24 active+clean
root@f6f6597a307b:/ceph/build# bin/ceph daemon mds.a git_version
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
{"git_version":"8adf01b98af39502aa7fe3d10c4b19935508eaa7"}
```

Mount CephFS:

```bash
root@f6f6597a307b:/ceph/build# mkdir /mnt/cephfs
root@f6f6597a307b:/ceph/build# bin/ceph-fuse /mnt/cephfs
2017-05-03 19:59:18.946554 7f2a8a0acec0 -1 WARNING: the following dangerous and experimental features are enabled: *
2017-05-03 19:59:18.946655 7f2a8a0acec0 -1 WARNING: the following dangerous and experimental features are enabled: *
2017-05-03 19:59:18.951092 7f2a8a0acec0 -1 WARNING: the following dangerous and experimental features are enabled: *
2017-05-03 19:59:18.953792 7f2a8a0acec0 -1 init, newargv = 0x55791ab0cea0 newargc=11
ceph-fuse[61363]: starting ceph client
ceph-fuse[61363]: starting fuse
```

Take a look at the performance counters:

```bash
root@f6f6597a307b:/ceph/build# bin/ceph daemon mds.b perf dump | grep req
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
        "request": 1,
        "handle_client_request": 1,
        "handle_slave_request": 0,
        "dispatch_client_request": 1,
        "req_lookupino": 0,
        "req_lookupparent": 0,
        "req_lookupname": 0,
        "req_lookup": 0,
        "req_lookupsnap": 0,
        "req_getattr": 1,
        "req_setattr": 0,
        "req_setlayout": 0,
        "req_setdirlayout": 0,
        "req_setxattr": 0,
        "req_rmxattr": 0,
        "req_readdir": 0,
        "req_setfilelock": 0,
        "req_getfilelock": 0,
        "req_create": 0,
        "req_open": 0,
        "req_mknod": 0,
        "req_link": 0,
        "req_unlink": 0,
        "req_rmdir": 0,
        "req_rename": 0,
        "req_mkdir": 0,
        "req_symlink": 0,
        "req_lssnap": 0,
        "req_mksnap": 0,
        "req_rmsnap": 0,
        "req_renamesnap": 0,
        "dispatch_server_request": 0
```

Decouple subtree:

```bash
root@f6f6597a307b:/ceph/build# mkdir /mnt/cephfs/bogus
root@f6f6597a307b:/ceph/build# bin/cephfs-journal-tool journal export myjournal.bin 
journal is 4194304~7150
wrote 7150 bytes at offset 4194304 to myjournal.bin
NOTE: this is a _sparse_ file; you can
	$ tar cSzf myjournal.bin.tgz myjournal.bin
      to efficiently compress it while preserving sparseness.
```

Materialize the snapshot in client memory:

```bash
root@f6f6597a307b:/ceph/build# bin/cephfs-journal-tool journal import myjournal.bin
undump myjournal.bin
start 4194304 len 7150 write_pos 4196467 format 1 trimmed_pos 4194304
writing header 200.00000000
Purging 2 objects from 1
 writing 4194304~7150
done.
```

Add events to the in-memory journal:

```bash
root@474aa159fd9b:/ceph/build# bin/cephfs-journal-tool event create summary --nfiles 100 --persist true --file events.bin
2017-05-04 00:12:53.206187 7f9e55dc6cc0  0 main_event: found update type=openc while searching for decoupled_dir=bogus
2017-05-04 00:12:53.206201 7f9e55dc6cc0  0 main_event: found update type=cap update while searching for decoupled_dir=bogus
2017-05-04 00:12:53.206203 7f9e55dc6cc0  0 main_event: found update type=mkdir while searching for decoupled_dir=bogus
Events by type:
  SESSION: 1
  SUBTREEMAP: 1
  SUBTREEMAP_TEST: 4
  UPDATE: 103
Errors: 0
```

Merge the updates into the metadata server:

```bash
root@474aa159fd9b:/ceph/build# bin/ceph daemon mds.b merge events.bin 
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
{
    "return_code": 104
}
```

Check to see the new files:

```bash
root@474aa159fd9b:/ceph/build# touch /mnt/cephfs/bogus/slkgasdh
root@474aa159fd9b:/ceph/build# ls /mnt/cephfs/bogus/
bogusfile0-ino-1099511627780.txt   bogusfile32-ino-1099511627812.txt  bogusfile56-ino-1099511627836.txt  bogusfile8-ino-1099511627788.txt
bogusfile1-ino-1099511627781.txt   bogusfile33-ino-1099511627813.txt  bogusfile57-ino-1099511627837.txt  bogusfile80-ino-1099511627860.txt
bogusfile10-ino-1099511627790.txt  bogusfile34-ino-1099511627814.txt  bogusfile58-ino-1099511627838.txt  bogusfile81-ino-1099511627861.txt
bogusfile11-ino-1099511627791.txt  bogusfile35-ino-1099511627815.txt  bogusfile59-ino-1099511627839.txt  bogusfile82-ino-1099511627862.txt
bogusfile12-ino-1099511627792.txt  bogusfile36-ino-1099511627816.txt  bogusfile6-ino-1099511627786.txt   bogusfile83-ino-1099511627863.txt
bogusfile13-ino-1099511627793.txt  bogusfile37-ino-1099511627817.txt  bogusfile60-ino-1099511627840.txt  bogusfile84-ino-1099511627864.txt
bogusfile14-ino-1099511627794.txt  bogusfile38-ino-1099511627818.txt  bogusfile61-ino-1099511627841.txt  bogusfile85-ino-1099511627865.txt
bogusfile15-ino-1099511627795.txt  bogusfile39-ino-1099511627819.txt  bogusfile62-ino-1099511627842.txt  bogusfile86-ino-1099511627866.txt
bogusfile16-ino-1099511627796.txt  bogusfile4-ino-1099511627784.txt   bogusfile63-ino-1099511627843.txt  bogusfile87-ino-1099511627867.txt
bogusfile17-ino-1099511627797.txt  bogusfile40-ino-1099511627820.txt  bogusfile64-ino-1099511627844.txt  bogusfile88-ino-1099511627868.txt
bogusfile18-ino-1099511627798.txt  bogusfile41-ino-1099511627821.txt  bogusfile65-ino-1099511627845.txt  bogusfile89-ino-1099511627869.txt
bogusfile19-ino-1099511627799.txt  bogusfile42-ino-1099511627822.txt  bogusfile66-ino-1099511627846.txt  bogusfile9-ino-1099511627789.txt
bogusfile2-ino-1099511627782.txt   bogusfile43-ino-1099511627823.txt  bogusfile67-ino-1099511627847.txt  bogusfile90-ino-1099511627870.txt
bogusfile20-ino-1099511627800.txt  bogusfile44-ino-1099511627824.txt  bogusfile68-ino-1099511627848.txt  bogusfile91-ino-1099511627871.txt
bogusfile21-ino-1099511627801.txt  bogusfile45-ino-1099511627825.txt  bogusfile69-ino-1099511627849.txt  bogusfile92-ino-1099511627872.txt
bogusfile22-ino-1099511627802.txt  bogusfile46-ino-1099511627826.txt  bogusfile7-ino-1099511627787.txt   bogusfile93-ino-1099511627873.txt
bogusfile23-ino-1099511627803.txt  bogusfile47-ino-1099511627827.txt  bogusfile70-ino-1099511627850.txt  bogusfile94-ino-1099511627874.txt
bogusfile24-ino-1099511627804.txt  bogusfile48-ino-1099511627828.txt  bogusfile71-ino-1099511627851.txt  bogusfile95-ino-1099511627875.txt
bogusfile25-ino-1099511627805.txt  bogusfile49-ino-1099511627829.txt  bogusfile72-ino-1099511627852.txt  bogusfile96-ino-1099511627876.txt
bogusfile26-ino-1099511627806.txt  bogusfile5-ino-1099511627785.txt   bogusfile73-ino-1099511627853.txt  bogusfile97-ino-1099511627877.txt
bogusfile27-ino-1099511627807.txt  bogusfile50-ino-1099511627830.txt  bogusfile74-ino-1099511627854.txt  bogusfile98-ino-1099511627878.txt
bogusfile28-ino-1099511627808.txt  bogusfile51-ino-1099511627831.txt  bogusfile75-ino-1099511627855.txt  bogusfile99-ino-1099511627879.txt
bogusfile29-ino-1099511627809.txt  bogusfile52-ino-1099511627832.txt  bogusfile76-ino-1099511627856.txt  slkgasdh
bogusfile3-ino-1099511627783.txt   bogusfile53-ino-1099511627833.txt  bogusfile77-ino-1099511627857.txt
bogusfile30-ino-1099511627810.txt  bogusfile54-ino-1099511627834.txt  bogusfile78-ino-1099511627858.txt
bogusfile31-ino-1099511627811.txt  bogusfile55-ino-1099511627835.txt  bogusfile79-ino-1099511627859.txt
```
