## Welcome!

Thanks for choosing to help with RasPlex - we'll have you up and running in no time.

## About

There is a lot of confusion about what RasPlex is. Put simply, RasPlex is [PlexHT](http://www.plexapp.com/desktop/) for the [raspberry pi](http://www.raspberrypi.org/). RasPlex is **community run** by volunteers (though we do accept [donations](http://srvthe.net/), and is **not** officially affiliated with Plex Inc, though we do have a close and fruitful relationship with the official Plex devs. To re-iterate, RasPlex is a port of the PlexHT **client** to Raspberry pi, not the [Plex Media Server](http://www.plexapp.com/getplex/).

Read more at our [homepage](http://rasplex.com)


## New Developer Bootcamp

### Getting Started

The main thing you'll need to get going is a development environment. Creating the development environment can take a little while, so we recommend that you run the process overnight. After this, subsequent builds are much faster.

You have two choices for development environments. You can create your own, native linux development environment, or use one of our provided virtual environments.
+ Read more on [[Native Development Environment Setup]]
+ Read more on [[Virtual Development Environment Setup]]


### Development Architecture

RasPlex uses OpenELEC primarily for it's amazing cross compiler toolchain, but also for the packages that they provide that are required by XBMC. RasPlex is made up of two main components - OpenELEC, which provides the linux operating system that runs the other component - Plex Home Theater (PHT). PHT is build on the latest XBMC code, which is why it is possible to easily get it to run on the Raspberry Pi.

Since Raspberry Pis use an arm ISA, it is necessary to use a cross compiler to generate the executables from a standard desktop computer, running x86_64 or x86 ISA's. When you run a build from OpenELEC for the first time (or on a new version of openelec) the first thing it does is use the local system's compiler to create a cross compiler. The cross compiler will build the binaries that can run on the raspberry pi. The final product is then put on a squashfs system by OpenELEC (we are hoping to change this since its read only), and then converted into block-device image file. This can then be written directly to an SD card, bootable by the Raspberry Pi

### Getting help and contributing back

For help, please connect to the irc server at irc.srvthe.net port 9999 using SSL, and join channel #plex, or use the [web client](http://chat.srvthe.net). You can also email Dale directly at dale.hamel@srvthe.net

You will need a github account - create one now!

Once you've proven yourself as a dev, you will be added to the "rasplex developers" group, and will be able to work directly off our repos. Until then, you will need to fork our repos and generate pull requests with your changes.

If you have trouble using git, we are happy to teach you :)

If you are looking for work to do, check out our issues page. The best way to co-ordinate is in the chat room.

## Advanced Topics

* [[Update system]] - Details on how the autoupdate system works
* [[RasPlex Installers]] - Details on how to build and develop the RasPlex GUI installers

## FAQ 

Read more at [[Developer FAQ]]