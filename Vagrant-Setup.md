## Why Virtual?

Providing a virtual development environment lowers the barrier to entry. Since a Linux based environment is required, Vagrant allows OS X and Windows users to run builds without a native Linux solution. Basically, you just install Vagrant, grab our vagrant file, run "vagrant up", and if you are on windows setup SSH - then you're good to go!

If you already have a native Linux installation, the performance will be much better in that.

## What is it?

We provide Vagrant boxes that will run on OS X, Windows, and Linux. This box already has all dependencies and a build environment set up inside it, with the important repos already cloned.

It wouldn't be a bad idea to review the [Vagrant documentation](http://docs.vagrantup.com/v2/).

## How do I use it?

You'll need 2 things:
+ Install the latest version of [Vagrant](http://www.vagrantup.com/downloads.html) for your platform
+ Install the latest version of [Virtualbox](https://www.virtualbox.org/wiki/Downloads) for your platform
+ A RasPlex Vagrantfile (details below)

To install Vagrant, download the appropriate package or installer from the downloads page, and install it using standard operating system procedures. On Windows and Mac OS X, the vagrant command should automatically be placed on your PATH. On other systems, you must add /opt/vagrant/bin to your PATH. You must also install Virtualbox, which is the Vagrant backend.

### Special note for Windows

If you are on Windows, you must also [install an ssh client](http://docs-v1.vagrantup.com/v1/docs/getting-started/ssh.html). You can get "Vagrant ssh" working by following the instructions from [stackoverflow](http://stackoverflow.com/questions/9885108/ssh-to-vagrant-box-in-windows)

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


## Setting up the Vagrant Box

Open up a terminal (command prompt on windows), and verify that vagrant is on the path by typing "vagrant -v". You should see output like "Vagrant 1.3.5".

Then, make a directory called "rasplex" and change into it (mkdir, cd or chdir), and download the [Vagrantfile](https://github.com/RasPlex/vagrant/releases) (not the .box file).

The rest is a piece of cake, from the directory with the Vagrantfile in it at the command line (cmd on windows, terminal on osx or linux), run (note: DO NOT use sudo for any vagrant commands, this will mess up permissions):

```bash
vagrant up # will automatically download and setup the image
vagrant ssh # gets you in, except on windows, without private key setup, see above for details /setup.
cd RasPlex
bash ./setup.sh # This will clone all the rasplex repos.
cd OpenELEC.tv ./buildman -wrlfi
```

**Please note** that the vagrant box is 500MB, so the download may take a while depending on your connection speed.

You should now be in your vagrant box!

## Tuning the vagrant box

By default, the vagrant image will not use many resources, so you will probably want to let it have more of your host system resources to speed up the build.

Edit the Vagrant file to your needs:

```ruby
  config.vm.customize ["modifyvm", :id, "--memory", "4096"]   #How much host memory in MB can it use?
  config.vm.customize ["modifyvm", :id, "--cpus", "2"]  # How many host CPU cores can it use?
  config.vm.customize ["modifyvm", :id, "--ioapic", "on"] # needed for multiple CPUs
```

In Vagrant Version 2, the syntax changed slightly, as the customize option was made to be virtualbox-specific:

```ruby
config.vm.provider :virtualbox do |v, override|
  v.customize ["modifyvm", :id, "--memory", "8192"] 
  v.customize ["modifyvm", :id, "--cpus", "4"]
end
```

Then restart the vm and verify that your settings were applied

```bash
vagrant reload # or alternatively, vagrant halt followed by vagrant up
vagrant ssh
nproc # how many cores were recognized? Should match --cpus above
free -m # how much free memory was detected? Should be close to --memory above
```

## Graphical vagrant

If you're more comfortable with a GUI, you can [enable it](http://stackoverflow.com/questions/19013851/enabling-gui-in-vagrantfile-settings) in the vagrant file:

```
config.vm.provider "virtualbox" do |v|
    v.gui = true
end
```
## Creating a Vagrant Box (advanced)

If you'd like to create your own Vagrant box to distribute, follow the guide to [[Creating a RasPlex Vagrant Box]]

## FAQ

Q: How do I get files into and out of my vagrant box?
```
A: Vagrant Makes this easy by automatically mounting the folder that you
put your Vagrantfile in to /vagrant inside the virtual machine. 
Just copy files from the host to the vagrant folder to send them to the machine, 
or from the virtual machine to this /vagrant folder to share them with the host.

ls /vagrant
```

Q: Why Vagrant and not just Virtualbox or VM Ware?
```
A: Vagrant is a nice, easy wrapper for Virtuabox or VMWare, 
and enables us to simply share these Vagrant files and run vagrant up 
this reduces the barrier to entry even further by abstracting out the hard parts
```

Q: I put my computer to sleep and now Vagrant is acting WEIRD - what gives?
```
A: This is a problem with Virtualbox. Just reboot it with

vagrant reload