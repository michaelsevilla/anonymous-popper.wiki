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
root@f6f6597a307b:/ceph/build# bin/cephfs-journal-tool event create summary --nfiles 100 --persist false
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


  - name: add events to the in memory journal and save to a file
    shell: docker exec cephfs cephfs-journal-tool event create summary --nfiles {{ nfiles }} --persist true --file /etc/ceph/events.bin
    register: results
  - local_action: lineinfile dest="{{ output }}" line="save,{{ ansible_date_time.time }},{{ results.delta }}" create="yes"

  - name: persist (and make redundant) our journal of additional events
    shell: docker exec cephfs rados -p cephfs_metadata put bogusjournal.bin /etc/ceph/events.bin
    register: results
  - local_action: lineinfile dest="{{ output }}" line="persist,{{ ansible_date_time.time }},{{ results.delta }}" create="yes"

  - name: add events to the in memory journal and apply them to the metadata store
    shell: docker exec cephfs cephfs-journal-tool event create summary --nfiles {{ nfiles }} --memapply true
    register: results
  - local_action: lineinfile dest="{{ output }}" line="apply,{{ ansible_date_time.time }},{{ results.delta }}" create="yes"

  - name: apply the events again (required for correctness -- it is a bug)
    shell: docker exec cephfs cephfs-journal-tool event apply summary
    register: results
  - local_action: lineinfile dest="{{ output }}" line="apply1,{{ ansible_date_time.time }},{{ results.delta }}" create="yes"

  - name: get the size of the journal file (to estimate transfer time)
    shell: ls -l /etc/ceph/events.bin | awk '{print $5}'
    register: results
  - local_action: lineinfile dest="{{ playbook_dir|dirname }}/results/{{ nfiles }}/fsize.txt" line="{{ nfiles }},{{ ansible_date_time.time }},{{ results.stdout }}" create="yes"

  - name: move that file to the control server
    fetch: src="/etc/ceph/events.bin" dest="/tmp/events.bin" flat=yes

- hosts: mdss[0]
  become: True
  tasks:

  - set_fact: output="{{ playbook_dir|dirname }}/results/{{ nfiles }}/summary-{{ stream }}.txt"

  - name: move that file to the metadata server
    copy: dest="/etc/ceph/events.bin" src="/tmp/events.bin"

  - name: merge it
    shell: docker exec ceph-{{ ansible_hostname }}-mds ceph daemon mds.{{ ansible_hostname }} merge /etc/ceph/events.bin
    register: results
  - local_action: lineinfile dest="{{ output }}" line="v.apply,{{ ansible_date_time.time }},{{ results.delta }}" create="yes"


  - name: move that file to the metadata server
    copy: dest="/etc/ceph/events.bin" src="/tmp/events.bin"

  - name: merge it
    shell: docker exec ceph-{{ ansible_hostname }}-mds ceph daemon mds.{{ ansible_hostname }} merge /etc/ceph/events.bin
    register: results
  - local_action: lineinfile dest="{{ output }}" line="v.apply,{{ ansible_date_time.time }},{{ results.delta }}" create="yes"
Contact GitHub API Training Shop Blog About
`
