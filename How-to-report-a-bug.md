tl;dr give us useful information or we can't help you. Minimum: Serial number, crash ID (if known),  debug logs, rasplex version, and plex media server version with a description of the bug. Without this, your issue will probably be closed or ignored as it's just adding to the noise.

Submitting an issue is one of the best ways to get nagging problems fixed. It's pretty cool if you think about it, that you can work directly with the developers to help make RasPlex better! Submitting an issue will take some time, so please commit to owning the issue and pushing it forward. By submitting an issue, you are participating in development! Thank you so much.

The more useful information you give us, the more likely we are to be able to solve the problem. 

Vague issues create a lot of noise and will be filtered or summarily closed if they are not clarified.

Log files are and crash ids / serial numbers are the most likely to give us what we need to debug the problem.

Report general RasPlex bugs against the [rasplex meta repository](https://github.com/RasPlex/RasPlex/issues) (this repo, there is a link to the issues page on the right ---->)

Report problems with the installer against [the installer directly](https://github.com/RasPlex/rasplex-installer/issues).

## Before you report a new issue

1. Make sure the issue is consistent - it has happened more than once, or it is something constant under some circumstance.
2. Check if it's a known issue with a workaround defined on the [troubleshooting page](https://github.com/RasPlex/RasPlex/wiki/Troubleshooting). Go to the [forums](https://forums.plexapp.com/index.php/forum/126-rasplex/) or [chatroom](http://chat.srvthe.net/) to try to see if this is a known issue, and get some front line help. Most problems can be solved before an issue is ever generated.
3. You **must** search for similar issues that have already been filed. If there is one, add more detail to it. If there isn't, then you can make a new one.


## Details to include

### Required

+ Serial number of your pi (new!)
+ Crash ID, if known - you can get this from the debug log if a crash was sent (new!)
+ Size of Raspberry Pi (256, 512)
+ Type of SD card (SDHC class 10?)
+ Internet connection type (Ethernet or Wifi)
+ **Version of RasPlex** (if not the latest, please see if the problem exists on latest first)
+ Log files (ensure that you enable "debug logging in Preferences -> System -> advanced" and try to reproduce the issue)
+ How did you install rasplex? (gui installer, win32 disk imager, what platform OSX/Win/Linux?)
+ Best description you can give of the problem
+ Steps to reproduce (what were you doing when it happened? Can you make it happen again?)

### Helpful

+ Version of Plex Server
+ Type of plex server (NaS? Remote? Local?)
+ Power supply type and power rating ( amperage?)
+ Comment on system load, cpu usage, and free memory (ssh in and run 'top' and 'free -m')

### Super awesome

+ A video (screen cap or just phone video) of the problem occurring (especially useful for weird bugs)

## Log files

Find the IP of rasplex from your router, or by going into "RasPlex Settings, connections". Sometimes just using "rasplex" will or "rasplex.local" work, but this isn't reliable. Ensure that you have debug logging enabled while you reproduce your problem (Preferences -> System -> Advanced).

SSH in to RasPlex (if you are on windows you will have to download [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) 
Using username "plexuser" password "rasplex", and get us the following file:

**/storage/.plexht/temp/**

You want to copy either the:

**plexhometheater.old.log**

or

**plexhometheater.log**

If the Raspberry Pi has restarted from crash or reboot then copy the "plexhometheater.old.log". 

If the Raspberry Pi is still running  while you are debugging then copy "plexhometheater.log".


Put the contents in pastebin. To do this:

**Either:**

Copy the contents of the log file and paste into http://pastebin.com/
Give it a Paste Name / Title
Click SUBMIT button.
It will then sho wyou the resultinging paste bin page.
Copy the URL (eg http://pastebin.com/a4PLs1mX) to include with your bug report.

**Or:**

Using a pastebin script or by copying the output of "cat" from the buffer.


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

## Packet Captures

Most weird or sporadic issues are network related, in which case we really need you to provide us with a packet capture (pcap) file. You can generate a pcap file by sshing in and running a command like one of the following:

```
tcpdump -i eth0 port not 22 -X -s 1000 -c 1000 -w packets.pcap # dumps 1000 packets that aren't SSH to a file
tcpdump -i eth0 port not 22  -w packets.pcap
```

Then use scp or a similar program like sftp to copy the packets.pcap file and post it to a service like dropbox or google drive, and provide us with the link.

# Feature requests

Please keep in mind that we do not have the capacity to implement very many features beyond what is supported by OpenELEC and PlexHT. That being said, occasionally it makes sense to some features to RasPlex, such as the precaching we've recently added, and the automatic partition expanding.

If you have a feature request, please use the 'enhancement' tag on the issue you've filed, and include:

+ The best possible description of the feature you can give (what it should do, in what situations)
+ Why this feature should be included
+ Any examples of where similar features have been implemented of reference (urls, other projects)

Sometimes, if a feature is beyond our capability to develop, we can forward it to plex inc. They have more man power, and if the feature is genuinely a good idea, they might end up developing it for us.