## Welcome!

Thanks for choosing to help with RasPlex - we'll have you up and running in no time.



## New Developer Bootcamp

### Getting Started

The main thing you'll need to get going is a development environment. Creating the development environment can take a little while, so we recommend that you run the process overnight. After this, subsequent builds are much faster.

You have two choices for development environments. You can create your own, native linux development environment, or use one of our provided virtual environments.
+ Read more on [[ How to setup a virtual development environment | Vagrant Setup]] (Basic / easier, slower but more reliable - OSX/Windows/Linux host)
+ Read more on [[Native Development Environment Setup]] (ADVANCED, but more performant - linux only)

Once you have a build environment set up, it's important to know how the [[build system works | rasplex buildsystem]]

### Running A Build

Builds are wrapped by our "buildman" script, that automates a few things and then wraps the normal "make" command. The output of a successful build will eventually be a .img file that you can flash to your raspberry pi.

The first time you run a build, OpenELEC will build itself, package by package, then build the target (in this case, plexht), and all of its dependencies. It will build any build-time dependencies first, then the target, then any remaining dependencies. Before any build time dependencies are built, the toolchain itself is built. OpenELEC won't rebuild any packages that it doesn't have to - if it has already got an up-to-date version of a package, it will just skip building it. The exception to this is when changing OpenELEC versions - the entire system must be rebuilt. Running a full rebuild typically takes several hours.

After the first build is complete, you can simply rebuild the target (plexht), by using the "-f" flag to buildman. Rebuilding the target will take only a few minutes. If you are doing incremental tests, you shouldn't bother using buildman - you can make changes directly in the build directory, then sync them back with the "sync-repo" script in the build directory. Even better in this case would be to use buildman's "--wip" option, to link your plex-home-theater repo to the actual build repo, this will keep track of your changes.

Project admins also have the option to deploy builds to sourceforge using buildman via their ssh credentials.

To see what buildman can do for you, run:

```bash
./buildman -h
```


### EzChair® Build process for PlexHT

Typically, OpenELEC fetches archives from a central location for every package. This is very time and bandwidth consuming if done over and over for plex-home-theater, so we have worked around it. When debugging minor changes, you don't want to have to constantly rebuild the whole project either - you want to take advantage of cached object files. Our "--wip" builds enable this very easily. 

The usage looks like this, from the root of the OpenELEC.tv repo:
+ ./buildman --wip -r -f # forces a new wip build
+ (wait for build to complete)
+ cd build.rasplex-RPi.arm.3.Y.Z/plexht-wip
+ (make any changes you want, then run "make", do some testing, repeat)
+ Review and commit your changes
+ Push your changes for PR with something like "git push origin HEAD:my-awesome-changes", then go to github and submit the branch for PR against rasplex-dev 

![JUST SHIP IT](http://media.tumblr.com/65a941021547ad5284b970a6a299f08f/tumblr_inline_mw6ouyNQFQ1r3hlrl.gif)

### Developer tools

Stub! Add more details on tcpdump, gdb, strace, top, free, etc here

#### vcdbg - debugging graphical issues

vcdbg reloc shows available memory.

vcdbg reloc |grep "[" | awk '{split($0,a," "); print a[12]}' | awk '{split($0,a,","); print a[1]}' | awk '{sum+=$1}END{print sum}'

http://www.raspberrypi.org/forum/viewtopic.php?f=67&t=23185

### Issue management

Please file issues against [the rasplex meta repo](https://github.com/RasPlex/RasPlex/issues?labels=bug&state=open), and pull issues from here for service.

When you close an issue, be sure to reference the commit that fixes it.

If you have a fix, generate a PR and reference the pull request in the issue.

### Getting help and contributing back

For help, please connect to the irc server at irc.srvthe.net port 9999 using SSL, and join channel #plex, or use the [web client](http://chat.srvthe.net). You can also email Dale directly at dale.hamel@srvthe.net

You will need a github account - create one now!

Once you've proven yourself as a dev, you will be added to the "rasplex developers" group, and will be able to work directly off our repos. Until then, you will need to fork our repos and generate pull requests with your changes.

Pull requests are done against our "rasplex-dev" branch.

If you have trouble using git, we are happy to teach you :)

If you are looking for work to do, check out our issues page. The best way to co-ordinate is in the chat room.

## Advanced Topics

* [[Update system]] - Details on how the autoupdate system works
* [[RasPlex Installers]] - Details on how to build and develop the RasPlex GUI installers

## FAQ 

Read more at [[Developer FAQ]]