# Quickstart

## Package Ceph into a container

Pull the paper repository code and build Ceph using the builder Docker container. We have a convenience script that builds Jewel-based images:

```bash
$ git clone https://github.com/michaelsevilla/anonymous-popper.git
$ cd anonymous-popper/images/ceph/
$ ./build.sh
```

Test the image to make sure it has the version of Ceph we want:

```bash
$ docker run --rm -it --entrypoint=ceph ceph/daemon:8adf01b --version
ceph version 9.0.0-18997-g8adf01b (8adf01b98af39502aa7fe3d10c4b19935508eaa7)
```

Push the image somewhere we can get it.

```bash
$ docker tag ceph/daemon:8adf01b michaelsevilla/ceph-daemon:8adf01b
$ docker push michaelsevilla/ceph-daemon:8adf01b
```

sudo apt-get install -y gdisk