## Thank you so much

Testers are always welcome. One of our core developers, LongChair, started out as a tester (the very first!). Over time, he got his hands dirty, and started profiling and came up with some great performance boosting patches. Becoming a tester is one of the best ways to contribute to the project, especially if you don't have technical skills.

## The art of testing

Really, anyone can be a tester, but we are trying to formalize the role of an official "rasplex tester". The main reason is to get better quality "issues" that our developers can work with. As a tester, you stand between the developers and the end users. You try to find problems with RasPlex, and relay them in a useful way to the developers.

One of the hardest things about being a tester is knowing what problems are actually RasPlex. As a tester, you should have an up-to-date copy of PlexHT installed on your Windows, Mac, or Linux box, so that you can compare the desktop version to RasPlex. If a problem is present on RasPlex but not these other platforms (especially Linux), then it is a legitimate bug. Feature requests outside of what already exists in PlexHT are beyond the scope of RasPlex. Such requests are still welcome, as we can forward them to the Plex developers.

## How to test

You should be able to install RasPlex builds manually, using your chosen platform. We are aiming to make the installation process easier at time of writing using our GUI installers, but manual installation is always a good fallback.

Once you have the image flashed, look for issues, or try to reproduce an existing issue. **In the greatest detail possible**, provide the steps to reproduce the issue. Provide such information as:
+ Plex server version
+ RasPlex version
+ Network topology ( Server connected wired to router? RasPlex connected wired or wireless to router? Multiple subnets? Remote rasplex? )
+ Exactly what you were doing, or can do, to reproduce the issue (provide a list of steps). Verify this yourself at least twice before submitting. 
+ The [[How to report a bug]] information

## Dos and don'ts of testing

Do:
+ Test out the latest stuff, compare it against upstream Plex, XBMC, and other platforms like base OpenELEC, raspbmc, and Xbian
+ Report bugs as github issues against the [RasPlex repository](https://github.com/RasPlex/RasPlex)
+ Talk with developers to try to get these bugs fixed

Don't:

+ Report issues on Facebook, forums, or other social channels - this causes a lot of noise on those channels, and makes it hard for the developers to find
+ Report duplicate issues, unless you aren't sure if it's a duplicate
