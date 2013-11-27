Introduction
------------

This part explains how to setup a development environement for Rasplex on the Raspberry Pi.

This development environement is made of two main parts :

* One cross compile environement running in a debian virtual machine.
* One Raspberry Pi OpenELEC image including RasPlex binaries.

In order to achieve proper building speed, binaries are compiled inside the cross compiling envrionement. 
Once the build succeeds, they are copied over to the Pi for debugging.

We will describe below how to set up each one of these parts.

Installing the cross compiling environement
-------------------------------------------

In order to get this environement you will need to get [VirtualBox](https://www.virtualbox.org/wiki/Downloads)


1. Download and install VirtualBox from the download page both :
    * VirtualBox main program
    * VirtualBox Extension Pack

2. Download and install a Linux distro
    * The OpenELEC build environment should get at least 10GB of free space.
    * We would recommend a very lightweight and console-only installation but you may choose other Linux distributions too
    * Download a full Ubuntu 12.10 or the lightweight Lubuntu [here](http://cdimage.ubuntu.com/lubuntu/releases/12.10/release/lubuntu-12.10-alternate-amd64+mac.iso)
    * Configure your VM to use multiple CPUs and about 1GB RAM if possible  
    * For a console only install press F4 on boot and select `console installation`
    * Just follow the install instructions. Installing such a linux distro is pretty easy nowadays

3. Install all dependencies
    * Install all dependencies via aptitude:
```
sudo aptitude install openssh-server avahi-daemon avahi-utils g++ nasm flex bison gawk gperf autoconf automake m4 cvs libtool byacc texinfo gettext zlib1g-dev libncurses5-dev git-core build-essential xsltproc libexpat1-dev zip autopoint xfonts-utils libxml-parser-perl parted dosfstools default-jre
```


4. Get the RasPlex sources
    * Get the sources via git
      - `git clone https://github.com/RasPlex/OpenELEC.tv.git` (read-only)
      - `git clone git@github.com:RasPlex/OpenELEC.tv.git` (for devs with write capabilities and ssh-key)


At this point you Dev VM should be ready.


Installing the dev RasPlex image
--------------------------------

You need a dev build image for the PI as openelec release build will mount rasplex on a readonly partition.
So get an SD card and the latest dev image here [here](https://sourceforge.net/projects/rasplex/files/latest/download?source=files)

Just install the image with the appropriate method depending on your platform.

Installation instructions can be found [here](http://rasplex.com/get-started/download-rasplex.html)



Getting a build up
---------------

First go into Openelec directory

~~~~~~~~
cd sources/Openelec.tv
~~~~~~~~


Then get the latest version from github

~~~~~~~~
git stash
git pull
~~~~~~~~


Finally start the build specifying the version (0.1.36 in the example below).

~~~~~~~~
./dobuild.sh -v 0.0.36
~~~~~~~~


Full build at the first time will take around 2 hours, so be patient


Sending your build to PI
---------------

To be continued