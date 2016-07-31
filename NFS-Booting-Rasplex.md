This is a basic overview for quick-configuration of NFS with RasPlex.

Note: This does *not* work with current versions of RasPlex, as the included kernel does not have NFS support compiled in. I was able to get it working with a custom compile of the kernel though.

Disclaimer: I use Debian for my Linux needs; commands may differ for your preferred flavor.

First up, install the NFS server package (I also list 7zip here as we need it later):
`apt-get update && apt-get install nfs-kernel-server p7zip-full`

Next, we need to prepare the directory that we'll be using for RasPlex's System image, and disk storage requirements.

* /home/rasplex
* /home/rasplex/system
* /home/rasplex/disk
* /home/rasplex/disk/plex1
* /home/rasplex/disk/plex2... and you get the idea.

Now we need to export these directories with NFS so they are accessible to the network's NFS clients:

We need to edit `/etc/exports` and add the parent RasPlex directory to the bottom of the file:
 `/home/rasplex  *(rw,no_root_squash,no_all_squash,no_subtree_check)`

Once this is done, close whichever editor you prefer to use and run `exportfs -rv`, this should now tell you that you've exported /home/rasplex, and we are ready to start preparing the RasPlex SD cards.
***

For the SD cards, because we are using NFS for all our needs, you can use the cheapest, slowest, and smallest SD cards you can find, they are only used when you turn your device on for about 5 seconds and then ignored until the next restart.



I'm going to configure two SD cards in this tutorial as per the directory structure.

First up, we need to grab the required files out of the image files for RasPlex to use, for this guide I'm grabbing the .img.gz file.
Make another directory in /home/rasplex called images (/home/rasplex/images), and move this file into the images folder.

next, we need to extract the .img from the .gz file: `gunzip rasplex-x.x.x.img.gz`

and now we extract the .img with 7zip: `7z e rasplex-x.x.x.img`

This will extract the contents of the RasPlex image file into the working directory and allow us access to 0.fat.

Now, make another directory called mount (/home/rasplex/images/mount) and type: `mount -o loop 0.fat /home/rasplex/images/mount` and then swap to the mount directory.

In this directory, there are a few files. First up we need to prepare a folder to work out of. `mkdir /home/rasplex/configs`

Now we copy all of the data from the mounted fat file to the config directory: `cp -rv * /home/rasplex/configs`

Now we need to move RasPlex into the NFS folder for booting. `mv SYSTEM /home/rasplex/system`

This leaves a few very, very small files. 9MB all up, perfect for a junky SD card.

First up, you'll want to edit "cmdline.txt" and replace all of the contents with

`ip=dhcp boot=NFS=192.168.3.10:/home/rasplex/system disk=NFS=192.168.3.10:/home/rasplex/disk/plex1 ssh`

Close and save the file, and then copy these onto a basic SD card formatted with FAT (I use windows for the SD cards so I don't have exact SD card configuration commands at this stage)

Repeat this process for each new RasPlex you are installing on your network, and you will only ever have to change /home/rasplex/disk/plex1, plex2, for each new directory & each device that is linked to that directory.

_You will also be able to upgrade them all at once from a single SYSTEM file by re-following the process and just replacing the existing SYSTEM file in the /home/rasplex/system folder._

**Remember, you need to ensure that you use the correct IP address for your NFS server (Set it statically).**

If you need any further help, the best place to ask is on irc at irc.srvthe.net #plex !
***


**OPTIONAL** Now you'll want to slightly overclock your RPi as SD card corruption is no longer a relevant issue.

Edit config.txt and go to the very bottom of the file. Here you'll see over_voltage=0 and a couple of other settings.

I have found (across more than ten devices) that the best settings are:
* over_voltage=2
* hdmi_force_hotplug=1
* hdmi_drive=2
* gpu_mem_256=64
* gpu_mem_512=140
* arm_freq=930
* core_freq=330
* sdram_freq=450

**Please understand while this may have worked for me across many devices, this may not work for everyone. Overclock at your own risk.**
**OPTIONAL!!**