
![Installer GUI](http://i.imgur.com/KLdR5kX.png)

## Motivation

The purpose of the GUI installers are to easily flash builds to SD cards for the end user. Many users are not very technically savvy, and having a simple GUI lowers the barrier to entry. We wanted to have a single installer that could be deployed to all 3 major platforms (windows, osx, linux), which is why we chose Qt.

The installer has been forked by the Xbian project as the [xbian universal installer](https://github.com/xbianonpi/xbian-installer-universal), and we are very pleased that they have done this. #HTPCUnite.

## Architecture

The installers are built in Qt, and include code from Win32diskimager. They parse data from Sourceforge, and figure out how to download the file directly. They then un-gzip the file (in memory), and write it to an SD card, selected by the user.

## Hacking

Grab the [repo](https://github.com/RasPlex/rasplex-installer) and read the [readme](https://github.com/RasPlex/rasplex-installer/blob/master/README.md)

