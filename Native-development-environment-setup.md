## Motivation

If you already have a Linux box, setting up a native development environment will be substantially more performant than a virtual box. This is more for technically savvy devs, who are familiar enough with linux to set things up. These are the same steps that we perform to generate our Vagrantfile. You may want to follow these steps if you don't use Vagrant (for instance, Parallels is faster on OS X).

## Setup

Since there are too many flavours of linux to cover here, we'll assume you know how to use your distro's package manager, and leave it at that. The instructions provided are for Ubuntu, but Gentoo or Archlinux (or even some Redhat based garbage) should work as well. Use a recent Linux, such as Ubuntu 13.10 or 14.04 if it's been released by now. The most important thing needed is a recent linux with git 1.82 or greater.

```
sudo apt-get install git
git clone https://github.com/RasPlex/RasPlex.git
cd RasPlex
git submodule init
git submodule update --remote --recursive
cd OpenELEC.tv
sudo apt-get install openjdk-7-jdk # 6 should be fine too
sudo apt-get install ninja-build
./buildman -wrlfi 
```


This will automatically clone plex-home-theater, then it will start the normal OpenELEC build. OpenELEC will look for things it needs on the path, and if it doesn't find them it will complain, but tell you what it needs. It should be able to automatically install whatever it doesn't have. Follow your distro's documentation to get all the needed dependencies. Usually, java is the most painful thing to install, but openjdk will do just fine.

After about 4-6 hours, depending on how beefy your hardware is, you'll have an image file sitting in the 'tmp' folder of your openelec.tv repo. You can dd this to an sd card (say, /dev/sdh) with:

```bash
dd if=tmp/rasplex-X.X.X.img of=/dev/sdh bs=1MB
```

You can then pop the SD card into your Pi, and away you go!