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
sudo apt-get install build-essential chrpath diffstat gawk libncurses5-dev python3-distutils texinfo
````
