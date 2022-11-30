This page provides information on how to flash the Raspberry Pi images built using the instructions found on the [Raspberry Pi Investigation Build Instructions](https://github.com/magic-lantern-studio/mle-documentation/wiki/Raspberry-Pi-Investigation-Build-Instructions) wiki page. These instructions assume you are updating the SD card from the Ubuntu 20.04 LTS 64-bit Host Development Platform.

# Copying the binaries to an SD card (or eMMC)

After the build completes, the bootloader, kernel and rootfs image files can be found in **/deploy/images/$MACHINE** with **MACHINE** is coming from your **local.conf**.

The _meta-rpi/scripts_ directory has some helper scripts to format and copy the files to a microSD card.

See [this post](https://jumpnowtek.com/rpi/Working-with-the-raspberry-pi-compute.html) for an additional first step required for the [RPi Compute](https://www.raspberrypi.org/products/compute-module/) eMMC.

## mk2parts.sh Script

This script will partition an SD card with the minimal 2 partitions required for the RPI.

Insert the microSD into your workstation and note where it shows up.

[lsblk](http://linux.die.net/man/8/lsblk) is convenient for finding the microSD card.

For example

````
$ lsblk
NAME    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda       8:0    0 931.5G  0 disk
|-sda1    8:1    0  93.1G  0 part /
|-sda2    8:2    0  93.1G  0 part /home
|-sda3    8:3    0  29.8G  0 part [SWAP]
|-sda4    8:4    0     1K  0 part
|-sda5    8:5    0   100G  0 part /oe5
|-sda6    8:6    0   100G  0 part /oe6
|-sda7    8:7    0   100G  0 part /oe7
|-sda8    8:8    0   100G  0 part /oe8
|-sda9    8:9    0   100G  0 part /oe9
`-sda10   8:10   0 215.5G  0 part /oe10
sdb       8:16   1   7.4G  0 disk
|-sdb1    8:17   1    64M  0 part
`-sdb2    8:18   1   7.3G  0 part
````

So we will use **sdb** for the card on this machine.

It doesn’t matter if some partitions from the SD card are mounted. The _mk2parts.sh_ script will unmount them.

> **WARNING**: This script will format any disk on your workstation so make sure you choose the SD card.

````
cd ~/rpi/meta-rpi/scripts
sudo ./mk2parts.sh sdb
````

You only have to format the SD card once.