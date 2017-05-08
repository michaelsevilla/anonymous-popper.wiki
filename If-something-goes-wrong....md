# If something goes wrong

Check to see if a build container is running:

```bash
minion@pl3:~$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
```

If there is nothing under these headings, then the container is not running. If that is the case, start a container to compile Ceph:

```bash
minion@pl3:~$ cd ceph
minion@pl3:~/ceph$ docker run -d -it --name cudelefs-dev -v `pwd`:/ceph -v /dev:/dev -v /run:/run -v /sys:/sys --privileged -v /mnt/cephfs:/mnt/cephfs:shared --entrypoint=/bin/bash cephbuilder/ceph:jewel
68407c1d87a5810a8086279880e77641068c728596945d1fc5f4b561aa180d56
```

