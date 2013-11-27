## Welcome!

Thanks for choosing to help with RasPlex - we'll have you up and running in no time.

## New Developer Bootcamp

### Getting Started

The main thing you'll need to get going is a development environment. Creating the development environment can take a little while, so we recommend that you run the process overnight. After this, subsequent builds are much faster.

You have two choices for development environments. You can create your own, native linux development environment, or use one of our provided virtual environments.
+ Read more on [[Native Development Environment Setup]]
+ Read more on [[Virtual Development Environment Setup]]


## Development Architecture

RasPlex uses OpenELEC primarily for it's amazing cross compiler toolchain, but also for the packages that they provide that are required by XBMC. RasPlex is made up of two main components - OpenELEC, which provides the linux operating system that runs the other component - Plex Home Theater (PHT). PHT is build on the latest XBMC code, which is why it is possible to easily get it to run on the Raspberry Pi.

Since Raspberry Pis use an arm ISA, it is necessary to use a cross compiler to generate the executables from a standard desktop computer, running x86_64 or x86 ISA's. When you run a build from OpenELEC for the first time (or on a new version of openelec) the first thing it does is use the local system's compiler to create a cross compiler. The cross compiler will build the binaries that can run on the raspberry pi. The final product is then put on a squashfs system by OpenELEC (we are hoping to change this since its read only), and then converted into block-device image file. This can then be written directly to an SD card, bootable by the Raspberry Pi

## Advanced Topics

* [[Update system]] - Details on how the autoupdate system works
* [[RasPlex Installers]] - Details on how to build and develop the RasPlex GUI installers

## FAQ 

Read more at [[Developer FAQ]]