The XBMC on which Plex and therefore RasPlex is based was designed for controlling it with a remote Control. While also supporting mouse, keyboard, and touch controls, the main method of control is designed around using the typical remote.

The HDMI connection of the Raspberry Pi with Rasplex installed features CEC (Consumer Electronics Control) connection between the Raspberry Pi and your TV and its remote.

In the **PREFERENCES --> SYSTEM --> INPUT DEVICES --> PERIPHERALS**  you will find your CEC connected device listed. Select it and then select OK and you will be taken to the options for configuring the CEC connection.

You have to experiment with the buttons on your remote to find out what buttons do what in which part of RasPlex as standard with your TV remote.

## Configuration & Tweaking Your Remote
To do this one needs to:

*1. Create or tweak a file named _**remote.xml**_ to correct functions or add add missing functions to the CEC configuration.

This is an example of the contents of this remote.xml file:

    <keymap>
      <global>
        <remote>
          <yellow>Play</yellow>
          <blue>FastForward</blue>
          <red>Rewind</red>
          <green>Stop</green>
          <left>Left</left>
          <right>Right</right>
          <up>Up</up>
          <down>Down</down>
          <select>Select</select>
        </remote>
      </global>
    </keymap>"


* 2. This file is then moved to:
**_/storage/.plexht/userdata/keymaps_**

using an SSH connection from your computer to you Raspberry Pi.

* 3. The Raspberry Pi must be restarted to read the new configuration file.

**__________________________________________________________________________**

A full XMBC keyboad.xml file that you can tweak and rename remote.xml can be found at:
https://raw.github.com/xbmc/xbmc/master/system/keymaps/keyboard.xml

NOTE you can keep the whole file and just tweak the settings you want to try to get to work. Buttons configs that do not apply to your remote will be ignored as they cannot be mapped.
The <global> section is a fall through - they will only be used if the button is not used...

The actions that can be used are listed here:
http://wiki.xbmc.org/index.php?title=Action_IDs

More info on keymaps can be found at:
http://wiki.xbmc.org/index.php?title=Keymap






