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
$ docker tag ceph/daemon:8adf01b michaelsevilla/ceph:8adf01b
$ docker push michaelsevilla/ceph:8adf01b
```

## Check out some CloudLab Nodes

Using our CloudLab [experiment profile](https://www.cloudlab.us/show-profile.php?uuid=20f9ef20-ad48-11e7-9b1e-90e2ba22fee4) to provision 10 Ubuntu nodes with Docker installed. Then push your keys to these nodes:

```bash
wget https://raw.githubusercontent.com/michaelsevilla/anonymous-popper/master/images/install/pushkeys.sh
chmod 750 pushkeys.sh
CLOUDLAB_NODES="c220g2-011106.wisc.cloudlab.us c220g2-011327.wisc.cloudlab.us c220g2-011313.wisc.cloudlab.us c220g2-011316.wisc.cloudlab.us c220g2-011112.wisc.cloudlab.us c220g2-011303.wisc.cloudlab.us c220g2-011329.wisc.cloudlab.us c220g2-011317.wisc.cloudlab.us c220g2-011107.wisc.cloudlab.us c220g2-011330.wisc.cloudlab.us" ./pushkeys.sh
```

Log into the head node