# Live TV

RasPlex (>=0.1.31) has basic support for LiveTV built-in. It can act as LiveTV frontend like XBMC does.

You can run also your TV-Backend on RasPlex by using tvheadend (installed via the OpenELEC add-on). See the OpenELEC wiki for more details on how to do this.


**NOTES**

*LiveTV support is very basic until now. Feel free to try it and report feedback. Don't expect a easy to install and super solid LiveTV system.*
*LiveTV is currently not supported with the default MediaStream skin. You need to use the Confluence skin until now.*
  

## Requirements

 * A running LiveTV backend (<http://wiki.xbmc.org/index.php?title=PVR/Backend>)
 * Most LiveTV content will need a MPEG2 License to play properly (<http://www.raspberrypi.com/mpeg-2-license-key/>)

## Setup

 1. The setup GUI is currently not reachable via the default skin. Go to `settings -> appearance -> skin` and change it from MediaStream to Confluence. 
 * Go to `settings -> Live TV -> General` and select `Enabled`
 * The alert will redirect you to the PVR addon selection now. You can reach this settings via `settings -> addons -> deactivated addons -> PVR-Clients`
 * Select the frontend to use, configure it and select `Enable`

Try accessing the LiveTV menu now and test your setup.


## Final steps

You're done.