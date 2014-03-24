The XBMC on which Plex and therefore RasPlex is based was designed for controlling it with a remote Control. While also supporting mouse, keyboard, and touch controls, the main method of control is designed around using the typical remote.

The HDMI connection of the Raspberry Pi with Rasplex installed features CEC (Consumer Electronics Control) connection between the Raspberry Pi and your TV and its remote.

In the **PREFERENCES --> SYSTEM --> INPUT DEVICES --> PERIPHERALS**  you will find your CEC connected device listed. Select it and then select OK and you will be taken to the options for configuring the CEC connection.

You have to experiment with the buttons on your remote to find out what buttons do what in which part of RasPlex as standard with your TV remote.

## Configuration & Tweaking Your Remote
To do this one needs to:

*1. Create or tweak a file named _**remote.xml**_ to correct functions or add add missing functions to the CEC configuration.

This is an example of the contents of this remote.xml file:

_**<keymap>**_
  _**<global>**_
    _**<remote>**_
      _**<back>Return</back>**_
      _**<yellow>Play</yellow>**_
      _**<blue>FastForward</blue>**_
      _**<red>Rewind</red>**_
      _**<green>Stop</green>**_
      _**<left>Left</left>**_
      _**<right>Right</right>**_
      _**<up>Up</up>**_
      _**<down>Down</down>**_
      _**<select>Select</select>**_
    _**</remote>**_
  _**</global>**_
_**</keymap>**_

* 2. This file is then moved to:
**_/storage/.plexht/userdata/keymaps_**

using an SSH connection from your computer to you Raspberry Pi.

* 3. The Raspberry Pi must be restarted to read the new configuration file.

***

More info on keymaps can be found at:
http://wiki.xbmc.org/index.php?title=Keymap

The actions that can be used are listed here:
http://wiki.xbmc.org/index.php?title=Action_IDs





