## Getting Started

We'll use an existing box as an example, but you could use any [vagrant box](http://www.vagrantbox.es/) as a starting point, adjusting the clean.sh script as necessary. You could theoretically also use packer and something like [this guy](https://bitbucket.org/ariya/packer-vagrant-linux/src) did to build from source.

We'll do a few things:
+ Set up the development toolchain
+ Clean up the image, to shrink the disk size
+ Package the box

### Setting up the development toolchain

Basically, just install git, whatever build tools you need, and clone the [openelec](https://github.com/RasPlex/OpenELEC.tv.git) repo, then try doing a build to make sure it has all it's dependencies.

### Clean up the image to make it "bootscale"

Creating files and deleting them causes entropy on the filesystem, we'll use this clean script to remove that entropy (as well as unnecessary cached files). This makes the image bootscale*.

```bash
#!/bin/bash -xe
#This script is to shrink the image size as much as possible
# script must be run as root

rm -rf /home/vagrant/OpenELEC.tv
[ -d /home/vagrant/.ccache-openelec ] && rm -rf /home/vagrant/.ccache-openelec

apt-get -y autoremove
apt-get clean

rm -rf /tmp/*

dd if=/dev/zero of=/EMPTY bs=1M || true #write zero to every available free block
rm -f /EMPTY # remove this file
dd if=/dev/zero of=/boot/EMPTY bs=1M || true # do this again for the boot partition
rm -f /boot/EMPTY
sync
```

### Packaging

From outside the VM run:

```bash
vagrant package 
du -hs package.box # this should be pretty small
```

Then just upload the box to sourceforge, in it's own directory under "vagrant".

