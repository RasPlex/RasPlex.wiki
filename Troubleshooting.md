# We're sorry!

While RasPlex works seamlessly out of box for most people, there are a number of patterns we have seen where there are issues that only happen in very specific situations. Thanks for sticking with us, and hopefully this advice will help.

# Issues and workarounds

While we work to fix these issues permanently, we are keeping a list of known workarounds for existing problems here.

## Rasplex rc1 fails to update to rc2 giving 'checksum error'

This has been reported by some users, and appears to have been caused by a conflict between the OpenELEC update system and the plex update system. Just waiting for the OpenELEC system to get rc2 and install it should resolve the problem.

Currently there is no way to retry a failed update, but manually deleting'.plexht/userdata/plexupdateinfo.xml' via ssh will allow it.


Otherwise, please flash rc2 manually, or wait for rc3.



## Rasplex crashes once it finds a local server, or soon after boot

The workaround is to run a full cleanup on your media server. Reference issue: https://github.com/RasPlex/RasPlex/issues/112

## RasPlex screen is tiny / calibration is way off after updating

This is due to a bug that only occurs when updated. The easiest work-around is to do a full re-install rather than update.

## Can't control RasPlex from web app

This will be fixed in a future version of the media server. For now, use plex.tv/web and it should work.

## Only "search" shows up when I launch RasPlex

This is because it couldn't find a media server. Logging into MyPlex on both RasPlex and your server almost always fixes the problem.

## I only get a black screen at boot

This is likely due to an hdmi compatibility issue. Try booting in safe mode by editing config.txt on your SD card, and add "hdmi_safe=1" to the end. If that fixes the problem ( or even if it doesn't ) file a bug report.