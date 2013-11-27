## Why Virtual?

Providing a virtual development environment lowers the barrier to entry. Since we require a linux based environment, this allows OS X and Windows users to run builds without a native linux solution.

If you already have a native linux installation, the performance will be much better in than.

## What is it?

We provide vagrant boxes that will run on OS X, Windows, and Linux. This box already has all dependencies and a build environment set up inside it, with the important repos already cloned.

It wouldn't be a bad idea to review the [Vagrant documentation](http://docs.vagrantup.com/v2/).

## How do I use it?

You'll need 3 things:
+ Install [Vagrant](http://downloads.vagrantup.com/) for your platform
+ Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads) for your platform
+ The RasPlex vagrant box, provided from dropbox below.

To install Vagrant, download the appropriate package or installer from the downloads page, and install it using standard operating system procedures. On Windows and Mac OS X, the vagrant command should automatically be placed on your PATH. On other systems, you must add /opt/vagrant/bin to your PATH. You must also install virtualbox, which is the vagrant backend.

### Special note for windows

If you are on windows, you must also [install an ssh client](http://docs-v1.vagrantup.com/v1/docs/getting-started/ssh.html). You can get "vagrant ssh" working by following the instructions from [stackoverflow](http://stackoverflow.com/questions/9885108/ssh-to-vagrant-box-in-windows)

Download Putty: http://www.chiark.greenend.org.uk/~sgtatham/putty/

In putty, set up a new connection far vagrant.

```
HostName: 127.0.0.1
Port: 2222
```
When you connect(Terminal Screen):

```
User: vagrant
Passwd: vagrant
```

Before you try to connect (after you have your box setup), verify your VM using cmd.exe:

```
vagrant status
```

If it is down use:

```
vagrant up
```


## Setting up the vagrant box

Open up a terminal (command prompt on windows), and verify that vagrant is on the path by typing "vagrant -v". You should see output like "Vagrant 1.3.5".

The rest is a piece of cake:

```bash
mkdir rasplex-dev 
cd rasplex-dev
vagrant box add rasplex http://sourceforge.net/projects/rasplex/files/vagrant/rasplexdev-env.box/download
vagrant init rasplex
vagrant up 
vagrant ssh # except on windows, without private key setup
```

(we also have a mirror at https://dl.dropboxusercontent.com/u/12363834/rasplexdev-env.box in case sourceforge doesn't work)
(We'll be adding more images at https://sourceforge.net/projects/rasplex/files/vagrant/ once we have a couple of others)

Please note that the vagrant box is 1.3 GB, so it will take about 30 minutes to download on a 1MB/s connection. We're working on making the image smaller...

You should now be in your vagrant box!

## Creating a Vagrant Box (advanced)

If you'd like to create your own vagrant box to distribute, follow the guide to [[Creating a RasPlex Vagrant Box]]
