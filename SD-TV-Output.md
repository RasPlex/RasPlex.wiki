## Overview

By default RasPlex uses HDMI, but many users would like to use the Analog outputs. 

We will try to come up with a better solution, but for the time being you must manually force RasPlex to go to SDTV mode.

## How to do this

You need to edit the Raspberry Pi config.txt file to do this. 

You must select an SDTV mode and SDTV aspect to suit your needs:


    sdtv_mode defines the TV standard for composite output (default=0)
    sdtv_mode=0    Normal NTSC
    sdtv_mode=1    Japanese version of NTSC – no pedestal
    sdtv_mode=2    Normal PAL
    sdtv_mode=3    Brazilian version of PAL – 525/60 rather than 625/50, different subcarrier
    sdtv_aspect defines the aspect ratio for composite output (default=1)
    sdtv_aspect=1  4:3
    sdtv_aspect=2  14:9
    sdtv_aspect=3  16:9

You have to disable the HDMI output commenting out the following parameter:

    hdmi_force_hotplug=1
    hdmi_drive=2

In this way

    #hdmi_force_hotplug=1
    #hdmi_drive=2

### On your PC

After flashing RasPlex to an SD card, the Linux partition that RasPlex lives on will not show up on your computer (unless you run Linux). However, the configuration file lives on a FAT32 partition, which is readable and writeable by both OS-X and Windows.

You can simply open the config.txt with a text editor, and make the necessary changes.

### By SSH

You can ssh into RasPlex and modify the config file with vi or nano

You must be root:
    
    su

Password is rasplex

    mount /flash -o remount,rw
    vi /flash/config.txt
    mount /flash -o remount,ro

Then reboot