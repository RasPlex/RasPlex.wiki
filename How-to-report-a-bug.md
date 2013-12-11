The more information you give us, the more likely we are to be able to solve the problem. 

Vague issues create a lot of noise and will be filtered if they are not clarified.

Log files are most likely to give us what we need to debug the problem.

Before you report an issue, you **must** search for similar issues. If there is one, add more detail to it. If there isn't, then you can make a new one.

Report general RasPlex bugs against the [rasplex meta repository](https://github.com/RasPlex/RasPlex/issues) (this repo, there is a link to the issues page on the right ---->)

Report problems with the installer against [the installer directly](https://github.com/RasPlex/rasplex-installer/issues).

## Hardware and Version info

### Required

+ Size of Raspberry Pi (256, 512)
+ Type of SD card (SDHC class 10?)
+ **Version of RasPlex** (if not the latest, please see if the problem exists on latest first)
+ Log files
+ Best description you can give of the problem
+ Steps to reproduce (what were you doing when it happened? Can you make it happen again?)

### Helpful

+ Version of Plex Server
+ Type of plex server (NaS? Remote? Local?)
+ Power supply type and power rating ( amperage?)

### Super awesome

+ A video (screen cap or just phone video) of the problem occurring (especially useful for weird bugs)

## Log files

Find the IP of rasplex from your router, or by going into "RasPlex Settings, connections". Sometimes just using "rasplex" will or "rasplex.local" work, but this isn't reliable.

SSH in to RasPlex (if you are on windows you will have to download [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) using username "plexuser" password "rasplex", and get us the following file:

/storage/.plexht/temp/plexhometheater.log


Put the contents in pastebin, either using a pastebin script or copying the output of "cat" from the buffer.

A very useful way to trim down the logs is "grep -i error /storage/.plexht/temp/plexhometheater.log" to submit only errors.

(https://sentynel.com/project/Pastebin_Script)
NOTE: you can now just run the command "pastelog" and get a url to the pastebin, but this won't work with larger log files.

Put it in a pastebin, and include the URL here.
 
```bash

ssh plexuser@rasplex.local # or whatever the ip is
(enter password "rasplex")
grep -i error /storage/.plexht/temp/plexhometheater.log # use plexhometheater.old.log if plex crashed
(go to pastebin.com and copy the results of the above to a log)
tail -n 40 /storage/.plexht/temp/plexhometheater.old.log # give us the last 40 lines of logs, more the better.
(do the same)
```

Include the pastebin URLs in your bug report.