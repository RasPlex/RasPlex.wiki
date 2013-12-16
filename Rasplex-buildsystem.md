## Development Architecture

RasPlex uses OpenELEC primarily for its amazing cross compiler toolchain, but also for the packages that they provide that are required by XBMC. RasPlex is made up of two main components - OpenELEC, which provides the linux operating system that runs the other component - Plex Home Theater (PHT). PHT is build on the latest XBMC code, which is why it is possible to easily get it to run on the Raspberry Pi.

Since Raspberry Pis use an arm ISA, it is necessary to use a cross compiler to generate the executables from a standard desktop computer, running x86_64 or x86 ISA's. When you run a build from OpenELEC for the first time (or on a new version of openelec) the first thing it does is use the local system's compiler to create a cross compiler. The cross compiler will build the binaries that can run on the raspberry pi. The final product is then put on a squashfs system by OpenELEC (we are hoping to change this since its read only), and then converted into block-device image file. This can then be written directly to an SD card, bootable by the Raspberry Pi.

So there are two main repos with rasplex:
+ [Our fork of openelec](https://github.com/RasPlex/OpenELEC.tv), which provides the build toolchain and Linux OS - our payload delivery system.
+ [Our fork of PlexHT](https://github.com/RasPlex/plex-home-theatre), which is the payload that we are delivering with OpenELEC.

### OpenELEC build system

Openelec is pretty amazing. The first time you run a build with OpenELEC, it will use your native compiler to build a cross compiler and other arm tools that will translate your intel/amd system to arm. 

Buildman will call scripts/image with some arguments. This script will resolve dependencies and figure out what order to build things in. The 'packages' folder specifies how packages should be built, and installed. There are 4 important files to know about:

+ meta - describes stuff like the version and dependencies of the package, and where to get the package source
+ unpack - describes any special instructions on how to unpack the source
+ build - describes how to build the package
+ install - describes how the package should be installed
+ package.mk - this is the new format that combines all of the above into a single file with several steps

Each time a package is made, a stamp file is created in the build director's '.stamp' subfolder. This is how openelec knows which packages to skip if a build is interrupted, or rerun.

Inside the build folder are two important folders:

+ image - this is where all executables, etc end up, and what will become the root filesystem of the complete image
+ toolchain - this is where the cross compiler is placed, as well as any library dependencies or headers needed during linktime

### PlexHT build system

Unlike XBMC, plex uses cmake as a build system. The specifics for raspberry pi are found in "plex/CMakeModules/PlatformConfigRPI.cmake"

On the OpenELEC side of things, this is invoked through "packages/mediacenter/plex/plexht/build", which specifies some variables and flags for cmake.

Adding new files, or tracking new files added by upstream XBMC, involves modifying the existing CMakeList.txt files. There are lots of examples of this. Any changes specifically for raspberry pi should be wrapped in 'if(TARGET_RPI)', so that the changes can eventually be upstreamed to plexinc's plex-home-theater-public repo.

## Debugging
 
Ensure that you use the '-d' flag when building. We have a few tools already working for debugging:

+ gdb
+ strace
+ tcpdump

But we are trying to add some profilers as well  

+ grof
+ oprofile 
+ systemtap

We plan on either doing tandem releases of release / debug for each version from now on, or at least having debug symbols available.

