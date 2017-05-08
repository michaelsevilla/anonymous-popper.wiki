# Building Ceph

For a general overview, check out Sage's tech talk [here](https://www.youtube.com/watch?v=t5UIehZ1oLs). For details about building Ceph on our machine, continue reading.

Assuming you are in the container, go to the build directory and build:

```bash
root@68407c1d87a5:/ceph# cd build
root@68407c1d87a5:/ceph/build# cmake ..
[...snip...]
root@68407c1d87a5:/ceph/build# make -j24
```