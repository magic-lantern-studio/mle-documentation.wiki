This page describes work being done to bring up the Magic Lantern Studio SDK and Titles on a Raspberry Pi platform.

# Resources

* [Raspberry Pi home site](https://www.raspberrypi.com/software/)
* [Cross compile Qt 5 for Raspberry Pi 3](http://heavybaremetal.com/index.php/blog/6-how-to-cross-compile-qt-5-for-raspberry-pi-3)

# Dependencies

* Ubuntu 20.04 LTS 64-bit Linux OS

# Details

## Setup Host Development Machine

These instructions use the Ubuntu 20.04 LTS 64-bit Linux platform for building the Raspberry Pi image using Yocto.

### Install Linux packages on Host Development Machine

````
sudo apt-get update
sudo apt-get install build-essential chrpath diffstat gawk libncurses5-dev python3-distutils texinfo git
````

### Configure for Bash Shell

Change the default Ubuntu shell from _dash_ to _bash_ by running this command from a shell:

````
sudo dpkg-reconfigure dash
````

Choose **No** to dash when prompted.

### Configure Yocto Build System


#### Clone the dependency repositories

For all upstream repositories, use the **dunfell** branch.

The directory layout described here is my preference. All of the paths to the meta-layers are configurable. If you choose something different, adjust the following instructions accordingly.

First retrieve the main Yocto project _**poky**_ layer:

````
git clone -b dunfell git://git.yoctoproject.org/poky.git poky-dunfell
````

Then retrieve the dependency layers:

````
cd poky-dunfell
git clone -b dunfell git://git.openembedded.org/meta-openembedded
git clone -b dunfell https://github.com/meta-qt5/meta-qt5
git clone -b dunfell git://git.yoctoproject.org/meta-raspberrypi
git clone -b dunfell git://git.yoctoproject.org/meta-security.git
````
These repositories shouldn’t need modifications other then periodic updates and can be reused for different projects or different boards.

Retrieve Magic Lantern common meta-layer changing some upstream package defaults and adding a few custom recipes.

````
git clone -b dunfell https://github.com/jumpnow/meta-jumpnow
````

#### Clone the meta-rpi repository

Create a separate sub-directory for the _**meta-rpi**_ repository before cloning. This is where you will be doing your customization.

````
mkdir ~/rpi
cd ~/rpi
git clone -b dunfell git@github.com:jumpnow/meta-rpi.git
````

The _**meta-rpi/README.md**_ file has the last commits from the dependency repositories that I tested. You can always checkout those commits explicitly if you run into problems.

#### Initialize the build directory

Choose a build directory. I tend to do this on a per board and/or per project basis so I can quickly switch between projects. For this example I’ll put the build directory under _~/rpi/_ with the _meta-rpi_ layer.

You could manually create the directory structure like this

````
mkdir -p ~/rpi/build/conf
````

Or you could use the Yocto environment script _**oe-init-build-env**_ like this passing in the path to the build directory

````
source poky-dunfell/oe-init-build-env ~/rpi/build
````

The Yocto environment script will create the build directory if it does not already exist.

#### Customize the configuration files

There are some sample configuration files in the _meta-rpi/conf_ directory.

Copy them to the _build/conf_ directory (removing the ‘_-sample_’)

````
cp meta-rpi/conf/local.conf.sample build/conf/local.conf
cp meta-rpi/conf/bblayers.conf.sample build/conf/bblayers.conf
````

If you used the _oe-init-build-env_ script to create the build directory, it generated some generic configuration files in the _build/conf_ directory. If you want to look at them, save them with a different name before overwriting.

It is not necessary, but you may want to customize the configuration files before your first build.

> Warning: Do not use the ‘~’ character when defining directory paths in the Yocto configuration files.